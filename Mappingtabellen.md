## Mappingtabelle *patients_*
Spaltenname | Datentyp | Beschreibung | Name Quelltabelle | Spaltenname Quelltabelle
-- | -- | -- | -- | -- |
ID | STRING | Primary Key. Unique Identifier of the patient. | patients | ID |
RACE | STRING | Description of the patient's primary race. | patients  | RACE |
ETHNICITY | STRING | Description of the patient's primary ethnicity. | patients  | ETHNICITY |
GENDER | STRING | Gender. M is male, F is female. | patients  | GENDER |
AGE | INT64 | Patients age in years. | patients | Calculation: (DEATHDATE or TODAY) - BIRTHDATE |
***

## Mappingtabelle *observations_*
Spaltenname | Datentyp | Beschreibung | Name Quelltabelle | Spaltenname Quelltabelle
-- | -- | -- | -- | -- |
CODE | STRING | Primary Key. Observation or Lab code from LOINC. | observations | CODE |
DESCRIPTION | STRING | Description of the observation or lab. | observations | DESCRIPTION  |
UNITS | STRING | The units of measure for the value. | observations | UNITS  |
TYPE| STRING | The datatype of Value: text or numeric. | observations | TYPE |
***

## Mappingtabelle *conditions_*
Spaltenname | Datentyp | Beschreibung | Name Quelltabelle | Spaltenname Quelltabelle
-- | -- | -- | -- | -- |
CODE | STRING | Primary Key. Diagnosis code from SNOMED-CT. | conditions | CODE |
DESCRIPTION | STRING | Description of the condition. | conditions | DESCRIPTION  |
***

## Mappingtabelle *careplans_code*
Spaltenname | Datentyp | Beschreibung | Name Quelltabelle | Spaltenname Quelltabelle
-- | -- | -- | -- | -- |
CODE | STRING | Primary Key. Code from SNOMED-CT. | careplans| CODE |
DESCRIPTION | STRING | Description of the care plan. | careplans | DESCRIPTION  |
***

## Mappingtabelle *careplans_reasoncode*
Spaltenname | Datentyp | Beschreibung | Name Quelltabelle | Spaltenname Quelltabelle
-- | -- | -- | -- | -- |
REASONCODE | STRING | Primary Key. Diagnosis code from SNOMED-CT that this care plan addresses. | careplans | REASONCODE |
REASONDESCRIPTION | STRING | Description of the reason code. | careplans | REASONDESCRIPTION  |

***

## Mappingtabelle *date_table*
Spaltenname | Datentyp | Beschreibung | Name Quelltabelle | Spaltenname Quelltabelle
-- | -- | -- | -- | -- |
DATE | DATE (YYYY-MM-DD)| Primary Key. | - | - |
DAY| STRING | Weekday from Monday to Sunday. | - | - |
WEEK| INT16 | Weeknumber of the year from 0 to 53. | - | - |
QUARTER| INT16 | Quarter of the year from 1 to 4. | - | - |
YEAR| INT16 | Year (YYYY). | - | - |
YEAR_HALF| INT16 | Year half: 0 or 1. | - | - |

***

## Mappingtabelle *fact_table*
Spaltenname | Datentyp | Beschreibung | Name Quelltabelle | Spaltenname Quelltabelle
-- | -- | -- | -- | -- |
PATIENT_ID | STRING | Foreign Key with reference to patients_.ID | careplans| CODE |
OBSERVATION_CODE | STRING | Foreign Key with reference to observations_.CODE | observations | CODE |
CONDITIONS_CODE | STRING | Foreign Key with reference to conditions_.CODE | conditions | CODE |
CAREPLANS_CODE | STRING | Foreign Key with reference to careplans_code.CODE | careplans | CODE |
CAREPLANS_REASONCODE | STRING | Foreign Key with reference to careplans_reasoncode.REASONCODE | careplans | REASONCODE |
DATE | DATE (YYYY-MM-DD)| Foreign Key with reference to date_table.DATE| careplans, conditions, observations | START, START, DATE|
ENDDATE| DATE (YYYY-MM-DD)| Foreign Key with reference to date_table.DATE| careplans, conditions | STOP  |
VALUE | STRING | The recorded value of the observation. | observations | VALUE |