## Forschungsfrage

Inwiefern korreliert Übergewicht mit unterschiedlichen Erkrankungen? Sind also Menschen mit Übergewicht häufiger an bestimmten Krankheiten erkranken?

## Explorative Analyse der Daten

TBD

## Benatwortung der Forschungsfrage

### Verteilung der Krankheiten

Zu beantwortung der Forschungsfrage haben wir uns ersteinmal einen Überblick über die Verteilung der Krankheiten in dem Datensatz mit Hilfe eines [Pie-Diagramms](https://matplotlib.org/stable/gallery/pie_and_polar_charts/pie_features.html) erstellt:

![disease_distribution](https://github.com/Fuenfgeld/DMA2022DataProjectC/blob/main/images/disease_distribution.png)

Dabei haben wir nur die Top 10 häufigsten vorkommenden Krankheitbilder betrachtet um eine Bessere übersicht über die Daten und der Auswertung beizubehalten. Aus dem Graph wird ersichtlich, dass fast 1/4 der codierten Krankheiten auf [Viral sinusitis](https://ada.com/de/conditions/bacterial-sinusitis/) zurückführen ist. Jedoch sind auch Krankheiten wie [Hypterension](https://www.who.int/news-room/fact-sheets/detail/hypertension) und [Prediabetes](https://en.wikipedia.org/wiki/Prediabetes) unter den Top 5 häuftigesten Krankheiten, welche schon in anderen Studien ein Zusammenhang mit Übergewicht gezeigt wurde [[1]](#1),[[2]](#2).

### Assoziation zwischen BMI-Werten und der Krankheiten

Um einen Zusammenhang zwischen den Übergewicht und den Krankheiten zu finden, mussten wir ersteimal Übergewicht definieren. Hierzu haben wir uns anhand der BMI-Wertes an folgenden [Kennzahlen](https://de.wikipedia.org/wiki/Body-Mass-Index) orrientiert und den Daten ihre zugehörige Klasse zugeordnet:

Klasse | BMI-Wert
-- | --
underweight| < 18
normal| >= 18 & < 25
overweight | >=25 & < 30
obese | >=30

Anschließend haben wir uns die Verteilung der BMI-Werte zu den Top 5 Krankheiten veranschaulicht. Dazu haben wir ersteinmal [Box-Plots](https://de.wikipedia.org/wiki/Box-Plot) und zusätzliche [Verteilungsfunktion](https://de.wikipedia.org/wiki/Verteilungsfunktion) erstellt. 

![bmi_disease_distribution](https://github.com/Fuenfgeld/DMA2022DataProjectC/blob/main/images/distribution.png)

Am Boxplot lässt sich nun gut erkennen, dass die meisten Patienten zu Zeitpunkt der jeweiligen Krankheit mindestens an Übergewicht ( BMI > 25) oder sogar bei [Hypterension](https://www.who.int/news-room/fact-sheets/detail/hypertension) & [Prediabetes](https://en.wikipedia.org/wiki/Prediabetes) Richtung der Kategorie *obese* gehen. In der Verteilungsfunktion lässt die relative Haufigkeit der Kranheiten gut veranschaulichen: Nimmt man zum Beispiel den BMI-Wert von ~ 28 sind bei den Krankheiten [Hypterension](https://www.who.int/news-room/fact-sheets/detail/hypertension) & [Prediabetes](https://en.wikipedia.org/wiki/Prediabetes) nur ca. 5% der Datenpunkte mit einen BMI-Wert <= 28, während es bei den anderen Krankheiten bei dem selben Wert schon ca. ~ 30 % beschrieben werden. 

Daraus lässt sich schließen, dass ein stärkes Übergewicht (größerer BMI-Wert) zur eine höhere Wahrscheinlichkeit für die Krankheiten [Hypterension](https://www.who.int/news-room/fact-sheets/detail/hypertension) & [Prediabetes](https://en.wikipedia.org/wiki/Prediabetes) führt.

### 

## Quellen
<a id="1">[1]</a> Landi F, Calvani R, Picca A, Tosato M, Martone AM, Ortolani E, Sisto A, D'Angelo E, Serafini E, Desideri G, Fuga MT, Marzetti E. Body Mass Index is Strongly Associated with Hypertension: Results from the Longevity Check-up 7+ Study. Nutrients. 2018 Dec 13;10(12):1976. doi: [10.3390/nu10121976](https://www.mdpi.com/2072-6643/10/12/1976).

<a id="2">[2]</a> Mainous AG 3rd, Tanner RJ, Jo A, Anton SD. Prevalence of Prediabetes and Abdominal Obesity Among Healthy-Weight Adults: 18-Year Trend. Ann Fam Med. 2016 Jul;14(4):304-10. doi: [10.1370/afm.1946.](https://www.annfammed.org/content/14/4/304)
