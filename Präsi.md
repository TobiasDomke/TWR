Unten bekommst du für **jede der 13 Folien**:

1. **Sprechtext (1:1 vorlesbar)** – so formuliert, dass es natürlich klingt und akademisch rüberkommt.
2. **Wissen & Begriffe (Stichpunkte)** – die wichtigsten Fachbegriffe und „warum macht man das so?“, damit du Rückfragen beantworten kannst.

---

## Folie 1 – UWB-Lokalisierung mit 3 Anchors

### Sprechtext (1:1)

„Guten Tag, ich stelle heute mein Projekt zur UWB-Lokalisierung mit drei Anchors vor. Der Kern ist eine Positionsschätzung in 2D, also ((x,y)), die aus UWB-Messungen abgeleitet wird. In meinem Setup sendet ein Tag regelmäßig ein Signal, und drei Anchors messen daraus Entfernungsinformationen. Die Position berechne ich nicht über drei absolute Distanzen, sondern über zwei Distanzdifferenzen relativ zu Anchor A, also (r_B-r_A) und (r_C-r_A). Dafür nutze ich einen Levenberg–Marquardt-Solver und ergänze eine Stabilisierung über ein Moving-Average-Fenster. Abschließend zeige ich eine Evaluation an 12 Messpunkten mit 26 Läufen, inklusive Fehlerverteilung und Bereichen, in denen das System besonders anfällig ist.“

### Wissen & Begriffe

* **UWB (Ultra Wideband):** Funktechnik mit sehr kurzen Impulsen → prinzipiell gut für Laufzeit-/Entfernungsmessungen.
* **Tag / Anchor:** Tag = mobiles Gerät; Anchors = feste Referenzstationen mit bekannten Koordinaten.
* **RTLS:** Real-Time Location System (Lokalisierung in nahezu Echtzeit).
* **Distanzdifferenzen (r_B-r_A):** „Wie viel weiter weg bin ich von B als von A?“ – das ist robuster interpretierbar als einzelne absolute Werte.
* **Warum Evaluation?** Damit du nicht nur „es funktioniert“, sondern **wie gut** und **unter welchen Bedingungen** sagst.

---

## Folie 2 – Agenda & Beitrag

### Sprechtext (1:1)

„Ich gliedere die Präsentation in fünf Teile: Zuerst skizziere ich Problem und Setup inklusive Geometrie. Danach zeige ich den Datenfluss bis hin zum Messmodell, also warum ich Distanzdifferenzen verwende. Im dritten Schritt erkläre ich den Solver und die Stabilisierung durch Moving Average und Kalibrierung. Dann kommen Evaluation und Ergebnisse, inklusive Metriken und Verteilung. Zum Schluss diskutiere ich Limitierungen und nenne konkrete nächste Schritte. Mein konkreter Beitrag ist dabei die vollständige RTLS-Kette: Der Tag sendet BLINK, Anchor A fusioniert zentral, B und C schicken Range-Reports. Zusätzlich habe ich den 2D-Solver implementiert, Stabilisierung ergänzt und die Auswertung mit Kennzahlen sowie Visualisierungen erstellt.“

### Wissen & Begriffe

* **Warum Agenda?** Wirkt professionell, zeigt Struktur, hilft dir beim Timing.
* **„Mein Beitrag“:** Sag immer klar, was du selbst gemacht hast: Implementierung + Auswertung + Schlussfolgerungen.

---

## Folie 3 – Problemstellung & Erfolgskriterien

### Sprechtext (1:1)

„Ziel ist, die 2D-Position eines Tags mit minimaler Infrastruktur zu bestimmen, konkret mit drei Anchors. Das ist in der Praxis herausfordernd, weil UWB-Messungen im Innenraum häufig durch NLOS und Multipath beeinflusst werden, wodurch Distanzen verzerrt oder sprunghaft werden. Zusätzlich spielt die Geometrie eine große Rolle: Je nachdem, wo der Tag steht, kann derselbe Messfehler sehr unterschiedliche Positionsfehler erzeugen. Außerdem gibt es hardwarebedingte Offsets, insbesondere Antenna-Delay, die systematische Verschiebungen verursachen können. Als Erfolgskriterien betrachte ich deshalb nicht nur eine einzige Zahl, sondern mehrere Metriken wie Mean, Median, RMSE und p95, und ich achte auf Ausreißer und Ortsabhängigkeit. Wichtig ist mir außerdem, dass die Parameter und der Datenfluss nachvollziehbar dokumentiert sind und am Ende ein plausibler Verbesserungsplan steht.“

