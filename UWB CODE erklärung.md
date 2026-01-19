Unten erst **grob** (wie das Gesamtsystem arbeitet), danach **pro Datei detailliert** (was jede Variable/Funktion/Schleife macht und warum).

---

## 1) Grober Überblick (Gesamtsystem)

Du hast ein **UWB-RTLS** (DWM1000/DW1000) mit **Tag + 3 Anchors**:

* **TAG_CODE.ino**: Der **Tag** sendet periodisch einen **BLINK** und startet dann eine **TWR-Lokalisierung** (Two-Way Ranging) über den RTLS-Stack.
* **Anchor_CODE.ino**: **Anchor A (Main/Reference)** ist der Koordinator:

  1. empfängt BLINK vom Tag
  2. startet/akzeptiert das Ranging (liefert **Range A↔Tag**)
  3. sammelt zusätzlich **Range-Reports** von Anchor B und C (B↔Tag, C↔Tag)
  4. berechnet daraus eine **2D-Position** des Tags (bei dir als “DTOA/TDOA” umgesetzt)
  5. macht optional **Antenna-Delay-Kalibrierung** über Mittelwerte
* **ANCHOR_B.ino / ANCHOR_C.ino**: **Slave-Anchors**

  * führen jeweils ihr Ranging “wenn sie dran sind” aus
  * senden ihre gemessene Distanz als **Report-Frame (Typ 0x60)** an Anchor A

### Ablauf als “Zeitplan / Kette”

Der RTLS-Stack wird wie eine **Kette** betrieben:

A → B → C → (zurück zu A)

Das sieht man an `next_anchor`:

* Anchor A: `next_anchor = 2`
* Anchor B: `next_anchor = 3`
* Anchor C: `next_anchor = 1`

### Wichtig: Was bei dir „DTOA/TDOA“ faktisch ist

In Anchor A berechnest du:

```cpp
dtB = (rB - rA)/c
dtC = (rC - rA)/c
```

Das sind **keine echten Empfangs-Zeitstempel-Differenzen**, sondern **aus gemessenen Ranges rückgerechnete Zeitdifferenzen**. Mathematisch entspricht das eher „Range-Difference-Constraints“ (Hyperbeln), ist aber nicht das klassische “TDOA aus ToA-Timestamps”. Funktioniert als Modell trotzdem, solange die Ranges konsistent sind.

---

## 2) Detailliert pro Datei

# A) `TAG_CODE.ino` (Tag)

### Zweck

Der Tag schläft, wacht periodisch auf und startet eine **TWR-Lokalisierung**. Er selbst berechnet keine Distanz; das passiert auf Anchor-Seite.

### Wichtige Blöcke

**1) Includes**

* `DW1000Ng*` + `DW1000NgRTLS.hpp`: RTLS-Funktionen wie `tagTwrLocalize()`.

**2) Pins**

* Für STM32: `PIN_SS = SS`, `PIN_RST = 9`.

**3) Identität**

* `EUI[] = "...:00:00"` → eindeutige UWB-ID des Tags.

**4) `blink_rate`**

* `volatile uint32_t blink_rate = 50;`

  * Tag sendet alle 50 ms einen Messzyklus (sehr schnell; üblich sind eher größere Werte, je nach Systemlast/Kollisionen).

**5) `DEFAULT_CONFIG`**
Muss **auf allen Geräten identisch** sein:

* Channel 5, 850 kbps, 16 MHz PRF, Preamble 256, Code 3, Standard SFD.

**6) Sleep-Konfiguration**
`SLEEP_CONFIG` + `DW1000Ng::deepSleep()`:

* Tag spart Strom zwischen Messungen.
* Nach dem Aufwachen: `spiWakeup()` und `setEUI(EUI)` (weil Teile der Konfiguration nach Sleep ggf. neu geladen werden müssen).

**7) `antennaDelayTag`**

* `uint16_t antennaDelayTag = 16420;`

  * Antennen-Delay beeinflusst ToF/Range-Genauigkeit. Muss im Idealfall passend kalibriert werden.

### Loop-Ablauf

1. `DW1000Ng::deepSleep();`
2. `delay(blink_rate);`
3. `spiWakeup(); setEUI(EUI);`
4. `DW1000NgRTLS::tagTwrLocalize(1500);`

   * Startet den RTLS-TWR-Handshake (BLINK und nachfolgende Nachrichten).
   * Timeout 1500 ms.
