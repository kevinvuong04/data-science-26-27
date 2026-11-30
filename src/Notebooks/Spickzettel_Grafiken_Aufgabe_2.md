# Spickzettel: Grafiken aus Aufgabe 2 (Data Preparation)

Bezieht sich auf `Aufgabe_2_Data_Preparation.ipynb`. Gegliedert wie das Notebook selbst, jede Grafik steht unter ihrem Titel aus dem Notebook. Zu jeder Grafik: **Warum** (welche Frage sie beantwortet), **Was / Lesart** (Achsen, wie man sie liest), **Erklärt** (welche Entscheidung sie begründet) und **Kernaussage**.

**Rote Linie:** Baseline (MAE 1,385) → Probleme verstehen (Teil 2) → jede Methode einzeln (Teil 4) → kumulativer Pfad (Teil 5) → finales Modell: MAE 0,760 auf der Validierung, 1,552 im Test.

Abschnitte ohne Grafik (2.5, 2.9, 2.10, 5.1) sind ausgelassen.

## Teil 1 – Einleitung, Daten laden und Split

### „Zeitlicher Split: Label pm25_target über die Zeit“
- **Warum:** zeigen, wie Training und Validierung zeitlich aufgeteilt sind.
- **Was / Lesart:** Liniendiagramm von `pm25_target` über die Zeit. Blau = Training (Juni bis 1. Oktober), orange = Validierung (Oktober). Lücken in der blauen Linie sind Stunden ohne Label (die längste: Ende August bis 3. September, 133 h).
- **Erklärt:** den zeitlichen 80/20-Split statt des zufälligen Splits aus Aufgabe 1. Der Test (Nov./Dez.) liegt auch zeitlich nach dem Training, die Validierung bildet das nach.
- **Kernaussage:** Validiert wird auf einem zusammenhängenden, späteren Zeitraum. So wird die echte Vorhersagesituation simuliert und kein Data Leakage erzeugt.

## Teil 2 – Methoden aufbauen

### 2.1 Negative Werte

#### „Anzahl negativer Werte je Feature (Originaldaten)“
- **Warum:** prüfen, wo physikalisch unmögliche Werte vorkommen.
- **Was / Lesart:** Balken je Konzentrations-Feature, Training und Validierung nebeneinander.
- **Erklärt:** die Plausibilitätskorrektur „negative Werte auf 0“.
- **Kernaussage:** Betroffen ist nur `no` (429 Werte im Training, 33 in der Validierung). Das sind Messfehler, keine echten Werte.

### 2.2 Regen pro Stunde statt Zählerstand

#### „vorher: rain_vol (Zählerstand) / nachher: Regen pro Stunde“
- **Warum:** zeigen, dass `rain_vol` keine Regenmenge ist.
- **Was / Lesart:** oben der Rohwert über die Zeit: steigt nur an, fällt nach einem Ausfall im Juli auf 0 und läuft dann bis 175 hoch. Unten die Differenz zur Vorstunde.
- **Erklärt:** die Umrechnung in `rain_per_hour` (Differenz zur Vorstunde, negative Differenz = Zähler-Reset → 0).
- **Kernaussage:** Der Zählerstand liegt im Oktober bei 135 bis 175 und damit über allem, was das Training kennt (bis 135). Das Modell müsste extrapolieren. Nach der Umrechnung liegt der Oktober im bekannten Bereich.

### 2.3 Ausreißer

#### „Low-Cost-Sensor vs. Referenz (Farbe: Luftfeuchte)“
- **Warum:** verstehen, woher die extremen `pm25_lowcost`-Werte kommen.
- **Was / Lesart:** Streudiagramm, x = `pm25_lowcost`, y = Label, Farbe = relative Luftfeuchte (gelb = feucht).
- **Erklärt:** warum Ausreißer ersetzt statt gelöscht werden und warum später die Interaktion mit der Luftfeuchte gebaut wird.
- **Kernaussage:** Die Ausreißer treten bei hoher Luftfeuchte auf (im Mittel 88 % statt 71 %). Auch die Referenz ist dann erhöht (6,7 statt 3,2). Die Werte sind übertrieben, aber nicht falsch.

#### „Korrelation mit dem Label im Training: Pearson vs. Spearman“
- **Warum:** herausfinden, bei welchen Features Ausreißer den linearen Zusammenhang verzerren.
- **Was / Lesart:** Balken je Feature, Pearson (linear, ausreißeranfällig) neben Spearman (Rangfolge, robust). Großer Abstand heißt: Zusammenhang vorhanden, aber linear verdeckt.
- **Erklärt:** auf welche Features sich die Ausreißerbehandlung konzentriert.
- **Kernaussage:** Den größten Abstand hat `pm25_lowcost` (Pearson 0,11, Spearman 0,72), danach `black_carbon` (0,27 zu 0,59). Der Sensor hängt stark mit dem Label zusammen, nur nicht linear.

