## Projektbeschreibung

## Ausgangslage
"Das ist Paul.<br> 
Paul arbeitet bei der Krankenkasse „VSN“ (Vor- statt Nachsorge). <br>
Er ist schon lange dabei und merkt, dass immer mehr übergewichtige Menschen mit Krankheiten die Leistungen der Krankenkasse fordern. <br>
Paul will, dass seine Krankenkasse Sportprogramme und Ernährungscoachings anbietet, um präventiv Menschen mit Übergewicht zu helfen.<br>
Jetzt will er seinen Vorgesetzten davon überzeugen, dass Übergewicht mit einer Menge an unterschiedlichen Krankheiten im Zusammenhang steht."<br> 

---

## Probleme / Anforderungen des Projekts

"Paul stellt seinem Chef seinen Plan vor und schlägt vor für seine Forschungsarbeit Daten aus der elektronischen Patientenakte zu verwenden.<br>
Pauls Chef ist einverstanden und möchte die Nachforschungen als repräsentative Studie umgesetzen. <br>
Besonders wichtig ist ihm auch, dass er bei jedem Schritt nachvollziehen kann, was genau passiert. <br>
Zudem soll jeder im Team die Analysen durchführen können, auch sich im Detail mit der Technik auseinander setzen zu müssen. <br>
Auch den Projektverlauf muss Paul transparent machen.<br>

Paul freut sich und will loslegen. Leider hat Paul keinerlei Erfahrungen wie genau er das anstellen soll – er kennt sich lediglich mit der Analyse aus.<br>
Wie kommt er nun also von A nach B?<br>

## Technische Lösung

_**Datenmanagementplan**_

"Dazu holt sich Paul Lena eine Expertin für Datenverarbeitung mit ins Boot.“ <br>
Lena arbeitete als Data Scientist und unterstützt Paul bei der Umsetzung seines Vorhabens. Sie erklärt Paul, dass er sich schon zu Beginn seiner Forschung Gedanken über sein Datenhandling machen muss."<br>

_Paul ist überfordert._<br>

_**Reproduzierbarkeit & Nachvollziehbarkeit**_<br>

"Sie erklärt, dass alles projektspezifische in einem Datenmanagementplan niedergeschrieben werden muss, der das ganze Forschungsprojekt zusammenhält. Paul muss z.B. beschreiben, wer die Studie durchführt, wie sie heißt und was sein Ziel ist, wo die Daten herkommen und wo er sie sicher aufbewahren will.<br>
Ist die Dokumentation abgeschlossen kann es richtig losgehen. Dafür müssen die Daten in eine für die Auswertung geeignete Form transformiert werden. 'Dieser Prozess wird ETL-Prozess genannt (extract-transform-load).', sagt Lena, 'Dabei werden die Daten aus den ursprünglichen Quellen extrahiert, dann in das Ziel-Datenschema transformiert und schließlich für die Auswertung in eine Datenbank geladen.'"<br>

### _1. Logging Konzept_<br>


**_Automatisiertes Protokollieren von System- und Prozessmeldungen_**<br>
"Nachdem Paul die Idee des ETL-Prozesses verstanden hat fragt er Lena: 'Mein Chef fordert von mir, dass ich die einzelnen Schritte im diesem Prozess transparent mache. Wie kann ich dies umsetzen?"

"'Alles was während des ETL-Prozess passiert, soll protokolliert werden. ' antwortet Lena.<br>
Dazu zeichen wir jeden Schritt auf. So kann klar auf gezeigt werden welcher Schritt gelaufen ist und in welchem Status der Prozess danach angekommen ist. <br>
Neben dem Status des einzelnen Transformationsschritts wird die Dauer und eine spezifische Beschreibung gespeichert. <br>
Die Dauer (1) beschreibt, wieviel Zeit der jeweilige ETL-Schritt in Anspruch genommen hat. <br>
Zusätzlich können wir auch wichtige Metriken zum Datensatz speichern (2). Zum Beispiel wie viele einzelne Patienten im Datensatz enthalten sind.<br>
Darüber hinaus können wir Fehler in der Pipeline tracken (3). <br>
Während des Prozess prüfen wir die Funktionen immer wieder auf ihre Funktionalität, um sicher zu stellen, ob alle Funktionen korrekt agieren und ob die Daten den Erwartungen entsprechen. Falls eine Funktion einen Fehler wirft, wird dieser protokollieren."

**_Aufzeichnung wird in einer Logdatei gespeichert._**<br>

"Alle Aufzeichnungen werden anschließend in einem abschließenden Status-Bericht gespeichert und können so nachverfolgt werden. Mit diesen kannst du dann deinem Vorgesetzten zeigen, was in dem Prozess abläuft."<br>
<br>

**_Dient der Aufzeichnung und Nachvollziehbarkeit (von Fehlerzuständen)_**<br>

"So kann jeder Nutzer im Falle eines Problems präzise Angaben machen, wo es hakt und man kann ihm möglichst einfach helfen, sagt Lena."<br>

### _2. CI_<br>
Paul ist zufrieden und fragt Lena nun: "Wie können wir sicherstellen, dass jeder aus unserem Team diesen Prozess ausführen kann, ohne dass man sich im Detail mit der Technik auseinandersetzen muss?"

