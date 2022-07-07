## Verwendete Daten [[1]](#1)

Die verwendeten Daten zur Beantwortung der Forschungsfragen liegen im [CSV-Format](https://www.w3.org/TR/tabular-data-primer/) vor. Es wurden vier unterschiedliche Krankheitsbilder betrachtet:

* Asthma
* Gallstones
* Hypertension
* Others

Je Krankheitsbild werden folgende Dateien zur Beantwortung der Fragestellung benötigen:

<html><body>
<!--StartFragment-->

Datei | Beschreibung
-- | --
careplans.csv | Patientenversorgungsplan, einschließlich Ziele.
conditions.csv | Zustand oder Diagnose des Patienten.
observations.csv | Patientenbeobachtungen einschließlich Vitalfunktionen und Laborberichten.
patients.csv | Demografische Patientendaten.

<!--EndFragment-->
</body>
</html>

<br>
Die Daten machen folgende Entwicklung durch:

![Schema](https://github.com/Fuenfgeld/DMA2022DataProjectC/blob/main/images/mapping_table.png)



## Datenaufbau

Der Aufbau der Tabellen wurde aus der [SYNTHEA<sup>TM</sup>: CSV-Export](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary)-Dokumentation übernommen. Dabei werden folgende medizinische Kodierungsstandards verwendet:
- [SNOMED-CT](https://www.snomed.org/)
- [LOINC](https://loinc.org/)

### Observations
| Column Name | Data Type | Required? | Description
| -- | -- | -- | --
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
| -- | -- | -- | --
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
| -- | -- | -- | --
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
| -- | -- | -- | --
| Start | Date (YYYY-MM-DD) | true | The date the condition was diagnosed.
| Stop | Date (YYYY-MM-DD) | false | The date the condition resolved, if applicable.
| Patient | UUID | true | Foreign key to the Patient.
| Encounter | UUID | true | Foreign key to the Encounter when the condition was diagnosed.
| Code | String | true | Diagnosis code from SNOMED-CT
| Description | String | true | Description of the condition.


## Datenqualität 

Zur Überprüfung der Qualität der Rohdaten für die forgestellte Forschungsfrage werden diese auf folgende Merkmale überprüft:

- Prozentuales Anzahl von Null-Werten im jedem Merkmal
- Prozentuales Anzahl von Gewichts und BMI Werten für Patieten

<a id="1">[1]</a>  [Daten Disclaimer](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Daten-Disclaimer)