#### „Anteil der Werte außerhalb der Boxplot-Grenzen (Grenzen aus dem Training) in %“
- **Warum:** prüfen, ob die Ausreißer-Grenzen aus dem Training auch zum Oktober passen.
- **Was / Lesart:** Anteil der Werte außerhalb der Boxplot-Grenzen (Q1 − 1,5·IQR, Q3 + 1,5·IQR, aus dem Training) in %, je Feature.
- **Erklärt:** dass die Verteilung sich im Oktober verschiebt (Drift).
- **Kernaussage:** Im Oktober liegen viel mehr Werte über den Trainingsgrenzen: `pm25_lowcost` 5,4 % → 20,6 %, `black_carbon` 6,1 % → 18,0 %, `no` 10,3 % → 42,9 %. Bei `no` und `black_carbon` sind das echte Belastungsspitzen.

#### „Boxplot pm25_lowcost (Stand nach 2.1 und 2.2)“
- **Warum:** die Ausreißer des Low-Cost-Sensors direkt sichtbar machen.
- **Was / Lesart:** zwei Boxplots. Die Box ist winzig (Median um 2,7), darüber viele Einzelpunkte bis in die Hunderte.
- **Erklärt:** die IQR-Regel als Definition von „Ausreißer“.
- **Kernaussage:** Wenige extreme Werte (bis 436 im Training, 595 im Oktober) dominieren die Skala, fast alle Werte liegen unter 10.

#### „Korrelation von pm25_lowcost mit dem Label je Kappe (Training)“
- **Warum:** begründen, *wo* `pm25_lowcost` gekappt wird, statt eine Schwelle zu raten.
- **Was / Lesart:** x = Kappe (3 bis 30 µg/m³), y = Korrelation mit dem Label. Drei Kurven: Pearson, Pearson nach `log(1+x)`, Spearman. Gestrichelt: IQR-Grenze (8,45) und 95. Perzentil (9,17).
- **Erklärt:** die Wahl der IQR-Grenze als Kappe (eigene Auswertung).
- **Kernaussage:** Spearman bleibt bei 0,72 (Kappen ändert die Rangfolge nicht) und ist damit die Obergrenze. Pearson nach `log(1+x)` hat ein Plateau von 8,0 bis 9,25 (≈ 0,680), und die IQR-Grenze liegt genau darauf. Ohne Kappen wären es nur 0,62 (mit log) bzw. 0,11 (ohne).

#### „pm25_lowcost roh / pm25_lowcost gekappt bei 8.45, dann log(1 + x)“
- **Warum:** den Effekt der Kappe auf die Regressionsgerade zeigen.
- **Was / Lesart:** zwei Streudiagramme mit roter Regressionsgerade. Links Rohwerte, rechts an der IQR-Grenze gekappt und dann `log(1+x)`.
- **Erklärt:** warum `pm25_lowcost` in der Baseline fast kein Gewicht hat (Koeffizient 0,015).
- **Kernaussage:** Links bestimmen wenige Ausreißer die Gerade, sie läuft an der Punktwolke vorbei. Rechts liegt sie mitten in der Wolke, Pearson steigt von 0,11 auf 0,68. Die senkrechte Punktreihe rechts sind die gekappten Werte.

### 2.4 Transformationen

#### „Histogramme der schiefen Features (ohne Titel im Notebook)“
- **Warum:** zeigen, welche Features transformiert werden müssen.
- **Was / Lesart:** ein Histogramm je Feature mit Schiefe > 1 (Stand nach 2.1/2.2). Fast alles steckt im ersten Balken, rechts ein langer, dünner Ausläufer.
- **Erklärt:** die Transformation (`log(1+x)` oder PowerTransformer) für alle Features mit Schiefe > 1 und ohne negative Werte.
- **Kernaussage:** Fast alle Schadstoffe sind stark rechtsschief (Schiefe 1,8 bei `co2` bis 22 bei `pm25_lowcost`). Für eine lineare Regression ist das ungünstig.

### 2.6 Fehlende Werte

#### „Fehlende Werte je Feature in %“
- **Warum:** Überblick, wie viel wo fehlt.
- **Was / Lesart:** Balken je Feature, Training und Validierung nebeneinander.
- **Erklärt:** die Feature Deletion von `co2`/`o3` (2.5) und dass Imputation vor allem das Training betrifft.
- **Kernaussage:** Im Training fehlen v. a. `ufp` und die Wetterdaten (ca. 15 %). In der Validierung fehlen fast nur `co2` (81,5 %) und `o3` (71,0 %).

