## Inhaltsverzeichnis
1. [Übersicht](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenvorverarbeitung#anonymisierung)<br>
2. [Schritt Anonymisierung](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenvorverarbeitung#datenpr%C3%BCfung)<br>
3. [Schritt Vorfilterung](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenvorverarbeitung#vergr%C3%B6berung-der-daten)<br>
4. [Schritt Zwischenspeicherung](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenvorverarbeitung#vergr%C3%B6berung-der-daten)<br>
5. [Mappingtabellen Sternschema](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenvorverarbeitung#vergr%C3%B6berung-der-daten)<br>
5.1 [Mappingtabelle Dimensionstabelle *patientsDimension*](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenvorverarbeitung#1-prozentualer-anteil-von-null-werten-bei-jedem-merkmal)<br>
5.2 [Mappingtabelle Dimensionstabelle  *diseaseDimension*](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenvorverarbeitung#2-pr%C3%BCfung-auf-duplikate)<br>
5.3 [Mappingtabelle Faktentabelle *fact_table*](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenvorverarbeitung#3-prozentualer-anteil-an-gewichts--und-bmi-werten-im-datensatz)<br>

***

# Übersicht
Folgende Abbildung zeigt die einzelnen Transformationsschritte die der Datensatz während des ETL-Prozesses durchläuft:<br>
<br>
<img src="https://github.com/Fuenfgeld/DMA2022DataProjectC/blob/main/images/filtered_data.png" width="1300">

# Schritt Anonymisierung
* Die Tabelle _patients_ wird zur Tabelle _anonymized_patients_, bei der die für das Forschungsprojekt unrelevante Spalten (`SSN`, `DRIVERS`, `PASSPORT`, `PREFIX`, `FIRST`, `LAST`, `MAIDEN`, `BIRTHPLACE`, `ADDRESS`, `ZIP`, `LAT`, `LON`) gelöscht wurden.
* Die Tabelle _conditions_ wird zur Tabelle _anonymized_conditions_
* Die Tabelle _observations_ wird zur Tabelle _anonymized_observations_<br>

Mehr zur Anonymisierung ist unter ... zu finden.

# Schritt Vorfilterung
Um uns die weitere Verarbeitung der Daten zu erleichtern entfernen wir alle Tabellenspalten die wir in der Analyse nicht benötigen. Daraus ergeben sich die neuen gefilterten Tabellen.<br>
* Die Tabelle _anonymized_patients_ wird zur Tabelle _filtered_patients_ und enthält nur noch die Attribute `patient_id`, `birth_date` und `death_date`
* Die Tabelle _anonymized_conditions_ wird zur Tabelle _filtered_conditions_ und enthält nur noch die Attribute `patient_id`, `code`, `description`, `start_date` und `end_date`
* Die Tabelle _anonymized_observations_ wird zur Tabelle _filtered_observations_ und enthält nur noch die Attribute `patient_id`, `code`, `description`, `date`, `value`, `units` und `type` mit `code` = `('8302-2', '29463-7', '39156-5', '8462-4', '8480-6', '8867-4')` 

# Schritt Zwischenspeicherung
Für jedes {attribute} =
* **_BMI_**
* **_height_**
* **_weight_**
* **_diastolic blood pressure_**
* **_systolic blood pressure_**
* **_heart rate_**

dass wir für unsere Forschungsarbeit betrachten wollen wird folgende Tabelle patient_condition_{attribute} angelegt: 

 Spaltenname| Datentyp | Beschreibung | Name Quelltabelle | Spaltenname Quelltabelle | 
-- | -- | -- | -- | -- |
`condition_row_id` | INT64 | Row id  | `filtered_conditions` | `rowid` |
`patient_id` | STRING | Unique Identifier of the patient. | `filtered_conditions` | `patient_id` |
`disease_code` | STRING | Diagnosis code from SNOMED-CT. | `filtered_conditions` | `code` |
`{attribute}` | STRING | Values of the {attribute} | `filtered_observations` | `value` |
`date_diff` | STRING | Minimum duration between the diagnose und the last measurement of {attribute}. | `filtered_conditions`, `filtered_observations` | `MIN(ABS(filtered_conditions.start_date - filtered_observations.date))` |

# Mappingtabellen Sternschema

## Mappingtabelle Dimensionstabelle *patientsDimension*
Spaltenname | Datentyp | Beschreibung | Name Quelltabelle | Spaltenname Quelltabelle | Insert FROM |
-- | -- | -- | -- | -- | -- |
`ID` | STRING | Primary Key. Unique Identifier of the patient. | `patients` | `ID` | `filtered_patients` |
`AGE` | INT64 | Patients age in years. | `patients` | `(filtered_patients.deathdate OR today()) - filtered_patients.birthdate` |  |
***

## Mappingtabelle Dimensionstabelle  *diseaseDimension*
Spaltenname | Datentyp | Beschreibung | Name Quelltabelle | Spaltenname Quelltabelle | Insert FROM |
-- | -- | -- | -- | -- | -- |
`CODE` | STRING | Primary Key. Diagnosis code from SNOMED-CT. | `conditions` | `CODE` | `filtered_conditions.code` |
`DESCRIPTION` | STRING | Description of the condition. | `conditions` | `DESCRIPTION`  | `filtered_conditions.description` |

***
## Mappingtabelle Faktentabelle *fact_table*
Durch JOIN-Abfragen werden die Tabellen patient_condition_{attribute} in der Faktentabelle vereint:
Spaltenname | Datentyp | Beschreibung | Name Quelltabelle | Spaltenname Quelltabelle | Insert FROM | 
-- | -- | -- | -- | -- | -- |
`PATIENT_ID` | STRING | Foreign Key with reference to patientsDimension.ID | `patients` | `ID` | `patient_condition_bmi.patient_id` |
`DISEASE_CODE` | STRING | Foreign Key with reference to diseaseDimension.CODE | `conditions` | `CODE` | `patient_condition_bmi.disease_code` |
`BMI` | STRING | BMI value of the patient. | `observations` | `VALUE` | `patient_condition_bmi.bmi`
`HEIGHT`| STRING | Body height of the patient. | `observations` | `VALUE` | `patient_condition_height.height`
`WEIGHT`| STRING | Body weight of the patient. | `observations` | `VALUE` | `patient_condition_weight.weight`
`HEART_RATE`| STRING | Heart rate of the patient.| `observations` | `VALUE` |  `patient_condition_heart_rate.heart_rate`
`DIASTOLIC_BLOOD_PRESSURE`| STRING | Diastolic blood pressure of the patient. | `observations` | `VALUE` | `patient_condition_diastolic_blood_pressure. diastolic_blood_pressure`
`SYSTOLIC_BLOOD_PRESSURE`| STRING | Systolic blood pressure of the patient. | `observations` | `VALUE` | `patient_condition_systolic_blood_pressure. systolic_blood_pressure`