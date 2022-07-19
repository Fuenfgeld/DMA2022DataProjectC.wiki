# Übersicht
Folgende Abbildung zeigt die einzelnen Transformationsschritte die der Datensatz während des ETL-Prozesses durchläuft:<br>
<br>
<img src="https://github.com/Fuenfgeld/DMA2022DataProjectC/blob/main/images/filtered_data.png" width="1300">

# Schritt Anonymisierung
Schon bei der Anonymisierung werden, die für das Forschungsprojekt unrelevante Spalten ('SSN', 'DRIVERS', 'PASSPORT', 'PREFIX', 'FIRST', 'LAST', 'MAIDEN', 'BIRTHPLACE',
    'ADDRESS', 'ZIP', 'LAT', 'LON') aus der Tabelle _patients_ gelöscht.
Genaueres zur Anonymisierung ist unter ... zu finden.

# Schritt Vorfilterung
Um uns die weitere Verarbeitung der Daten zu erleichtern entfernen wir alle Tabellenspalten die wir in der Analyse nicht benötigen. Daraus ergeben sich die neuen gefilterten Tabellen.<br>
* Die Tabelle _anonymized_patients_ wird zur Tabelle _filtered_patients_ und enthält nur noch die Attribute `patient_id`, `birth_date` und `death_date`
* Die Tabelle _anonymized_conditions_ wird zur Tabelle _filtered_conditions_ und enthält nur noch die Attribute `patient_id`, `code`, `description`, `start_date` und `end_date`
* Die Tabelle _anonymized_observations_ wird zur Tabelle _filtered_observations_ und enthält nur noch die Attribute `patient_id`, `code`, `description`, `date`, `value`, `units` und `type` mit `code` = `('8302-2', '29463-7', '39156-5', '8462-4', '8480-6', '8867-4')` 

# Mappingtabellen Sternschema
## Mappingtabelle *patientsDimension*
Spaltenname | Datentyp | Beschreibung | Name Quelltabelle | Spaltenname Quelltabelle
-- | -- | -- | -- | -- |
ID | STRING | Primary Key. Unique Identifier of the patient. | patients | ID |
AGE | INT64 | Patients age in years. | patients | Calculation: (DEATHDATE or TODAY) - BIRTHDATE |
***

## Mappingtabelle *diseaseDimension*
Spaltenname | Datentyp | Beschreibung | Name Quelltabelle | Spaltenname Quelltabelle
-- | -- | -- | -- | -- |
CODE | STRING | Primary Key. Diagnosis code from SNOMED-CT. | conditions | CODE |
DESCRIPTION | STRING | Description of the condition. | conditions | DESCRIPTION  |
***


## Mappingtabelle *fact_table*
Spaltenname | Datentyp | Beschreibung | Name Quelltabelle | Spaltenname Quelltabelle
-- | -- | -- | -- | -- |
PATIENT_ID | STRING | Foreign Key with reference to _patientsDimension_.ID | patients| ID |
DISEASE_CODE | STRING | Foreign Key with reference to _diseaseDimension_.CODE | conditions| CODE |
BMI | STRING | BMI value of the patient. | observations | VALUE |
HEIGHT| STRING | Body height of the patient. | observations | VALUE |
WEIGHT| STRING | Body weight of the patient. | observations | VALUE |
HEART_RATE| STRING | Heart rate of the patient.| observations | VALUE |
DIASTOLIC_BLOOD_PRESSURE| STRING | Diastolic blood pressure of the patient. | observations | VALUE |
SYSTOLIC_BLOOD_PRESSURE| STRING | Systolic blood pressure of the patient. | observations | VALUE |