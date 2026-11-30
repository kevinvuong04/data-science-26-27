# Spickzettel: Grafiken aus Aufgabe 2 (Data Preparation)

Bezieht sich auf `Aufgabe_2_Data_Preparation.ipynb`. Gegliedert wie das Notebook selbst, jede Grafik steht unter ihrem Titel aus dem Notebook. Zu jeder Grafik: **Warum** (welche Frage sie beantwortet), eine Lesehilfe mit **x-Achse**, **y-Achse**, **Farben/Elemente** und **So liest man sie** (Schritt für Schritt), **Erklärt** (welche Entscheidung sie begründet) und **Kernaussage**.

**Rote Linie:** Baseline (MAE 1,385) → Probleme verstehen (Teil 2) → jede Methode einzeln (Teil 4) → kumulativer Pfad (Teil 5) → finales Modell: MAE 0,760 auf der Validierung, 1,552 im Test.

Abschnitte ohne Grafik (2.5, 2.9, 2.10, 5.1) sind ausgelassen.

## Teil 1 – Einleitung, Daten laden und Split

### „Zeitlicher Split: Label pm25_target über die Zeit“
- **Warum:** zeigen, wie Training und Validierung zeitlich aufgeteilt sind.
- **x-Achse:** Zeit, stündlich von Juni bis Ende Oktober 2024.
- **y-Achse:** `pm25_target`, also die Feinstaub-Referenzmessung in µg/m³ (das Label, das vorhergesagt werden soll).
- **Farben/Elemente:** Blau = Training (Juni bis 1. Oktober), orange = Validierung (Oktober). Unterbrechungen der blauen Linie = Stunden ohne Label.
- **So liest man sie:**
  1. Von links nach rechts ist die Zeit.
  2. Wo Blau aufhört und Orange beginnt, liegt der Split.
  3. Orange liegt komplett *nach* Blau, es gibt keine Durchmischung.
  4. Die Lücken in Blau sind die 204 entfernten Stunden ohne Label.
- **Erklärt:** den zeitlichen 80/20-Split statt des zufälligen Splits aus Aufgabe 1. Der Test (Nov./Dez.) liegt auch zeitlich nach dem Training, die Validierung bildet das nach.
- **Kernaussage:** Validiert wird auf einem zusammenhängenden, späteren Zeitraum. So wird die echte Vorhersagesituation simuliert und kein Data Leakage erzeugt.

## Teil 2 – Methoden aufbauen

### 2.1 Negative Werte

#### „Anzahl negativer Werte je Feature (Originaldaten)“
- **Warum:** prüfen, wo physikalisch unmögliche Werte vorkommen.
- **x-Achse:** Die sieben Konzentrations-Features (`pm25_lowcost`, `no`, `no2`, `o3`, `co2`, `black_carbon`, `ufp`).
- **y-Achse:** Anzahl der Stunden mit negativem Wert.
- **Farben/Elemente:** Blau = Training, orange = Validierung.
- **So liest man sie:**
  1. Für jedes Feature zwei Balken nebeneinander.
  2. Fehlt ein Balken, ist die Anzahl 0.
  3. Nur bei `no` gibt es überhaupt Balken.
- **Erklärt:** die Plausibilitätskorrektur „negative Werte auf 0“.
- **Kernaussage:** Betroffen ist nur `no` (429 Werte im Training, 33 in der Validierung). Das sind Messfehler, keine echten Werte.

### 2.2 Regen pro Stunde statt Zählerstand

#### „vorher: rain_vol (Zählerstand) / nachher: Regen pro Stunde“
- **Warum:** zeigen, dass `rain_vol` keine Regenmenge ist.
- **x-Achse:** Zeit (Juni bis Oktober), in beiden Teilgrafiken gleich.
- **y-Achse:** Oben: der Rohwert `rain_vol` (Zählerstand). Unten: Regen pro Stunde = Zählerstand minus Zählerstand der Vorstunde.
- **Farben/Elemente:** Blau = Training, orange = Validierung (Oktober).
- **So liest man sie:**
  1. Oben: Die Linie steigt nur, sie fällt nie, außer beim Reset im Juli auf 0. So verhält sich ein Zähler, keine Regenmenge.
  2. Die orange Linie liegt oben höher als alles Blaue, der Oktober ist also außerhalb des Trainingsbereichs.
  3. Unten: einzelne Spitzen (Regenstunden), sonst 0. Blau und Orange liegen hier im selben Wertebereich.
- **Erklärt:** die Umrechnung in `rain_per_hour` (Differenz zur Vorstunde, negative Differenz = Zähler-Reset → 0).
- **Kernaussage:** Der Zählerstand liegt im Oktober bei 135 bis 175 und damit über allem, was das Training kennt (bis 135). Das Modell müsste extrapolieren. Nach der Umrechnung liegt der Oktober im bekannten Bereich.

### 2.3 Ausreißer

#### „Low-Cost-Sensor vs. Referenz (Farbe: Luftfeuchte)“
- **Warum:** verstehen, woher die extremen `pm25_lowcost`-Werte kommen.
- **x-Achse:** `pm25_lowcost`, der Messwert des günstigen Sensors in µg/m³ (0 bis über 400).
- **y-Achse:** `pm25_target`, die Referenzmessung in µg/m³.
- **Farben/Elemente:** Jeder Punkt = eine Trainingsstunde. Farbe = relative Luftfeuchte (Farbskala rechts): dunkelviolett = trocken, gelb = sehr feucht.
- **So liest man sie:**
  1. Fast alle Punkte kleben links bei x unter 10, dort steigen sie steil an.
  2. Rechts liegen wenige Punkte mit riesigen Sensorwerten, die Referenz ist dort aber nur leicht erhöht.
  3. Diese Punkte sind fast alle gelb, also bei hoher Feuchte.
  4. Folgerung: Der Sensor übertreibt bei Feuchte.
- **Erklärt:** warum Ausreißer ersetzt statt gelöscht werden und warum später die Interaktion mit der Luftfeuchte gebaut wird.
- **Kernaussage:** Die Ausreißer treten bei hoher Luftfeuchte auf (im Mittel 88 % statt 71 %). Auch die Referenz ist dann erhöht (6,7 statt 3,2). Die Werte sind übertrieben, aber nicht falsch.

#### „Korrelation mit dem Label im Training: Pearson vs. Spearman“
- **Warum:** herausfinden, bei welchen Features Ausreißer den linearen Zusammenhang verzerren.
- **x-Achse:** Die Features (Stand nach 2.1 und 2.2).
- **y-Achse:** Korrelationskoeffizient mit dem Label, von −1 bis +1 (0 = kein Zusammenhang).
- **Farben/Elemente:** Blau = Pearson (misst nur lineare Zusammenhänge, empfindlich für Ausreißer), orange = Spearman (misst nur die Rangfolge, robust).
- **So liest man sie:**
  1. Pro Feature die beiden Balken vergleichen.
  2. Sind sie ähnlich hoch, ist der Zusammenhang linear und ungestört.
  3. Ist Orange viel höher als Blau, gibt es einen Zusammenhang, den Ausreißer für die lineare Messung verdecken.
  4. Balken unter 0 = negativer Zusammenhang (mehr Feature, weniger Feinstaub).
- **Erklärt:** auf welche Features sich die Ausreißerbehandlung konzentriert.
- **Kernaussage:** Den größten Abstand hat `pm25_lowcost` (Pearson 0,11, Spearman 0,72), danach `black_carbon` (0,27 zu 0,59). Der Sensor hängt stark mit dem Label zusammen, nur nicht linear.

