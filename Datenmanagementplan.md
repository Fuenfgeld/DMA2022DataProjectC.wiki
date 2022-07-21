## Inhaltsverzeichnis
1. [Administrative Daten](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan/_edit#1-administrative-daten)<br>
2. [Verantwortlichkeiten](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan/_edit#2-verantwortlichkeiten)<br>
3. [Datenmanagement](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan/_edit#3-datenmanagement)<br>
3.1 [Datenerhebung](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan/_edit#31-datenerhebungdaten-generieren-und-bearbeiten)<br>
3.2 [Datenspeicherung und Datenzugriff](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan/_edit#32-datenspeicherung-und-datenzugriff)<br>
3.3 [Datendokumentation und Metadaten erstellen](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan/_edit#33-datendokumentation-und-metadaten-erstellen)<br>
3.4 [Data Sharing](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan/_edit#34-data-sharing)
***
# 1. Administrative Daten

| |Beschreibung|
|--------|--------|
|Projektname|DMA2022DataProjectC|
|Projektbeschreibung mit Datensatzbeschreibung| Zur Beantwortung der Forschungsfrage, ob Übergewicht mit unterschiedlichen Krankheiten korreliert, werden Patientendaten aus der elektronischen Patientenakte in Form von _csv_-Dateien analysiert.|
|Projektlaufzeit (Beginn/Ende)|02-06-2022 bis 21-07-2022|
|Forschungsförderer und –programm bzw. Eigenfinanzierung| Die Forschung erfolgt in Eigenfinanzierung.|
|Projektleiter| Die Leitung des Studienmoduls erfolgt durch Maximilian Fünfgeld.|
|Studienleiter| n.a.|
|Zuständige Ethikkommission| n.a.|
|Relevante Policies| n.a.|
|Datum der Erstellung/Änderung DMP, Version|<21-07-2022, Version 1.0>|
***
# 2. Verantwortlichkeiten

Name | Rolle | Kontakt|
|--------|--------|-------- |
| Niklas Büchner | Forscher, Datenmanager | niklas.buechner@master-bids.de | 
| Lukas Burger |Forscher, Datenmanager| lukas.burger@master-bids.de|
| Sofia Henninger |Forscher, Datenmanager| sofia.henninger@master-bids.de|
***

# 3. Datenmanagement

## 3.1 Datenerhebung (Daten generieren und bearbeiten)
**A. Beschreibung der Forschungsdaten** <br>
<br>
Es erfolgt eine Sekundäranalyse auf bereits existierenden Datenbeständen. Die Daten stammen aus der elektronischen Patientenakte. Wir erhalten die Daten gruppiert nach Erkrankung in identisch aufgebauten Tabellen. Die Konsistenz der Datenbereitstellung je Krankheit erleichtert die Auswertung, über unterschiedliche Krankheiten hinweg, enorm.<br>
<br>
Die numerischen [Daten](https://github.com/Fuenfgeld/DMA2022DataProjectC/tree/main/data) werden im *csv*-Format zur Verfügung gestellt. Dabei gibt es je nach Datei 400 - 250.000 Zeilen. In den Daten befinden sich keine Freitext-Angaben. Alles wurde mit kontrolliertem Vokabular beschrieben. Jede Beschreibung ist einem eindeutigen Code zugeordnet.
<br>
Die einzelnen *csv*-Dateien pro Krankheitsbild sind gemeinsam in einem Ordner abgelegt.<br>
Der Aufbau der Quelldaten wird unter dem Punkt [Beschreibung der Quelldaten](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datendokumentation-und-Metadaten#datenaufbau) genauer beschrieben.<br>
<br>

**B. Metadaten**<br>
<br>
Die Dokumentation der Metadaten zu jedem Attribut der Quelltabellen sind unter [Beschreibung der Quelldaten in der Spalte *Description*](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datendokumentation-und-Metadaten#datenaufbau) zu finden.<br>
Es wurden folgende Metadatenstandards verwendet: 
- [SNOMED-CT](https://www.snomed.org/)
- [LOINC](https://loinc.org/)<br>
<br>

**C. Verarbeitungsschritte der Rohdaten**<br>
<br>
Die Datenverarbeitung erfolgt unter der Verwendung eines Systems zur Versionskontrolle: Git. 
Die Rohdatenverarbeitung durchläuft folgende Verarbeitungsschritte:
* Laden der *.csv-Quelldaten in eine SQLite3 Datenbank
* Kontrolle der Konsistenz und [Qualität](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenvorverarbeitung#datenpr%C3%BCfung) der Rohdaten
* [Anonymisierung](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenvorverarbeitung#anonymisierung)
* [Filterung und Vergröberung](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenvorverarbeitung#vergr%C3%B6berung-der-daten)
* [Transformation](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Mappingtabellen): Überführung der Daten ins [Sternschema](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenschema)
* [Analyse](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Analyse)
<br>

**D. Datenanalyse**<br>
<br>
Die statistische Analyse erfolgt unter der Verwendung von pandas. Pandas ist eine Programmbibliothek zur Verarbeitung und Analyse von Daten in der Programmiersprache Python. Insbesondere enthält sie Datenstrukturen und Operatoren für den Zugriff auf numerische Tabellen und Zeitreihen.<br>
Ebenso wird die Bibliothek seaborn zu Analysezwecke herangezogen. Seaborn ist eine Python-Datenvisualisierungsbibliothek, die auf matplotlib basiert. Sie bietet eine High-Level-Schnittstelle zum Zeichnen attraktiver und informativer statistischer Grafiken.<br>
Alle verwendeten Bibliotheken und ihre zugehörigen Versionen sind unter [Systemumgebung](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Systemumgebung) dokumentiert.<br>
<br>

## 3.2 Datenspeicherung und Datenzugriff<br>
Die Rohdaten werden in Google Drive und in diesem GitHub Repository gespeichert.<br>
Näheres zur Datensicherheit und dem Schutz von sensiblen Daten während der Forschungsarbeit ist der [Datenschutzfolgeabschätzung](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenschutzfolgeabsch%C3%A4tzung) zu entnehmen.<br>
<br>

**A. Datenorganisation inklusive Versionierung**<br>
Die Rohdaten sind zunächst als *.csv*-Dateien innerhalb von Google Drive abgelegt - nur die o.g. [Mitglieder](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan#2-verantwortlichkeiten) dieses Projekts haben Zugriff. Die *.csv*-Dateien werden mit Hilfe von pandas in eine SQLite Datenbank eingelesen und können dort mittles SQL-Operationen transformiert werden. Zugriff hierauf haben die Projektmitglieder. Die ETL-Strecke wird für jeden öffentlich zugänglichen.<br>
<br>
Die Ordnerstruktur ist hierarchisch klar organisiert. Dateien sind eindeutig identifizierbar und versioniert. Mehr dazu ist unter [Übersicht GitHub Repository](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/%C3%9Cbersicht-GitHub-Repository) zu finden.<br>
Die Daten mit den Formaten *.csv* werden über *.ipynb* und *.py* transformiert und als *.sqlite* aufbewahrt und verfügbar gemacht.

**B. Datenerhaltung (inkl. Speicherung und Backup)**<br>
Speicherung und Backup werden während der Projektlaufzeit durch die Verwendung eines Systems zur Versionskontrolle (Git) sichergestellt.<br>
Das Sicherstellen der Reproduzierbarkeit wird hier dokumentiert: [Nachvollziehbarkeit und Reproduzierbarkeit](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Nachvollziehbarkeit-und-Reproduzierbarkeit#reproduzierbarkeit)<br>
Um sicherzustellen, dass der ETL-Prozess und die Analyse fehlerfrei läuft, wird das GitHub Repository um eine [CI](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Nachvollziehbarkeit-und-Reproduzierbarkeit/_edit#continuous-integration) ergänzt.
Zur besseren Nachvollziehbarkeit der einzelnen Transformationsschritte werden [Statusupdates](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Nachvollziehbarkeit-und-Reproduzierbarkeit/_edit#logging-konzept) in einer log-Datei gespeichert und diese bei jedem Commit mit der aktuellen Version des Codes als [Release](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Nachvollziehbarkeit-und-Reproduzierbarkeit/_edit#release-management) gespeichert. Auch einzelne [Test](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Nachvollziehbarkeit-und-Reproduzierbarkeit/_edit#tests)-Ergebnisse können so dokumentiert werden.

**C. Zugriffssicherheit** <br>
Während der Forschung haben ausschließlich die Projektmitarbeiter Zugriff zu den Daten. Anhand der für jede Tabelle gebildeten Hashsumme als Identifikator kann überprüft werden, ob es sich bei der vorliegende Tabelle um die Original-Quelltabelle handelt.<br>
Da mit personenbezogenen Daten gearbeitet wird, müssen die in diesem Zusammenhang geltenden Rechtsvorschriften eingehalten werden. Genaueres zu diesem Thema wird in der [Datenschutzfolgeabschätzung](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenschutzfolgeabsch%C3%A4tzung) beschrieben.<br>

## 3.3 Datendokumentation und Metadaten erstellen<br>
Die Datendokumentation erfolgt in diesem GitHub Repository unter [Datendokumentation](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datendokumentation-und-Metadaten).

## 3.4 Data Sharing
**A. Publikation, Verfügbarmachung der Daten**<br>
Alle Daten werden verfügbar gemacht. Sensible Daten, wie die *.csv-Quelldaten* sind davon ausgenommen und stehen nur den Projektmitarbeitern über einen privaten Google Drive Ordner zur Verfügung.<br>
Die öffentlichen Daten sind in diesem GitHub Repository abgelegt.<br>

**B. Langzeitarchivierung**<br>
Wie in den Regeln zur guten wissenschaftlichen Praxis der DFG vorgesehen, werden die Forschungsdaten für mind. 10 Jahre archiviert. Die Langzeitarchivierung erfolgt über dieses GitHub Repository [Fuenfgeld/DMA2022DataProjectC](#https://github.com/Fuenfgeld/DMA2022DataProjectC). Es erfolgt keiner weiteren Überprüfung der hier dokumentierten Codes, sodass keinerlei Haftung übernommen wird, sollte es zu einer [Kontaminierung mittels Schadsoftware](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenschutzfolgeabsch%C3%A4tzung#kontaminierung-mittels-schadsoftware) kommen.  