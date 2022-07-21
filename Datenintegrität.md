## Definiton

Der Begriff Datenintegrität bezieht sich auf die Korrektheit, Vollständigkeit und Konsistenz von Daten. Auch die Sicherheit von Daten mit Blick auf regulatorische Anforderungen, wie z. B. die Datenschutz, CCPA und DSGVO, und der Schutz der Daten fallen unter diesen Begriff [[1]](#1). Dabei unterscheidet man zwischen physikalischer und logischer Datenintegrität.

## Physikalische Datenintegrität

Die Daten werden auf GitHub und Google-Drive gehostet und werden in der Cloud gespeichert. Dabei werden die Daten auf unterschiedlichen Datenzentren redundant gespeichert und gleichzeitig die Änderungen versioniert. Somit können bei physischen Angriffen, wie zum Beispiel Naturkatastrophen, Stromausfällen oder Hackerangriffen die Daten immer noch bearbeitet werden.

## Logische Datenintegrität 

### Vollständigkeit
* Berechnung der relativen Häufigkeit von Null-Werte pro Merkmal. 

### Eindeutigkeit
* Überprüfung der Fremdschlüssel-Relationen in *observations* & *conditions* 

### Aktualität
* Für alle ursprünglichen Daten wird ein MD5-Hash erzeugt und im ETL-Prozess ausgewertet. Im Rahmen des Durchlauflogs dokumentieren wir hiermit, ob die in der Analyse genutzten Daten mit den erwarteten Daten übereinstimmen.

### Historisierung
* Speicherung von zusätzlicher Lade-Daten/Änderungs-Daten mit timestamp.

### Widerspruchsfreiheit
* Kontrolle jedes einzelne Datenelements auf seine Korrektheit d.h. wurden gültige Werte (siehe [hier](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenschema)) eingetragen, ggf. kann diese auch mit Lookup Tabellen z.B. für Kodierungssysteme erweitert werden. Es werden folgende Attribute der Faktentabelle geprüft und bei Fehler auf `NULL` gesetzt:

 Attribut| Prüfungarts | Untere Grenze | Obere Grenze |
-- | -- | -- | -- |
`weight` | Gültiger Wertebreich | 0.5  | 600 | 
`height` | Gültiger Wertebreich | 0.25 | 280 | 
`bmi` | Gültiger Wertebreich | 5 | 100 | 
`heart_rate` | Gültiger Wertebreich | 20 | 280 | 
`diastolic_blood_pressure` & `systolic_blood_pressure` | Vergleich Untereinander | `diastolic_blood_pressure` | `systolic_blood_pressure` |

## Logging-File

Während des ETL-Prozess werden die zwischen Schritte separat in ein Log-File gespeichert, sodass Änderungen und Probleme leicht nachvollzogen werden können.

* Pfad/Identifizer: Wo kommen die Roh-Daten her?
* Timestamp: Wann wurde der Prozess ausgeführt?
* Boolean/Text: Sind Unittests durchgelaufen inkl. Fehlerbeschreibung?
* Boolean/Text: Überprüfung der Korrektheit der Transformationen.
* Boolean: Erreichbarkeit der Datenbank.
* Boolean/Text: Prüfung, ob Daten gespeichert wurden und ETL-Prozess komplett abgelaufen ist.

# Quellen
<a id="1">[1]</a>  [Datenintegrität: Bedeutung, Arten & Risiken, talend](https://web.archive.org/web/20211005183655/https://www.talend.com/de/resources/was-ist-datenintegritaet/)