### Wissen & Begriffe

* **NLOS (Non-Line-of-Sight):** Kein direkter Sichtpfad → Signal läuft Umwege → gemessene Distanz oft zu groß.
* **Multipath:** Mehrere Signalwege gleichzeitig → Messung kann springen/instabil werden.
* **GDOP/Geometrieeffekt:** Ungünstige Anchor-Anordnung oder Tag-Position → Fehler verstärken sich stark.
* **Antenna Delay:** Hardwareverzögerung (Elektronik/Antenne) → konstanter Distanzoffset möglich.
* **p95:** 95% der Fehler liegen darunter → sehr praxisnah (Fast-Worst-Case).

---

## Folie 4 – Systemarchitektur (Tag + 3 Anchors)

### Sprechtext (1:1)

„Hier ist die Systemarchitektur. Der Tag sendet ungefähr alle 50 Millisekunden einen BLINK und geht dazwischen in Deep-Sleep, um Energie zu sparen. Anchor A ist der Main-Anchor mit Adresse 1: Er initiiert das Ranging, sammelt die Messwerte und berechnet die Position. Anchor B und C, mit Adresse 2 und 3, messen ebenfalls ihre Entfernung zum Tag und senden diese Werte als Range-Report-Frames an Anchor A. Die Schlüsselidee ist, dass Anchor A seine eigene Distanz (r_A) mit (r_B) und (r_C) kombiniert und daraus Distanzdifferenzen bildet: (d_B=r_B-r_A) und (d_C=r_C-r_A). Aus diesen Differenzen wird anschließend die Position geschätzt und optional geglättet.“

### Wissen & Begriffe

* **BLINK:** „Hallo“-Telegramm des Tags, das die Kette anstößt.
* **Deep-Sleep:** Stromsparmodus zwischen den Sendungen.
* **Main-Anchor / Fusion:** Zentral rechnen = konsistente Ergebnisse + ein Filter an einer Stelle.
* **Range-Report:** Funkpaket, das die gemessene Entfernung eines Anchors an den Main-Anchor überträgt.

---

## Folie 5 – Datenfluss (Frame-Ebene)

### Sprechtext (1:1)

„Auf Frame-Ebene lässt sich der Ablauf so zusammenfassen: Erstens sendet der Tag den BLINK. Zweitens startet Anchor A den RTLS-Handshake. Drittens führt A Two-Way-Ranging durch und berechnet (r_A). Viertens machen B und C ebenfalls ihr Ranging und bestimmen (r_B) und (r_C). Fünftens senden B und C einen Range-Report an A. In meinem Format ist das ein Frame-Typ 0x60, inklusive Quelladresse und Range in Millimetern. Das ist wichtig, weil A damit die Werte von B und C rein über Funk einsammeln kann – ohne zusätzliche Verkabelung oder Synchronleitungen – und die komplette Fusion zentral passiert. Im aktuellen Stand bilde ich die Zeitdifferenzen effektiv aus ((r_B-r_A)/c) bzw. ((r_C-r_A)/c), also range-basiert, weil B und C keine echten ToA-Zeitstempel übertragen.“

### Wissen & Begriffe

* **TWR (Two-Way Ranging):** Entfernung über Hin- und Rückantwort → robust, weil keine harte Uhr-Synchronisation nötig ist.
* **Frame-Typ 0x60:** Kennzeichnet dein Report-Paketformat.
* **„Range in mm“:** Praktisch, weil integer-stabil; später wird in Meter umgerechnet.
* **Warum zentral?** Ein Ort für Plausibilitätschecks/Filter → weniger Inkonsistenzen.

---

## Folie 6 – Geometrie & Messaufbau

### Sprechtext (1:1)

