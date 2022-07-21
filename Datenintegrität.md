## Inhaltsverzeichnis
*  [Definition](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenintegrit%C3%A4t#definition)<br>
*  [Physikalische Datenintegrität](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenintegrit%C3%A4t#physikalische-datenintegrit%C3%A4t)<br>
*  [Logische Datenintegrität](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenintegrit%C3%A4t#logische-datenintegrit%C3%A4t)<br>
    *  [Vollständigkeit](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenintegrit%C3%A4t#vollst%C3%A4ndigkeit)<br>
    *  [Eindeutigkeit](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenintegrit%C3%A4t#eindeutigkeit)<br>
    *  [Aktualität](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenintegrit%C3%A4t#aktualit%C3%A4t)<br>
    *  [Historisierung](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenintegrit%C3%A4t#historisierung)<br>
    *  [Widerspruchsfreiheit](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenintegrit%C3%A4t#widerspruchsfreiheit)
***
# Definition

Der Begriff Datenintegrität bezieht sich auf die Korrektheit, Vollständigkeit und Konsistenz von Daten. Auch die Sicherheit von Daten mit Blick auf regulatorische Anforderungen, wie z. B. die Datenschutz, CCPA und DSGVO, und der Schutz der Daten fallen unter diesen Begriff [[1]](#1). Dabei unterscheidet man zwischen physikalischer und logischer Datenintegrität.

# Physikalische Datenintegrität

Die Daten werden auf GitHub und Google-Drive gehostet und werden in der Cloud gespeichert. Dabei werden die Daten auf unterschiedlichen Datenzentren redundant gespeichert und gleichzeitig die Änderungen versioniert. Somit können bei physischen Angriffen, wie zum Beispiel Naturkatastrophen, Stromausfällen oder Hackerangriffen die Daten immer noch bearbeitet werden.

# Logische Datenintegrität 

## Vollständigkeit
* Berechnung der relativen Häufigkeit von Null-Werte pro Merkmal.

Code: [`Vollständigkeit`](https://nbviewer.org/github/Fuenfgeld/DMA2022DataProjectC/blob/main/src/ETL.ipynb#Vollständigkeit)

## Eindeutigkeit
* Überprüfung der Fremdschlüssel-Relationen in *observations* & *conditions* 

Code: [`Eindeutigkeit`](https://nbviewer.org/github/Fuenfgeld/DMA2022DataProjectC/blob/main/src/ETL.ipynb#Eindeutigkeit)

## Aktualität
* Für alle ursprünglichen Daten wird ein MD5-Hash erzeugt und im ETL-Prozess ausgewertet. Im Rahmen des Durchlauflogs dokumentieren wir hiermit, ob die in der Analyse genutzten Daten mit den erwarteten Daten übereinstimmen.

## Historisierung
* Speicherung von zusätzlicher Lade-Daten/Änderungs-Daten mit timestamp.

Code: [`Aktualität & Historisierung`](https://nbviewer.org/github/Fuenfgeld/DMA2022DataProjectC/blob/main/src/ETL.ipynb#Aktualität) 

## Widerspruchsfreiheit
* Kontrolle jedes einzelnen Datenelements auf seine Korrektheit, d.h. wurden gültige Werte (siehe [Datenschema](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenschema)) eingetragen, ggf. kann diese auch mit Lookup Tabellen z.B. für Kodierungssysteme erweitert werden. Es werden folgende Attribute der Faktentabelle geprüft und bei Fehler auf `NULL` gesetzt:

 Attribut| Prüfungart | Untere Grenze | Obere Grenze |
-- | -- | -- | -- |
`weight` | Gültiger Wertebereich | 0.5  | 600 | 
`height` | Gültiger Wertebereich | 0.25 | 280 | 
`bmi` | Gültiger Wertebereich | 5 | 100 | 
`heart_rate` | Gültiger Wertebereich | 20 | 280 | 
`diastolic_blood_pressure` & `systolic_blood_pressure` | Vergleich untereinander | `diastolic_blood_pressure` | `systolic_blood_pressure` |

Code: [`Widerspruchsfreiheit`](https://nbviewer.org/github/Fuenfgeld/DMA2022DataProjectC/blob/main/src/ETL.ipynb#Widerspruchsfreiheit)
***

# Quellen
<a id="1">[1]</a>  [Datenintegrität: Bedeutung, Arten & Risiken, talend](https://web.archive.org/web/20211005183655/https://www.talend.com/de/resources/was-ist-datenintegritaet/)