#### „Anteil der Werte außerhalb der Boxplot-Grenzen (Grenzen aus dem Training) in %“
- **Warum:** prüfen, ob die Ausreißer-Grenzen aus dem Training auch zum Oktober passen.
- **x-Achse:** Die Features.
- **y-Achse:** Anteil der Werte außerhalb der Boxplot-Grenzen in % (Grenzen immer aus dem Training berechnet).
- **Farben/Elemente:** Blau = Training, orange = Validierung.
- **So liest man sie:**
  1. Im Training liegen per Definition nur wenige Prozent außerhalb.
  2. Ist der orange Balken viel höher als der blaue, sieht der Oktober anders aus als das Training (Verteilungsverschiebung).
  3. Am stärksten bei `no`, `pm25_lowcost` und `black_carbon`.
- **Erklärt:** dass die Verteilung sich im Oktober verschiebt (Drift).
- **Kernaussage:** Im Oktober liegen viel mehr Werte über den Trainingsgrenzen: `pm25_lowcost` 5,4 % → 20,6 %, `black_carbon` 6,1 % → 18,0 %, `no` 10,3 % → 42,9 %. Bei `no` und `black_carbon` sind das echte Belastungsspitzen.

#### „Boxplot pm25_lowcost (Stand nach 2.1 und 2.2)“
- **Warum:** die Ausreißer des Low-Cost-Sensors direkt sichtbar machen.
- **x-Achse:** Zwei Gruppen: Training und Validierung.
- **y-Achse:** `pm25_lowcost` in µg/m³.
- **Farben/Elemente:** Box = mittlere 50 % der Werte (Q1 bis Q3), Strich in der Box = Median, Antennen (Whisker) = bis 1,5 × IQR, Kreise = Ausreißer.
- **So liest man sie:**
  1. Die Box ist so klein, dass sie fast wie ein Strich am Boden aussieht, weil fast alle Werte unter 10 liegen.
  2. Darüber stapeln sich Kreise bis in die Hunderte, das sind die Ausreißer.
  3. Die y-Achse wird durch diese wenigen Werte gestreckt.
- **Erklärt:** die IQR-Regel als Definition von „Ausreißer“.
- **Kernaussage:** Wenige extreme Werte (bis 436 im Training, 595 im Oktober) dominieren die Skala, fast alle Werte liegen unter 10.

#### „Korrelation von pm25_lowcost mit dem Label je Kappe (Training)“
- **Warum:** begründen, *wo* `pm25_lowcost` gekappt wird, statt eine Schwelle zu raten.
- **x-Achse:** Mögliche Kappe in µg/m³ (3 bis 30). Alle Werte über der Kappe werden auf die Kappe gesetzt.
- **y-Achse:** Korrelation des gekappten `pm25_lowcost` mit dem Label (Training).
- **Farben/Elemente:** Drei Kurven: Pearson, Pearson nach `log(1+x)`, Spearman. Gestrichelt schwarz = IQR-Grenze (8,45), gestrichelt grau = 95. Perzentil (9,17).
- **So liest man sie:**
  1. Jeder Punkt einer Kurve beantwortet: Wie stark wäre die Korrelation, wenn ich an dieser Stelle kappe?
  2. Das Maximum einer Kurve ist die beste Kappe.
  3. Spearman ist eine waagrechte Linie, weil Kappen die Rangfolge nicht ändert, sie zeigt die Obergrenze.
  4. Die Kurve „Pearson nach log“ hat ein flaches Plateau, und die IQR-Grenze liegt darauf.
  5. Nach rechts (hohe Kappe, kaum gekappt) fällt Pearson ab.
- **Erklärt:** die Wahl der IQR-Grenze als Kappe (eigene Auswertung).
- **Kernaussage:** Spearman bleibt bei 0,72 (Kappen ändert die Rangfolge nicht) und ist damit die Obergrenze. Pearson nach `log(1+x)` hat ein Plateau von 8,0 bis 9,25 (≈ 0,680), und die IQR-Grenze liegt genau darauf. Ohne Kappen wären es nur 0,62 (mit log) bzw. 0,11 (ohne).

#### „pm25_lowcost roh / pm25_lowcost gekappt bei 8.45, dann log(1 + x)“
- **Warum:** den Effekt der Kappe auf die Regressionsgerade zeigen.
- **x-Achse:** Links: `pm25_lowcost` roh in µg/m³. Rechts: `pm25_lowcost` an der IQR-Grenze gekappt und dann `log(1+x)` (dimensionslos, ca. 0 bis 2,2).
- **y-Achse:** `pm25_target` in µg/m³, in beiden Teilgrafiken.
- **Farben/Elemente:** Blaue Punkte = Trainingsstunden, rote Linie = Regressionsgerade (beste Gerade nach kleinsten Quadraten). Pearson im Titel.
- **So liest man sie:**
  1. Links: Die Gerade wird von den wenigen Punkten ganz rechts flach gezogen und läuft an der dichten Wolke links vorbei.
  2. Rechts: Die Gerade geht mitten durch die Wolke.
  3. Die senkrechte Punktreihe am rechten Rand sind alle gekappten Werte (gleicher x-Wert).
  4. Je besser die Gerade zur Wolke passt, desto höher Pearson (0,11 → 0,68).
- **Erklärt:** warum `pm25_lowcost` in der Baseline fast kein Gewicht hat (Koeffizient 0,015).
- **Kernaussage:** Links bestimmen wenige Ausreißer die Gerade, sie läuft an der Punktwolke vorbei. Rechts liegt sie mitten in der Wolke, Pearson steigt von 0,11 auf 0,68. Die senkrechte Punktreihe rechts sind die gekappten Werte.

### 2.4 Transformationen

#### „Histogramme der schiefen Features (ohne Titel im Notebook)“
- **Warum:** zeigen, welche Features transformiert werden müssen.
- **x-Achse:** In jedem Feld: der Wert des jeweiligen Features in seiner Originaleinheit.
- **y-Achse:** Anzahl der Trainingsstunden je Wertebereich (30 Balken pro Feld).
- **Farben/Elemente:** Ein Feld je Feature mit Schiefe über 1. Die Achsen sind je Feld unterschiedlich skaliert.
- **So liest man sie:**
  1. Ein „schönes“ Histogramm wäre eine Glocke in der Mitte.
  2. Hier ist fast immer nur der erste Balken links hoch, der Rest ist flach.
  3. Die x-Achse reicht trotzdem weit nach rechts, weil dort einzelne extreme Werte liegen.
  4. Das ist das Bild einer stark rechtsschiefen Verteilung.
- **Erklärt:** die Transformation (`log(1+x)` oder PowerTransformer) für alle Features mit Schiefe > 1 und ohne negative Werte.
- **Kernaussage:** Fast alle Schadstoffe sind stark rechtsschief (Schiefe 1,8 bei `co2` bis 22 bei `pm25_lowcost`). Für eine lineare Regression ist das ungünstig.

### 2.6 Fehlende Werte

#### „Fehlende Werte je Feature in %“
- **Warum:** Überblick, wie viel wo fehlt.
- **x-Achse:** Die 14 Original-Features.
- **y-Achse:** Anteil fehlender Werte in %.
- **Farben/Elemente:** Blau = Training, orange = Validierung.
- **So liest man sie:**
  1. Blau: viele Features bei etwa 15 %, das ist der Ausfall der Wetterstation.
  2. Orange: fast überall 0, nur `co2` und `o3` ragen mit über 70 % heraus.
  3. Daraus folgt, dass die Imputation fast nur das Training betrifft.
- **Erklärt:** die Feature Deletion von `co2`/`o3` (2.5) und dass Imputation vor allem das Training betrifft.
- **Kernaussage:** Im Training fehlen v. a. `ufp` und die Wetterdaten (ca. 15 %). In der Validierung fehlen fast nur `co2` (81,5 %) und `o3` (71,0 %).