„Hier ist die Geometrie und der Messaufbau. Ich arbeite in einem 2D-Koordinatensystem, wobei Anchor A als Referenz bei ((0,0)) liegt. Die Positionen von Anchor B und C sind ebenfalls fest eingetragen. Gemessen habe ich 12 reale Messpunkte, insgesamt 26 Läufe. Für jeden Lauf erhalte ich eine Rohschätzung und zusätzlich eine geglättete Schätzung über MA(80). Die Karte zeigt reale Punkte und geschätzte Punkte, und die Pfeile sind Fehlervektoren, also Richtung und Länge der Abweichung. Diese Darstellung ist hilfreich, weil man sofort erkennt, ob Fehler zufällig streuen oder ob es systematische Verschiebungen in bestimmten Bereichen gibt.“

### Wissen & Begriffe

* **Fehlervektor:** Pfeil von Realposition zur Schätzung → zeigt Größe + Richtung des Fehlers.
* **Ortsabhängigkeit:** Lokalisierung ist meist nicht überall gleich gut; Geometrie und Umgebung zählen.
* **Warum mehrere Läufe?** Damit du nicht nur einen Zufallstreffer bewertest, sondern Streuung/Robustheit.

---

## Folie 7 – Messmodell: Distanzdifferenzen

### Sprechtext (1:1)

„Das Messmodell basiert auf Distanzdifferenzen relativ zu Anchor A. Statt drei absolute Distanzen gleichzeitig exakt zu erfüllen, nutze ich zwei Differenzen: (d_B=r_B-r_A) und (d_C=r_C-r_A). Geometrisch entspricht jede solche Differenz einer Hyperbel: Alle Punkte, die dieselbe Differenz haben, liegen auf einer Kurve. Mit zwei unabhängigen Differenzen entstehen zwei Hyperbeln, deren Schnittpunkt die Position ergibt. Formal berechne ich aus einer Positionshypothese (x) die geometrischen Distanzen (r_A(x), r_B(x), r_C(x)) und bilde Residuen, also Abweichungen zwischen Modell und Messung. Die beste Position ist dann diejenige, die die Summe der quadratischen Residuen minimiert. Wichtig als Praxisdetail: In meinem aktuellen Stand sind die Differenzen aus Range-Werten abgeleitet, weil keine echten Ankunftszeitstempel übertragen werden.“

### Wissen & Begriffe

* **Hyperbel:** Menge von Punkten mit gleicher Distanzdifferenz zu zwei Fixpunkten.
* **Residuum:** „Wie stark passt mein Modell zur Messung?“ (Sollte nahe 0 sein.)
* **Warum Quadratsumme?** Standard in Mess-/Schätzproblemen; große Fehler werden stärker bestraft.
* **DTOA/TDOA-ähnlich:** Idee kommt aus „Zeitdifferenz“ – bei dir praktisch aus „Distanzdifferenz“ gebildet.

---

## Folie 8 – Solver: Levenberg–Marquardt (2D)

### Sprechtext (1:1)

„Da die Distanzfunktionen nichtlinear sind – es steckt eine Wurzel aus Quadraten drin – nutze ich einen iterativen Solver, konkret Levenberg–Marquardt. Die Idee ist: Ich starte mit einem vernünftigen Startwert, typischerweise dem letzten geglätteten Wert, und verbessere die Position Schritt für Schritt. In jeder Iteration berechne ich die Residuen und die lokale Sensitivität, also wie stark sich die Residuen ändern, wenn ich (x) oder (y) minimal verschiebe. Daraus ergibt sich ein Update (\Delta), das ich auf die aktuelle Schätzung addiere. Levenberg–Marquardt ist dabei eine robuste Kombination aus schnellem Gauss-Newton und stabilem Gradient-Descent: Wenn die Lösung besser wird, gehe ich aggressiver vor, wenn nicht, werde ich vorsichtiger. Ich begrenze die Iterationen auf 25 oder breche ab, wenn die Änderung sehr klein wird. Praktisch prüfe ich außerdem Plausibilität, etwa dass Ranges gültig sind, und dass pro BLINK nur ein Report pro Anchor verarbeitet wird.“

### Wissen & Begriffe

