\# TodoApp

Eine einfache Aufgabenverwaltung. Übungsprojekt für Übung 4 (Software Engineering).



\## Szenario 1: Ein neues Projekt erstellen



Was ist der Unterschied zwischen Working Directory, Staging Area und Repository?



Das Working Directory ist der Projektordner mit den Dateien, wie sie gerade auf der Festplatte liegen und bearbeitet werden. Die Staging Area ist ein Zwischenbereich, in dem Änderungen für den nächsten Commit vorgemerkt werden. Das Repository enthält alle Commits, also die gesamte Versionsgeschichte, dauerhaft gespeichert.



Warum müssen Dateien vor einem Commit mit git add vorgemerkt werden?



Git übernimmt nicht automatisch alle Änderungen in einen Commit. Mit git add entscheidet man bewusst, welche Änderungen in den nächsten Commit kommen.



Welche Informationen werden in einem Commit gespeichert?



Ein Commit speichert einen vollständigen Schnappschuss aller versionierten Dateien, den Autor und Committer mit Zeitstempel, die Commit-Nachricht sowie einen Verweis auf den oder die Eltern-Commits. Aus diesen Daten wird eine eindeutige Prüfsumme (SHA-1-Hash) berechnet, die den Commit identifiziert.



