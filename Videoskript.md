## Projektbeschreibung

## Ausgangslage
"Das ist Paul.<br> 
Paul arbeitet bei der Krankenkasse „VSN“ (Vor- statt Nachsorge). <br>
Er ist schon lange dabei und merkt, dass immer mehr übergewichtige Menschen mit Krankheiten die Leistungen der Krankenkasse fordern. <br>
Paul will, dass seine Krankenkasse Sportprogramme und Ernährungscoachings anbietet, um präventiv Menschen mit Übergewicht zu helfen.<br>
Jetzt will er seinen Vorgesetzten davon überzeugen, dass Übergewicht mit einer Menge an unterschiedlichen Krankheiten im Zusammenhang steht."<br> 

---

## Probleme / Anforderungen des Projekts

"Paul stellt seinem Chef seinen Plan vor. Für seine Forschungsarbeit will Paul Daten aus der elektronischen Patientenakte verwenden.<br>
Pauls Chef legt großen Wert darauf, das Paul verantwortungsvoll mit den hochsensiblen Gesundheitsdaten umgeht. Er will, dass das Ganze als repräsentative Studie umgesetzt wird. Besonders wichtig ist ihm auch, dass er bei jedem Schritt nachvollziehen kann, was genau passiert. Jeder soll die Analysen durchführen können, auch wenn er oder sie sich nicht auskennt. <br>
Leider hat Paul keinerlei Erfahrungen wie genau er das anstellen soll – er kennt sich lediglich mit der Analyse aus.<br>
Wie kommt er nun also von A nach B?<br>
Paul holt sich einen Experten für Datenverarbeitung mit ins Boot.“ <br>

## Technische Lösung

_**Datenmanagementplan**_

"Ab jetzt kommt Lena mit ins Spiel. Lena arbeitete als Data Scientist und unterstützt Paul bei der Umsetzung seines Vorhabens. Sie erklärt Paul, dass er sich schon zu Beginn seiner Forschung Gedanken über sein Datenhandling machen muss."<br>

_Paul ist überfordert._<br>

_**Reproduzierbarkeit & Nachvollziehbarkeit**_<br>

"Sie erklärt, dass alles projektspezifische in einem Datenmanagementplan niedergeschrieben werden muss, der das ganze Forschungsprojekt zusammenhält. Paul muss z.B. beschreiben, wer die Studie durchführt, wie sie heißt und was sein Ziel ist, wo die Daten herkommen und wo er sie sicher aufbewahren will.<br>
 Ist die Dokumentation abgeschlossen kann es richtig losgehen. Dafür müssen die Daten in eine für die Auswertung geeignete Form transformiert werden. 'Dieser Prozess wird ETL-Prozess genannt (extract-transform-load)', sagt Lena, 'und diesen Prozess wollen wir möglichst nachvollziehbar gestalten.'"<br>

### _1. Logging Konzept_<br>


**_Automatisiertes Protokollieren von System- und Prozessmeldungen_**<br>

"Alles was während des ETL-Prozess passiert, soll protokolliert werden. <br>
Dafür wird ein Objekt angelegt, das einzelne Status-Berichte aufzeichnet. Neben dem Status des einzelnen Transformationsschritts wird die Dauer und eine spezifische Beschreibung gespeichert. <br>
Die Dauer (1) beschreibt, wieviel Zeit der jeweilige ETL-Schritt in Anspruch genommen hat. Zusätzlich können wir auch wichtige Metriken zum Datensatz speichern (2). Zum Beispiel wie viele einzelne Patienten im Datensatz enthalten sind.<br>
Darüber hinaus können wir Fehler in der Pipeline tracken (3). Falls eine Funktion einen Fehler wirft können wir diesen auch protokollieren. Zum Beispiel, die Prüfung, ob eine Verbindung mit der Datenbank hergestellt werden konnte."<br>

**_Aufzeichnung wird in einer Logdatei gespeichert._**<br>

"Alle Aufzeichnungen werden anschließend in einem abschließenden Status-Bericht gespeichert und können so nachverfolgt werden."<br>
<br>

**_Dient der Aufzeichnung und Nachvollziehbarkeit (von Fehlerzuständen)_**<br>

"So kannst jeder Nutzer im Falle eines Problems präzise Angaben machen, wo es hakt und ihm kann möglichst einfach - z.B. via remote Zugriff - geholfen werden, sagt Lena."<br>

### _2. CI_<br>
"Sie fährt fort: Für eine bessere Reproduzierbarkeit ergänzen wir unser Programm zur Versionsverwaltung z.B. Git durch eine CI (continous integration). Die Idee dahinter ist, dass bei jeder Änderung, die freigeschalten wird, eine Prüfung stattfindet, ob der implementierte ETL-Prozess noch fehlerfrei durchläuft. Das heißt, bei jeder Änderung bekommen wir also eine Rückmeldung, ob unser Prozess noch funktioniert oder nicht. So können wir sofort festzustellen, falls wir einen Fehler gemacht haben."

