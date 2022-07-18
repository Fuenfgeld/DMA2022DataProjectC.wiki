## Forschungsfrage

Inwiefern korreliert Übergewicht mit unterschiedlichen Erkrankungen? Sind also Menschen mit Übergewicht häufiger an bestimmten Krankheiten erkrankt?

## Explorative Analyse der Daten

TBD

## Beantwortung der Forschungsfrage

### Verteilung der Krankheiten

Zu Beantwortung der Forschungsfrage haben wir uns erst einmal einen Überblick über die Verteilung der Krankheiten in dem Datensatz mit Hilfe eines [Kuchen-Diagramms](https://matplotlib.org/stable/gallery/pie_and_polar_charts/pie_features.html) verschafft:

![disease_distribution](https://github.com/Fuenfgeld/DMA2022DataProjectC/blob/main/images/disease_distribution.png)

Für eine bessere Übersicht haben wir die Top 10 am häufigsten im Datensatz vorkommenden Krankheiten betrachtet. Aus dem Diagramm wird ersichtlich, dass fast 1/4 der kodierten Krankheiten auf [viral sinusitis](https://ada.com/de/conditions/bacterial-sinusitis/) (eine Virusinfektion der Nebenhöhle) zurückführen ist. Jedoch sind auch Krankheiten wie [Hypertension](https://www.who.int/news-room/fact-sheets/detail/hypertension) (Bluthochdruck) und [Prediabetes](https://en.wikipedia.org/wiki/Prediabetes) (Vorstadium des Diabetes mellitus) unter den Top 5 häufigsten Krankheiten, bei denen schon in anderen Studien ein Zusammenhang mit Übergewicht festgestellt wurde [[1]](#1),[[2]](#2).

### Assoziation zwischen BMI-Werten und den Krankheiten

#### Definition Übergewicht
Um einen Zusammenhang zwischen Übergewicht und den Krankheiten zu finden, müssen wir zu Beginn den Begriff Übergewicht definieren. Hierzu haben wir uns anhand der BMI-Werte an folgenden [Kennzahlen](https://de.wikipedia.org/wiki/Body-Mass-Index) orientiert und den Daten ihre zugehörige Klasse zugeordnet:

|BMI-Wert | Klasse 
|-- | -- |
|< 18 | untergewichtig
|>= 18 & < 25 | normalgewichtig
|>=25 & < 30 | übergewichtig
|>=30 | adipös (fettleibig)

#### Korrelation
Anschließend haben wir uns die Verteilung der BMI-Werte zu den Top 10 Krankheiten veranschaulicht.<br>
Dazu haben wir [Box-Plots](https://de.wikipedia.org/wiki/Box-Plot) und [Verteilungsfunktionen](https://de.wikipedia.org/wiki/Verteilungsfunktion) erstellt. 

![bmi_disease_distribution](https://github.com/Fuenfgeld/DMA2022DataProjectC/blob/main/images/distribution.png)

Am Boxplot lässt sich nun gut erkennen, dass die meisten Patienten zum Zeitpunkt der Erkrankung mindestens an Übergewicht leiden ( BMI > 25) oder bei [Hypterension](https://www.who.int/news-room/fact-sheets/detail/hypertension) und [Prediabetes](https://en.wikipedia.org/wiki/Prediabetes) sogar Richtung Fettleibigkeit gehen. In der Verteilungsfunktion lässt sich die relative Häufigkeit der Anzahl Erkrankten pro BMI-Wert gut veranschaulichen: Nimmt man zum Beispiel den BMI-Wert von ~ 28 sind bei den Krankheiten [Hypterension](https://www.who.int/news-room/fact-sheets/detail/hypertension) & [Prediabetes](https://en.wikipedia.org/wiki/Prediabetes) nur ca. 5% der Datenpunkte mit einen BMI-Wert <= 28, während es bei den anderen Krankheiten bei dem selben Wert schon ca. ~ 30 % beschrieben werden. 

Daraus lässt sich schließen, dass Menschen mit Übergewicht (größerer BMI-Wert) häufiger an den Krankheiten [Hypterension](https://www.who.int/news-room/fact-sheets/detail/hypertension) und [Prediabetes](https://en.wikipedia.org/wiki/Prediabetes) erkranken.

### 

## Quellen
<a id="1">[1]</a> Landi F, Calvani R, Picca A, Tosato M, Martone AM, Ortolani E, Sisto A, D'Angelo E, Serafini E, Desideri G, Fuga MT, Marzetti E. Body Mass Index is Strongly Associated with Hypertension: Results from the Longevity Check-up 7+ Study. Nutrients. 2018 Dec 13;10(12):1976. doi: [10.3390/nu10121976](https://www.mdpi.com/2072-6643/10/12/1976).

<a id="2">[2]</a> Mainous AG 3rd, Tanner RJ, Jo A, Anton SD. Prevalence of Prediabetes and Abdominal Obesity Among Healthy-Weight Adults: 18-Year Trend. Ann Fam Med. 2016 Jul;14(4):304-10. doi: [10.1370/afm.1946.](https://www.annfammed.org/content/14/4/304)