#### „Längste Lücke am Stück je Feature in Stunden“
- **Warum:** unterscheiden, ob Werte einzeln oder in langen Ausfällen fehlen. Davon hängt das Verfahren ab.
- **Was / Lesart:** Balken = längste zusammenhängende Lücke in Stunden, Training vs. Validierung.
- **Erklärt:** warum der Median allein problematisch ist und warum Listwise Deletion überhaupt in Frage kommt.
- **Kernaussage:** Es fehlen lange Blöcke: Wetterdaten bis 356 h (fast 15 Tage), `co2` 318, `pm25_lowcost` 306, `ufp` 248 h. 99,6 bis 100 % der fehlenden Werte liegen in Lücken über 6 h.

#### „Lückenmatrix msno.matrix (ohne Titel im Notebook)“
- **Warum:** sehen, *wann* und *gemeinsam mit welchen Features* Werte fehlen.
- **Was / Lesart:** jede Zeile ist eine Stunde (oben Juni, unten Oktober, Validierung ab Zeile 2891), weiß = fehlt.
- **Erklärt:** das systematische Fehlen (Wetterstation) und die Folge „im Oktober fehlt kaum etwas“.
- **Kernaussage:** Die sieben Wetter-Features fallen gleichzeitig aus (gemeinsamer weißer Querbalken, Ausfall der Wetterstation). `o3`/`co2` fehlen im Oktober größtenteils, `no`, `no2`, `black_carbon` sind fast lückenlos. Die Validierung kann die Imputation deshalb kaum prüfen.

### 2.7 Windrichtung

#### „Windrichtung als Sinus und Cosinus“
- **Warum:** zyklische Kodierung anschaulich machen.
- **Was / Lesart:** Beispielwinkel (10° bis 350°) als Punkte auf dem Einheitskreis, x = `wind_sin`, y = `wind_cos`.
- **Erklärt:** warum `wind_direction` durch zwei Features ersetzt wird.
- **Kernaussage:** Als Zahl liegen 10° und 350° 340 auseinander, auf dem Kreis sind sie Nachbarn. Mit Sinus und Cosinus sehen ähnliche Richtungen auch für das Modell ähnlich aus.

### 2.8 Interaktion (Feature Engineering)

#### „Low-Cost-Sensor und Referenz je Luftfeuchte (Training, Median in µg/m³)“
- **Warum:** die Idee hinter der Interaktion `lowcost_x_humidity` belegen.
- **Was / Lesart:** Balken je Feuchteklasse (unter 60 % bis über 90 %), Median Low-Cost neben Median Referenz.
- **Erklärt:** das neue Feature `pm25_lowcost × relative_humidity`.
- **Kernaussage:** Bei trockener Luft misst der Sensor zu wenig (Verhältnis 0,59), bei über 90 % Feuchte fast das Doppelte (1,95). Die Referenz steigt nur leicht (2,7 → 3,9). Der Sensorfehler hängt also von der Feuchte ab.

## Teil 3 – Baseline

### „Baseline: tatsächlich vs. vorhergesagt (Validierung)“
- **Warum:** erster Eindruck von der Modellgüte.
- **Was / Lesart:** x = tatsächlicher Wert, y = Vorhersage. Ideal wäre die Diagonale.
- **Erklärt:** den Ausgangspunkt (MAE 1,385, R² 0,098).
- **Kernaussage:** Breite, flache Punktwolke ohne klare Diagonale, einzelne Vorhersagen schießen bis 14 nach oben. Die Baseline erklärt kaum etwas.

### „Baseline: MAE und R² der Validierung je nach Split“
- **Warum:** die Baseline einordnen und den Effekt des Splits zeigen.
- **Was / Lesart:** drei Gruppen: naive Vorhersage (immer der Mittelwert), Baseline mit zufälligem Split, Baseline mit zeitlichem Split. Je Gruppe ein MAE- und ein R²-Balken.
- **Erklärt:** warum der zeitliche Split ehrlicher ist, obwohl er schlechter aussieht.
- **Kernaussage:** Zufälliger Split R² 0,359, zeitlicher Split nur 0,098. Die naive Vorhersage liegt bei R² ≈ 0 (leicht negativ), MAE 1,554. Die Baseline ist nur 11 % besser als „immer den Mittelwert raten“.

