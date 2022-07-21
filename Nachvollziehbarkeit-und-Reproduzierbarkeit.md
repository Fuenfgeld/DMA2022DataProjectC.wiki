## Inhaltsverzeichnis
* [Einleitung](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Nachvollziehbarkeit-und-Reproduzierbarkeit/_edit#einleitung)<br>
* [Continuous Integration](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Nachvollziehbarkeit-und-Reproduzierbarkeit#continuous-integration)<br>
* [Logging Konzept](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Nachvollziehbarkeit-und-Reproduzierbarkeit#logging-konzept)<br>
* [Tests](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Nachvollziehbarkeit-und-Reproduzierbarkeit#tests)<br>
* [Release Management](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Nachvollziehbarkeit-und-Reproduzierbarkeit#release-management)<br>
* [Reproduzierbarkeit](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Nachvollziehbarkeit-und-Reproduzierbarkeit/_edit#reproduzierbarkeit)<br>
***
# Einleitung
Um sicherzustellen, dass der ETL-Prozess und die Analyse fehlerfrei läuft, wird das GitHub Repository um eine [CI](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Nachvollziehbarkeit-und-Reproduzierbarkeit/_edit#continuous-integration) ergänzt. <br>
Zur besseren Nachvollziehbarkeit der einzelnen Transformationsschritte werden [Statusupdates](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Nachvollziehbarkeit-und-Reproduzierbarkeit/_edit#logging-konzept) in einer log-Datei gespeichert und diese bei jedem Commit mit der aktuellen Version des Codes als [Release](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Nachvollziehbarkeit-und-Reproduzierbarkeit/_edit#release-management) gespeichert. Auch einzelne [Test](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Nachvollziehbarkeit-und-Reproduzierbarkeit/_edit#tests)-Ergebnisse können so dokumentiert werden.<br>
Zur Sicherstellung der [Reproduzierbarkeit](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Nachvollziehbarkeit-und-Reproduzierbarkeit/_edit#reproduzierbarkeit) werden Hashsummen der Tabellen berechnet. 
***

# Continuous Integration
GitHub wird durch eine CI (continous integration) ergänzt. Die Idee dahinter ist, dass bei jeder Änderung an den Analysen und dem ETL-Prozess, eine Prüfung auf Fehler stattfindet. Damit kann sichergestellt werden, dass der ETL-Prozess zu jeder Zeit korrekt funktioniert und sich keine Fehler einschleichen.<br>

Der zusätzliche Vorteil der CI ist, dass dies eine automatisierte Prüfung darstellt, die gleichzeitig auch die Auswertung erstellt. Damit kann jeder Nutzer seine Anpassungen an der Analyse oder dem ETL-Prozess im Versionsverwaltungssystem hinterlegen und der Prozess wird automatisiert ausgeführt.<br>
Das Aufsetzen der CI ist hier zu finden: [`ci.yml`](https://github.com/Fuenfgeld/DMA2022DataProjectC/blob/main/.github/workflows/ci.yml)

***

# Logging Konzept
Um den ETL-Prozess transparent zu machen wird jede Aktion dokumentiert.
Dafür wird ein logger Objekt im Prozess angelegt, welches einzelne Status-Berichte aufzeichnet. So kann klar gezeichnet werden welcher Schritt gelaufen ist und in welchem Status der Prozess danach angekommen ist. Neben dem Status des einzelnen Transformationsschritts wird die Dauer und eine spezifische Beschreibung gespeichert.<br>
Die Dauer (1) beschreibt, wieviel Zeit der jeweilige ETL-Schritt in Anspruch genommen hat. Zusätzlich können wir auch wichtige Metriken zum Datensatz speichern (2). Darüber hinaus können wir Fehler in der Pipeline tracken (3). Falls eine Funktion einen Fehler wirft, wird dieser protokollieren.
Anschließend werden alle Metriken in einer json-Datei gespeichert und können so nachverfolgt werden. 

Die Definition der Klasse logger ist in folgendem Python-Skript zu finden: [`logger.py`](https://github.com/Fuenfgeld/DMA2022DataProjectC/blob/main/src/logger.py)


***

# Tests
Während des ETL-Prozesses werden folgende Tests durchgeführt:

* Prüfung auf korrekte Datenbankverbindung
* Prüfung, ob alle Patienten IDs extrahiert werden konnten
* Prüfung, ob alle Patienten IDs erfolgreich anonymisiert wurden

Durch einzelne Test kann sicherstellt werden, dass die Pipeline ordnungsgemäß funktioniert. Die Ergebnisse der Test werden auch in der log-Datei abgespeichert.<br>
Die Definition der Klasse TestExecutor ist in folgendem Python-Skript zu finden: [`test_executer.py`](https://github.com/Fuenfgeld/DMA2022DataProjectC/blob/main/src/test_executer.py)
***

# Release Management
Nach jedem Commit, wenn die CI erfolgreich durchläuft, wird der aktuelle Stand des Forschungsprojektes (alle Skripte, Bilder, Tabellen und Dokumentationen) als aktuelle Version (als sog. Release) abgespeichert. Zusätzlich wird die log-Datei abgespeichert.
Damit kann man sich über den zeitlichen Ablauf des Projektes informieren und hat Zugriff auf die gesamte Projekthistorie.

***
# Reproduzierbarkeit
Für alle ursprünglichen Tabellen wird ein MD5-Hash erzeugt und im ETL-Prozess mit dem MD5-Hash der eingeladenen Tabellen abgeglichen. Im Rahmen des Durchlauflogs wird dokumentieren, ob die in der Analyse genutzten Daten mit den erwarteten Daten übereinstimmen.<br>
Die Umsetzung im Code ist im Notebook zu finden: [`Reproduzierbarkeit`](https://nbviewer.org/github/Fuenfgeld/DMA2022DataProjectC/blob/main/src/ETL.ipynb#Setup-der-Daten)
