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
Pauls Chef legt großen Wert darauf, das Paul verantwortungsvoll mit den hochsensiblen Gesundheitsdaten umgeht. Er will, dass das Ganze als repräsentative Studie umgesetzt wird. Besonders wichtig ist ihm auch, dass er bei jedem Schritt nachvollziehen kann, was genau passiert. Auch den Projektverlauf muss Paul transparent machen. Zudem soll jeder die Analysen durchführen können, auch sich im Detail mit der Technik auseinander setzen zu müssen. <br>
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
"Nachdem Paul die Idee des ETL-Prozesses verstanden hat fragt er Lena: 'Mein Chef fordert von mir, dass ich die einzelnen Schritte im diesem Prozess transparent mache. Wie kann ich dies umsetzen?"

"'Alles was während des ETL-Prozess passiert, soll protokolliert werden. ' antwortet Lena.<br>
Dafür wird ein Berichteerstatter im Prozess angelegt, um einzelne Status-Berichte aufzeichnet. So kann klar auf gezeichnet werden welcher Schritt gelaufen ist und in welchem Status der Prozess danach angekommen ist. Neben dem Status des einzelnen Transformationsschritts wird die Dauer und eine spezifische Beschreibung gespeichert. <br>
Die Dauer (1) beschreibt, wieviel Zeit der jeweilige ETL-Schritt in Anspruch genommen hat. Zusätzlich können wir auch wichtige Metriken zum Datensatz speichern (2). Zum Beispiel wie viele einzelne Patienten im Datensatz enthalten sind.<br>
Darüber hinaus können wir Fehler in der Pipeline tracken (3). Während des Prozess werden auch immer wieder Stichproben gemacht, ob alle Funktionen korrekt agieren und ob die Daten den Erwartungen entsprechen. Falls eine Funktion einen Fehler wirft, wird dieser protokollieren. "<br>

**_Aufzeichnung wird in einer Logdatei gespeichert._**<br>

"Alle Aufzeichnungen werden anschließend in einem abschließenden Status-Bericht gespeichert und können so nachverfolgt werden. Mit diesen kannst du dann deinem Vorgesetzten zeigen, was in dem Prozess abläuft."<br>
<br>

**_Dient der Aufzeichnung und Nachvollziehbarkeit (von Fehlerzuständen)_**<br>

"So kann jeder Nutzer im Falle eines Problems präzise Angaben machen, wo es hakt und man kann ihm möglichst einfach helfen, sagt Lena."<br>

### _2. CI_<br>
"Sie fährt fort: Für eine bessere Reproduzierbarkeit über den Verlauf des Projektes hinweg ergänzen wir unsere Versionsverwaltung z.B. Git durch eine CI (continous integration). Die Idee dahinter ist, dass bei jeder Änderung an unseren Analysen und dem ETL-Prozess, eine Prüfung auf Fehler stattfindet. Damit können wir sicherstellen, dass der ETL-Prozess zu jederzeit korrekt funktioniert uns sich keine Fehler einschleichen. Wie bekommen also bei jeder Änderung eine Rückmeldung, ob unser Prozess noch funktioniert oder nicht."

"Der zusätzliche Vorteil der CI ist, dass dies eine automatisierte Prüfung darstellt, die gleichzeitig auch die Auswertung erstellt. Damit kann jeder Nutzer seine Anpassungen an der Analyse oder dem ETL-Prozess im Versionsverwaltungssystem hinterlegen und der Prozess wird automatisiert ausgeführt. Dadurch triffst du auch die zweite Anforderung deines Vorgesetztens.

### _3. Release Management_<br>

"Paul ist beeindruckt. 'Wie kann ich den Verlauf des Projektes meinem Chef zugänglich machen? Das war seine letztes Anliegen.' fragt Paul.

"Wenn wir eine Änderung freigeben und die CI erfolgreich durchläuft, dann speichern wir den aktuellen Stand unseres Forschungsprojektes als aktuelle Version (als sog. Release) ab, sagt Lena. Unser gesamtes Verzeichnis, indem alle notwendigen Dateien, z.B. Skripte, Bilder, Tabellen und Dokumentationen abgelegt sind, werden zwischengespeichert. Zusätzlich dazu wird der Status-Bericht angehängt und archiviert. Damit kann dein Vorgesetzter sich über den zeitlichen Ablauf des Projektes informieren und hat Zugriff auf die gesamte Projekthistorie."<br>