#### „Längste Lücke am Stück je Feature in Stunden“
- **Warum:** unterscheiden, ob Werte einzeln oder in langen Ausfällen fehlen. Davon hängt das Verfahren ab.
- **x-Achse:** Die Features.
- **y-Achse:** Länge der längsten zusammenhängenden Lücke in Stunden.
- **Farben/Elemente:** Blau = Training, orange = Validierung.
- **So liest man sie:**
  1. Ein hoher Balken heißt, das Feature fällt am Stück lange aus.
  2. 356 Stunden sind fast 15 Tage.
  3. Kurze Balken (`no`, `no2`, `black_carbon`) bedeuten nur kurze Aussetzer.
  4. Bei langen Lücken ist ein konstanter Ersatzwert (Median) eine grobe Näherung.
- **Erklärt:** warum der Median allein problematisch ist und warum Listwise Deletion überhaupt in Frage kommt.
- **Kernaussage:** Es fehlen lange Blöcke: Wetterdaten bis 356 h (fast 15 Tage), `co2` 318, `pm25_lowcost` 306, `ufp` 248 h. 99,6 bis 100 % der fehlenden Werte liegen in Lücken über 6 h.

#### „Lückenmatrix msno.matrix (ohne Titel im Notebook)“
- **Warum:** sehen, *wann* und *gemeinsam mit welchen Features* Werte fehlen.
- **x-Achse:** Die 14 Features als Spalten.
- **y-Achse:** Die Stunden der Trainingsdatei als Zeilen: oben Juni, unten Oktober. Die Validierung beginnt bei Zeile 2891.
- **Farben/Elemente:** Dunkel = Wert vorhanden, weiß = Wert fehlt. Die Linie rechts zeigt je Zeile, wie viele Werte vorhanden sind.
- **So liest man sie:**
  1. Weiße Flächen suchen.
  2. Ein weißer Querbalken über mehrere Spalten gleichzeitig heißt, diese Features fallen gemeinsam aus (hier die Wetterstation).
  3. Weiße Bereiche ganz unten betreffen den Oktober (`co2`, `o3`).
  4. Durchgehend dunkle Spalten sind fast lückenlos.
- **Erklärt:** das systematische Fehlen (Wetterstation) und die Folge „im Oktober fehlt kaum etwas“.
- **Kernaussage:** Die sieben Wetter-Features fallen gleichzeitig aus (gemeinsamer weißer Querbalken, Ausfall der Wetterstation). `o3`/`co2` fehlen im Oktober größtenteils, `no`, `no2`, `black_carbon` sind fast lückenlos. Die Validierung kann die Imputation deshalb kaum prüfen.

### 2.7 Windrichtung

#### „Windrichtung als Sinus und Cosinus“
- **Warum:** zyklische Kodierung anschaulich machen.
- **x-Achse:** `wind_sin` = Sinus des Winkels (−1 bis +1).
- **y-Achse:** `wind_cos` = Cosinus des Winkels (−1 bis +1).
- **Farben/Elemente:** Jeder Punkt = eine Beispiel-Windrichtung, beschriftet mit dem Winkel. Die Linie verbindet sie zum Kreis.
- **So liest man sie:**
  1. Jeder Winkel wird zu einem Punkt auf dem Kreis.
  2. 0°/360° liegt oben, 90° rechts, 180° unten, 270° links.
  3. 10° und 350° liegen direkt nebeneinander oben, obwohl ihre Zahlen 340 auseinander sind.
  4. Genau diese Nachbarschaft soll das Modell sehen.
- **Erklärt:** warum `wind_direction` durch zwei Features ersetzt wird.
- **Kernaussage:** Als Zahl liegen 10° und 350° 340 auseinander, auf dem Kreis sind sie Nachbarn. Mit Sinus und Cosinus sehen ähnliche Richtungen auch für das Modell ähnlich aus.

### 2.8 Interaktion (Feature Engineering)

#### „Low-Cost-Sensor und Referenz je Luftfeuchte (Training, Median in µg/m³)“
- **Warum:** die Idee hinter der Interaktion `lowcost_x_humidity` belegen.
- **x-Achse:** Klassen der relativen Luftfeuchte (unter 60 % bis über 90 %).
- **y-Achse:** Median in µg/m³.
- **Farben/Elemente:** Blau = Low-Cost-Sensor, orange = Referenz.
- **So liest man sie:**
  1. Pro Feuchteklasse die beiden Balken vergleichen.
  2. Links (trocken) ist Blau kleiner als Orange, der Sensor misst zu wenig.
  3. Nach rechts wächst Blau stark, Orange kaum.
  4. Ganz rechts ist Blau fast doppelt so hoch, der Sensor misst zu viel.
- **Erklärt:** das neue Feature `pm25_lowcost × relative_humidity`.
- **Kernaussage:** Bei trockener Luft misst der Sensor zu wenig (Verhältnis 0,59), bei über 90 % Feuchte fast das Doppelte (1,95). Die Referenz steigt nur leicht (2,7 → 3,9). Der Sensorfehler hängt also von der Feuchte ab.

## Teil 3 – Baseline

### „Baseline: tatsächlich vs. vorhergesagt (Validierung)“
- **Warum:** erster Eindruck von der Modellgüte.
- **x-Achse:** Tatsächlicher Wert (`pm25_target`) in µg/m³.
- **y-Achse:** Vorhersage der Baseline in µg/m³.
- **Farben/Elemente:** Jeder Punkt = eine Stunde im Oktober.
- **So liest man sie:**
  1. Ein perfektes Modell hätte alle Punkte auf der Diagonalen (x = y), die nicht eingezeichnet ist.
  2. Punkte über der Diagonalen = Überschätzung, darunter = Unterschätzung.
  3. Hier bildet die Wolke keine klare Diagonale, und einzelne Punkte liegen weit oben (Vorhersage bis 14).
- **Erklärt:** den Ausgangspunkt (MAE 1,385, R² 0,098).
- **Kernaussage:** Breite, flache Punktwolke ohne klare Diagonale, einzelne Vorhersagen schießen bis 14 nach oben. Die Baseline erklärt kaum etwas.

### „Baseline: MAE und R² der Validierung je nach Split“
- **Warum:** die Baseline einordnen und den Effekt des Splits zeigen.
- **x-Achse:** Drei Modelle: naive Vorhersage (immer der Mittelwert), Baseline mit zufälligem Split, Baseline mit zeitlichem Split.
- **y-Achse:** Wert der Kennzahl. MAE in µg/m³, R² ohne Einheit. Beide teilen sich dieselbe Achse.
- **Farben/Elemente:** Blau = MAE (kleiner ist besser), orange = R² (größer ist besser, 1 = perfekt, 0 = so gut wie der Mittelwert).
- **So liest man sie:**
  1. Blaue Balken untereinander vergleichen: Fehlergröße.
  2. Orange Balken vergleichen: erklärter Anteil.
  3. Der zufällige Split hat das höchste R², weil er geschönt ist.
  4. Die naive Vorhersage hat R² ≈ 0 (leicht darunter), sie ist der Nullpunkt.
- **Erklärt:** warum der zeitliche Split ehrlicher ist, obwohl er schlechter aussieht.
- **Kernaussage:** Zufälliger Split R² 0,359, zeitlicher Split nur 0,098. Die naive Vorhersage liegt bei R² ≈ 0 (leicht negativ), MAE 1,554. Die Baseline ist nur 11 % besser als „immer den Mittelwert raten“.

### „zufälliger Split (Aufgabe 1) / zeitlicher Split: eine Woche, jeder Punkt ist eine Stunde“
- **Warum:** anschaulich machen, *warum* der zufällige Split zu optimistisch ist.
- **x-Achse:** Zeit, jeweils eine Woche.
- **y-Achse:** `pm25_target` in µg/m³.
- **Farben/Elemente:** Jeder Punkt = eine Stunde. Blau = Training, orange = Validierung. Oben zufälliger Split, unten zeitlicher Split.
- **So liest man sie:**
  1. Oben sind blaue und orange Punkte bunt gemischt, jede orange Stunde hat blaue Nachbarn.
  2. Weil benachbarte Stunden fast gleich sind, muss das Modell dort kaum etwas vorhersagen.
  3. Unten hört Blau auf und Orange beginnt als neuer Block, das Modell muss wirklich in die Zukunft schauen.