### „zufälliger Split (Aufgabe 1) / zeitlicher Split: eine Woche, jeder Punkt ist eine Stunde“
- **Warum:** anschaulich machen, *warum* der zufällige Split zu optimistisch ist.
- **Was / Lesart:** zwei Punktdiagramme über eine Woche, jeder Punkt eine Stunde. Blau = Training, orange = Validierung.
- **Erklärt:** Data Leakage durch Autokorrelation (0,96 zur Vorstunde).
- **Kernaussage:** Oben (zufällig) liegt fast jede Validierungsstunde zwischen zwei Trainingsstunden (96 % haben einen Nachbarn im Training), das Modell füllt nur Lücken. Unten (zeitlich) ist die Validierung ein neuer Block, wie später der Test.

### „Baseline auf der Validierung: tatsächlich und vorhergesagt über die Zeit“
- **Warum:** sehen, *wo* die Baseline danebenliegt.
- **Was / Lesart:** Liniendiagramm Oktober, blau = Referenz, orange = Baseline-Vorhersage.
- **Erklärt:** die Analyse „Warum ist die Baseline so schwach?“.
- **Kernaussage:** Die Vorhersage liegt in 72 % der Stunden zu hoch (Ø 4,04 statt 3,18). Die größten Ausschläge (bis 14,4) liegen am 23./24. Oktober, wenn der Low-Cost-Sensor bei 94 bis 95 % Feuchte bis 595 misst.

## Teil 4 – Jede Methode einzeln

### „Jede Methode einzeln: MAE (Validierung) ggü. Baseline absolut in µg/m³ (sortiert, kleiner = besser)“ | „Jede Methode einzeln: MAE (Validierung) ggü. Baseline in % (sortiert, kleiner = besser)“
- **Warum:** isoliert messen, was jede Methode allein auf der Baseline bringt.
- **Was / Lesart:** Balken je Methode/Variante, sortiert. Negativ = besser als die Baseline. G20 in µg/m³, G21 in %.
- **Erklärt:** die Grundlage für den Vergleich „einzeln vs. kumulativ“ in Teil 6.
- **Kernaussage:** Allein am stärksten ist die Forward Selection (−22,7 %), weil sie problematische Features (`pm25_lowcost`, `rain_vol`) einfach weglässt. Danach Regen pro Stunde (−11,8 %), Top 10 Korrelation (−10,7 %), Kappen an der IQR-Grenze (−8,9 %), Interaktion (−8,6 %), `log(1+x)` (−8,3 %). Schlechter machen es Varianzfilter (+10,5 %), Listwise Deletion (+9,1 %), Median als Ausreißerersatz und PowerTransformer (je +6,4 %). Keine Methode kommt allein in die Nähe des kumulativen Pfads.

## Teil 5 – Kombinationen: der kumulative Pfad

### 5.2 Regen pro Stunde

#### 5.2.2 Grafik: Vorhersage vorher und nachher

##### „Validierung, ganzer Oktober (vorher: Zählerstand rain_vol, nachher: Regen pro Stunde)“
- **Warum:** zeigen, *wo* im Oktober der Schritt die Vorhersage verändert.
- **Was / Lesart:** blau = Referenz, grau gestrichelt = vorher (mit Zählerstand), orange = nachher (Regen pro Stunde). MAE steht in der Legende.
- **Erklärt:** die Übernahme von 5.2 (MAE 1,387 → 1,222, R² 0,096 → 0,265).
- **Kernaussage:** Mit Zählerstand liegt die Vorhersage fast den ganzen Oktober zu hoch (Extrapolation), mit Regen pro Stunde verschwindet der Versatz. Die Ausschläge am 23./24. Oktober bleiben, die kommen vom Low-Cost-Sensor.

### 5.3 Ausreißer, Transformation und Feature Deletion gemeinsam

#### 5.3.2 Grafik: Heatmap der 36 Kombinationen

##### „MAE (Validierung) der 36 Kombinationen aus 5.3“
- **Warum:** Ausreißer, Transformation und Feature Deletion hängen zusammen und werden deshalb gemeinsam statt nacheinander bewertet.
- **Was / Lesart:** Zeilen = co2/o3 behalten/entfernt × 6 Ausreißervarianten, Spalten = keine Transformation / `log(1+x)` / PowerTransformer. Zellwert = MAE der Validierung, blau = gut, rot = schlecht.
- **Erklärt:** die Wahl „IQR-Grenze + `log(1+x)` + co2/o3 entfernt“.
- **Kernaussage:** Bestes Feld: MAE 0,846 (von 1,222). Die untere Hälfte (co2/o3 entfernt) ist durchgehend besser, die PowerTransformer-Spalte durchgehend schlechter. Schrittweise ausgewählt wäre man nur bei 0,995 gelandet (Sackgasse).

#### 5.3.3 Entscheidung und Wirkung auf die Vorhersage

