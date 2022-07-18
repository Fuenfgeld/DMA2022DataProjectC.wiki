## Sternschema

Für Analysen ausgelegte Datenschemata werden häufig optimiert mehrere Datenzenten oder ein Data Warehouse, dass auf der OLAP-Verarbeitung basiert verwendet. Hierzu gibt verschiedene Datenmodelle um die Daten in einem Data Warehouse anzulegen. Das verbreiteste Datenmodell für diese Zwecke ist das sogenannte Stern-Schema (Star Schema). Diese hat durch den Verzicht auf eine Normalisierung  und den somit eingesparten Joins eine höhere Abfragegeschwindigkeit. Neben dem [hier](https://nbviewer.org/github/Fuenfgeld/DMA2022DataProjectC/blob/main/src/ETL.ipynb#Star-Schema) verwendeten Sternen-Schema gibt es auch die sogenannten Galaxy- und Snowflake-Schemen, die wiederum eine Erweiterung des Sternschema sind.


## Aufbau

![Schema](https://github.com/Fuenfgeld/DMA2022DataProjectC/blob/main/images/star_schema.png)

Als Faktentabelle wurde die Observations-Tabelle verwendet und mit zusätzlichen Fremdschlüssel der Datenquellen erweitert. Für unsere Forschungsfrage wurden diese auf folgende Daten begrenzt:

* patients
* conditions
* observations