- **Erklärt:** Data Leakage durch Autokorrelation (0,96 zur Vorstunde).
- **Kernaussage:** Oben (zufällig) liegt fast jede Validierungsstunde zwischen zwei Trainingsstunden (96 % haben einen Nachbarn im Training), das Modell füllt nur Lücken. Unten (zeitlich) ist die Validierung ein neuer Block, wie später der Test.

### „Baseline auf der Validierung: tatsächlich und vorhergesagt über die Zeit“
- **Warum:** sehen, *wo* die Baseline danebenliegt.
- **x-Achse:** Zeit, Oktober (Validierung).
- **y-Achse:** `pm25_target` in µg/m³.
- **Farben/Elemente:** Blau = tatsächlicher Wert (Referenz), orange = Vorhersage der Baseline.
- **So liest man sie:**
  1. Der senkrechte Abstand zwischen den Linien ist der Fehler in dieser Stunde.
  2. Liegt Orange über Blau, schätzt das Modell zu hoch.
  3. Hier liegt Orange meistens drüber.
  4. Die hohen Spitzen um den 23. Oktober haben in Blau kein Gegenstück, sie kommen vom Sensor.
- **Erklärt:** die Analyse „Warum ist die Baseline so schwach?“.
- **Kernaussage:** Die Vorhersage liegt in 72 % der Stunden zu hoch (Ø 4,04 statt 3,18). Die größten Ausschläge (bis 14,4) liegen am 23./24. Oktober, wenn der Low-Cost-Sensor bei 94 bis 95 % Feuchte bis 595 misst.

## Teil 4 – Jede Methode einzeln

### „Jede Methode einzeln: MAE (Validierung) ggü. Baseline absolut in µg/m³ (sortiert, kleiner = besser)“ | „Jede Methode einzeln: MAE (Validierung) ggü. Baseline in % (sortiert, kleiner = besser)“
- **Warum:** isoliert messen, was jede Methode allein auf der Baseline bringt.
- **x-Achse:** Alle Methoden und Varianten aus Teil 2, sortiert nach Wirkung (links die besten).
- **y-Achse:** Veränderung des MAE auf der Validierung gegenüber der Baseline. Erste Grafik in µg/m³, zweite in %.
- **Farben/Elemente:** Ein Balken je Methode. Nulllinie = Baseline (1,385).
- **So liest man sie:**
  1. Balken nach unten (negativ) = Methode senkt den Fehler = besser.
  2. Balken nach oben = Methode macht es schlechter.
  3. Länge des Balkens = Stärke der Wirkung.
  4. Beide Grafiken zeigen dasselbe, einmal absolut und einmal relativ.
- **Erklärt:** die Grundlage für den Vergleich „einzeln vs. kumulativ“ in Teil 6.
- **Kernaussage:** Allein am stärksten ist die Forward Selection (−22,7 %), weil sie problematische Features (`pm25_lowcost`, `rain_vol`) einfach weglässt. Danach Regen pro Stunde (−11,8 %), Top 10 Korrelation (−10,7 %), Kappen an der IQR-Grenze (−8,9 %), Interaktion (−8,6 %), `log(1+x)` (−8,3 %). Schlechter machen es Varianzfilter (+10,5 %), Listwise Deletion (+9,1 %), Median als Ausreißerersatz und PowerTransformer (je +6,4 %). Keine Methode kommt allein in die Nähe des kumulativen Pfads.

## Teil 5 – Kombinationen: der kumulative Pfad

### 5.2 Regen pro Stunde

#### 5.2.2 Grafik: Vorhersage vorher und nachher

##### „Validierung, ganzer Oktober (vorher: Zählerstand rain_vol, nachher: Regen pro Stunde)“
- **Warum:** zeigen, *wo* im Oktober der Schritt die Vorhersage verändert.
- **x-Achse:** Zeit, Oktober (Validierung).
- **y-Achse:** `pm25_target` in µg/m³.
- **Farben/Elemente:** Blau = tatsächlich, grau gestrichelt = Vorhersage vorher (mit Zählerstand), orange = Vorhersage nachher (mit Regen pro Stunde). MAE beider Varianten in der Legende.
- **So liest man sie:**
  1. Grau und Orange mit Blau vergleichen: Welche Linie liegt näher?
  2. Wo Grau über Orange liegt, hat der Schritt eine Überschätzung beseitigt.
  3. Hier liegt Grau vor allem ab Mitte Oktober deutlich höher.
- **Erklärt:** die Übernahme von 5.2 (MAE 1,387 → 1,222, R² 0,096 → 0,265).
- **Kernaussage:** Mit Zählerstand liegt die Vorhersage fast den ganzen Oktober zu hoch (Extrapolation), mit Regen pro Stunde verschwindet der Versatz. Die Ausschläge am 23./24. Oktober bleiben, die kommen vom Low-Cost-Sensor.

### 5.3 Ausreißer, Transformation und Feature Deletion gemeinsam

#### 5.3.2 Grafik: Heatmap der 36 Kombinationen

##### „MAE (Validierung) der 36 Kombinationen aus 5.3“
- **Warum:** Ausreißer, Transformation und Feature Deletion hängen zusammen und werden deshalb gemeinsam statt nacheinander bewertet.
- **x-Achse:** Spalten: Transformation (keine, `log(1+x)`, PowerTransformer).
- **y-Achse:** Zeilen: co2/o3 behalten bzw. entfernt, kombiniert mit der Ausreißer-Variante (Mittelwert, Median, IQR-Grenze, 5./95. Perzentil, Winsorizing, 5./95. für alle Schadstoffe).
- **Farben/Elemente:** Zahl in der Zelle = MAE der Validierung. Blau = niedrig = gut, rot = hoch = schlecht.
- **So liest man sie:**
  1. Jede Zelle ist eine komplette Kombination aus drei Entscheidungen.
  2. Die blaueste Zelle suchen, das ist die beste Kombination (0,846).
  3. Ganze Zeilen und Spalten vergleichen: Die untere Hälfte (entfernt) ist blauer, die rechte Spalte (PowerTransformer) röter.
- **Erklärt:** die Wahl „IQR-Grenze + `log(1+x)` + co2/o3 entfernt“.
- **Kernaussage:** Bestes Feld: MAE 0,846 (von 1,222). Die untere Hälfte (co2/o3 entfernt) ist durchgehend besser, die PowerTransformer-Spalte durchgehend schlechter. Schrittweise ausgewählt wäre man nur bei 0,995 gelandet (Sackgasse).

#### 5.3.3 Entscheidung und Wirkung auf die Vorhersage

##### „Validierung, ganzer Oktober / Ausschnitt 2024-10-21 bis 2024-10-27 (vorher: Stand nach 5.2)“
- **Warum:** die Wirkung des größten Einzelschritts im Zeitverlauf zeigen.
- **x-Achse:** Zeit. Oben der ganze Oktober, unten ein Zoom auf den 21. bis 27. Oktober.
- **y-Achse:** `pm25_target` in µg/m³.
- **Farben/Elemente:** Blau = tatsächlich, grau gestrichelt = vorher (Stand nach 5.2), orange = nachher (nach 5.3). MAE in der Legende.
- **So liest man sie:**
  1. Im Zoom die Tage 23./24. Oktober anschauen: Grau schießt nach oben, Orange nicht.
  2. An ruhigen Tagen ist Grau fast flach, Orange folgt dem Auf und Ab von Blau.
  3. Stellen, an denen Orange unter 0 fällt, sind die neue Schwäche.