##### „Validierung, ganzer Oktober / Ausschnitt 2024-10-21 bis 2024-10-27 (vorher: Stand nach 5.2)“
- **Warum:** die Wirkung des größten Einzelschritts im Zeitverlauf zeigen.
- **Was / Lesart:** wie G22, oben der ganze Oktober, unten ein Zoom auf den 21. bis 27. Oktober.
- **Erklärt:** wie Kappen und Logarithmus die Vorhersage verändern.
- **Kernaussage:** Die Ausschläge bis 14 µg/m³ am 23./24. Oktober sind weg. Vorher war die Vorhersage oft flach bei 4 bis 5, nachher folgt sie dem Auf und Ab der Referenz. Nebenwirkung: an einigen Tagen (8. und 19. Oktober) werden Werte unter 0 vorhergesagt.

#### 5.3.4 Grafik: Verteilungen vorher und nachher

##### „pm25_lowcost, no, black_carbon, rain_per_hour – jeweils vorher / nachher“
- **Warum:** zeigen, was Kappen und Logarithmus mit den Verteilungen machen.
- **Was / Lesart:** oben (blau) Stand nach 5.2, unten (orange) nach 5.3, für `pm25_lowcost`, `no`, `black_carbon`, `rain_per_hour`. Die x-Achsen unterscheiden sich.
- **Erklärt:** warum die lineare Regression danach besser funktioniert.
- **Kernaussage:** Die Schiefe sinkt stark: `pm25_lowcost` 22,0 → 0,25, `no` 18,5 → 1,7, `black_carbon` 12,9 → 2,3. `rain_per_hour` bleibt schief (5,8), weil fast immer 0 gemessen wird.

### 5.4 Fehlende Werte

#### 5.4.1 Welche Features hängen zusammen?

##### „Korrelation zwischen den Features (Training, Stand nach 5.3)“
- **Warum:** herausfinden, welche Features sich gegenseitig vorhersagen können. Das ist die Voraussetzung für Regression- und KNN-Imputation.
- **Was / Lesart:** Heatmap aller Feature-Paare (Training, Stand nach 5.3). Rot = positiv, blau = negativ. Schwelle |r| > 0,5.
- **Erklärt:** welches Imputationsverfahren je Feature erlaubt ist.
- **Kernaussage:** Zwei Cluster: Verkehrsschadstoffe (`no`, `no2`, `black_carbon`, `ufp`, r bis 0,75) und Wetter (`temperature`–`relative_humidity` −0,55, `relative_humidity`–`glob_rad` −0,54). Die Wetter-Features fallen aber gleichzeitig aus. Nutzbare Partner in den Lücken haben deshalb nur `no`, `no2` und `ufp`.

#### 5.4.2 Listwise Deletion

##### „Trainingsstunden je Monat, die die Listwise Deletion behalten bzw. löschen würde“
- **Warum:** zeigen, *welche* Daten durch das Zeilenlöschen verloren gingen.
- **Was / Lesart:** gestapelte Balken je Monat, behalten vs. gelöscht.
- **Erklärt:** warum die Listwise Deletion abgelehnt wird (MAE 0,846 → 0,990).
- **Kernaussage:** Gelöscht würden 391 Stunden, fast nur im Juli, alle ohne Wetterdaten (Ausfall der Wetterstation). Mehr als der halbe Juli ginge verloren, obwohl Schadstoffe und Label dort gültig sind.

#### 5.4.3 Imputation je Feature

##### „MAE (Validierung) je Imputationsverfahren minus MAE mit Median (negativ = besser als Median)“
- **Warum:** je Feature das beste Füllverfahren wählen.
- **Was / Lesart:** Balken = MAE mit Verfahren minus MAE mit Median. Negativ = besser als der Median, fehlender Balken = Verfahren nicht erlaubt (kein Zusammenhang).
- **Erklärt:** die gewählte Kombination (z. B. KNN für `no`/`no2`, Mittelwert für `pm25_lowcost`).
- **Kernaussage:** Fast alle Unterschiede liegen unter 0,01 µg/m³. Eindeutig ist nur, dass Regression und KNN bei `ufp` schaden (≈ +0,03). Gesamtgewinn 0,846 → 0,830, die Wahl beruht also auf sehr kleinen Unterschieden.

### 5.5 Windrichtung

#### 5.5.2 Grafik: Label je Windrichtung

