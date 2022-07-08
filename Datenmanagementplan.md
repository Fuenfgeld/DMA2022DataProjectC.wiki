## Inhaltsverzeichnis
1. [Administrative Daten](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan/_edit#1-administrative-daten)<br>
2. [Verantwortlichkeiten](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan/_edit#2-verantwortlichkeiten)<br>
3. [Datenmanagement](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan/_edit#3-datenmanagement)<br>
3.1 [Datenerhebung](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan/_edit#31-datenerhebungdaten-generieren-und-bearbeiten)<br>
3.2 [Datenspeicherung und Datenzugriff](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan/_edit#32-datenspeicherung-und-datenzugriff)<br>
3.3 [Datendokumentation und Metadaten erstellen](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan/_edit#33-datendokumentation-und-metadaten-erstellen)<br>
3.4 [Data Sharing](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan/_edit#34-data-sharing)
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
*Wer (z. B. Rolle, Position und Institution) wird für die Datenverwaltung verantwortlich sein (d. h. der Datenverwalter)?*<br>
*Welche Ressourcen (z. B. finanziell und zeitlich) werden für das Datenmanagement und die Sicherstellung, dass die Daten FAIR (Findable, Accessible, Interoperable, Re-usable) sind?*<br>
<br>

Name | Rolle | Kontakt|
|--------|--------|-------- |
| Niklas Büchner | Forscher, Datenmanager | --- | 
| Lukas Burger |Forscher, Datenmanager| lukas.burger@master-bids.de|
| Sofia Henninger |Forscher, Datenmanager| sofia.henninger@master-bids.de|
***

## 3. Datenmanagement

### 3.1 Datenerhebung(Daten generieren und bearbeiten)
**A. Beschreibung der Forschungsdaten** <br>
<br>
*Wie werden neue Daten erhoben oder erstellt und/oder wie werden vorhandene Daten wiederverwendet?*<br>
Es erfolgt eine Sekundäranalyse auf bereits existierenden Datenbeständen. Die Daten werden von einem einzigen Krankenhaus zur Verfügung gestellt. Das Krankenhaus sammelt Daten gruppiert nach Erkrankung in identisch aufgebauten Tabellen. Die Konsistenz der Datenbereitstellung je Krankheit erleichtert die Auswertung, über unterschiedliche Krankheiten hinweg, enorm.<br>
<br>
*Welche Daten (z.B. Art, Format und Umfang) werden gesammelt oder produziert?*<br>
Die numerischen Daten werden uns im *csv*-Format zur Verfügung gestellt. Dabei gibt es je nach Datei 400 - 250.000 Zeilen. In den Daten befinden sich keine Freitext-Angaben. Alles wurde mit kontrolliertem Vokabular beschrieben. Jede Beschreibung ist einem eindeutigen Code zugeordnet.
<br>
Die einzelnen *csv*-Dateien pro Krankheitsbild sind gemeinsam in einem Ordner abgelegt. Die Ordnerstruktur sieht folgendermaßen aus:

/data/
├── allergy<br>
│   ├── careplans.csv<br>
│   ├── conditions.csv<br>
│   ├── observations.csv<br>
│   └── patients.csv<br>
├── asthma<br>
│   ├── careplans.csv<br>
│   ├── conditions.csv<br>
│   ├── observations.csv<br>
│   └── patients.csv<br>
├── gallstones<br>
│   ├── careplans.csv<br>
│   ├── conditions.csv<br>
│   ├── observations.csv<br>
│   └── patients.csv<br>
├── hypertension<br>
│   ├── careplans.csv<br>
│   ├── conditions.csv<br>
│   ├── observations.csv<br>
│   └── patients.csv<br>
├── others<br>
│   ├── careplans.csv<br>
│   ├── conditions.csv<br>
│   ├── observations.csv<br>
│   └── patients.csv<br>


Der Aufbau der Daten wird unter dem Punkt [Datendokumentation und Metadaten](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datendokumentation-und-Metadaten) genauer beschrieben.
<br>

**B. Metadaten**<br>
<br>
*Welche Metadaten und Dokumentationen (zum Beispiel die Methodik der Datenerhebung und die Art der Organisation der Daten) werden die Daten begleiten?*<br><br>
*Geben Sie an, welche Metadaten bereitgestellt werden sollen, um anderen dabei helfen, die Daten zu identifizieren und zu finden. Geben Sie an, welche Metadatenstandards (zum Beispiel zum Beispiel DDI, TEI, EML, MARC, CMDI) verwendet werden. Verwenden Sie gemeinschaftliche Metadatenstandards, wenn
diese vorhanden sind.*<br>
<br>

**C. Verarbeitungsschritte der Rohdaten**<br>
<br>
Die Datenverarbeitung erfolgt unter der Verwendung eines Systems zur Versionskontrolle: Git. 
Die Rohdatenverarbeitung durchläuft folgende Verarbeitungsschritte:
* Laden der *.csv-Quelldaten in eine SQLite3 Datenbank
* Kontrolle der Konsistenz und Qualität der Rohdaten
   * Prüfung, ob es nur eindeutige Patienten-Ids und eindeutige Codes gibt
   * Prüfung, ob jedem Code nur eine eindeutige Beschreibung zugeordnet ist
   * Leere Felder ausgeben lassen
* Maßnahmen zur Qualitätssicherung
    * ggf. Bereinigung der Rohdaten
* Anonymisierung
* ... 
<br>

**D. Datenanalyse**<br>
<br>
Die statistische Analyse erfolgt unter der Verwendung von pandas. Pandas ist eine Programmbibliothek zur Verarbeitung und Analyse von Daten in der Programmiersprache Python. Insbesondere enthält sie Datenstrukturen und Operatoren für den Zugriff auf numerische Tabellen und Zeitreihen.<br>
<br>

### 3.2 Datenspeicherung und Datenzugriff<br>
Die Rohdaten werden in Google Drive gespeichert.<br>
<br>
*Wie werden die Daten und Metadaten **während des Forschungsprozesses** gespeichert und gesichert ?*<br>
(~~Es wird empfohlen, die Daten an mindestens zwei getrennten Orten zu speichern~~)<br>
Näheres zur Datensicherheit und dem Schutz von sensiblen Daten während der Forschungsarbeit ist der [Datenschutzfolgeabschätzung](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenschutzfolgeabsch%C3%A4tzung) zu entnehmen.<br>
<br>

**A. Datenorganisation inklusive Versionierung**<br>
Die Rohdaten sind zunächst als **.csv*-Dateien innerhalb von Google Drive in einem geteilten Ordner abgelegt - nur die Teilnehmer des Moduls "Datenarchivierung und Management in der Forschung" haben Zugriff. Die **.csv*-Dateien werden mit Hilfe von Google Colab in eine Datenbank eingelesen und können dort mittles SQL-Operationen transformiert werden. Zugriff hierauf haben die o.g. [Mitglieder](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan#2-verantwortlichkeiten) sowie der Dozent. Nach Durchführung der ETL-Strecke mit Python wird das erzeugte Data-Warehouse (DWH) in einem öffentlich zugänglichen Google Drive Ordner abgelegt.<br>
<br>
Die Ordnerstruktur ist hierarchisch klar organisiert. Dateien sind eindeutig identifizierbar und versioniert.<br>
Die Daten mit den Formaten *.csv* werden über *.ipynb*, *.py* und *.sql* transformiert und als *.db* aufbewahrt und verfügbar gemacht.

**B. Datenerhaltung (inkl. Speicherung und Backup)**<br>
Speicherung und Backup werden während der Projektlaufzeit durch den Studienleiter/Projektleiter ~~in Kooperation mit dem HLZ~~ sichergestellt.<br>
Das Backup erfolgt *1mal* wöchentlich.

**C. Zugriffssicherheit** <br>
*Welche Methoden oder Software-Tools werden für den Zugang zu den Daten und Nutzung der Daten gebraucht?*<br>
*Wie wird die Anwendung eines eindeutigen und dauerhaften Identifikators (z.B. ein Digital Object Identifier (DOI)) für jeden Datensatz sichergestellt werden?*<br>
*Wer hat während der Forschung Zugang zu den Daten?*
Während der Forschung haben ausschließlich die Projektmitarbeiter Zugriff zu den Daten. <br>
Da mit personenbezogenen Daten gearbeitet wird, müssen die in diesem Zusammenhang geltenden Rechtsvorschriften eingehalten werden. Genaueres zu diesem Thema wird in der [Datenschutzfolgeabschätzung] (https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenschutzfolgeabsch%C3%A4tzung) beschrieben.<br>

### 3.3 Datendokumentation und Metadaten erstellen<br>
Die Datendokumentation erfolgt in dem GitHub Repository [DMA2022DataProjectC](https://github.com/Fuenfgeld/DMA2022DataProjectC)
in folgendem [Abschnitt](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datendokumentation-und-Metadaten)

### 3.4 Data Sharing
**A. Publikation, Verfügbarmachung der Daten**<br>
Alle Daten werden verfügbar gemacht. Sensible Daten, wie die **.csv-Quelldaten* sind davon ausgenommen und stehen nur den Projektmitarbeitern über einen privaten Google Drive Ordner zur Verfügung.<br>
Die öffentlichen Daten sind als [Datenbankdatei](#) in einem öffentlichen Google Drive Ordner abgelegt.<br>

**B. Langzeitarchivierung**<br>
Wie in den Regeln zur guten wissenschaftlichen Praxis der DFG vorgesehen, werden die Forschungsdaten für mind. 10 Jahre archiviert. Die Langzeitarchivierung erfolgt über einen öffentlich zugänglichen Google Drive Ordner, sowie über das GitHub Repository [Fuenfgeld/DMA2022DataProjectC](#https://github.com/Fuenfgeld/DMA2022DataProjectC).