- **Erklärt:** wie Kappen und Logarithmus die Vorhersage verändern.
- **Kernaussage:** Die Ausschläge bis 14 µg/m³ am 23./24. Oktober sind weg. Vorher war die Vorhersage oft flach bei 4 bis 5, nachher folgt sie dem Auf und Ab der Referenz. Nebenwirkung: an einigen Tagen (8. und 19. Oktober) werden Werte unter 0 vorhergesagt.

#### 5.3.4 Grafik: Verteilungen vorher und nachher

##### „pm25_lowcost, no, black_carbon, rain_per_hour – jeweils vorher / nachher“
- **Warum:** zeigen, was Kappen und Logarithmus mit den Verteilungen machen.
- **x-Achse:** Wert des Features. Oben in der Originaleinheit, unten nach Kappen und `log(1+x)`, daher andere Skala.
- **y-Achse:** Anzahl der Trainingsstunden je Wertebereich.
- **Farben/Elemente:** Obere Reihe blau = vorher (nach 5.2), untere Reihe orange = nachher (nach 5.3). Eine Spalte je Feature.
- **So liest man sie:**
  1. Spaltenweise lesen: oben und unten gehören zum selben Feature.
  2. Oben steckt fast alles in einem Balken ganz links.
  3. Unten verteilen sich die Werte über viele Balken, die Form nähert sich einer Glocke.
  4. Bei `rain_per_hour` bleibt ein hoher Balken bei 0, weil es meistens nicht regnet.
- **Erklärt:** warum die lineare Regression danach besser funktioniert.
- **Kernaussage:** Die Schiefe sinkt stark: `pm25_lowcost` 22,0 → 0,25, `no` 18,5 → 1,7, `black_carbon` 12,9 → 2,3. `rain_per_hour` bleibt schief (5,8), weil fast immer 0 gemessen wird.

### 5.4 Fehlende Werte

#### 5.4.1 Welche Features hängen zusammen?

##### „Korrelation zwischen den Features (Training, Stand nach 5.3)“
- **Warum:** herausfinden, welche Features sich gegenseitig vorhersagen können. Das ist die Voraussetzung für Regression- und KNN-Imputation.
- **x-Achse:** Die Features.
- **y-Achse:** Dieselben Features in derselben Reihenfolge.
- **Farben/Elemente:** Zahl in der Zelle = Korrelation r zwischen Zeilen- und Spalten-Feature. Rot = positiv, blau = negativ, hell = kaum Zusammenhang.
- **So liest man sie:**
  1. Zeile und Spalte wählen, die Zelle am Kreuzungspunkt ablesen.
  2. Die Diagonale ist immer 1 (Feature mit sich selbst).
  3. Die Matrix ist spiegelsymmetrisch, eine Hälfte reicht.
  4. Kräftig farbige Zellen mit |r| > 0,5 sind die kollinearen Paare, z. B. der rote Block der Verkehrsschadstoffe.
- **Erklärt:** welches Imputationsverfahren je Feature erlaubt ist.
- **Kernaussage:** Zwei Cluster: Verkehrsschadstoffe (`no`, `no2`, `black_carbon`, `ufp`, r bis 0,75) und Wetter (`temperature`–`relative_humidity` −0,55, `relative_humidity`–`glob_rad` −0,54). Die Wetter-Features fallen aber gleichzeitig aus. Nutzbare Partner in den Lücken haben deshalb nur `no`, `no2` und `ufp`.

#### 5.4.2 Listwise Deletion

##### „Trainingsstunden je Monat, die die Listwise Deletion behalten bzw. löschen würde“
- **Warum:** zeigen, *welche* Daten durch das Zeilenlöschen verloren gingen.
- **x-Achse:** Monat (Juni bis Oktober; der Oktober-Balken ist klein, weil das Training am 1. Oktober endet).
- **y-Achse:** Anzahl der Trainingsstunden.
- **Farben/Elemente:** Gestapelte Balken: blau = würde behalten, orange = würde gelöscht.
- **So liest man sie:**
  1. Die Gesamthöhe ist die Zahl der Trainingsstunden im Monat.
  2. Der orange Anteil oben ist das, was die Listwise Deletion wegwerfen würde.
  3. Nur im Juli ist ein großer oranger Block, das ist der Ausfall der Wetterstation.
- **Erklärt:** warum die Listwise Deletion abgelehnt wird (MAE 0,846 → 0,990).
- **Kernaussage:** Gelöscht würden 391 Stunden, fast nur im Juli, alle ohne Wetterdaten (Ausfall der Wetterstation). Mehr als der halbe Juli ginge verloren, obwohl Schadstoffe und Label dort gültig sind.

#### 5.4.3 Imputation je Feature

##### „MAE (Validierung) je Imputationsverfahren minus MAE mit Median (negativ = besser als Median)“
- **Warum:** je Feature das beste Füllverfahren wählen.
- **x-Achse:** Die Features mit Lücken.
- **y-Achse:** MAE mit dem Verfahren minus MAE mit dem Median, in µg/m³.
- **Farben/Elemente:** Ein Balken je Verfahren (Mittelwert, Regression, KNN). Schwarze Linie = 0 = Median. Fehlt ein Balken, ist das Verfahren für dieses Feature nicht erlaubt.
- **So liest man sie:**
  1. Balken unter der Nulllinie = besser als der Median.
  2. Balken über der Linie = schlechter.
  3. Auf die Achse achten: Die Werte sind winzig (meist unter 0,01).
  4. Nur bei `ufp` ragen Regression und KNN deutlich nach oben.
- **Erklärt:** die gewählte Kombination (z. B. KNN für `no`/`no2`, Mittelwert für `pm25_lowcost`).
- **Kernaussage:** Fast alle Unterschiede liegen unter 0,01 µg/m³. Eindeutig ist nur, dass Regression und KNN bei `ufp` schaden (≈ +0,03). Gesamtgewinn 0,846 → 0,830, die Wahl beruht also auf sehr kleinen Unterschieden.

### 5.5 Windrichtung

#### 5.5.2 Grafik: Label je Windrichtung

##### „Mittelwert pm25_target je Windrichtung (Training); erste und letzte Klasse grenzen auf dem Kreis aneinander“
- **Warum:** prüfen, ob die Windrichtung überhaupt Information trägt und ob das Muster zyklisch ist.
- **x-Achse:** Windrichtung in 30°-Klassen. 0° = Nord, 90° = Ost, 180° = Süd, 270° = West.
- **y-Achse:** Mittelwert von `pm25_target` in µg/m³.
- **Farben/Elemente:** Ein Balken je Richtungsklasse. Der erste und der letzte Balken sind auf dem Kreis Nachbarn.
- **So liest man sie:**
  1. Links (Nordost bis Ost) sind die Balken höher, in der Mitte (Süd bis Südwest) niedriger.
  2. Das Muster steigt und fällt wie eine Welle.
  3. Eine Gerade über den Winkel könnte nur „immer mehr“ oder „immer weniger“ abbilden, eine Welle nicht.
- **Erklärt:** warum sin/cos besser ist als der Winkel (MAE 0,830 → 0,808).
- **Kernaussage:** Wind aus Nordost/Ost bringt 4,1 bis 4,7 µg/m³, aus Süd/Südwest nur 3,0 bis 3,1. Das Muster ist eine Welle über den Kreis, die eine Gerade auf dem Winkel nicht abbilden kann, sin/cos schon.

### 5.6 Interaktion Low-Cost × Luftfeuchte

#### 5.6.2 Grafiken: Warum und wo hilft die Interaktion?

