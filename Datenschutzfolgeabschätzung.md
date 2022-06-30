## Kurzbeschreibung des Projekts
Im Rahmen dieses Projekts werden synthetisch generierte Patientendaten verarbeitet. Die Erkrankungen und die Patienten sind frei erfunden. Es bedarf deshalb keiner Patienteneinwilligung.<br>
<br>
...<br>
<br>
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
Die Rohdaten enthalten umfangreiche personenbezogene Daten. Dazu zählen Name, Geschlecht, Geburtsdatum, Geburtsort, Adresse, Familienstand, Krankenversicherung, Gesundheitsdaten, ethnische Daten und Religionszugehörigkeit.
Die Beantwortung der Forschungsfrage erfordert die Speicherung und Verarbeitung eines Teils dieser Informationen. Die Datenextraktion und -analyse sowie Speicherung wird auf folgende personenbezogene Daten reduziert:<br>
<br>
* ID
* BIRTHYEAR
* RACE
* ETHNICITY
* GENDER
<br>

**Anonymisierung/ Pseudonymisierung/ Verschlüsselung der Daten**<br>
<br>
Die Verarbeitung personenbezogener Daten zu Analysezwecken erfordert zwingend eine Anonymisierung oder Pseudonymisierung sowie eine Verschlüsselung der Zugriffswege. <br>
Im ersten Schritt wird die Menge an Rohdaten auf den für die Studie notwendigen Anteil an Daten reduziert (s. o.). Stammdatenattribute, die für die Analyse notwendig sind und an denen ein(e) Patient*in identifiziert werden kann, werden vergröbert (z.B. Geburtsjahr statt genaues Geburtsdatum). Anschließend werden die primären Patienteninformation (Id) mit Hilfe von Hashfunktionen anonymisiert. Im vorliegenden Anwendungsfall ist keine Rückübertragung der gewonnen Erkenntnisse auf die Patienten notwendig, weshalb auf eine Pseudonymisierung mit Zuordnungstabelle verzichtet werden kann. Durch die Anonymisierung gelten die Daten nicht mehr als personenbezogene Daten und es ist keine Einholung einer Patienteneinwilligung zur Aufbewahrung und/oder Weitergabe der Daten notwendig. AUs diesem Grund wird auch auf eine ethische Prüfung durch eine Ethikkommission verzichtet.<br>
<br>
**Datenzugriff**<br>
<br>
Der Zugriff auf die Quelldaten ist aus urheberrechtlichen Gründen nur den [Projektmitgliedern](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenmanagementplan#2-verantwortlichkeiten) gestattet.<br>
Das Data-Warehouse, welches anonymisierte Daten enthält ist über Google Drive öffentlich zugänglich und darf ohne Einschränkung von Dritten weiterverwendet werden.<br>

***

## Risiken
**Mögliche Risiken**<br>
<br>
Tendenziell besteht das Risiko, dass die Analyse-Ergebnissen zur Ableitung von Diagnose- oder Therapieempfehlungen für Patient*innen eingesetzt werden. Da es sich allerdings um fiktive Daten handelt spielt eine Beeinträchtigung der Rechte und Freiheiten von Patienten keine Rolle. Die Ergebnisse entsprechen nicht tatsächlichen Messwerten oder Erkrankungen und dürfen nicht in Auswertungen von realen Populationsdaten einbezogen werden.<br>
<br>
**Datenverlust**<br>
<br>
Das Risiko eines Datenverlustes ist sehr gering. Sollten die exemplarischen Quelldaten verloren gehen, können jederzeit neue Daten generiert werden. Falls sich die Regeln für die Generierung dabei nicht ändern, sind ebenfalls vergleichbare Auswertungsergebnisse aus den Daten zu erwarten. Es besteht daher keine Notwendigkeit, im vorliegenden Fall eine aufwendige Absicherung gegen Datenverlust vorzunehmen. Bei Datenverlust der Quelldaten besteht lediglich das Risiko, dass die Auswertung nicht mehr durchgeführt werden kann oder dass sie falsche Ergebnisse liefert.<br>
<br>
**Datenmissbrauch**<br>
<br>
Durch die synthetische Natur der Quelldaten wird eine missbräuchliche Verwendung der Daten als sehr gering eingeschätzt. Auch mit Zusatzwissen besteht keine Rückverfolgbarkeit und somit kein Risiko des Datenmissbrauchs.<br>
<br>
**Weitere Risikos**<br>
<br>
Nach Abschluss der Studie erfolgt kein Update und keine weitere Überprüfung der hier dokumentierten Codes. Für eine korrekte Ausführung der Analyse sind bestimmte Softwarebibliotheken von Nöten. Zugrundeliegende Infrastrukturdienste wie Google Drive, Google Colab oder GitHub können vom Betreiber eingestellt werden. Für mögliche Kontamination mit Malware oder Schadsoftware kann keine Haftung übernommen werden. Die Ausführung der Codes erfolgt auf eigenes Risiko.<br>
<br>
**Grad des Risikos laut Risikoanalyse**<br>
<br>
Laut [Risikoanalyse](https://www.lda.bayern.de/de/thema_dsfa.html) werden die Risiken (1) Datenverlust, (2) Datenmissbrauch und (3) mögliche Kontaminierung mittels Schadsoftware als geringe Risiken eingestuft. Sowohl die Eintrittswahrscheinlichkeit, als auch die Schwere des möglichen Schadens ist gering. Dadurch ergeben sich laut DSGVO folgende Ausnahmen verschiedener Verpflichtungen, so dass diese Maßnahmen nicht durchgeführt werden müssen:
* Bei einer Datenschutzverletzung ohne Risiko (z. B. harmloser Fehlversand innerhalb einer Organisation) muss die Datenschutzaufsichtsbehörde nicht informiert werden.<br>
* Ein Verzeichnis der Verarbeitungstätigkeiten ist (unter Berücksichtigung anderer Faktoren wie z. B. unregelmäßige Verarbeitung) bei geringem Risiko nicht zu erstellen.<br>

**Schutzmaßnahmen**<br>
<br>
Die Quelldaten werden nur einem möglichst kleinen Personenkreis zugänglich gemacht. Sie werden nur lokal in Google Drive gespeichert und können nur von den Projektmitarbeitenden eingesehen und verwendet werden.