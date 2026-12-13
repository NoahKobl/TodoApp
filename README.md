\# TodoApp – Meine Aufgabenliste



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



\## Szenario 4: Ein neues Feature entwickeln (Branching)



Warum verwendet man Branches?



Branches sind voneinander unabhängige, parallele Entwicklungslinien. Man kann damit neue Features, Bugfixes oder Experimente isoliert entwickeln, ohne die stabile Version (main) zu verändern.



Was passiert mit den Dateien beim Wechsel zwischen Branches?



Git ersetzt den Inhalt des Working Directory durch den Stand des letzten Commits des Ziel-Branches: Dateien werden geändert, hinzugefügt oder gelöscht. Nicht committete Änderungen werden mitgenommen, sofern sie nicht mit dem Ziel-Branch kollidieren - sonst verweigert Git den Wechsel.



Welche Vorteile bietet die Entwicklung neuer Funktionen in eigenen Branches?



Der Hauptbranch bleibt stabil und lauffähig. Mehrere Entwickler bzw. Features können parallel entwickelt werden, ohne sich gegenseitig zu stören. Ein misslungenes Feature kann einfach verworfen werden.



\## Szenario 5: Das neue Feature integrieren (Merge)



Was passiert bei einem Merge?



Die Änderungen eines Branches werden in den aktuellen Branch übernommen. Falls beide Branches eigene Commits haben, entsteht ein Merge-Commit mit zwei Eltern. Hat nur der Feature-Branch neue Commits, erfolgt ein Fast-Forward.



Was versteht man unter einem Fast-Forward-Merge?



Wenn der Zielbranch (main) seit dem Abzweigen des Feature-Branches keine eigenen Commits bekommen hat, muss nichts zusammengeführt werden. Git schiebt den Zeiger von main einfach auf den letzten Commit des Feature-Branches vor. Es entsteht kein Merge-Commit, die Historie bleibt linear.



Warum kann ein Branch nach einem erfolgreichen Merge gelöscht werden?



Nach dem Merge sind alle Commits des Feature-Branches in main enthalten, es geht beim Löschen also nichts verloren. Das Löschen hält die Branch-Liste übersichtlich.



\## Szenario 6: Einen Merge-Konflikt lösen



Wann entsteht ein Merge-Konflikt?



Wenn beide Branches dieselben Zeilen derselben Datei unterschiedlich geändert haben, oder wenn eine Datei auf einer Seite gelöscht und auf der anderen geändert wurde. Git kann dann nicht automatisch entscheiden, welche Version richtig ist.



Wie kennzeichnet Git widersprüchliche Änderungen?



Git schreibt Konfliktmarker in die betroffene Datei: Zwischen <<<<<<< HEAD und ======= steht die Version des aktuellen Branches (main), zwischen ======= und >>>>>>> feature-layout die Version des anderen Branches. git status listet die Datei als „both modified“ unter „Unmerged paths“, und git diff zeigt die Konfliktstellen an.



Wie kann ein Merge-Konflikt aufgelöst werden?



Die Datei öffnen, entscheiden, welche Version (oder welche Kombination) übernommen wird, und alle Konfliktmarker entfernen. Danach die Datei mit git add als gelöst markieren und den Merge mit git commit abschließen.



\## Szenario 7: Einen Fehler in der Versionsgeschichte korrigieren



Wie funktioniert git revert?



git revert <commit> berechnet die Änderungen des angegebenen Commits und wendet deren Gegenteil an: hinzugefügte Zeilen werden entfernt, entfernte Zeilen wieder eingefügt. Das Ergebnis wird als neuer Commit gespeichert („Revert...“).



Warum wird beim Revert ein neuer Commit erzeugt?



Damit die bestehende Historie nicht verändert wird. Der fehlerhafte Commit bleibt nachvollziehbar in der Geschichte, und seine Rücknahme ist ebenfalls dokumentiert.



Was ist der Unterschied zwischen git revert und git reset?



git revert macht eine Änderung durch einen zusätzlichen Commit rückgängig, die Historie bleibt erhalten. git reset verschiebt den Branch-Zeiger auf einen früheren Commit, die nachfolgenden Commits verschwinden aus der Historie.



\## Szenario 8: Änderungen vorübergehend sichern (Stashing)



Wozu dient git stash?



git stash speichert alle noch nicht committeten Änderungen (Working Directory und Staging Area) vorübergehend in einem Stapel (Stash) und setzt das Working Directory auf den Stand des letzten Commits zurück. Später können die Änderungen wiederhergestellt werden.



Wann ist Stashing sinnvoll?



Wenn man mitten in einer unfertigen Arbeit schnell den Branch wechseln muss (z. B. für einen dringenden Bugfix), die Änderungen aber noch nicht committen will.



Was ist der Unterschied zwischen git stash apply und git stash pop?



Beide stellen die gesicherten Änderungen wieder her. git stash apply lässt den Eintrag im Stash erhalten (er kann erneut angewendet werden). git stash pop entfernt den Eintrag nach erfolgreichem Anwenden aus der Stash-Liste.



\## Szenario 9: Mit einem Remote-Repository arbeiten



Was ist der Unterschied zwischen einem lokalen und einem Remote-Repository?



Das lokale Repository liegt auf dem eigenen Rechner, enthält die vollständige Historie und ermöglicht Arbeiten auch ohne Internet. Ein Remote-Repository liegt auf einem Server (z. B. GitHub) und dient als gemeinsamer Austauschpunkt für das Team und als Sicherung. Die beiden werden nicht automatisch abgeglichen, sondern nur explizit über push, fetch und pull.



Worin unterscheiden sich git fetch und git pull?



git fetch lädt neue Commits und Branches vom Remote herunter. Lokale Branches und das Working Directory bleiben unverändert, man kann die Änderungen also erst ansehen. git pull ist git fetch plus anschließendes git merge in den aktuellen Branch, übernimmt die Änderungen also sofort.



Was passiert bei git push?



Die lokalen Commits des Branches, die am Remote noch fehlen, werden auf den Server übertragen. Hat der Remote-Branch inzwischen Commits, die lokal fehlen, wird der Push abgelehnt. In diesem Fall muss man zuerst pullen. Mit git push -u origin main wird zusätzlich der Upstream-Branch gesetzt, sodass künftig git push und git pull ohne weitere Angaben funktionieren.



\## Szenario 10: Zusammenarbeit im Team (Pull- bzw. Merge-Requests)



Wie können mehrere Entwickler gleichzeitig an einem Projekt arbeiten?



Jeder Entwickler hat einen vollständigen Klon des gemeinsamen Remote-Repositories und arbeitet auf eigenen Feature-Branches. Die Branches werden auf das Remote gepusht und über Pull/Merge Requests in main integriert. Durch regelmäßiges Pullen bleibt jeder auf dem aktuellen Stand - eventuelle Konflikte werden beim Merge gelöst.



Welche Aufgabe haben Pull Requests bzw. Merge Requests?



Ein Pull/Merge Request ist eine Anfrage, einen Branch in einen anderen (meist main) zu übernehmen. Er ermöglicht Code-Reviews, Diskussionen und Kommentare zu einzelnen Zeilen. Erst nach Prüfung und Freigabe des Requests wird gemergt, wodurch die Qualität von main gesichert wird.



Warum sollte der Hauptbranch möglichst stabil bleiben?



main ist die Basis für alle neuen Branches und meist die Version, die ausgeliefert bzw. deployt wird. Ist main fehlerhaft, sind alle Entwickler betroffen, die davon abzweigen oder pullen. Ein stabiler main stellt sicher, dass es jederzeit eine funktionierende, lauffähige Version gibt.