##### „Low-Cost-Sensor (gekappt, log) gegen Referenz, je nach Luftfeuchte (Training)“
- **Warum:** zeigen, *warum* die Interaktion hilft.
- **x-Achse:** `pm25_lowcost` nach 5.3, also gekappt und logarithmiert (ca. 0 bis 2,2).
- **y-Achse:** `pm25_target` in µg/m³.
- **Farben/Elemente:** Blau = trockene Stunden (unter 70 %), orange = feuchte Stunden (über 85 %). Je eine Regressionsgerade, Steigung in der Legende.
- **So liest man sie:**
  1. Die beiden Geraden vergleichen.
  2. Die orange Gerade liegt tiefer: Bei gleichem Sensorwert ist die Referenz bei Feuchte niedriger.
  3. Sie ist auch flacher (3,93 statt 4,56).
  4. Ein Modell ohne Interaktion hat nur eine Gerade für beide Gruppen.
- **Erklärt:** das Feature `lowcost_x_humidity`.
- **Kernaussage:** Bei gleichem Sensorwert ist die Referenz bei feuchter Luft niedriger, die Gerade liegt tiefer und ist flacher (Steigung 3,93 statt 4,56). Ein einziger Koeffizient reicht dafür nicht, die Interaktion erlaubt eine feuchteabhängige Gewichtung.

##### „MAE (Validierung) je Luftfeuchte, vor und nach der Interaktion“
- **Warum:** prüfen, ob der Gewinn dort entsteht, wo die Begründung es erwarten lässt.
- **x-Achse:** Klassen der relativen Luftfeuchte.
- **y-Achse:** MAE auf der Validierung in µg/m³ (mittlerer Fehler in dieser Klasse).
- **Farben/Elemente:** Blau = vorher (Stand nach 5.5), orange = nachher (mit Interaktion).
- **So liest man sie:**
  1. Pro Klasse: Ist Orange niedriger als Blau, hilft die Interaktion dort.
  2. Rechts (feucht) ist Orange deutlich niedriger.
  3. Links (trocken) ist Orange etwas höher, dort gibt es aber nur wenige Stunden.
- **Erklärt:** die Übernahme der Interaktion (MAE 0,808 → 0,760).
- **Kernaussage:** Der Gewinn kommt aus den feuchten Stunden: über 90 % von 1,290 auf 1,142, 80 bis 90 % von 0,768 auf 0,719 (471 von 723 Stunden). In den wenigen trockenen Stunden wird es leicht schlechter. Das Muster bestätigt die Hypothese.

### 5.7 Skalierung

#### 5.7.2 Grafik: standardisierte Koeffizienten

##### „Standardisierte Koeffizienten der linearen Regression (Stand nach 5.7)“
- **Warum:** nach der Skalierung die Features in ihrer Wichtigkeit vergleichbar machen.
- **x-Achse:** Standardisierter Koeffizient: Um wie viel µg/m³ ändert sich die Vorhersage, wenn das Feature um eine Standardabweichung steigt?
- **y-Achse:** Die Features, sortiert von negativ (unten) nach positiv (oben).
- **Farben/Elemente:** Liegende Balken. Nach rechts = positiv, nach links = negativ.
- **So liest man sie:**
  1. Balken nach rechts: mehr von diesem Feature erhöht die Vorhersage.
  2. Balken nach links: senkt sie.
  3. Die Länge zeigt die Wichtigkeit, weil alle Features dieselbe Skala haben.
  4. `pm25_lowcost` und `lowcost_x_humidity` nur zusammen deuten, weil sie verbunden sind.
- **Erklärt:** warum der StandardScaler trotz unverändertem MAE übernommen wird (Interpretierbarkeit, KNN in Aufgabe 3).
- **Kernaussage:** Am wichtigsten sind `pm25_lowcost` (+2,43), `black_carbon` (+1,12) und `lowcost_x_humidity` (−0,99). Das negative Vorzeichen der Interaktion heißt: Je feuchter, desto weniger zählt der Sensorwert.

### 5.8 Feature Selection

#### 5.8.1 Korrelation und VIF

##### „|r| mit dem Label je Feature (Training)“
- **Warum:** Grundlage für die Filter-Verfahren der Feature Selection (Top 5/Top 10).
- **x-Achse:** Die Features, sortiert nach Stärke.
- **y-Achse:** Betrag der Korrelation mit dem Label |r|, 0 bis 1.
- **Farben/Elemente:** Ein Balken je Feature.
- **So liest man sie:**
  1. Links die Features, die allein am stärksten mit dem Label zusammenhängen.
  2. Rechts die schwachen.
  3. Achtung: Das ist ein Einzelblick. Ein Feature kann allein schwach sein und zusammen mit anderen trotzdem helfen.
- **Erklärt:** die Reihenfolge der Forward Selection und die Top-k-Auswahl.
- **Kernaussage:** Vorne `pm25_lowcost` (0,66), `lowcost_x_humidity` (0,54), `black_carbon` (0,47). Hinten `relative_humidity` (0,09), `rain_per_hour` (0,04), `glob_rad` (0,03). Schwache Einzelkorrelation heißt aber nicht nutzlos, die Feuchte wirkt über die Interaktion.

##### „VIF je Feature (Training, Grenze laut Folie 20: 10)“
- **Warum:** Multikollinearität prüfen (Grenze VIF ≥ 10).
- **x-Achse:** Die Features, sortiert nach VIF.
- **y-Achse:** VIF (Variance Inflation Factor). 1 = unabhängig, ab 10 gilt Multikollinearität als hoch. Die Grenze 10 ist nicht eingezeichnet.
- **Farben/Elemente:** Ein Balken je Feature.
- **So liest man sie:**
  1. Der VIF zeigt, wie gut ein Feature durch die anderen erklärt werden kann.
  2. Nur drei Balken liegen über 10: die Interaktion, `pm25_lowcost` und `relative_humidity`.
  3. Das ist zu erwarten, weil die Interaktion aus den beiden anderen berechnet wird.
- **Erklärt:** das Verfahren „VIF < 10“ und warum es trotzdem nicht übernommen wird.
- **Kernaussage:** Hohe VIFs nur bei `lowcost_x_humidity` (69,5), `pm25_lowcost` (43,7) und `relative_humidity` (13,1). Das ist strukturelle Multikollinearität, weil die Interaktion aus beiden berechnet wird. Für die Vorhersage ist das kein Problem, nur für die Einzelinterpretation der Koeffizienten.

#### 5.8.2 Verfahren vergleichen und entscheiden

##### „MAE (Validierung) je Verfahren der Feature Selection“
- **Warum:** die fünf Verfahren direkt vergleichen.
- **x-Achse:** Die Verfahren der Feature Selection.
- **y-Achse:** MAE auf der Validierung in µg/m³.
- **Farben/Elemente:** Ein Balken je Verfahren. Schwarz gestrichelt = MAE mit allen 14 Features (0,760).
- **So liest man sie:**
  1. Jeden Balken mit der gestrichelten Linie vergleichen.
  2. Ein Balken darunter hieße: Verfahren hilft.
  3. Hier reicht keiner darunter, die Backward Elimination liegt genau darauf, weil sie nichts entfernt.
- **Erklärt:** die Entscheidung, keine Auswahl zu übernehmen.
- **Kernaussage:** Kein Balken liegt unter der Linie. Varianzfilter 1,054, Top 5 1,336, Top 10 1,157, VIF < 10 0,813, Forward 0,855. Die Backward Elimination entfernt nichts (0,760). Alle 14 Features bleiben.

##### „Forward Selection: MAE (Validierung) je Iteration“
- **Warum:** zeigen, warum die Forward Selection hier scheitert.
- **x-Achse:** Iteration. Beschriftet mit dem Feature, das in diesem Schritt geprüft wird (zuerst `pm25_lowcost`, dann „+ Feature“).
- **y-Achse:** MAE auf der Validierung in µg/m³.
- **Farben/Elemente:** Graue Linie = MAE mit dem gerade geprüften Feature. Große orange Punkte = Feature behalten (neuer bester Stand). Schwarz gestrichelt = alle 14 Features.
- **So liest man sie:**
  1. Von links nach rechts gehen.
  2. Ein oranger Punkt heißt: Das Feature hat den MAE gesenkt und bleibt drin.
  3. Ein grauer Punkt darüber heißt: verworfen.
  4. Am Ende mit der gestrichelten Linie vergleichen, sie liegt tiefer, die Auswahl ist also schlechter als alle Features.
