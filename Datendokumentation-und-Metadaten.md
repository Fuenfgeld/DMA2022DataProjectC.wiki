// TODO

Eine Dokumentation der Forschungsdaten und damit verbundenen Metadaten für die (Roh-) Datensätze, die Transformationen sowie der Ergebnisse wird angefertigt und in einem [GitHub Repository](#https://github.com/Fuenfgeld/DMA2022DataProjectC) zur Verfügung gestellt.<br>

- [ ]  Auflistung aller relevanten Methoden, Programme, log-files
- [ ]  Auflistung der Ergebnisdateien
- [ ]  Evtl. Erstellung une Beschreibung neuer Daten

## Einleitung

Die für dieses Projekt verwendete Daten bestehen aus synthetisch erstellen Patientendaten und ihrer zugehörige Gesundheitsakten. Die Daten wurde mit [Syntehic Patient Generation](https://github.com/synthetichealth/synthea) von [SYNTHEA<sup>TM</sup>](https://synthetichealth.github.io/synthea/) erzeugt, dass eine Vielzahl an unterschieldichen Features, wie zum Beispiel: Konfigurierbare Statistiken zu Krankheits-und Demographischen Daten, Export in [HL7 FHIR-Format](https://www.hl7.org/)(Datenaustausch-Standard zwischen Softwaresystem im Gesundheitswesen) und viele weitere, untersützt.


## Syntethic Patient Generation

[SYNTHEA<sup>TM</sup>](https://synthetichealth.github.io/synthea/) ist ein synthetischer Patientengenerator, der die Krankengeschichte synthetischer Patienten modelliert. Dabei liegt der Schwerpunkt darauf qualitativ hochwertige, synthetische, realistische, aber nicht echte Patientendaten und zugehörige Gesundheitsakten zu generieren, die alle Aspekte der Gesundheitsversorgung abdecken. Die resultierenden Daten sind dadurch frei von Kosten-, Datenschutz- und Sicherheitsbeschränkungen und können ohne Einschränkung für eine Vielzahl sekundärer Verwendungen in Wissenschaft, Forschung, Industrie und von der Regierung verwendet werden.

Die Erstellung von Daten mit [SYNTHEA<sup>TM</sup>](https://synthetichealth.github.io/synthea/) erweist sich als sehr schlicht und erfordert nur Java 1.8 (select JDK, not JRE install) und eine Konfigurationsdatei zur Angabe des Exportformats. Die Daten werden dann basierend auf sogenannten Modulen, die die einzelnen Statistiken und Kodierungschemata enthalten, erstellt. Die zur Verfügung stehenden Module können in der [Modul-Gallerie](https://github.com/synthetichealth/synthea/wiki/Module-Gallery) heruntergeladen werden.<br>
Zusätzlich bietet [SYNTHEA<sup>TM</sup>](https://synthetichealth.github.io/synthea/) auch einen Online-Modul-Builder, in dem man die Moduldateien als eine Art Zustandsdiagramm anzeigen, interagieren und bearbeiten kann.
Somit kann die Datenmenge leicht erweitert und durch eigene Module spezifiziert werden.


## Verwendete Daten

Die verwendeten Daten zur Beantwortung der Forschungsfragen liegen im [CSV-Format](https://www.w3.org/TR/tabular-data-primer/) vor und können [hier](https://github.com/Fuenfgeld/DatamanagementAndArchiving/tree/main/SynteticPatientData) heruntergeladen werden. Sie sind in acht unterschiedliche Krankheitsbilder aufgeteilt:

* Allergie
* Asthma
* Mammakarzinom
* Kolonkarzinom
* COVID-19
* Dermatitis
* Lungenkarzinom
* Metabolisches Syndrom

Zur Beschreibung des jeweiligen Krankheitsbildes exportiert [SYNTHEA<sup>TM</sup>](https://synthetichealth.github.io/synthea/) folgende Dateien ([SYNTHEA<sup>TM</sup>: CSV-Export](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary))

<html><body>
<!--StartFragment-->

Datei | Beschreibung
-- | --
careplans.csv | Patientenversorgungsplan, einschließlich Ziele.
conditions.csv | Zustand oder Diagnose des Patienten.
devices.csv | Am Patienten befestigte permanente und semi-permanente Geräte.
disease.csv | Erkrankungsspezifikationen.
encounters.csv | Fallbezogene Daten.
imaging_studies.csv | Metadaten zur Patientenbildgebung.
immunizations.csv |  Impfdaten des Patienten.
medications.csv | Medikationsdaten des Patienten.
observations.csv | Patientenbeobachtungen einschließlich Vitalfunktionen und Laborberichten.
organizations.csv | Anbieter von Organisationen einschließlich Krankenhäusern.
patients.csv | Demografische Patientendaten.
payer_transitions.csv | Übergangsdaten(d.h. Änderungen in der Krankenversicherung).
payers.csv |Organisationsdaten des Zahlers.
procedures.csv | Patientenverfahrensdaten einschließlich Operationen.
providers.csv | Personal, die Patienten versorgen.
supplies.csv | Verbrauchsmaterial für die Pflege.

<!--EndFragment-->
</body>
</html>

Für unsere Fragestellung sind jedoch nur folgende Daten von Interesse:
- Observations
- Careplans 
- Patients

## Datenaufbau

Der Aufbau der Tabellen wurde aus der [SYNTHEA<sup>TM</sup>: CSV-Export](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary)-Dokumentation übernommen. Dabei werden folgende medizinische Kodierungsstandards verwendet:
- [SNOMED-CT](https://www.snomed.org/)
- [LOINC](https://loinc.org/)

### Observations

  | Column Name | Data Type | Required? | Description
-- | -- | -- | -- | --
  | Date | iso8601 UTC Date (yyyy-MM-dd'T'HH:mm'Z') | true | The date and time the observation was performed.
  | Patient | UUID | true | Foreign key to the Patient.
  | Encounter | UUID | true | Foreign key to the Encounter where the observation was performed.
  | Code | String | true | Observation or Lab code from LOINC
  | Description | String | true | Description of the observation or lab.
  | Value | String | true | The recorded value of the observation.
  | Units | String | false | The units of measure for the value.
  | Type | String | true | The datatype of Value: text or numeric



### Careplans 

  | Column Name | Data Type | Required? | Description
-- | -- | -- | -- | --
  | Id | UUID | true | Primary Key. Unique Identifier of the care plan.
  | Start | Date (YYYY-MM-DD) | true | The date the care plan was initiated.
  | Stop | Date (YYYY-MM-DD) | false | The date the care plan ended, if applicable.
  | Patient | UUID | true | Foreign key to the Patient.
  | Encounter | UUID | true | Foreign key to the Encounter when the care plan was initiated.
  | Code | String | true | Code from SNOMED-CT
  | Description | String | true | Description of the care plan.
  | ReasonCode | String | true | Diagnosis code from SNOMED-CT that this care plan addresses.
  | ReasonDescription | String | true | Description of the reason code.


### Patients 

  | Column Name | Data Type | Required? | Description
-- | -- | -- | -- | --
  | Id | UUID | true | Primary Key. Unique Identifier of the patient.
  | BirthDate | Date (YYYY-MM-DD) | true | The date the patient was born.
  | DeathDate | Date (YYYY-MM-DD) | false | The date the patient died.
  | SSN | String | true | Patient Social Security identifier.
  | Drivers | String | false | Patient Drivers License identifier.
  | Passport | String | false | Patient Passport identifier.
  | Prefix | String | false | Name prefix, such as Mr., Mrs., Dr., etc.
  | First | String | true | First name of the patient.
  | Last | String | true | Last or surname of the patient.
  | Suffix | String | false | Name suffix, such as PhD, MD, JD, etc.
  | Maiden | String | false | Maiden name of the patient.
  | Marital | String | false | Marital Status. M is married, S is single. Currently no support for divorce (D) or widowing (W)
  | Race | String | true | Description of the patient's primary race.
  | Ethnicity | String | true | Description of the patient's primary ethnicity.
  | Gender | String | true | Gender. M is male, F is female.
  | BirthPlace | String | true | Name of the town where the patient was born.
  | Address | String | true | Patient's street address without commas or newlines.
  | City | String | true | Patient's address city.
  | State | String | true | Patient's address state.
  | County | String | false | Patient's address county.
  | Zip | String | false | Patient's zip code.
  | Lat | Numeric | false | Latitude of Patient's address.
  | Lon | Numeric | false | Longitude of Patient's address.
  | Healthcare_Expenses | Numeric | true | The total lifetime cost of healthcare to the patient (i.e. what the patient paid).
  | Healthcare_Coverage | Numeric | true | The total lifetime cost of healthcare services that were covered by Payers (i.e. what the insurance company paid).


## Conditions

  | Column Name | Data Type | Required? | Description
-- | -- | -- | -- | --
  | Start | Date (YYYY-MM-DD) | true | The date the condition was diagnosed.
  | Stop | Date (YYYY-MM-DD) | false | The date the condition resolved, if applicable.
  | Patient | UUID | true | Foreign key to the Patient.
  | Encounter | UUID | true | Foreign key to the Encounter when the condition was diagnosed.
  | Code | String | true | Diagnosis code from SNOMED-CT
  | Description | String | true | Description of the condition.


