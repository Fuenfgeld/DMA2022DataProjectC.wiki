## Einleitung

Datenqualität ist die Korrektheit der Erfassung und Inhalte von Daten. Eine niedrige Datenqualität meint dabei meist, dass Daten fehlen, sie inkorrekt oder inkonsistent sind. Diese ist vorallem Wichtig um richtige Analyse und Entscheidungen abzuleiten und gibt einen Indikator, ob die Forschunugsfrage mit den verwendeten Daten beanwortet werden kann. 

## Messung der Datenfehler

Zur Überprüfung der Qualität der Rohdaten für die forgestellte Forschungsfrage werden folgende Merkmale überprüft:

- Prozentuales Anzahl von Null-Werten im jedem Merkmal:

    Die Rohdaten werden zuvor auf die Anzahl an NULL-Values überprüft. Weisen mehr als **ein drittel der Daten**   Lücken in der Codierung auf, wird ein Fehler in der Verfassung angenommen und die Daten müssen manuell Überprüft werden.

- Prüfung auf Duplikate:

    Duplikate verfälschen die  Ergebnisse des Anlyseteil durch Steigerung der Grundgesamheit mit gleichen Werten. Somit müssen die Daten auf Duplikate in den einzelnen Files überprüft werden, um gleiche Messungen zu finden und gegebenfalls im ETL-Process zu entfernen.

- Prozentuales Anzahl von Gewichts und BMI Werten für Patieten: 

    Für unsere Forschungsfrage sind BMI-Werte relevant und müssen für den Patienten mindestes einmal codiert worden sein. Um die Forschungsfrage mit den zur vorliegenden Daten zu beanworten, sollten auch hier mindestens **ein drittel der Daten** mit einen BMI Codiert worden sein.
    
## Ergebnisse

### Prozentuales Anzahl von Null-Werten im jedem Merkmal

* Found 0.0% null-values.

⟹ Es konnten **keine** Null-Werte in den Rohdaten fesgestellt werden.

### Prüfung auf Duplikate

* Found 0 duplicate-values in careplans.
* Found 0 duplicate-values in conditions.
* Found 20608 duplicate-values in observations.
* Found 0 duplicate-values in patients.

⟹ Es wurde 20608 Duplikate in der Observation-Datei gefunden. Dies liegt daran, dass Patiente mehrmals die gleiche Beobachtung codiert bekommen haben und ist für die weitere Forschungsfrage nicht relevant.

### Prozentuales Anzahl von Gewichts und BMI Werten für Patieten

* Total num of patients 1326.
* Found 450 patients (33.9%) with 3539 BMI-values.

⟹ Es wurde bei 450 von 1326 Patienten 3539 BMI-Werte codiert. Somit stehen genügend Daten (>33% der Gesamtmenge) für die Forschungsfrage zur Verfügung.