- **Erklärt:** den Reihenfolge-Effekt bei Wrapper-Verfahren.
- **Kernaussage:** `black_carbon`, `no2`, `wind_cos` und `no` werden früh verworfen, weil ihr „Partner“ noch fehlt. Der große Sprung kommt erst mit `temperature` in Iteration 11 (1,053 → 0,900). Am Ende landet sie bei 0,855, also deutlich über 0,760.

## Teil 6 – Vergleich und Auswahl

### „MAE (Validierung) ggü. Baseline absolut in µg/m³ (kleiner = besser)“ | „MAE (Validierung) ggü. Baseline relativ in % (kleiner = besser)“ | „R² (Validierung) ggü. Baseline absolut (größer = besser)“
- **Warum:** von der Case Study gefordert: absolute und relative Verbesserung visualisieren.
- **x-Achse:** Die übernommenen Schritte in der Reihenfolge des Pfads (Negativwerte bis StandardScaler).
- **y-Achse:** Veränderung gegenüber der Baseline, kumulativ: MAE in µg/m³, MAE in %, R² absolut.
- **Farben/Elemente:** Ein Balken je Schritt. Jeder Balken enthält alle Schritte davor.
- **So liest man sie:**
  1. Die Balken wachsen von links nach rechts, weil sich die Schritte aufaddieren.
  2. Beim MAE: je tiefer nach unten, desto besser. Beim R²: je höher nach oben, desto besser.
  3. Der große Sprung zwischen zwei Nachbarbalken zeigt den wichtigsten Schritt (5.3).
- **Erklärt:** wie sich das Endergebnis aufbaut.
- **Kernaussage:** Am Ende MAE −0,625 bzw. −45,1 % (1,385 → 0,760), R² +0,61 (0,098 → 0,707). Der große Sprung passiert in 5.3. Für R² wird keine Prozentangabe gemacht, weil der Ausgangswert nahe 0 liegt.

### „Overfitting-Check: MAE Training vs. Validierung“ | „Overfitting-Check: R² Training vs. Validierung“
- **Warum:** von der Case Study gefordert: prüfen, ob das Modell nur das Training auswendig lernt.
- **x-Achse:** Die Baseline und alle übernommenen Schritte.
- **y-Achse:** Erste Grafik: MAE in µg/m³. Zweite Grafik: R².
- **Farben/Elemente:** Blau = Training, orange = Validierung.
- **So liest man sie:**
  1. Pro Schritt die beiden Balken vergleichen.
  2. Overfitting erkennt man daran, dass das Training viel besser ist als die Validierung (MAE: Blau viel kleiner; R²: Blau viel größer).
  3. Bei der Baseline klafft R² auseinander, am Ende sind beide fast gleich hoch.
- **Erklärt:** dass das finale Modell generalisiert.
- **Kernaussage:** Kein Overfitting. Final MAE 0,903 (Training) zu 0,760 (Validierung), R² 0,708 zu 0,707. Bei der Baseline klaffte R² noch auseinander (0,323 zu 0,098), ab 5.3 steigen beide gemeinsam.

### „MAE (Validierung) ggü. Baseline in %: kumulativ (Teil 5) vs. einzeln (Teil 4) (kleiner = besser)“
- **Warum:** zeigen, dass Schritte sich gegenseitig verstärken oder überflüssig machen.
- **x-Achse:** Alle Methoden: die übernommenen Schritte und alle einzeln getesteten Varianten.
- **y-Achse:** Veränderung des MAE gegenüber der Baseline in %.
- **Farben/Elemente:** Blau = kumulativ (Teil 5, mit allen Schritten davor), orange = einzeln (Teil 4, allein auf den Originaldaten). Fehlt ein Balken, wurde die Methode nur in einer Variante bewertet.
- **So liest man sie:**
  1. Wo beide Balken da sind, vergleichen: Ist Blau viel tiefer als Orange, wirkt die Methode erst im Zusammenspiel.
  2. Hat eine Methode nur Orange, wurde sie im Pfad nicht übernommen oder anders kombiniert.
- **Erklärt:** die Learnings „Schritte wirken zusammen“ und „Reihenfolge zählt“.
- **Kernaussage:** Kappen (−8,9 %), `log(1+x)` (−8,3 %) und co2/o3 entfernen (−1,4 %) sind einzeln schwach, gemeinsam nach 5.1/5.2 aber −38,9 %. Umgekehrt ist die Forward Selection einzeln am stärksten (−22,7 %) und im Pfad nutzlos, weil die Probleme dann schon behoben sind.

## Teil 7 – Diagnose des finalen Modells auf der Validierung

### „Validierung (Oktober): tatsächlich vs. vorhergesagt“
- **Warum:** den Fortschritt im Zeitverlauf direkt sichtbar machen.
- **x-Achse:** Zeit, Oktober.
- **y-Achse:** `pm25_target` in µg/m³.
- **Farben/Elemente:** Blau = tatsächlich, grau gestrichelt = Baseline, orange = finales Modell.
- **So liest man sie:**
  1. Orange mit Grau vergleichen: Welche Linie folgt Blau besser?
  2. Die grauen Spitzen um den 23. Oktober fehlen bei Orange.
  3. Orange geht mit den Schwankungen von Blau mit.
- **Erklärt:** die Gesamtwirkung der Data Preparation.
- **Kernaussage:** Das finale Modell folgt dem Verlauf deutlich besser, die Ausschläge der Baseline (bis 14 µg/m³ um den 23. Oktober) sind weg.

### „Finales Modell: tatsächlich vs. vorhergesagt (Validierung)“
- **Warum:** prüfen, ob die Beziehung linear ist.
- **x-Achse:** Tatsächlicher Wert in µg/m³.
- **y-Achse:** Vorhersage des finalen Modells in µg/m³.
- **Farben/Elemente:** Jeder orange Punkt = eine Oktoberstunde.
- **So liest man sie:**
  1. Wie in der Baseline-Grafik gegen die gedachte Diagonale lesen.
  2. Die Wolke ist viel enger als bei der Baseline.
  3. Sie ist aber gekrümmt: unten breit gestreut bis unter 0, oben flacht sie ab. Eine Gerade passt nicht perfekt.
- **Erklärt:** die Grenzen der linearen Regression und den Ausblick auf Aufgabe 3.
- **Kernaussage:** Viel enger als G16, aber gekrümmt. Bei niedrigen Werten große Streuung bis unter 0, bei hohen Werten flacht der Anstieg ab. Eine Gerade beschreibt das nur teilweise.

### „Finales Modell: Residuen gegen Vorhersage (Validierung)“
- **Warum:** klassischer Regressions-Check: Residuen sollten zufällig um 0 streuen.
- **x-Achse:** Vorhersage des finalen Modells in µg/m³.
- **y-Achse:** Residuum = tatsächlich minus vorhergesagt, in µg/m³.
- **Farben/Elemente:** Jeder Punkt = eine Oktoberstunde. Die Nulllinie (kein Fehler) ist nicht eingezeichnet.
- **So liest man sie:**
  1. Punkte über 0: Das Modell hat zu niedrig geschätzt.
  2. Punkte unter 0: zu hoch geschätzt.
  3. Ideal wäre ein gleichmäßiges Band um 0 ohne Muster.
  4. Hier gibt es ein Muster: links eher über 0, in der Mitte viele weit darunter.
- **Erklärt:** systematische Fehler des Modells.
- **Kernaussage:** Kein Zufallsmuster. Bei sehr kleinen Vorhersagen positive Residuen (zu niedrig), im mittleren Bereich viele deutlich negative bis −3,6 (zu hoch). Das spricht für nichtlineare Modelle in Aufgabe 3.