* **Iterativer Solver:** Findet Lösung durch wiederholtes Verbessern statt „einmal ausrechnen“.
* **Jacobian (J):** Mathematisch: Ableitungen der Residuen nach (x,y) → sagt, in welche Richtung man korrigieren soll.
* **(\lambda) in LM:** „Sicherheitsregler“: groß = vorsichtig; klein = schneller.
* **Warum Startwert wichtig?** Verhindert falsche Konvergenz / beschleunigt stabile Lösung.

---

## Folie 9 – Stabilisierung: Moving Average & Kalibrierung

### Sprechtext (1:1)

„Um die Ausgabe stabiler zu machen, nutze ich zwei Maßnahmen. Erstens ein Moving Average über die letzten 80 Positionsschätzungen. Das reduziert hochfrequentes Zittern und vor allem einzelne Ausreißer: Man sieht zum Beispiel, dass der maximale Fehler deutlich sinkt und auch das 95%-Quantil besser wird. Der Trade-off ist eine Verzögerung, und wenn systematische Fehler vorhanden sind, kann ein Mittelwert diese nicht automatisch entfernen. Zweitens ist die Antenna-Delay-Kalibrierung wichtig: Jedes Board hat interne Verzögerungen, die sich als konstanter Range-Offset bemerkbar machen können. Ich messe eine bekannte Referenzdistanz, mittlere über 500 Samples, bestimme den Fehler in Metern und rechne ihn über den Faktor METERS_PER_AD in eine Delay-Korrektur um. Das liefert einen Vorschlag für neue Delay-Werte, um systematische Offsets zu reduzieren.“

### Wissen & Begriffe

* **Moving Average (MA):** Mittelwertfilter → glättet Rauschen, reduziert Ausreißer; Nachteil: **Lag**.
* **Tail:** „hinterer Teil“ der Fehlerverteilung → große Fehler/Ausreißer.
* **Kalibrierung:** Abgleich mit bekannter Distanz, um systematische Offsets zu korrigieren.
* **METERS_PER_AD:** Umrechnung „Delay-Einheit → Meter“ (dein empirischer Faktor).

---

## Folie 10 – Evaluation: Daten & Metriken

### Sprechtext (1:1)

„Die Evaluation basiert auf 12 realen Messpositionen mit bekannten Koordinaten und insgesamt 26 Läufen. Für jeden Lauf berechne ich den euklidischen Fehler, also die Luftlinien-Distanz zwischen geschätzter Position und realer Position. Ich berichte mehrere Metriken: Mean als Durchschnitt, Median als typischer Fehler, RMSE als Fehlerenergie mit stärkerer Gewichtung großer Abweichungen und p95 als praxisnahe ‚Fast-Worst-Case‘-Kennzahl. Zusätzlich zeige ich nicht nur Zahlen, sondern auch Plots: Eine CDF für die Verteilung und eine Auswertung pro Messpunkt, um Hotspots zu identifizieren. Dadurch lässt sich nicht nur sagen, wie gut das System im Mittel ist, sondern wo und warum es scheitert.“

### Wissen & Begriffe

* **Euklidischer Fehler:** (\sqrt{(\Delta x)^2+(\Delta y)^2}) – die direkte Distanz.
* **Median vs. Mean:** Median ist robuster gegen Ausreißer.
* **RMSE:** Bestraft große Fehler stärker → zeigt, ob Ausreißer stark reinhauen.
* **p95:** Sehr geeignet, wenn man Zuverlässigkeit beschreiben will.

---

## Folie 11 – Ergebnisse (1/2): Kennzahlen

### Sprechtext (1:1)

„Hier sind die Fehlerkennzahlen in Metern zusammengefasst, jeweils für die Rohschätzung und für MA(80). Man sieht klar, dass MA(80) den Tail verbessert: p95 sinkt deutlich und der maximale Fehler reduziert sich stark. Auch der RMSE verbessert sich, was bedeutet, dass die Fehlerenergie insgesamt kleiner wird. Gleichzeitig steigt der Median – das ist der wichtige Trade-off. Eine plausible Erklärung ist, dass Glättung bei systematischer Verschiebung oder bei langsamen Drift-Effekten nicht automatisch hilft, sondern im Gegenteil einen Bias oder Lag sichtbar machen kann. Zusammengefasst: MA(80) macht die Ausgabe robuster gegen Ausreißer, löst aber nicht die grundlegenden Ursachen systematischer Fehler.“

