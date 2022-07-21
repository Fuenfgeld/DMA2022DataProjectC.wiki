## Inhaltsverzeichnis
* [Continuous Integration](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenschutzfolgeabsch%C3%A4tzung#kurzbeschreibung-des-projekts)<br>
* [Logging Konzept](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenschutzfolgeabsch%C3%A4tzung#pr%C3%BCfen-der-notwendigkeit-einer-datenschutzfolgeabsch%C3%A4tzung-dsfa)<br>
* [Tests](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenschutzfolgeabsch%C3%A4tzung#personenbezogene-daten)<br>
* [Release Management](https://github.com/Fuenfgeld/DMA2022DataProjectC/wiki/Datenschutzfolgeabsch%C3%A4tzung#m%C3%B6gliche-risiken)<br>
***

# Continuous Integration
Für eine bessere Reproduzierbarkeit über den Verlauf des Projektes hinweg wird GitHub durch eine CI (continous integration) ergänzt. Die Idee dahinter ist, dass bei jeder Änderung an den Analysen und dem ETL-Prozess, eine Prüfung auf Fehler stattfindet. Damit kann sichergestellt werden, dass der ETL-Prozess zu jeder Zeit korrekt funktioniert und sich keine Fehler einschleichen.<br>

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