##### „Mittelwert pm25_target je Windrichtung (Training); erste und letzte Klasse grenzen auf dem Kreis aneinander“
- **Warum:** prüfen, ob die Windrichtung überhaupt Information trägt und ob das Muster zyklisch ist.
- **Was / Lesart:** Balken je 30°-Klasse, Höhe = mittleres `pm25_target`. Erste und letzte Klasse grenzen auf dem Kreis aneinander.
- **Erklärt:** warum sin/cos besser ist als der Winkel (MAE 0,830 → 0,808).
- **Kernaussage:** Wind aus Nordost/Ost bringt 4,1 bis 4,7 µg/m³, aus Süd/Südwest nur 3,0 bis 3,1. Das Muster ist eine Welle über den Kreis, die eine Gerade auf dem Winkel nicht abbilden kann, sin/cos schon.

### 5.6 Interaktion Low-Cost × Luftfeuchte

#### 5.6.2 Grafiken: Warum und wo hilft die Interaktion?

##### „Low-Cost-Sensor (gekappt, log) gegen Referenz, je nach Luftfeuchte (Training)“
- **Warum:** zeigen, *warum* die Interaktion hilft.
- **Was / Lesart:** Streudiagramm (Stand nach 5.3, gekappt + log), blau = trocken (< 70 %), orange = feucht (> 85 %), je eine Regressionsgerade.
- **Erklärt:** das Feature `lowcost_x_humidity`.
- **Kernaussage:** Bei gleichem Sensorwert ist die Referenz bei feuchter Luft niedriger, die Gerade liegt tiefer und ist flacher (Steigung 3,93 statt 4,56). Ein einziger Koeffizient reicht dafür nicht, die Interaktion erlaubt eine feuchteabhängige Gewichtung.

##### „MAE (Validierung) je Luftfeuchte, vor und nach der Interaktion“
- **Warum:** prüfen, ob der Gewinn dort entsteht, wo die Begründung es erwarten lässt.
- **Was / Lesart:** Balken je Feuchteklasse, MAE vorher vs. nachher.
- **Erklärt:** die Übernahme der Interaktion (MAE 0,808 → 0,760).
- **Kernaussage:** Der Gewinn kommt aus den feuchten Stunden: über 90 % von 1,290 auf 1,142, 80 bis 90 % von 0,768 auf 0,719 (471 von 723 Stunden). In den wenigen trockenen Stunden wird es leicht schlechter. Das Muster bestätigt die Hypothese.

### 5.7 Skalierung

#### 5.7.2 Grafik: standardisierte Koeffizienten

##### „Standardisierte Koeffizienten der linearen Regression (Stand nach 5.7)“
- **Warum:** nach der Skalierung die Features in ihrer Wichtigkeit vergleichbar machen.
- **Was / Lesart:** liegende Balken, sortiert. Wert = Veränderung der Vorhersage in µg/m³ je Standardabweichung des Features.
- **Erklärt:** warum der StandardScaler trotz unverändertem MAE übernommen wird (Interpretierbarkeit, KNN in Aufgabe 3).
- **Kernaussage:** Am wichtigsten sind `pm25_lowcost` (+2,43), `black_carbon` (+1,12) und `lowcost_x_humidity` (−0,99). Das negative Vorzeichen der Interaktion heißt: Je feuchter, desto weniger zählt der Sensorwert.

### 5.8 Feature Selection

#### 5.8.1 Korrelation und VIF

##### „|r| mit dem Label je Feature (Training)“
- **Warum:** Grundlage für die Filter-Verfahren der Feature Selection (Top 5/Top 10).
- **Was / Lesart:** Balken, absteigend sortiert.
- **Erklärt:** die Reihenfolge der Forward Selection und die Top-k-Auswahl.
- **Kernaussage:** Vorne `pm25_lowcost` (0,66), `lowcost_x_humidity` (0,54), `black_carbon` (0,47). Hinten `relative_humidity` (0,09), `rain_per_hour` (0,04), `glob_rad` (0,03). Schwache Einzelkorrelation heißt aber nicht nutzlos, die Feuchte wirkt über die Interaktion.

##### „VIF je Feature (Training, Grenze laut Folie 20: 10)“
- **Warum:** Multikollinearität prüfen (Grenze VIF ≥ 10).
- **Was / Lesart:** Balken, absteigend sortiert.
- **Erklärt:** das Verfahren „VIF < 10“ und warum es trotzdem nicht übernommen wird.
- **Kernaussage:** Hohe VIFs nur bei `lowcost_x_humidity` (69,5), `pm25_lowcost` (43,7) und `relative_humidity` (13,1). Das ist strukturelle Multikollinearität, weil die Interaktion aus beiden berechnet wird. Für die Vorhersage ist das kein Problem, nur für die Einzelinterpretation der Koeffizienten.

#### 5.8.2 Verfahren vergleichen und entscheiden