### Wissen & Begriffe

* **Interpretation Tail:** p95/Max runter = weniger extreme Ausreißer.
* **Warum Median hoch?** MA kann bei Bias „mitmitteln“ oder durch Lag die typische Abweichung erhöhen.
* **Bias:** Systematische Verschiebung (z. B. ständig zu weit „oben rechts“).
* **Lag:** Verzögerung durch Glättung.

---

## Folie 12 – Ergebnisse (2/2): Verteilung & Hotspots

### Sprechtext (1:1)

„Diese Folie zeigt die Ergebnisse als Verteilung und ortsabhängig. In der CDF sieht man, wie groß der Anteil der Messungen ist, der unter einer bestimmten Fehlerschwelle liegt. Das ist anschaulicher als nur ein Mittelwert, weil man Ausreißer sofort erkennt. Der Plot ‚Fehler pro Messpunkt‘ zeigt außerdem, dass die Performance deutlich ortsabhängig ist: Einzelne Punkte dominieren den Gesamtfehler und sind damit Hotspots. MA(80) stabilisiert zwar, aber wenn an einem Ort systematische Effekte wie NLOS oder ungünstige Geometrie auftreten, verschwindet das Problem dadurch nicht. Daraus folgt: Für echte Robustheit braucht man entweder mehr Redundanz, also bessere Geometrie oder einen zusätzlichen Anchor, und außerdem Outlier-Handling, das NLOS-Situationen gezielt erkennt und abmildert.“

### Wissen & Begriffe

* **CDF:** „Wie viel Prozent sind besser als X?“ – sehr gut für Verteilungen.
* **Hotspot:** Ort, an dem Fehler typischerweise groß sind (Geometrie/NLOS).
* **Outlier-Handling:** Strategien gegen Ausreißer (z. B. Werte verwerfen oder geringer gewichten).
* **Warum MA nicht reicht:** MA glättet Symptome, nicht die Ursache.

---

## Folie 13 – Fazit & nächste Schritte (inkl. Backup-Parameter)

### Sprechtext (1:1)

„Als Fazit in drei Sätzen: Erstens habe ich ein End-to-End-Setup mit Tag und drei Anchors implementiert, bei dem Anchor A zentral fusioniert und B und C ihre Ranges reporten. Zweitens erfolgt die Positionsschätzung über Distanzdifferenzen mit einem Levenberg–Marquardt-Solver, und ich habe das System an 12 Messpunkten mit 26 Läufen evaluiert. Drittens reduziert MA(80) Ausreißer deutlich – zum Beispiel sinkt p95 spürbar –, aber systematische Effekte durch Geometrie und NLOS bleiben limitierend. Als nächste Schritte sehe ich: erstens echtes TDOA, indem B und C Zeitstempel der Ankunft übertragen und Synchronisation beziehungsweise Drift berücksichtigt wird. Zweitens Outlier-Handling, etwa durch robuste Gewichtungen oder Gating. Drittens eine Geometrieverbesserung durch Layout-Optimierung oder einen vierten Anchor. Als Backup habe ich hier außerdem die wichtigsten Parameter dokumentiert, damit die Ergebnisse nachvollziehbar sind.“

### Wissen & Begriffe

* **Echtes TDOA:** Nicht aus Ranges abgeleitet, sondern aus Zeitstempeln → methodisch „sauberer“, aber Synchronisation nötig.
* **Sync/Skew:** Uhren laufen nicht exakt gleich → muss modelliert/kompensiert werden.
* **Huber/Gating (kurz):** Messwerte mit hoher Abweichung weniger stark oder gar nicht berücksichtigen.
* **Kalman/EKF:** Filter, die Bewegung dynamisch modellieren (besser als stumpfer Mittelwert).

---

Wenn du willst, erstelle ich dir zusätzlich (separat, sehr hilfreich fürs Seminar):

* **„Fragen & Antworten“-Spickzettel** (1 Seite): 10 häufige Prüferfragen + perfekte Kurzantworten, exakt passend zu deinen Folien.
