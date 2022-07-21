## Inhaltsverzeichnis
* [Kurzbeschreibung des Projekts](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenschutzfolgeabsch%C3%A4tzung#kurzbeschreibung-des-projekts)<br>
* [Prüfen der Notwendigkeit einer Datenschutzfolgeabschätzung](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenschutzfolgeabsch%C3%A4tzung#pr%C3%BCfen-der-notwendigkeit-einer-datenschutzfolgeabsch%C3%A4tzung-dsfa)<br>
* [Personenbezogene Daten](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenschutzfolgeabsch%C3%A4tzung#personenbezogene-daten)<br>
* [Mögliche Risiken](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenschutzfolgeabsch%C3%A4tzung#m%C3%B6gliche-risiken)<br>
* [Schutzmaßnahmen](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenschutzfolgeabsch%C3%A4tzung#schutzma%C3%9Fnahmen)<br>
* [Grad des Risikos laut Risikoanalyse](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenschutzfolgeabsch%C3%A4tzung#grad-des-risikos-laut-risikoanalyse)<br>
***


## Kurzbeschreibung des Projekts
Wir, als Krankenkasse, wollen untersuchen, inwiefern Übergewicht mit unterschiedlichen Erkrankungen korreliert. Um die Auswirkungen von Übergewicht in einem frühen Stadium erfassen zu können, soll überprüft werden, ob Übergewicht Auswirkungen auf den Blutdruck und auf die Herzfrequenz hat.
Sind deutliche Zusammenhänge zu erkennen, so sollen angepasste Sportprogramme, Selbsthilfegruppen und Ernährungscoachings angeboten werden.
<br>

***

## Prüfen der Notwendigkeit einer Datenschutzfolgeabschätzung (DSFA)<br>

Die Datenschutzgrundverordnung (DSGVO) selbst nennt in Artikel 35 Abs. 3 drei Arten von Verarbeitungsvorgängen, für die **in jedem
Fall** eine Datenschutz-Folgenabschätzung durchgeführt werden muss. Dies sind:<br>
<br>
a) _systematische und umfassende Bewertung persönlicher Aspekte natürlicher Personen, die
sich auf automatisierte Verarbeitung einschließlich Profiling gründet und die ihrerseits als
Grundlage für Entscheidungen dient, die Rechtswirkung gegenüber natürlichen Personen
entfalten oder diese in ähnlich erheblicher Weise beeinträchtigen;_<br>
<br>
--> nicht zutreffend<br>
<br>
b) _umfangreiche Verarbeitung besonderer Kategorien von personenbezogenen Daten gemäß
Artikel 9 Absatz 1 oder von personenbezogenen Daten über strafrechtliche Verurteilungen
und Straftaten gemäß Artikel 10 und_<br>
<br>
--> **zutreffend**, da Gesundheitsdaten verarbeitet werden<br>
<br>
c) _systematische umfangreiche Überwachung öffentlich zugänglicher Bereiche._<br>
<br>
--> nicht zutreffend<br>
***
## Personenbezogene Daten
**Welche personenbezogenen Daten werden erfasst?**<br>
<br>
Die Rohdaten enthalten umfangreiche personenbezogene Daten. Dazu zählen Name, Geschlecht, Geburtsdatum, Sterbedatum (falls vorhanden), Geburtsort, Adresse, Familienstand, Krankenversicherung, Gesundheitsdaten, ethnische Daten und Religionszugehörigkeit.
Die Beantwortung der Forschungsfrage erfordert die Speicherung und Verarbeitung eines Teils dieser Informationen. Die Datenextraktion und -analyse sowie Speicherung wird auf folgende personenbezogene Daten reduziert:<br>
* ID
* AGE (BIRTHDATE, DEATHDATE)

***

## Mögliche Risiken

### Datenverlust
Es kann durch unterschiedliche Einflüsse zu einem Datenverlust kommen. Darunter zählen unter anderem der Benutzer, Schadsoftware oder der Administrator. Das Risiko eines missbräuchlichen Gebrauchs personenbezogener Daten ist bei einem Datenverlustes sehr gering.
<br>

### Datenmissbrauch
Tendenziell besteht das Risiko, dass die Analyse-Ergebnissen zur Ableitung von Diagnose- oder Therapieempfehlungen für Patient*innen eingesetzt werden. Da die Daten allerdings anonymisiert vorliegen spielt eine Beeinträchtigung der Rechte und Freiheiten von Patienten eine untergeordnete Rolle. Es besteht keine Rückverfolgbarkeit und somit kein Risiko des Datenmissbrauchs. Die missbräuchliche Verwendung der Daten wird als sehr gering eingeschätzt.<br>
Alternativ könnte Schadsoftware die Daten unbrauchbar machen.
<br>

### Kontaminierung mittels Schadsoftware
Nach Abschluss der Studie erfolgt kein Update und keine weitere Überprüfung der hier dokumentierten Codes. Für eine korrekte Ausführung der Analyse sind bestimmte Softwarebibliotheken von Nöten. Zugrundeliegende Infrastrukturdienste wie GitHub oder Google Drive können vom Betreiber eingestellt werden. Für mögliche Kontamination mit Malware oder Schadsoftware kann keine Haftung übernommen werden. Die Ausführung der Codes erfolgt auf eigenes Risiko.
<br>


***

## Schutzmaßnahmen
**Vergröberung der Daten**<br>
<br>
Im ersten Schritt wird die Menge an Rohdaten auf den für die Studie notwendigen Anteil an Daten reduziert. Stammdatenattribute, die für die Analyse notwendig sind und an denen ein Patient identifiziert werden kann, werden vergröbert. Genaueres siehe unter [Datenvorverarbeitung](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenvorverarbeitung#vergr%C3%B6berung-der-daten). So wird die Schwere der Auswirkung, sollte es zu einem Datenverlust (1) oder Datenmissbrauch (2) kommen, minimiert. <br>
Code: [`Vorfilterung`](https://nbviewer.org/github/Fuenfgeld/DMA2022DataProjectC/blob/main/src/ETL.ipynb#Vorfilterung-der-Datens%C3%A4tze),
[`Vergröberung`](https://nbviewer.org/github/Fuenfgeld/DMA2022DataProjectC/blob/main/src/ETL.ipynb#Dimensionstabelle-patientDimension)<br>
<br>
**Anonymisierung der Daten**<br>
<br>
Die Verarbeitung personenbezogener Daten zu Analysezwecken erfordert zwingend eine Anonymisierung oder Pseudonymisierung: Die primäre Patienteninformation (ID) wird mit Hilfe von Hashfunktionen anonymisiert. Genaueres ist unter [Anonymisierung](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenvorverarbeitung#anonymisierung) zu finden. Im vorliegenden Anwendungsfall ist keine Rückübertragung der gewonnen Erkenntnisse auf die Patienten notwendig, weshalb auf eine Pseudonymisierung mit Zuordnungstabelle verzichtet werden kann.<br> Durch die Anonymisierung gelten die Daten nicht mehr als personenbezogene Daten und es ist keine Einholung einer Patienteneinwilligung zur Aufbewahrung und/oder Weitergabe der Daten notwendig. Aus diesem Grund wird auch auf eine ethische Prüfung durch eine Ethikkommission verzichtet. Das Risiko von Datenmissbrauch (2) wird durch diese Maßnahme eingedämmt.<br>
Code: [`Anonymisierung`](https://nbviewer.org/github/Fuenfgeld/DMA2022DataProjectC/blob/main/src/ETL.ipynb#Anonymisierung)<br>
<br>
**Zugriff**<br>
<br>
Die Quelldaten werden nur einem möglichst kleinen Personenkreis zugänglich gemacht, um die Wahrscheinlichkeit von Datenmissbrauch zu verringern. Die Quelldaten werden nur lokal in GitHub gespeichert und können nur von den Projektmitarbeitenden eingesehen und verwendet werden. Das Risiko von Datenmissbrauch (2) wird durch diese Maßnahme eingedämmt.<br>
<br>
**Speicherung**<br>
<br>
Um einen Datenverlust zu vermeiden werden die Roh- und Analysedaten an zwei unabhängigen Orten gespeichert. Das Risiko eines Datenverlusts (1) wird durch diese Maßnahme reduziert. Die zusätzliche Speicherung der Daten befindet sich in Google Drive und ist unter der Beachtung von *Zugriffrechten* nur innerhalb des Projektteams erreichbar. <br>
<br>
**Reproduzierbarkeit**<br>
<br>
Damit sichergestellt werden kann, dass die Datensätze nicht verändert wurden, kann eine Checksumme pro Tabellen berechnet werden. Dafür wird pro Zeile ein Hashwert gebildet, der dann über alle Zeilen aufsummiert wird. Das Risiko einer möglichen Kontaminierung der Quelldaten mittels Schadsoftware (3) wird durch diese Maßnahme eingedämmt.<br>
Code: [`Reproduzierbarkeit`](https://nbviewer.org/github/Fuenfgeld/DMA2022DataProjectC/blob/main/src/ETL.ipynb#Setup-der-Daten)<br>
***

## Grad des Risikos laut Risikoanalyse
Laut [Risikoanalyse](https://www.lda.bayern.de/de/thema_dsfa.html) werden die Restrisiken von Datenverlust (1), Datenmissbrauch (2) und mögliche Kontaminierung mittels Schadsoftware (3) als geringe Risiken eingestuft. Sowohl die Eintrittswahrscheinlichkeit, als auch die Schwere des möglichen Schadens ist gering. Dadurch ergeben sich laut DSGVO folgende Ausnahmen verschiedener Verpflichtungen, so dass diese Maßnahmen nicht durchgeführt werden müssen:
* Bei einer Datenschutzverletzung ohne Risiko (z. B. harmloser Fehlversand innerhalb einer Organisation) muss die Datenschutzaufsichtsbehörde nicht informiert werden.<br>
* Ein Verzeichnis der Verarbeitungstätigkeiten ist (unter Berücksichtigung anderer Faktoren wie z.B. unregelmäßige Verarbeitung) bei geringem Risiko nicht zu erstellen.<br>