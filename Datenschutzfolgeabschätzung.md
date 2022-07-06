## Kurzbeschreibung des Projekts
Wir, als Krankenkasse, wollen untersuchen, inwiefern Übergewicht mit unterschiedlichen Erkrankungen korreliert, also, ob nachweislich festzustellen ist, dass Menschen mit Übergewicht häufiger an bestimmten Krankheiten erkranken. Um die Auswirkungen von Übergewicht in einem frühen Stadium erfassen zu können, soll überprüft werden, ob Übergewicht Auswirkungen auf den Blutdruck, auf die Herzfrequenz, auf den Glucose-Wert im Blut und/oder auf den Cholesterinspiegel hat.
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
<br>
* ID
* AGE (BIRTHDATE, DEATHDATE)
* RACE
* ETHNICITY
* GENDER
<br>

***

## Mögliche Risiken

### Datenverlust
Es kann durch unterschiedliche Einflüsse zu einem Datenverlust kommen. Darunter zählen unter anderem der Benutzer, Schadsoftware oder der Administrator. Das Risiko eines missbräuchlichen Gebrauchs personenbezogener Daten ist bei einem Datenverlustes sehr gering.
<br>

### Datenmissbrauch
Tendenziell besteht das Risiko, dass die Analyse-Ergebnissen zur Ableitung von Diagnose- oder Therapieempfehlungen für Patient*innen eingesetzt werden. Da die Daten allerdings anonymisiert vorliegen spielt eine Beeinträchtigung der Rechte und Freiheiten von Patienten eine untergeordnete Rolle. Es besteht keine Rückverfolgbarkeit und somit kein Risiko des Datenmissbrauchs. Die missbräuchliche Verwendung der Daten wird als sehr gering eingeschätzt.<br>
Alternativ könnte Schadsoftware die Daten unbrauchbar machen.
<br>

### Weitere Risiken
Nach Abschluss der Studie erfolgt kein Update und keine weitere Überprüfung der hier dokumentierten Codes. Für eine korrekte Ausführung der Analyse sind bestimmte Softwarebibliotheken von Nöten. Zugrundeliegende Infrastrukturdienste wie Google Drive, Google Colab oder GitHub können vom Betreiber eingestellt werden. Für mögliche Kontamination mit Malware oder Schadsoftware kann keine Haftung übernommen werden. Die Ausführung der Codes erfolgt auf eigenes Risiko.
<br>


***

## Schutzmaßnahmen
**Vergröberung der Daten**<br>
<br>
Im ersten Schritt wird die Menge an Rohdaten auf den für die Studie notwendigen Anteil an Daten reduziert. Stammdatenattribute, die für die Analyse notwendig sind und an denen ein Patient identifiziert werden kann, werden vergröbert. Es wird lediglich das Alter eines jeden Patienten und nicht sein genaues Geburts- und Sterbedatum (falls vorhanden) gespeichert.<br>
<br>
**Anonymisierung der Daten**<br>
<br>
Die Verarbeitung personenbezogener Daten zu Analysezwecken erfordert zwingend eine Anonymisierung oder Pseudonymisierung sowie eine Verschlüsselung der Zugriffswege: Die primäre Patienteninformation (ID) wird mit Hilfe von Hashfunktionen anonymisiert. Im vorliegenden Anwendungsfall ist keine Rückübertragung der gewonnen Erkenntnisse auf die Patienten notwendig, weshalb auf eine Pseudonymisierung mit Zuordnungstabelle verzichtet werden kann.<br> Durch die Anonymisierung gelten die Daten nicht mehr als personenbezogene Daten und es ist keine Einholung einer Patienteneinwilligung zur Aufbewahrung und/oder Weitergabe der Daten notwendig. AUs diesem Grund wird auch auf eine ethische Prüfung durch eine Ethikkommission verzichtet.<br>
<br>
**Zugriff**<br>
<br>
Die Quelldaten werden nur einem möglichst kleinen Personenkreis zugänglich gemacht, um die Wahrscheinlichkeit von Datenmissbrauch zu verringern. Die Quelldaten werden nur lokal in GitHub gespeichert und können nur von den Projektmitarbeitenden eingesehen und verwendet werden.<br>
<br>
**Speicherung**<br>
<br>
Um einen Datenverlust zu vermeiden werden die Roh- und Analysedaten an zwei unabhängigen Orten gespeichert.<br>
<br>
**Reproduzierbarkeit**<br>
<br>
Damit sichergestellt werden kann, dass die Datensätze nicht verändert wurden, kann eine Checksumme pro Tabellen berechnet werden. Dafür wird pro Zeile ein Hashwert gebildet, der dann über alle Zeilen aufsummiert wird (Checksumme).<br>


***

## Grad des Risikos laut Risikoanalyse
Laut [Risikoanalyse](https://www.lda.bayern.de/de/thema_dsfa.html) werden die Risiken (1) Datenverlust, (2) Datenmissbrauch und (3) mögliche Kontaminierung mittels Schadsoftware als geringe Risiken eingestuft. Sowohl die Eintrittswahrscheinlichkeit, als auch die Schwere des möglichen Schadens ist gering. Dadurch ergeben sich laut DSGVO folgende Ausnahmen verschiedener Verpflichtungen, so dass diese Maßnahmen nicht durchgeführt werden müssen:
* Bei einer Datenschutzverletzung ohne Risiko (z. B. harmloser Fehlversand innerhalb einer Organisation) muss die Datenschutzaufsichtsbehörde nicht informiert werden.<br>
* Ein Verzeichnis der Verarbeitungstätigkeiten ist (unter Berücksichtigung anderer Faktoren wie z. B. unregelmäßige Verarbeitung) bei geringem Risiko nicht zu erstellen.<br>