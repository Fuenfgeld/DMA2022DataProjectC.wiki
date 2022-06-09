## Inhaltsverzeichnis
1. [Administrative Daten](#[Fuenfgeld/DMA2022DataProjectC](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan/_edit#1-administrative-daten))<br>
2. [Verantwortlichkeiten](#https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan/_edit#2-verantwortlichkeiten)<br>
3. [Datenmanagement](#https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan/_edit#3-datenmanagement)<br>
3.1 [Datenerhebung](#https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan/_edit#31-datenerhebungdaten-generieren-und-bearbeiten)<br>
3.2 [Datenspeicherung und Datenzugriff](#https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan/_edit#32-datenspeicherung-und-datenzugriff)<br>
3.3 [Datendokumentation und Metadaten erstellen](#https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan/_edit#33-datendokumentation-und-metadaten-erstellen)<br>
3.4 [Data Sharing](#https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan/_edit#34-data-sharing)
***
## 1. Administrative Daten

| |Beschreibung|
|--------|--------|
|Projekt ID|---|
|Projektname|---|
|Projektbeschreibung mit Datensatzbeschreibung|---|
|Projektlaufzeit (Beginn/Ende)|02-06-2022 bis 07-07-2022|
|Forschungsförderer und –programm bzw. Eigenfinanzierung| Die Forschung erfolgt in Eigenfinanzierung.|
|Projektleiter| Die Leitung des Studienmoduls erfolgt durch Maximilian Fünfgeld.|
|Studienleiter| n.a.|
|Zuständige Ethikkommission| n.a.|
|Relevante Policies| n.a.|
|Datum der Erstellung/Änderung DMP, Version|<dd-mmm-yyyy, Version 1.0>|
***
## 2. Verantwortlichkeiten

Name | Rolle | Kontakt|
|--------|--------|-------- |
| Niklas Büchner | Forscher, Datenmanager |---| 
| Lukas Burger |Forscher, Datenmanager| ---|
| Sofia Henninger |Forscher, Datenmanager| sofia.henninger@master-bids.de|
***

## 3. Datenmanagement

### 3.1 Datenerhebung(Daten generieren und bearbeiten)

**A. Beschreibung der zu erhebenden Forschungsdaten** <br>
Es erfolgt eine Sekundäranalyse auf bereits existierenden Datenbeständen. Die Datengrundlage dieses Projekts bilden synthetische Patientendaten, welche mittels [Synthea<sup>TM</sup>](https://github.com/synthetichealth/synthea/wiki) erstellt wurden. Synthea<sup>TM</sup> generiert qualitativ hochwertige synthetische, realistische, aber nicht reale Patientendaten und zugehörige Gesundheitsakten, die alle Aspekte der Gesundheitsversorgung abdecken. <br>
<br>
Der Aufbau der Daten wird [hier]() beschrieben. <br>
<br>
Da es sich nicht um reale Patientendaten handelt muss keine vorherige Einwilligung zur Studienteilnahme erfolgen.

**B. Verarbeitungsschritte der Rohdaten und Datenanalyse**<br>
Die Rohdatenverarbeitung durchläuft folgende Verarbeitungsschritte:
* Laden der *.csv-Quelldaten inn eine SQLite3 Datenbank
* ...
* ... 
<br>
Transkription, Bereinigung, Anonymisierung<br>
Die statistische Analyse erfolgt mit …<br>
<br>
**C. Maßnahmen zur Qualitätssicherung**<br>
Die Qualität der Daten wird überprüft auf … mittels …<br>

### 3.2 Datenspeicherung und Datenzugriff<br>
**A. Datenorganisation inklusive Versionierung**<br>
Die Rohdaten sind zunächst als **.csv*-Dateien innerhalb von Google Drive in einem geteilten Ordner abgelegt - nur die Teilnehmer des Moduls "Datenarchivierung und Management in der Forschung" haben Zugriff. Die **.csv*-Dateien werden mit Hilfe von Google Colab in eine Datenbank eingelesen und können dort mittles SQL-Operationen transformiert werden. Zugriff hierauf haben die o.g. [Mitglieder](#https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan/_edit#2-verantwortlichkeiten) sowie der Dozent. Nach Durchführung der ETL-Strecke mit Python wird das erzeugte Data-Warehouse (DWH) in einem öffentlich zugänglichen Google Drive Ordner abgelegt.<br>
<br>
Die Ordnerstruktur ist hierarchisch klar organisiert. Dateien sind eindeutig identifizierbar und versioniert.<br>
Die Daten mit den Formaten *.csv* werden über *.ipynb*, *.py* und *.sql* transformiert und als *.db* aufbewahrt und verfügbar gemacht.

**B. Datenerhaltung (inkl. Speicherung und Backup)**<br>
..... <br<
Speicherung und Backup werden während der Projektlaufzeit durch den Studienleiter/Projektleiter in Kooperation mit dem HLZ sichergestellt.<br>
Das Backup erfolgt 1mal wöchentlich.

**C. Zugriffssicherheit** <br>
Die synthetischen Patientendaten von Synthea<sup>TM</sup> dürfen ohne Einschränkung für Sekundärzwecken in Wissenschaft, Forschung, Industrie und Regierung verwendet werden. Technische und organisatorische Schutzmaßnahmen der Daten sind aus diesem Grund nicht von Nöten.<br>

### 3.3 Datendokumentation und Metadaten erstellen<br>

Eine Dokumentation der Forschungsdaten und damit verbundenen Metadaten für die (Roh-) Datensätze, die Transformationen sowie der Ergebnisse wird angefertigt und in einem [GitHub Repository](#https://github.com/Fuenfgeld/DMA2022DataProjectC) zur Verfügung gestellt.<br>
<br>
Folgende Dateien werden erstellt unter Beschreibung der benutzten Datenelemente und Formate und Metadaten:<br>
* ... (Auflistung aller generierten relevanten (Roh-) Datensätze) <br>
* ... (Auflistung aller relevanten Methoden, Programme, log-files) <br>
* ... (Auflistung der Ergebnisdateien)<br>


### 3.4 Data Sharing
**A. Publikation, Verfügbarmachung der Daten**<br>
Alle Daten werden verfügbar gemacht. Sensible Daten, wie die **.csv-Quelldaten* sind davon ausgenommen und stehen nur den Projektmitarbeitern über einen privaten Google Drive Ordner zur Verfügung.<br>
Die öffentlichen Daten sind als [Datenbankdatei](#) in einem öffentlichen Google Drive Ordner abgelegt. Die Verfügbarmachung und Bereitstellung der Daten erfolgt über das Repositorium [Fuenfgeld/DMA2022DataProjectC](#https://github.com/Fuenfgeld/DMA2022DataProjectC).<br>


**B. Langzeitarchivierung**<br>
.... <br>
Wie in den Regeln zur guten wissenschaftlichen Praxis der DFG vorgesehen, werden die Forschungsdaten für mind. 10 Jahre archiviert. Die Langzeitarchivierung erfolgt über das HLU in der heiCloud der Universität Heidelberg. Zusätzlich werden die Projektergebnisse und alle relevanten Forschungsdaten für xx Jahre wo abgelegt.
Die zu erwartende Gesamtgröße beträgt maximal xx GB.
Zusätzlich werden alle Daten intern abgelegt unter ….
