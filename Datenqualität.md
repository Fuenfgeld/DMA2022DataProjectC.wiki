## Einleitung

Datenqualität ist die Korrektheit der Erfassung und Inhalte von Daten. Eine niedrige Datenqualität meint dabei meist, dass Daten fehlen, sie inkorrekt oder inkonsistent sind. Diese ist vor allem wichtig um richtige Analysen und Entscheidungen abzuleiten und gibt einem einen Indikator, ob die Forschungsfrage mit den verwendeten Daten beantwortet werden kann. 

## Messung der Datenfehler

Zur Überprüfung der Qualität der Rohdaten für die vorgestellte Forschungsfrage werden folgende Merkmale betrachtet:

- Prozentuale Anzahl von Null-Werten im jedem Merkmal:

    Die Rohdaten werden auf die Anzahl an NULL-Values überprüft. Weisen mehr als **ein drittel der Daten** Lücken in der Kodierung auf, wird ein Fehler in der Verfassung angenommen und die Daten müssen manuell Überprüft werden.

- Prüfung auf Duplikate:

    Duplikate verfälschen die Ergebnisse des Analyseteil durch Steigerung der Grundgesamtheit mit gleichen Werten. Somit müssen die Daten auf Duplikate in den einzelnen Files überprüft werden, um gleiche Messungen zu finden und gegebenenfalls im ETL-Prozess zu entfernen.

- Prozentualer Anteil an Gewichts- und BMI-Werten im Datensatz: 

    Für unsere Forschungsfrage sind BMI-Werte relevant und müssen für den Patienten mindestes einmal kodiert sein. Um die Forschungsfrage mit den vorliegenden Daten zu beantworten, sollten auch hier mindestens **ein drittel der Daten** mit einen BMI kodiert sein.
    
## Ergebnisse

### Prozentualer Anteil an Null-Werten im jedem Merkmal

* Found 0.0% null-values.

⟹ Es konnten **keine** Null-Werte in den Rohdaten gefunden werden.

### Prüfung auf Duplikate

* Found 0 duplicate-values in *careplans*.
* Found 0 duplicate-values in *conditions*.
* Found 20608 duplicate-values in *observations*.
* Found 0 duplicate-values in *patients*.

⟹ Es wurde 20608 Duplikate in der *observation*-Datei gefunden. Dies liegt daran, dass Patienten mehrmals die gleiche Beobachtung kodiert bekommen haben und ist somit für unsere Forschungsfrage nicht relevant.

### Prozentualer Anteil an Gewichts- und BMI-Werten im Datensatz

* Total number of patients: 1326.
* Found 450 patients (33.9%) with 3539 BMI-values.

⟹ Es wurde bei 450 von 1326 Patienten 3539 BMI-Werte kodiert. Somit stehen genügend Daten (>33% der Gesamtmenge) für die Forschungsfrage zur Verfügung.
