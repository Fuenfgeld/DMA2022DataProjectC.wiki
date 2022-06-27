# Meetingnotizen 27.06.2022

## Aktueller Stand

- CI Pipeline läuft nicht durch, weil Pandas nicht installiert ist
- Weitere Daten wurden hinzugefügt
- `extract.py` wurde für die neuen Daten angepasst
- Sternschema hängt noch daran, dass wir die Daten nur einmalig importieren wollen. Sobald das läuft, sollte das Sternschema fertig sein.
- Wir schauen, wie viele Patienten wir mit BMI haben und sortieren alle anderen aus.
- Die neuen Daten scheinen laut Datenexploration gut auszusehen.
- Mögliche Analysen
  - Korrelations Analyse: Gewicht & Krankheit
  - PCA: Wenn wir noch weitere Features mit einbeziehen wollen
  - Lineare Regression
  - Entscheidungsbaum
- Great Expectations für uns eher ungeeignet. Begründung siehe #31

## Aufgaben
- Installieren von pandas, numpy & mathplot-lib + Videoskript + Annonymisierung -> Niklas
- Sternschema fertig + Diagramm + Datenschutzfolgeabschätzung -> Sofia
- Auswertungen -> Lukas

## Offene Fragen
- Passen die Auswertungen so?