"Daraufhin antwortet Lena: Für eine einfache Ausführung ergänzen wir unsere Versionsverwaltung z.B. Git durch eine sogenannte CI (continous integration). Die Idee dahinter ist, dass der ETL-Prozess und die Analysen zentral und für jede Änderung sowohl an dem Prozess als auch an den Analysen ausgeführt werden können. Damit stellen wir nicht nur sicher, dass jeder die Analysen ausführen kann, sondern wir haben auch eine automatisierte Prüfung auf Fehler. Damit können wir auch sicherstellen, dass der ETL-Prozess zu jederzeit korrekt funktioniert uns sich keine Fehler einschleichen. Wie bekommen also bei jeder Änderung direkt eine Rückmeldung, ob unser Prozess noch funktioniert oder nicht."

"Alles was jemand machen muss, der die Analysen durchführen möchte, ist den automatisierten Prozess anzustoßen. Alternativ kann die Person auch einfach eine Änderung in unserer Versionsverwaltung hinzufügen und der Prozess wird von alleine erneut angestoßen."

### _3. Release Management_<br>

"Paul ist beeindruckt, auch weil man damit jeden einzelnen Lauf des Prozesses und der Analysen damit reproduzierbar gemacht wurde. Wenn man einen aktuellen Stand erneut ausführen möchte, kann man die Prozess mit dem jeweiligen Stand einfach noch einmal anstoßen.
'Wie kann ich den Verlauf des Projektes meinem Chef zugänglich machen?' fragt Paul.

"Wenn wir eine Änderung freigeben und die CI erfolgreich durchläuft, dann können wir den aktuellen Stand unseres Forschungsprojektes als als sog. Release speichern, sagt Lena. Die CI erstellt dafür ein Verzeichnis, mit alle notwendigen Dateien inklusiver aller Skripte, Bilder, Tabellen, Dokumentationen und Analyseergebnisse. Zusätzlich dazu wird der Status-Bericht angehängt und archiviert. Dieses Verzeichnis hängen wir dann an die Versionsverwaltung an, so dass dein Vorgesetzter sich über den zeitlichen Ablauf des Projektes informieren kann. Außerdem kann er die Ergebnisse jeder Änderung und deren Auswirkung auf die Analysen sehen."<br>

"Für Paul ist das ganze sehr abstrakt, er fragt Lena, ob sie ihm das Konzept der Releases an einem Beispiel zeigen kann."<br>
<br>
_**Start screen recording:** ci.yml in GitHub Repository öffnen. Mit dem Maus-Zeiger die entsprechenden Abschnitte markieren._

// TODO: BEHALTEN?
"In diesem Skript wird die CI aufgesetzt. Nach der Definition der Systemumgebung werden die notwendige Python- und Java-Version festgelegt. Anschließend werden die erforderlichen Bibliotheken installieren. Im letzten Teil sind die Befehle zu sehen, mit denen das Jupyter Notebook ausgeführt werden kann.<br>
Im unteren Abschnitt der Datei wird das Release Management organisiert. Hier wird definiert, was nach erfolgreichem Durchlauf der Pipeline wo gespeichert werden soll."

_Zurück in das GitHub Repository. Aufzeigen, wo die Releases zu finden sind.<br>
Auf 'Release' klicken -> auf den letzten 'Release/artefacts.zip/artefacts-for-release/etl-log.json' klicken. Kurz erklären, was in der Datei zu finden ist._

"In der Projektübersicht kannst du nun deine Releases an der rechten Seite sehen.<br> Wenn du auf eines der Releases klickst, dann kannst du die gespeicherten Dateien sehen. <br>
Die `artifacts.zip` ist die Datei, in der die Status-Berichte gespeichert werden.<br>
Schauen wir uns beispielsweise den Bericht des ETL-Prozesses an. Hier kann man die Versionen der verwendeten Bibliotheken ablesen. ('pandas ist installed with version 1.4.3')<br>
Es wird außerdem vermerkt, ob eine erfolgreiche Verbindung mit der Datenbank hergestellt werden konnte ('Test ran successfully: Test connection to database'),<br> wieviel Duplikate im Datensatz gefunden wurden ('Found 0 duplicate-values in anonymized_patients')<br> oder wie lange es gedauert hat die Daten zu anonymisieren (' Anonymizing all data sets in 74101ms').
***

---

## Ergebnis
<img src="https://github.com/Fuenfgeld/DMA2022DataProjectC/blob/main/images/distribution.svg" width="1080">

_Um das Ganze abzurunden eine Grafik zur Auswertung der Forschungsfrage zeigen._

"Nachdem Paul mit Lenas Hilfe den gesamten Prozess aufgesetzt hat, kann er sich nun an seine Auswertungen machen. Dank Lena sind seine Daten in einem Sternschema, einem Datenformat mit dem man besonders einfach Auswertungen erstellen kann.

Er möchte wissen, ob zwischen bestimmten Krankheiten wie Preddiabetes oder Bluthochdruck eine Relation mit dem BMI-Wert existiert. Seine Analyse ergibt, dass ein hoher BMI klar diese Krankheiten begünstigt."

Paul schaut nun auf seinen Tag zurück. Es war heute ein langer Tag. Er hat mit Lena erfolgreich einen ETL-Prozess aufgebaut, der nicht nur die einzelnen Schritte transparent macht, sondern auch alle Ergebniss über den Projektverlauf aufzeigt. All das wurde so umgesetzt, dass jeder aus seinem Team Analysen machen kann, ohne sich mit technischen Details auseinandersetzen zu müssen. Zu guter Letzt hat er eine klare Relation zwischen Krankheiten und dem BMI nachgewiesen.

Paul geht davon aus, dass sein Vorgesetzter sehr zufrieden mit ihm sein wird. Nach diesem erfolgreihen Tag hat sich Paul sein Nachtruhe wohl verdient und er legt sich schlafen. Und wir können nur sagen, 'Gute Nacht Paul, schlafe gut'."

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