"Für Paul ist das ganze sehr abstrakt, er fragt Lena, ob sie ihm das Konzept der Releases an einem Beispiel zeigen kann."<br>
<br>
_**Start screen recording:** ci.yml in GitHub Repository öffnen. Mit dem Maus-Zeiger die entsprechenden Abschnitte markieren._

"In diesem Skript wird die CI aufgesetzt. Nach der Definition der Systemumgebung werden die notwendige Python- und Java-Version festgelegt. Anschließend werden die erforderlichen Bibliotheken installieren. Im letzten Teil sind die Befehle zu sehen, mit denen das Jupyter Notebook ausgeführt werden kann.<br>
Im unteren Abschnitt der Datei wird das Release Management organisiert. Hier wird definiert, was nach erfolgreichem Durchlauf der Pipeline wo gespeichert werden soll."

_Zurück in das GitHub Repository. Aufzeigen, wo die Releases zu finden sind.<br>
Auf 'Release' klicken -> auf den letzten 'Release/artefacts.zip/artefacts-for-release/etl-log.json' klicken. Kurz erklären, was in der Datei zu finden ist._

"In der Projektübersicht kannst du nun deine Releases an der rechten Seite sehen.<br>
Dieses Zip-Archiv ist die Datei, in der die Status-Berichte gespeichert werden.<br>
Schauen wir uns beispielsweise den Bericht des ETL-Prozesses an. Hier kann man die Versionen der verwendeten Bibliotheken ablesen. ('pandas ist installed with version 1.4.3')<br>
Es wird außerdem vermerkt, ob eine erfolgreiche Verbindung mit der Datenbank hergestellt werden konnte ('Test ran successfully: Test connection to database'),<br> wieviel Duplikate im Datensatz gefunden wurden ('Found 0 duplicate-values in anonymized_patients')<br> oder wie lange es gedauert hat die Daten zu anonymisieren (' Anonymizing all data sets in 74101ms').
***
... 

### Sternschema (Kurz Transform/Load des ETL)

_Übersicht des ETL-Prozess eventuell im Monitor anzeigen und richtung Transfrom zoomen._

„Zum Schluss hilft Lena die Daten im den ETL-Prozess nach Pauls Analysekriterien umzuwandeln. Hierzu verwendet Lena das Sternschema, womit nur die relevanten Daten, die Paul für seine Analyse braucht in einer sogenannten Faktentabelle abgelegt werden. Zusätzlich dazu werden noch Dimensionstabllen mit beschreibenden Attribute zu den "Fakten" erstellt. Somit kann sich Paul ganz seinen Analysen widmen und läuft nicht die Gefahr durch komplizierte Abfragen Fehler zu produzieren.“

---

## Ergebnis
<img src="https://github.com/Fuenfgeld/DMA2022DataProjectC/blob/main/images/distribution.svg" width="1080">

_Um das Ganze abzurunden eine Grafik zur Auswertung der Forschungsfrage zeigen._

"Nachdem Paul seine Analyse beendet hat, ist er mit seiner Arbeit sehr zufrieden. Er kann klar nachweisen, dass zwischen bestimmten Krankheiten wie Preddiabetes oder Bluthochdruck eine Relation mit dem BMI-Wert existiert. Das wird er morgen guten Gewissens seinem Vorgesetzten präsentieren!

Für Paul war das heute ein langer Tag. Er hat mit Lena einen ETL-Prozess aufgebaut, der nicht nur die einzelnen Schritte transparent macht, sondern auch alle Ergebniss über den Projektverlauf aufzeigt. All das wurde so umgesetzt, dass jeder aus seinem Team Analysen machen kann, ohne sich mit technischen Details auseinandersetzen zu müssen. Zu guter Letzt hat er eine klare Relation zwischen Krankheiten und dem BMI nachgewiesen.

Nach diesem erfolgreihen Tag hat sich Paul sein Nachtruhe wohl verdient und er legt sich schlafen. Und wir können nur sagen, 'Gute Nacht Paul, schlafe gut'."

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