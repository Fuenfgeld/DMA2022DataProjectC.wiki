## Inhaltsverzeichnis
* [Anonymisierung](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenvorverarbeitung#anonymisierung)<br>
* [Datenprüfung](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenvorverarbeitung#datenpr%C3%BCfung)<br>
    * [Null-Werte](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenvorverarbeitung#1-prozentualer-anteil-von-null-werten-bei-jedem-merkmal)<br>
    * [Duplikate](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenvorverarbeitung#2-pr%C3%BCfung-auf-duplikate)<br>
    * [Anteil an Gewichts- und BMI-Werten](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenvorverarbeitung#3-prozentualer-anteil-an-gewichts--und-bmi-werten-im-datensatz)<br>
* [Vergröberung der Daten](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenvorverarbeitung#vergr%C3%B6berung-der-daten)<br>

***

# Anonymisierung

Zur Anonymisierung werden zwei Schritte genutzt. Dazu werden alle Merkmale, die zur Identifizierung genutzt werden könnten und nicht in der Studie benötigt werden, aus dem Datensatz entfernt. Zudem werden die noch verbliebenen Datensätze so verändert, dass man keine Rückschlüsse mehr auf die Patienten machen kann. Dies geschieht, indem die Patienten-IDs verändert werden.

Die veränderten Patienten-IDs werden wie folgt berechnet: Es wird eine zufällige Zeichenkette generiert, die zusammen mit der ursprünglichen Patienten-ID mit dem MD5 Algorithmus gehasht wird. Durch die Kombination der zufälligen Zeichenkette und der originalen ID bekommt der Patient in jedem Durchlauf eine andere einzigartige ID. Damit kann man auch nicht mehr von den ursprünglichen Daten auf die in der Analyse genutzten Daten schließen.

Zum Abschluss werden die originalen Daten aus der Analyse-Datenbank gelöscht, um sicher zu gehen, dass nur noch mit den anonymisierten Daten gearbeitet werden kann.


Code: [`Anonymisierung`](https://nbviewer.org/github/Fuenfgeld/DMA2022DataProjectC/blob/main/src/ETL.ipynb#Anonymisierung)
***

# Datenprüfung

Datenqualität ist ein Maß für die Korrektheit der Daten. Eine niedrige Datenqualität meint dabei meist, dass Daten fehlen, sie inkorrekt oder inkonsistent sind. Die Datenqualität ist vor allem wichtig um richtige Analysen und Entscheidungen abzuleiten und gibt einem einen Indikator, ob die individuelle Forschungsfrage mit den vorliegenden Daten beantwortet werden kann. 

Zur Überprüfung der Qualität der Rohdaten für die vorgestellte Forschungsfrage werden folgende Merkmale betrachtet:

## 1. Prozentualer Anteil von Null-Werten bei jedem Merkmal

Die Rohdaten werden auf die Anzahl an NULL-Values überprüft. Weisen mehr als **ein drittel der Daten** Lücken in der Kodierung auf, wird ein Fehler in der Verfassung angenommen und die Daten müssen manuell überprüft werden.<br>
Code: [`NULL-Values`](https://nbviewer.org/github/Fuenfgeld/DMA2022DataProjectC/blob/main/src/ETL.ipynb#NULL-Values)
### Ergebnis:
> _Found 0.0% null-values._<br> 

⟹ Es konnten **keine** Null-Werte in den Rohdaten gefunden werden.


## 2. Prüfung auf Duplikate

Duplikate verfälschen die Ergebnisse des Analyseteil durch Steigerung der Grundgesamtheit mit gleichen Werten. Somit müssen die Daten in den einzelnen Dateien auf Duplikate geprüft werden, um gleiche Messungen zu finden und gegebenenfalls im ETL-Prozess zu entfernen.<br>
Code: [`Duplikate`](https://nbviewer.org/github/Fuenfgeld/DMA2022DataProjectC/blob/main/src/ETL.ipynb#Pr%C3%BCfung-auf-Duplikate)
### Ergebnis:
> _Found 0 duplicate-values in *careplans*._<br>
> _Found 0 duplicate-values in *conditions*._<br>
> _Found 20608 duplicate-values in *observations*_.<br>
> _Found 0 duplicate-values in *patients*_.<br>

⟹ Es wurde 20608 Duplikate in der *observation*-Datei gefunden. Dies liegt daran, dass Patienten mehrmals die gleiche Beobachtung kodiert bekommen haben und ist somit für unsere Forschungsfrage nicht relevant.

## 3. Prozentualer Anteil an Gewichts- und BMI-Werten im Datensatz

Für unsere Forschungsfrage sind BMI-Werte relevant und müssen für den Patienten mindestes einmal kodiert sein. Um die Forschungsfrage mit den vorliegenden Daten beantworten zu können, sollten auch hier mindestens **ein drittel der Daten** mit einen BMI kodiert sein.<br>
Code: [`Anteil an Gewichts- und BMI-Werten`](https://nbviewer.org/github/Fuenfgeld/DMA2022DataProjectC/blob/main/src/ETL.ipynb#Prozentuales-Anzahl-von-Gewichts-und-BMI-Werten-f%C3%BCr-Patieten)
### Ergebnis:
> _Total number of patients: 1326._
> _Found 450 patients (33.9%) with 3539 BMI-values._

⟹ Es wurde bei 450 von 1326 Patienten 3539 BMI-Werte kodiert. Somit stehen genügend Daten (>33% der Gesamtmenge) für die Forschungsfrage zur Verfügung.

***


# Vergröberung der Daten 
Um Patienten nicht anhand ihrer sekundären Stammdatenattribute identifizieren zu können wird eine Datenvergröberung des Geburtsdatums vorgenommen. Es wird lediglich das Alter eines jeden Patienten und nicht sein genaues Geburts- und Sterbedatum (falls vorhanden) gespeichert. Das Alter errechnet sich aus der Differenz von Sterbe- und Geburtsdatum bzw. aus der Differenz des heutigen Tages und dem Geburtsdatum.<br>
Code: 
[`Vorfilterung`](https://nbviewer.org/github/Fuenfgeld/DMA2022DataProjectC/blob/main/src/ETL.ipynb#Vorfilterung-der-Datens%C3%A4tze),
[`Vergröberung`](https://nbviewer.org/github/Fuenfgeld/DMA2022DataProjectC/blob/main/src/ETL.ipynb#Dimensionstabelle-patientDimension)