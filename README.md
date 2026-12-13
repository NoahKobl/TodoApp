\# TodoApp

Eine einfache Aufgabenverwaltung. Übungsprojekt für Übung 4 (Software Engineering).



\## Szenario 1: Ein neues Projekt erstellen



Was ist der Unterschied zwischen Working Directory, Staging Area und Repository?



Das Working Directory ist der Projektordner mit den Dateien, wie sie gerade auf der Festplatte liegen und bearbeitet werden. Die Staging Area ist ein Zwischenbereich, in dem Änderungen für den nächsten Commit vorgemerkt werden. Das Repository enthält alle Commits, also die gesamte Versionsgeschichte, dauerhaft gespeichert.



Warum müssen Dateien vor einem Commit mit git add vorgemerkt werden?



Git übernimmt nicht automatisch alle Änderungen in einen Commit. Mit git add entscheidet man bewusst, welche Änderungen in den nächsten Commit kommen.



Welche Informationen werden in einem Commit gespeichert?



Ein Commit speichert einen vollständigen Schnappschuss aller versionierten Dateien, den Autor und Committer mit Zeitstempel, die Commit-Nachricht sowie einen Verweis auf den oder die Eltern-Commits. Aus diesen Daten wird eine eindeutige Prüfsumme (SHA-1-Hash) berechnet, die den Commit identifiziert.



\## Szenario 2: Änderungen nachvollziehen



Was zeigt git diff an?



git diff zeigt zeilenweise die Unterschiede zwischen dem Working Directory und der Staging Area, also alle Änderungen, die noch nicht mit git add vorgemerkt wurden.



Worin unterscheiden sich git diff und git diff --staged?



git diff vergleicht das Working Directory mit der Staging Area. git diff --staged vergleicht die Staging Area mit dem letzten Commit, zeigt also, was beim nächsten git commit übernommen wird.



Warum sind aussagekräftige Commit-Nachrichten wichtig?



Die Commit-Historie dient als Dokumentation des Projekts. Gute Nachrichten erklären, was und warum etwas geändert wurde. Das erleichtert Fehlersuche, Code-Reviews, die Zusammenarbeit im Team und das spätere Wiederfinden oder Rückgängigmachen bestimmter Änderungen.



\## Szenario 3: Einen Fehler rückgängig machen



Was ist der Unterschied zwischen git restore und git restore --staged?



git restore <datei> setzt die Datei im Working Directory auf den Stand der Staging Area (bzw. des letzten Commits) zurück, die lokalen Änderungen werden also verworfen. git restore --staged <datei> nimmt die Änderung nur aus der Staging Area heraus. Die Datei im Working Directory bleibt unverändert, die Änderung ist also nicht verloren, sondern nur nicht mehr vorgemerkt.



Welche Änderungen gehen beim Wiederherstellen einer Datei verloren?



Bei git restore <datei> gehen alle Änderungen an dieser Datei im Working Directory verloren, die noch nicht vorgemerkt bzw. committet wurden. Diese sind unwiderruflich weg, weil Git sie nie gespeichert hat. Bereits committete Stände (und mit git add vorgemerkte Inhalte) bleiben erhalten. Bei git restore --staged geht nichts verloren.