### _3. Release Management_<br>
"Wenn wir eine Änderung freigeben und die CI erfolgreich durchläuft, dann speichern wir den aktuellen Stand unseres Forschungsprojektes als aktuelle Version (als sog. Release) ab. Unser gesamtes Verzeichnis, indem alle notwendigen Dateien, z.B. Skripte, Bilder, Tabellen und Dokumentationen abgelegt sind, wird zwischengespeichert. Zusätzlich wird der Status-Bericht angehängt und gespeichert."<br>

"Für Paul ist das ganze sehr abstrakt, er fragt Lena, ob sie ihm das Konzept an einem Beispiel zeigen kann."<br>
<br>
_**Start screen recording:** ci.yml in GitHub Repository öffnen. Mit dem Maus-Zeiger die entsprechenden Abschnitte markieren._

"In diesem Skript wird die CI aufgesetzt. Nach der Definition der Systemumgebung werden die notwendige Python- und Java-Version festgelegt. Anschließend werden die erforderlichen Bibliotheken installieren. Im letzten Teil sind die Befehle zu sehen, mit denen das Jupyter Notebook ausgeführt werden kann.<br>
Im unteren Abschnitt der Datei wird das Release Management organisiert. Hier wird definiert, was nach erfolgreichem Durchlauf der Pipeline wo gespeichert werden soll."

_Zurück in das GitHub Repository. Aufzeigen, wo die Releases zu finden sind.<br>
Auf 'Release' klicken -> auf den letzten 'Release/artefacts.zip/artefacts-for-release/etl-log.json' klicken. Kurz erklären, was in der Datei zu finden ist._

"Das ist die Datei, in der die Status-Berichte gespeichert werden.<br>
Hier kann man zum Beispiel die Versionen der verwendeten Bibliotheken ablesen. ('pandas ist installed with version 1.4.3')<br>
Es wird z.B. vermerkt, ob eine erfolgreiche Verbindung mit der Datenbank hergestellt werden konnte ('Test ran successfully: Test connection to database'),<br> wieviel Duplikate im Datensatz gefunden wurden ('Found 0 duplicate-values in anonymized_patients')<br> oder wie lange es gedauert hat die Daten zu anonymisieren (' Anonymizing all data sets in 74101ms').
***
... 

### Sternschema (Kurze Zusammenfassung/Transform des ETL)

_Übersicht des ETL-Prozess eventuell im Monitor anzeigen und richtung Transfrom zoomen._

„Zum Schluss hilft Lena die Daten im den ETL-Prozess nach Pauls Analysekriterien umzuwandeln. Hierzu verwendet Lena das Sternschema, womit nur die relevanten Daten, die Paul für seine Analyse braucht in einer sogenannten Faktentabelle abgelegt werden. Zusätzlich dazu werden noch Dimensionstabllen mit beschreibene Attribute zu den "Fakten" erstellt. Somit kan sich Paul ganz seinen Analysen widmen und läuft nicht die Gefahr durch komplizierte Abfragen Fehler zu produzieren.“

---

## Ergebnis
<img src="https://github.com/Fuenfgeld/DMA2022DataProjectC/blob/main/images/distribution.svg" width="1080">

_Um das Ganze abzurunden eine Grafik zur Auswertung der Forschungsfrage zeigen._

"Paul ist mit seiner Arbeit sehr zufrieden, da er schon erste relationen zwischen bestimmten Krankheiten wie Preddiabetes oder Bluthochdruck mit dem BMI-Wert festellen kann. Das kann er guten Gewissens morgen seinem Vorgesetzten präsentieren!

Damit hat er nun einen langen Tag hinter sich und legt sich schlafen. Gute Nacht Paul."

***

## Ergänzungen
* _Wenn wir die einzelnen Auswertungsschritte in Funktionen packen, können wir auch die einzelnen Funktionen einfach testen._
* _Frage: Wird immer nur ein Release erzeugt, wenn die CI erfolgreich durchgelaufen ist??_
* _Frage: Sollen wir konkret auf die Umsetzung eingehen also auch Code zeigen??_

_Begründungen für Logging & Datenvalidierung in der Pipeline:_
- _Nachvollziehbarkeit_
- _Pipeline ist transparent, man kann genau sehen was funktioniert hat und was nicht._
- _Pipeline ist keine Blackbox._
- _Paul kann schon während der Forschungszeit seinem Chef transparent auf dem Laufenden halten und immer wieder seinen Forschungsstand präsentieren._
- _Da mit medizinischen Daten gearbeitet wird, muss sehr genau gearbeitet werden. Vllt mit Ethik-Kommision begründen._
- _Pipeline ist so gut, dass Paul sich auf seine Forschung konzentrieren kann und sich nicht mit der Technik auseinander setzen muss._