##### „MAE (Validierung) je Verfahren der Feature Selection“
- **Warum:** die fünf Verfahren direkt vergleichen.
- **Was / Lesart:** Balken = MAE der Validierung, gestrichelte Linie = alle 14 Features (0,760).
- **Erklärt:** die Entscheidung, keine Auswahl zu übernehmen.
- **Kernaussage:** Kein Balken liegt unter der Linie. Varianzfilter 1,054, Top 5 1,336, Top 10 1,157, VIF < 10 0,813, Forward 0,855. Die Backward Elimination entfernt nichts (0,760). Alle 14 Features bleiben.

##### „Forward Selection: MAE (Validierung) je Iteration“
- **Warum:** zeigen, warum die Forward Selection hier scheitert.
- **Was / Lesart:** grau = MAE mit dem gerade geprüften Feature, orange = behaltene Features, gestrichelt = alle 14 Features.
- **Erklärt:** den Reihenfolge-Effekt bei Wrapper-Verfahren.
- **Kernaussage:** `black_carbon`, `no2`, `wind_cos` und `no` werden früh verworfen, weil ihr „Partner“ noch fehlt. Der große Sprung kommt erst mit `temperature` in Iteration 11 (1,053 → 0,900). Am Ende landet sie bei 0,855, also deutlich über 0,760.

## Teil 6 – Vergleich und Auswahl

### „MAE (Validierung) ggü. Baseline absolut in µg/m³ (kleiner = besser)“ | „MAE (Validierung) ggü. Baseline relativ in % (kleiner = besser)“ | „R² (Validierung) ggü. Baseline absolut (größer = besser)“
- **Warum:** von der Case Study gefordert: absolute und relative Verbesserung visualisieren.
- **Was / Lesart:** Balken je übernommenem Schritt, immer kumulativ gegen die Baseline. MAE: negativ = besser, R²: positiv = besser.
- **Erklärt:** wie sich das Endergebnis aufbaut.
- **Kernaussage:** Am Ende MAE −0,625 bzw. −45,1 % (1,385 → 0,760), R² +0,61 (0,098 → 0,707). Der große Sprung passiert in 5.3. Für R² wird keine Prozentangabe gemacht, weil der Ausgangswert nahe 0 liegt.

### „Overfitting-Check: MAE Training vs. Validierung“ | „Overfitting-Check: R² Training vs. Validierung“
- **Warum:** von der Case Study gefordert: prüfen, ob das Modell nur das Training auswendig lernt.
- **Was / Lesart:** je Schritt zwei Balken nebeneinander (Training, Validierung). Overfitting hieße: Training deutlich besser als Validierung.
- **Erklärt:** dass das finale Modell generalisiert.
- **Kernaussage:** Kein Overfitting. Final MAE 0,903 (Training) zu 0,760 (Validierung), R² 0,708 zu 0,707. Bei der Baseline klaffte R² noch auseinander (0,323 zu 0,098), ab 5.3 steigen beide gemeinsam.

### „MAE (Validierung) ggü. Baseline in %: kumulativ (Teil 5) vs. einzeln (Teil 4) (kleiner = besser)“
- **Warum:** zeigen, dass Schritte sich gegenseitig verstärken oder überflüssig machen.
- **Was / Lesart:** je Methode zwei Balken: Veränderung in % kumulativ und einzeln. Fehlende Balken = Methode nur in einer der beiden Varianten bewertet.
- **Erklärt:** die Learnings „Schritte wirken zusammen“ und „Reihenfolge zählt“.
- **Kernaussage:** Kappen (−8,9 %), `log(1+x)` (−8,3 %) und co2/o3 entfernen (−1,4 %) sind einzeln schwach, gemeinsam nach 5.1/5.2 aber −38,9 %. Umgekehrt ist die Forward Selection einzeln am stärksten (−22,7 %) und im Pfad nutzlos, weil die Probleme dann schon behoben sind.

## Teil 7 – Diagnose des finalen Modells auf der Validierung

### „Validierung (Oktober): tatsächlich vs. vorhergesagt“
- **Warum:** den Fortschritt im Zeitverlauf direkt sichtbar machen.
- **Was / Lesart:** blau = Referenz, grau gestrichelt = Baseline, orange = finales Modell.
- **Erklärt:** die Gesamtwirkung der Data Preparation.
- **Kernaussage:** Das finale Modell folgt dem Verlauf deutlich besser, die Ausschläge der Baseline (bis 14 µg/m³ um den 23. Oktober) sind weg.

