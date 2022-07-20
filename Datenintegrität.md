## Definiton

Der Begriff Datenintegrität bezieht sich auf die Korrektheit, Vollständigkeit und Konsistenz von Daten. Auch die Sicherheit von Daten mit Blick auf regulatorische Anforderungen, wie z. B. die Datenschutz, CCPA und DSGVO, und der Schutz der Daten fallen unter diesen Begriff [[1]](#1). Dabei unterscheidet man zwischen physikalischer und logischer Datenintegrität.

## Physikalische Datenintegrität

Die Daten werden auf GitHub und Google-Drive gehostet und werden in der Cloud gespeichert. Dabei werden die Daten auf unterschiedlichen Datenzentren redundant gespeichert und gleichzeitig die Änderungen versioniert. Somit können bei physischen Angriffen, wie zum Beispiel Naturkatastrophen, Stromausfällen oder Hackerangriffen die Daten immer noch bearbeitet werden.

## Logische Datenintegrität 

### Vollständigkeit
* Berechnung der relativen Häufigkeit von Null-Werte pro Merkmal. 

### Eindeutigkeit
* Überprüfung der UID-Personen auf Eindeutigkeit.
* Überprüfung der Fremdschlüssel-Relationen in *observations* & *conditions* 

### Aktualität
* Für alle ursprünglichen Daten wird ein MD5-Hash erzeugt und im ETL-Prozess ausgewertet. Im Rahmen des Durchlauflogs dokumentieren wir hiermit, ob die in der Analyse genutzten Daten mit den erwarteten Daten übereinstimmen.

### Historisierung
* Speicherung von zusätzlicher Lade-Daten/Änderungs-Daten mit timestamp.

### Widerspruchsfreiheit
* Kontrolle jedes einzelne Datenelements auf seine Korrektheit d.h. wurden gültige Werte (siehe [hier](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenschema)) eingetragen, ggf. mit Lookup Tabellen z.B. für Kodierungssysteme. 


## ETL-Prozess

1. Einladen der Roh-Dateien im *csv*-Format.
2. Überprüfung der Eindeutigkeit der USER-ID in für Personen.
3. Überprüfung der Fremdschlüssel zu den Personen.
4. Kontrollieren der Datenelemente auf Korrektheit.
5. Pseudonymisierung der Personen-Daten.
6. Überführung der Daten ins [Sternschema](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenschema)
7. Erstellung einer Status-Tabelle:
    * Lade/Änderung: Werden die Daten geändert oder neu erstellt.
    * Date: Timestamp der Erstellung.
    * Hash_sum: Berechnung eines Hash-Wertes auf die Daten.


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