5. Wenn erfolgreich:

   * `blink_rate = res.new_blink_rate;` (Anchor kann dem Tag eine neue Rate „zuweisen“)

---

# B) `Anchor_CODE.ino` (Anchor A = Main/Reference)

### Zweck

Anchor A ist:

* **Ranging-Anchor** (misst A↔Tag)
* **Collector** (empfängt B/C-Reports)
* **Position Solver** (berechnet (x,y))
* **Kalibrier-Tool** (Antenna-Delay-Vorschläge)

---

## 1) Mittelwertpuffer (Glättung)

```cpp
#define AVG_WINDOW 80
double avgBufX[...], avgBufY[...]
```

* speichert die letzten 80 Positionsschätzungen
* `addToAverage()` schiebt rein
* `getAveragePosition()` bildet den Mittelwert
* wird doppelt genutzt:

  1. **Glättung** in der Ausgabe
  2. **Startwert** für den Optimierer (wichtig für stabile Konvergenz)

---

## 2) Physik-Konstanten

```cpp
const double SPEED_OF_LIGHT = 299702547.0;
const double DWT_TIME_UNITS = 1/(499.2e6*128);
```

* Lichtgeschwindigkeit (dein Wert)
* DW1000-Zeitbasis (≈ 15.65 ps pro Tick)
* `toa_s = rxTimestamp * DWT_TIME_UNITS` ist aktuell nur Debug (wird nicht für Solver genutzt).

---

## 3) Geometrie (Anchor-Positionen & “Real Tag Position”)

```cpp
position_self = {0,0}   // Anchor A
position_B    = {-2.215, 3.345}
position_C    = { 3.775, 3.15}
```

Und du definierst eine „Real Position“ des Tags über Wand/Fenster-Offsets:

```cpp
float X_TAG = Wandabstand + 0.355;
float Y_TAG = Fensterabstand - 3.935;
```

Das dient als **Ground Truth** zum Vergleichen der Schätzung.

---

## 4) Range-Variablen + “valid_*”

* `range_self`, `range_B`, `range_C`: letzte gemessene Distanzwerte
* `valid_A/B/C`: „letzter plausibler Wert“ (wird nur aktualisiert, wenn > 0.1 m)

Das verhindert, dass ein einzelner Aussetzer sofort alles auf 0 setzt.

---

## 5) Identitäten & Adressen

* `DW1000Ng::setDeviceAddress(1);` → Anchor A hat **Adresse 1**
* `tag_shortAddress = {0x05,0x00}` → Tag-Short-Addr
* Reports von B/C werden anhand `src_addr == 2` oder `3` erkannt.

---

## 6) UWB Konfiguration

`DEFAULT_CONFIG` muss identisch zu Tag/B/C sein, sonst kein sauberes Ranging.

Frame Filter:

```cpp
frame_filtering_configuration_t ANCHOR_FRAME_FILTER_CONFIG = {
  false, false, true, false, false, false, false, true
};
```

Du lässt bestimmte Frame-Typen durch (z. B. Data/Beacon etc.). Wichtig: Du greifst später auf `recv_data[9]` zu, d. h. du erwartest bestimmte Frame-Struktur.

---

## 7) Antenna-Delay-Kalibrierung

* `antennaDelay`, `antennaDelay_B`, `antennaDelay_C`
* `REAL_DISTANCE*` sind bekannte echte Distanzen für Kalibrier-Setup
* Du sammelst je Anchor `N_SAMPLES = 500` Ranges:

  * Mittelwert → Fehler in Metern → Umrechnung in Antenna-Delay-Einheiten über

    ```cpp
    METERS_PER_AD = 0.0047;
    deltaAD = error / METERS_PER_AD;
    suggested = antennaDelay + deltaAD;
    ```

**Interpretation:** Wenn dein Mittelwert zu groß ist, soll AntennaDelay so verschoben werden, dass der gemessene Range näher an REAL_DISTANCE liegt.

---

## 8) “DTOA/TDOA 2D Solver” (Levenberg-Marquardt)

Ziel: Finde Position **X = (x,y)**, sodass die **Range-Differenzen** passen:

* Modell (A ist Referenz):

  * `dB = rB - rA`
  * `dC = rC - rA`

Cost:

```cpp
e1 = (|X-B| - |X-A|) - dB
e2 = (|X-C| - |X-A|) - dC
cost = e1^2 + e2^2
```

Optimierer:

* 25 Iterationen
* Jacobian 2×2 (`j11..j22`)
* LM-Dämpfung `lambda`, wird kleiner bei Erfolg, größer bei Misserfolg
* Startwert:

  * bevorzugt der aktuelle Moving-Average
  * sonst Schwerpunkt der Anchors

**Warum das wichtig ist:** Ohne guten Startwert springt LM gern in lokale Minima oder konvergiert schlecht.

---

## 9) `setup()`

* init DW1000, config setzen, frame filtering, network ID, device address (1), timeouts, antenna delay.

---

## 10) `loop()` – der Kern

### a) Frame empfangen

```cpp
if (!DW1000NgRTLS::receiveFrame()) return;
```

Dann `recv_len` und `recv_data[]`.

### b) BLINK vom Tag

```cpp
if (recv_data[0] == BLINK) {
   transmitRangingInitiation(...)
   anchorRangeAccept(... next_anchor)
   range_self = result.range;
}
```

Das ist der Start eines Messzyklus.

Danach:

* `valid_*` aktualisieren
* wenn alle drei valid sind:

  * `dtB`, `dtC` aus Range-Differenz
  * Solver aufrufen
  * `addToAverage()`
  * Ausgabe: Real Position, DTOA-Position, Mittelwert

### c) Kalibrierung

In jedem BLINK-Zyklus sammelst du die Ranges:

* wenn je Anchor 500 Samples zusammen sind → Vorschläge ausgeben → Zähler reset.

### d) Range-Reports von B/C (Frame Typ 0x60)

```cpp
else if (recv_data[9] == 0x60) {
   src_addr = bytesAsValue(&recv_data[7],2);
   range_mm = bytesAsValue(&recv_data[10],2);
}
```

* `recv_data[7..8]` ist die Source-Adresse (B=2, C=3)
* `recv_data[10..11]` ist Range in mm

Du setzt `received_B/C`, um pro Zyklus nicht mehrfach zu überschreiben.

---

# C) `ANCHOR_B.ino` (Anchor B Slave)

### Zweck

Anchor B führt sein Ranging aus, wenn der RTLS-Stack ihn dran nimmt, und schickt sein Ergebnis per Report an Anchor A.

### Identität

* DeviceAddress = 2
* `EUI "...:00:02"`
* `next_anchor = 3` (danach ist Anchor C dran)

### Setup

* gleiche `DEFAULT_CONFIG` wie alle
* `antennaDelay = 16512`
* Frame Filtering etwas „enger“ als A

### Report-Frame (Typ 0x60)

`transmitRangeReport()` baut:

```cpp
byte rangingReport[] = {
  DATA, SHORT_SRC_AND_DEST, seq,
  netId(2), dest(2), src(2),
  0x60,
  range_mm(2)
};
```

Wichtig sind:

* Ziel: `main_anchor_address = {0x01,0x00}`
* Quelle: `my_address = {0x02,0x00}`
* Range in Millimetern als `uint16_t`

### Loop

```cpp
RangeAcceptResult result = anchorRangeAccept(... next_anchor);
if (result.success) {
   delay(2);
   range_self = result.range;
   transmitRangeReport();
}
```

* `delay(2)` ist ein einfacher Kollisionspuffer.

---

# D) `ANCHOR_C.ino` (Anchor C Slave)

Fast identisch zu B, nur:

* DeviceAddress = 3
* `EUI "...:00:03"`
* `antennaDelay = 16530`
* `next_anchor = 1` (Kette zurück zum Main Anchor A)

Report-Mechanik und Loop sind gleich.

---

## 3) Zwei praktische Hinweise (aus dem Code heraus)

1. **“TDOA” ist bei dir aus Ranges abgeleitet**
   Wenn du wirklich TDOA/DTOA aus Empfangszeiten willst, müssten B und C zusätzlich **präzise RX-Timestamps** (oder ToA-Differenzen) an A senden (nicht nur Range in mm). In deinem Code ist das schon als Kommentar angedeutet.

2. **Kalibrierung: METERS_PER_AD**
   Die Genauigkeit deiner `suggested antennaDelay` hängt extrem daran, ob `0.0047 m/AD` für dein Setup passt. Wenn der Faktor daneben liegt, driftet der Vorschlag.

---

Wenn du willst, kann ich dir im nächsten Schritt auch **die Frame-Bytes (Index 0..11)** einmal sauber als „Protokoll“ aufzeichnen (was an welcher Stelle steht) und markieren, warum Anchor A genau `recv_data[9]` und `recv_data[10]` ausliest.
