## Projektbeschreibung

## Ausgangslage
"Das ist Paul.<br> 
Paul arbeitet bei der Krankenkasse „VSN“ (Vor- statt Nachsorge). <br>
Er ist schon lange dabei und merkt, dass immer mehr übergewichtige Menschen mit Krankheiten die Leistungen der Krankenkasse fordern. <br>
Paul will, dass seine Krankenkasse Sportprogramme und Ernährungscoachings anbietet, um präventiv Menschen mit Übergewicht zu helfen.<br>
Jetzt will er seinen Vorgesetzten davon überzeugen, dass Übergewicht mit einer Menge an unterschiedlichsten Krankheiten im Zusammenhang steht."<br> 

---

## Probleme / Anforderungen des Projekts

"Für seine Forschungsarbeit will Paul Daten aus der elektronischen Patientenakte verwenden. Da es sich um hochsensible Gesundheitsdaten handelt will er das Ganze als repräsentative Studie durchführen. So steht alles auf festen Beinen und er hat eine bessere Chance sein Erkenntnis gegenüber seinem Chef zu vertreten. Besonders wichtig ist ihm, dass nachvollziehbar ist, was genau in jedem Schritt passiert.<br>
Leider hat er keinerlei Erfahrungen wie genau er das anstellen soll – er kennt sich nur mit der Analyse aus.<br>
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

* wichtige Metriken zum Datensatz tracken
* Fehler, z.B. ob die Datenbank-Verbindung erfolgreich aufgebaut werden konnte
* Zeit

"Alles was während des ETL-Prozess passiert, soll protokolliert werden. Dafür wird ein Logger Objekt angelegt, welches bei jedem Transformationsschritt einen Status, die Dauer und eine Beschreibung speichert. Als Status wird abgespeichert um welchen Schritt es sich handelt. Die Dauer gibt an wie viel Zeit der ETL-Schritt in Anspruch genommen hat und die Beschreibung, ~ob der Schritt erfolgreich war oder nicht~. Zusätzlich loggen wir wichtige Metriken (z.B. wie viel Datensätze Input und Output eines Schrittes waren). Das kann z.B. so aussehen. "<br>
<br>
"Die Klasse Logger wird extern in einem Python-Skript definiert. Und hat folgende Attribute und Methoden...(TBD)"<br>

**_Aufzeichnung wird in einer Logdatei gespeichert._**<br>

"Die Analysen, die wir fahren, werden alle in Funktionen ausgelagert, die dem Logger-Objekt als Parameter übergeben werden. Am Ende werten wir alle Timings aus und schreiben sie in eine Logdatei. Falls eine Analyse einen Fehler wirft, sollte die Funktion eine Exception werfen, die wir dann von außen fangen und auch loggen können."<br>

**_Dient der Aufzeichnung und Nachvollziehbarkeit (von Fehlerzuständen)_**<br>

"Falls Paul Probleme beim Durchlauf der Pipeline hat, kann er präzise Angaben machen, wo es hakt und ihm kann möglichst einfach - z.B. via remote Zugriff - geholfen werden"<br>



### _2. Tests für die Pipeline_<br>
_Wir erstellen alle unsere Analysen & ETL-Schritte als einzelne Funktionen denen wir die Datenbank als Parameter übergeben. Damit können wir dann für die Tests präparierte Testdatenbanken erstellen und den Funktionen übergeben._<br>
_Dann würde ich ein Testorchestrator (oder wie auch immer wir die Klasse nennen wollen) erstellen, der dann alle Tests ausführt und sicherstellt, dass die Pipeline funktioniert. Dieser hat dann auch die Verantwortung die Ergebnisse der Tests zu loggen._

### _3. Release Management_<br>
_Wir sehen erstmal jeden Commit als einzelnes Release. Dann würde ich eine Pipeline bauen, die den ganzen ausführbaren Code in eine ZIP-Datei packt und als Artefakte zu GitHub als Release hochlädt._<br>
_Zusätzlich dazu würde ich vorschlagen, dass wir noch einen Ordner erstellen, in den unser Notebook Daten schreiben kann, den wir dann auch als "Auswertungsergebnis" auf GitHub zu dem Release hinzufügt._<br>
<br>
_Wir immer nur ein Release erzeugt, wenn die CI erfolgreich durchgelaufen ist??_


„Lena hilft Paul den ETL-Prozess seinen Vorstellungen entsprechen umzusetzen. Anschließend kann sich Paul seinen Analysen widmen.“

---

## Ergebnis
_Um das Ganze abzurunden eine Grafik zur Auswertung der Forschungsfrage zeigen._

"Paul ist mit seiner Arbeit sehr zufrieden. Das kann er guten Gewissens morgen seinem Vorgesetzten präsentieren. Gute Nacht"

***

## Ergänzungen
* _Wenn wir die einzelnen Auswertungsschritte in Funktionen packen, können wir auch die einzelnen Funktionen einfach testen._

_Begründungen für Logging & Datenvalidierung in der Pipeline:_
- _Nachvollziehbarkeit_
- _Pipeline ist transparent, man kann genau sehen was funktioniert hat und was nicht._
- _Pipeline ist keine Blackbox._
- _Paul kann schon während der Forschungszeit seinem Chef transparent auf dem Laufenden halten und immer wieder seinen Forschungsstand präsentieren._
- _Da mit medizinischen Daten gearbeitet wird, muss sehr genau gearbeitet werden. Vllt mit Ethik-Kommision begründen._
- _Pipeline ist so gut, dass Paul sich auf seine Forschung konzentrieren kann und sich nicht mit der Technik auseinander setzen muss._