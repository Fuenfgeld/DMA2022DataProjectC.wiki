# Inhaltsverzeichnis
1. [Forschungsfrage](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan/_edit#1-administrative-daten)<br>
2. [Explorative Analyse der Daten](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan/_edit#2-verantwortlichkeiten)<br>
3. [Beantwortung der Forschungsfrage](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan/_edit#3-datenmanagement)<br>
3.1 [Verteilung der Krankheiten](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan/_edit#31-datenerhebungdaten-generieren-und-bearbeiten)<br>
3.2 [Assoziation zwischen BMI-Werten und den Krankheiten](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan/_edit#32-datenspeicherung-und-datenzugriff)<br>
3.3 [Korrelation BMI vs. Krankheiten](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan/_edit#33-datendokumentation-und-metadaten-erstellen)<br>
3.4 [Vorhersage mittels Entscheidungsbaum](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan/_edit#33-datendokumentation-und-metadaten-erstellen)<br>
4. [Future Work](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan/_edit#3-datenmanagement)<br>
5. [Quellen](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan/_edit#3-datenmanagement)<br>

***

# [Forschungsfrage](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki)

Inwiefern korreliert Übergewicht mit unterschiedlichen Erkrankungen? Sind also Menschen mit Übergewicht häufiger an bestimmten Krankheiten erkrankt?

***

# Explorative Analyse der Daten

##  BMI / Alters-Verteilung

Der Body-Mass-Index, kurz BMI, ist ein Index, um das Verhältnis von Körpergewicht zur Körpergröße zu berechnen. Bekannt ist er auch unter den Abkürzungen KMZ (Körpermassezahl), KMI (Körpermasseindex) und QKI (Quetelet-Kaup-Index). Der Body-Mass-Index ist ein guter Maßstab, um schnell festzustellen, ob eine Person ein gesundes Normalgewicht oder an Unter- bzw. Übergewicht leidet. Die folgende Grafik zeigt die Verteilung von BMI-Wert und dem Alter. Dabei erkennt man, dass fast alle Patienten ab einem Alter von 40 Jahre an Übergewicht leiden und in unseren Datensatz nur jüngere Patienten normalgewichtig sind.

<img src="https://github.com/Fuenfgeld/DMA2022DataProjectC/blob/main/images/ageXbmi_distribution.svg" width="480">

***

# Beantwortung der Forschungsfrage

## Verteilung der Krankheiten

Zu Beantwortung der Forschungsfrage haben wir uns erst einmal einen Überblick über die Verteilung der Krankheiten in dem Datensatz mit Hilfe eines [Kuchen-Diagramms](https://matplotlib.org/stable/gallery/pie_and_polar_charts/pie_features.html) verschafft.<br>
Code: [`Pie-chart`](https://nbviewer.org/github/Fuenfgeld/DMA2022DataProjectC/blob/main/src/analysis.ipynb#Krankheitsverteilung)

![disease_distribution](https://github.com/Fuenfgeld/DMA2022DataProjectC/blob/main/images/disease_distribution.svg)

_Abbildung 1: Verteilung der Top 10 Krankheiten des Gesamt-Datensatzes nach Personen mit BMI Kodierungen._

Für eine bessere Übersicht haben wir die Top 10 am häufigsten im Datensatz vorkommenden Krankheiten betrachtet. Aus dem Diagramm wird ersichtlich, dass fast 1/4 der kodierten Krankheiten auf [viral sinusitis](https://ada.com/de/conditions/bacterial-sinusitis/) (eine Virusinfektion der Nebenhöhle) zurückführen ist. Jedoch sind auch Krankheiten wie [Hypertension](https://www.who.int/news-room/fact-sheets/detail/hypertension) (Bluthochdruck) und [Prediabetes](https://en.wikipedia.org/wiki/Prediabetes) (Vorstadium des Diabetes mellitus) unter den Top 10 häufigsten Krankheiten, bei denen schon in anderen Studien ein Zusammenhang mit Übergewicht festgestellt wurde [[1]](#1),[[2]](#2).

## Assoziation zwischen BMI-Werten und den Krankheiten

#### Definition Übergewicht
Um einen Zusammenhang zwischen Übergewicht und den Krankheiten zu finden, müssen wir zu Beginn den Begriff Übergewicht definieren. Hierzu haben wir uns anhand der BMI-Werte an folgenden [Kennzahlen](https://de.wikipedia.org/wiki/Body-Mass-Index) orientiert und den Daten ihre zugehörige Klasse zugeordnet:

|BMI-Wert | Klasse 
|-- | -- |
|< 18 | untergewichtig
|>= 18 & < 25 | normalgewichtig
|>=25 & < 30 | übergewichtig
|>=30 | adipös (fettleibig)

## Korrelation BMI vs. Krankheiten
Anschließend haben wir uns die Verteilung der BMI-Werte zu den Top 10 Krankheiten veranschaulicht.<br>
Dazu haben wir [Boxplots](https://de.wikipedia.org/wiki/Box-Plot) und ihre zugehörigen [Verteilungsfunktionen](https://de.wikipedia.org/wiki/Verteilungsfunktion) erstellt.<br>
Code: [`Beantwortung der Forschungsfrage`](https://nbviewer.org/github/Fuenfgeld/DMA2022DataProjectC/blob/main/src/analysis.ipynb#Beantwortung-der-Forschungsfrage)

<img src="https://github.com/Fuenfgeld/DMA2022DataProjectC/blob/main/images/distribution.svg" width="1080">

_Abbildung 2: Verteilung der BMI Werte zu den einzelnen Erkrankungsdiagnosen._

Am Boxplot lässt sich nun gut erkennen, dass die meisten Patienten zum Zeitpunkt der Erkrankung mindestens an Übergewicht leiden ( BMI > 25) oder bei Hypertension, [Anemia](https://de.wikipedia.org/wiki/An%C3%A4mie), [Chronic sinusitis](https://www.icd10data.com/ICD10CM/Codes/J00-J99/J30-J39/J32-/J32.9), [Metabolic syndrome X](https://www.mayoclinic.org/diseases-conditions/metabolic-syndrome/symptoms-causes/syc-20351916) und Prediabetes sogar Richtung Fettleibigkeit gehen. In der Verteilungsfunktion lässt sich die relative Häufigkeit der Anzahl Erkrankten pro BMI gut veranschaulichen: Nimmt man zum Beispiel den BMI von ~ 28 sind bei den Krankheiten Hypertension und Prediabetes nur ca. 5% der Datenpunkte mit einen BMI <= 28, während es bei den anderen Krankheiten bei dem selben Wert schon ca. ~ 30 % beschrieben werden. 

Daraus lässt sich schließen (bestätigen), dass Menschen mit Übergewicht (höherer BMI) eine höhere Wahrscheinlichkeit haben an Krankheiten wie Hypertension und Prediabetes zu erkranken.

## Vorhersage mittels Entscheidungsbaum

Um nun Patienten besser beraten zu können wurde mit den folgenden Merkmalen ein Entscheidungsbaum für die oben genannten Erkrankungen erstellt:<br>
Code: [`Entscheidungsbaum`](https://nbviewer.org/github/Fuenfgeld/DMA2022DataProjectC/blob/main/src/analysis.ipynb#Prognosen-mittels-Entscheidungsbaum)<br>

| Merkmal|      Code      |
|----------|:-------------:|
| Body Height |  8302-2 |
| Body Weight |    29463-7   |
| Body Mass Index | 39156-5 |
| Diastolic Blood Pressure | 8462-4 |
| Systolic Blood Pressure | 8480-6 |
| Heart rate | 8867-4 |

<img src="https://github.com/Fuenfgeld/DMA2022DataProjectC/blob/main/images/decision_tree.svg" width="1080">

_Abbildung 3: Aufbau eines einfachen Entscheidungsbaums für die Top 10 Krankheiten durch den [Gini Index](https://medium.com/analytics-steps/understanding-the-gini-index-and-information-gain-in-decision-trees-ab4720518ba8)._

Dabei zeigt sich das der diastolische Blutdruck mit <= 93.5 die größten Teilmengen zu den Krankheiten begrenzt. Der BMI folgt auf der zweiten Ebene und zeigt dort eine Abgrenzung von <= 24.75, welches sich mit der Kategorie Übergewicht BMI >= 25 ergänzt.

***

# Future Work

Die hier vorgestellten Analysen sind nur ein erster Einblick in die Möglichkeiten, wie die Forschungsfrage beantwortet werden kann und wie zukünftige Vorhersagen gemacht werden können. Unsere Analysen beziehen sich nur auf die jeweiligen hier vorgestellten Krankheiten (TOP 10 der am häufigsten vorkommenden Krankheiten) und wenigen Beobachtungen. Um weitere Analysen zu Krankheitsvorhersage durchzuführen, sollte man mehr Features mit einbeziehen und eventuell eine PCA zur Feature-Reduktion durchführen. Außerdem könnte man noch einen Vergleichs(test)-Datensatz zur Überprüfung der Nachvollziehbarkeit verwenden z.B. mit [Ensemble Learning](https://data-science-blog.com/blog/2017/12/03/ensemble-learning/).
 

# Quellen
<a id="1">[1]</a> Landi F, Calvani R, Picca A, Tosato M, Martone AM, Ortolani E, Sisto A, D'Angelo E, Serafini E, Desideri G, Fuga MT, Marzetti E. Body Mass Index is Strongly Associated with Hypertension: Results from the Longevity Check-up 7+ Study. Nutrients. 2018 Dec 13;10(12):1976. doi: [10.3390/nu10121976](https://www.mdpi.com/2072-6643/10/12/1976).

<a id="2">[2]</a> Mainous AG 3rd, Tanner RJ, Jo A, Anton SD. Prevalence of Prediabetes and Abdominal Obesity Among Healthy-Weight Adults: 18-Year Trend. Ann Fam Med. 2016 Jul;14(4):304-10. doi: [10.1370/afm.1946.](https://www.annfammed.org/content/14/4/304)
