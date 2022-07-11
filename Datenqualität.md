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
    