### „Finales Modell: Residuen über die Zeit (Validierung)“
- **Warum:** prüfen, ob Fehler zeitlich gehäuft auftreten.
- **x-Achse:** Zeit, Oktober.
- **y-Achse:** Residuum (tatsächlich minus vorhergesagt) in µg/m³.
- **Farben/Elemente:** Orange Linie = Residuum des finalen Modells.
- **So liest man sie:**
  1. Ausschläge nach unten = Überschätzung, nach oben = Unterschätzung.
  2. Auf die Dauer achten: Große Fehler halten über mehrere Stunden an.
  3. Kein durchgehender Trend über den Monat.
- **Erklärt:** warum der Validierungs-MAE unsicher ist.
- **Kernaussage:** Fehler kommen in Phasen über mehrere Stunden (Autokorrelation 0,96), meist als Überschätzung. Einen Trend über den Monat gibt es nicht. Der Oktober enthält damit nur wenige unabhängige Fehlerphasen.

### „Residuen tatsächlich − vorhergesagt, Baseline (Validierung)“ | „Residuen tatsächlich − vorhergesagt, finales Modell (Validierung)“
- **Warum:** Verteilung der Fehler vergleichen und die Annahme normalverteilter Fehler prüfen.
- **x-Achse:** Residuum (tatsächlich minus vorhergesagt) in µg/m³.
- **y-Achse:** Anzahl der Stunden (20 Balken).
- **Farben/Elemente:** Erste Grafik Baseline, zweite Grafik finales Modell. Die x-Achsen sind unterschiedlich skaliert.
- **So liest man sie:**
  1. Wo liegt der höchste Balken? Ideal wäre bei 0.
  2. Wie breit ist das Histogramm? Schmaler = kleinere Fehler.
  3. Ein langer Ausläufer nach links = gelegentlich starke Überschätzung.
  4. Achtung: Erst auf die x-Achsen schauen, bevor man die Breite vergleicht.
- **Erklärt:** die Verbesserung der Fehlerverteilung und die verbleibende Verzerrung.
- **Kernaussage:** Die Spannweite schrumpft von −11,6…+4,4 auf −3,6…+2,2, die Standardabweichung von 1,55 auf 0,93. Das finale Histogramm ist annähernd glockenförmig, aber mit Ausläufer nach links. Beide Modelle schätzen im Mittel zu hoch (−0,86 bzw. −0,40). Dazu 17 negative Vorhersagen an 9 Tagen.

## Teil 8 – Einmaliger Test

### „MAE: Baseline vs. finales Modell“
- **Warum:** das Endergebnis auf ungesehenen Daten zeigen.
- **x-Achse:** Datensatz: Validierung und Test.
- **y-Achse:** MAE in µg/m³.
- **Farben/Elemente:** Blau = Baseline, orange = finales Modell.
- **So liest man sie:**
  1. Innerhalb eines Datensatzes: Orange ist kleiner als Blau, also besser.
  2. Zwischen den Datensätzen: Im Test sind beide Balken höher, der Test ist schwieriger.
- **Erklärt:** wie gut die Data Preparation auf neue Daten übertragbar ist.
- **Kernaussage:** Validierung 1,385 → 0,760, Test 2,201 → 1,552. Das finale Modell ist überall besser, der Test ist aber deutlich schwerer als die Validierung.

### „Verbesserung absolut (MAE gesunken, R² gestiegen)“
- **Warum:** von der Case Study geforderte absolute Verbesserung.
- **x-Achse:** Datensatz: Validierung und Test.
- **y-Achse:** Absolute Verbesserung: MAE-Rückgang in µg/m³ bzw. R²-Anstieg.
- **Farben/Elemente:** Blau = „MAE gesunken“, orange = „R² gestiegen“.
- **So liest man sie:**
  1. Hier bedeutet ein höherer Balken immer mehr Verbesserung.
  2. Validierung und Test fast gleich hoch: Absolut bringt die Data Preparation im Test genauso viel.
- **Erklärt:** dass der absolute Gewinn im Test genauso groß ist wie in der Validierung.
- **Kernaussage:** MAE −0,625 (Validierung) bzw. −0,650 (Test). R² +0,61 bzw. +0,61 (Test: −0,120 → 0,487).

### „Verbesserung MAE relativ in %“
- **Warum:** von der Case Study geforderte relative Verbesserung.
- **x-Achse:** Datensatz: Validierung und Test.
- **y-Achse:** Rückgang des MAE in % der Baseline.
- **Farben/Elemente:** Ein Balken je Datensatz.
- **So liest man sie:**
  1. Höher = größere relative Verbesserung (hier ist positiv gut, anders als in Teil 4 und 6).
  2. Im Test kleiner, weil die Baseline dort schon einen viel höheren Fehler hat.
- **Erklärt:** den Abstand zwischen Validierung und Test.
- **Kernaussage:** −45,1 % auf der Validierung, −29,5 % im Test. Relativ weniger, weil die Baseline im Test schon viel schlechter ist. Mögliche Gründe: Winterdaten nie gesehen, Sensor-Drift, Sommer-Mittelwerte bei langen Ausfällen, nichtlineare Restfehler.

## Teil 9 – Export und Learnings

### Entscheidungsregister

#### „Veränderung des MAE (Validierung) durch jeden Schritt gegenüber dem Stand davor (negativ = besser)“
- **Warum:** jede Entscheidung aus Teil 5 einzeln bewerten, auch die abgelehnten.
- **x-Achse:** Alle Entscheidungen aus Teil 5, auch die abgelehnten (Listwise Deletion, Feature Selection).
- **y-Achse:** Veränderung des MAE gegenüber dem Stand direkt davor, in µg/m³.
- **Farben/Elemente:** Ein Balken je Entscheidung.
- **So liest man sie:**
  1. Anders als in Teil 6 ist der Bezug nicht die Baseline, sondern jeweils der vorige Stand.
  2. Balken nach unten = Schritt hilft.
  3. Der lange Balken nach oben ist die Listwise Deletion, deshalb wurde sie abgelehnt.
  4. Balken nahe 0 = Schritt ändert praktisch nichts.
- **Erklärt:** welcher Schritt wie viel beigetragen hat und warum Listwise Deletion und Feature Selection fehlen.
- **Kernaussage:** 5.3 ist der größte Hebel (−0,376), danach Regen pro Stunde (−0,164), Interaktion (−0,048), Windrichtung (−0,022), Imputation (−0,016). Die Listwise Deletion wäre deutlich schlechter gewesen (+0,143) und wurde abgelehnt. Negativwerte, Skalierung und Feature Selection ändern praktisch nichts.

## Merksätze für die Präsentation

1. **Split:** Zeitreihe mit Autokorrelation 0,96, daher zeitlicher Split. Der zufällige Split täuscht Güte vor (Teil 1, Teil 3).
2. **Messung verstehen:** Zählerstand statt Regenmenge, Winkel statt Zahl, Sensorfehler bei Feuchte. Daraus kommt ein großer Teil der Verbesserung (2.2, 2.7, 2.8, 5.5, 5.6).
3. **Ausreißer:** kappen statt löschen, und die Grenze per Korrelation begründen (2.3).
4. **Kombinationen:** Zusammenhängende Schritte gemeinsam bewerten, schrittweise Auswahl endet in einer Sackgasse (5.3, Teil 6).
5. **Fehlende Werte:** systematisch (Wetterstation), daher keine Listwise Deletion (2.6, 5.4).
6. **Feature Selection:** Kein Verfahren hilft, Filter und Forward Selection übersehen Features, die nur zusammen wirken (5.8).
7. **Grenzen:** Residuen zeigen Nichtlinearität und Phasenfehler, der Test ist schwerer als die Validierung (Teil 7, Teil 8).