### „Finales Modell: tatsächlich vs. vorhergesagt (Validierung)“
- **Warum:** prüfen, ob die Beziehung linear ist.
- **Was / Lesart:** x = tatsächlich, y = vorhergesagt. Ideal: Punkte auf der Diagonale.
- **Erklärt:** die Grenzen der linearen Regression und den Ausblick auf Aufgabe 3.
- **Kernaussage:** Viel enger als G16, aber gekrümmt. Bei niedrigen Werten große Streuung bis unter 0, bei hohen Werten flacht der Anstieg ab. Eine Gerade beschreibt das nur teilweise.

### „Finales Modell: Residuen gegen Vorhersage (Validierung)“
- **Warum:** klassischer Regressions-Check: Residuen sollten zufällig um 0 streuen.
- **Was / Lesart:** x = Vorhersage, y = Residuum (tatsächlich − vorhergesagt). Positiv = zu niedrig geschätzt, negativ = zu hoch.
- **Erklärt:** systematische Fehler des Modells.
- **Kernaussage:** Kein Zufallsmuster. Bei sehr kleinen Vorhersagen positive Residuen (zu niedrig), im mittleren Bereich viele deutlich negative bis −3,6 (zu hoch). Das spricht für nichtlineare Modelle in Aufgabe 3.

### „Finales Modell: Residuen über die Zeit (Validierung)“
- **Warum:** prüfen, ob Fehler zeitlich gehäuft auftreten.
- **Was / Lesart:** Liniendiagramm der Residuen über den Oktober.
- **Erklärt:** warum der Validierungs-MAE unsicher ist.
- **Kernaussage:** Fehler kommen in Phasen über mehrere Stunden (Autokorrelation 0,96), meist als Überschätzung. Einen Trend über den Monat gibt es nicht. Der Oktober enthält damit nur wenige unabhängige Fehlerphasen.

### „Residuen tatsächlich − vorhergesagt, Baseline (Validierung)“ | „Residuen tatsächlich − vorhergesagt, finales Modell (Validierung)“
- **Warum:** Verteilung der Fehler vergleichen und die Annahme normalverteilter Fehler prüfen.
- **Was / Lesart:** Histogramme mit 20 Bins, Residuum = tatsächlich − vorhergesagt.
- **Erklärt:** die Verbesserung der Fehlerverteilung und die verbleibende Verzerrung.
- **Kernaussage:** Die Spannweite schrumpft von −11,6…+4,4 auf −3,6…+2,2, die Standardabweichung von 1,55 auf 0,93. Das finale Histogramm ist annähernd glockenförmig, aber mit Ausläufer nach links. Beide Modelle schätzen im Mittel zu hoch (−0,86 bzw. −0,40). Dazu 17 negative Vorhersagen an 9 Tagen.

## Teil 8 – Einmaliger Test

### „MAE: Baseline vs. finales Modell“
- **Warum:** das Endergebnis auf ungesehenen Daten zeigen.
- **Was / Lesart:** zwei Gruppen (Validierung, Test), je Baseline und finales Modell.
- **Erklärt:** wie gut die Data Preparation auf neue Daten übertragbar ist.
- **Kernaussage:** Validierung 1,385 → 0,760, Test 2,201 → 1,552. Das finale Modell ist überall besser, der Test ist aber deutlich schwerer als die Validierung.

### „Verbesserung absolut (MAE gesunken, R² gestiegen)“
- **Warum:** von der Case Study geforderte absolute Verbesserung.
- **Was / Lesart:** je Datensatz zwei Balken: Rückgang des MAE und Anstieg des R².
- **Erklärt:** dass der absolute Gewinn im Test genauso groß ist wie in der Validierung.
- **Kernaussage:** MAE −0,625 (Validierung) bzw. −0,650 (Test). R² +0,61 bzw. +0,61 (Test: −0,120 → 0,487).

### „Verbesserung MAE relativ in %“
- **Warum:** von der Case Study geforderte relative Verbesserung.
- **Was / Lesart:** ein Balken je Datensatz.
- **Erklärt:** den Abstand zwischen Validierung und Test.
- **Kernaussage:** −45,1 % auf der Validierung, −29,5 % im Test. Relativ weniger, weil die Baseline im Test schon viel schlechter ist. Mögliche Gründe: Winterdaten nie gesehen, Sensor-Drift, Sommer-Mittelwerte bei langen Ausfällen, nichtlineare Restfehler.

## Teil 9 – Export und Learnings

### Entscheidungsregister

#### „Veränderung des MAE (Validierung) durch jeden Schritt gegenüber dem Stand davor (negativ = besser)“
- **Warum:** jede Entscheidung aus Teil 5 einzeln bewerten, auch die abgelehnten.
- **Was / Lesart:** Balken je Schritt, Bezug ist der Stand direkt davor (nicht die Baseline). Negativ = besser.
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
