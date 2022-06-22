## Sternschema

Für Analysen werden oft Daten aus mehreren Datenbanken benötigt, weswegen sie in einem Datenlager – oder auch Data Warehouse genannt – zusammengefasst und gespeichert werden. Ein Data Warehouse, welche auf der OLAP-Verarbeitung basiert, ist somit eine für Analysezwecke optimierte Datenbank.
Es gibt verschiedene Datenmodelle um die Daten in einem Data Warehouse anzulegen. Das verbreiteste Datenmodell für diese Zwecke ist das sogenannte Sternen-Schema (Star Schema). Neben dem Sternen-Schema gibt es auch die sogenannten Galaxy- und Snowflake-Schemen, die wiederum eine Erweiterung des Sternschema sind. 


## Aufbau

![Schema](https://github.com/Fuenfgeld/DMA2022DataProjectC/blob/main/images/Data_schema.png)

Als Faktentablle wurde die Patients-Tabelle verwendet und mit zusätzlichen Fremdschlüssel der Datenquellen erweitert. Für unsere Forschungsfrage wurden diese auf folgende Daten begerenzt:

* Observations
* Careplans
* Diseases