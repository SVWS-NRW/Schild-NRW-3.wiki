Welcome to the Schild3-BetaTest wiki!

[[https://user-images.githubusercontent.com/34127980/96366665-4b630f00-1149-11eb-87e0-e4ed45aec95b.jpg|alt=Schild3-Logo]]

## Inhaltsverzeichnis

- [Systemvoraussetzungen](#Systemvoraussetzungen)
- [Hinweise zu Meldungen](#Hinweise-zu-Meldungen)
- [Umgang mit Label](#Umgang-mit-Label)
- [Workflow mit Milestones](#Workflow-mit-Milestones)
- [Informationen zu Releases und Bugfixes](#Informationen-zu-Releases-und-Bugfixes)


## Systemvoraussetzungen

Windows 10 64bit

Auflösung FullHD 1920x1080

min. 500 MB Festplatten-Speicher


## Hinweise zu Meldungen
**Regel 1**<br/>
Erstellen Sie nach Möglichkeit für jeden Bug ein separates Issue.

**Regel 2**<br/>
Sofern eine Fehlermeldung von SchILD-NRW3 ausgegeben wird, sollte das Fehlerprotokoll als Datei hinzugefügt werden.
Aktivieren Sie dazu die Auswahl "Copy to Clipboard":


![Copy to Clipboard](https://github.com/SVWS-NRW/Schild3-BetaTest/blob/master/graphics/clipboard.png)


Nach Klick auf "OK" wird das Fehlerprotokoll im Ordner Documents gespeichert. Sollte dies nicht der Fall sein, kann nach Auswahl "Copy to Clipboard" die Tastenkombination "Strg + C" gedrückt werden, um die Fehlermeldung zu kopieren. Der kopierte Text sollte dann in eine separate Datei "dateiname.txt" eingefügt werden.

Die Datei kann nun mit der linken Maustaste in das Issue-Textfeld gezogen werden.

**Regel 3**<br/>
Issues sollten lediglich für Bugs genutzt werden. Bei Fragen zur Bedienung oder zur Installation findet man in der Anleitung oder im Forum schnell Hilfe:
* [Anleitung SchILD-NRW3](https://schulverwaltungsinfos.nrw.de/svws/wiki/index.php?title=SchILD-NRW)
* [Forum](https://schulverwaltungsinfos.nrw.de/svws/forum/viewforum.php?f=87)
* [Dokumentation SVWS-Server](https://doku.svws-nrw.de/)

## Umgang mit Label
+ **Graue Label Reiter:xxx**    
 Diese Label geben an, an welcher Stelle im Programm ein Bug auftritt. Ein Bug im aktuellen Halbjahr eines Schülers erhält beispielsweise das Label Reiter:Schueler 
+ **Cherry-pick**     
 Ein Issue, welches mit dem Label Cherry-pick markiert ist, kann im Bugfix aufgenommen werden, sofern ein Bugfix zur Verfügung gestellt werden muss. Nur ausreichend getestete Issues erhalten dieses Label. Das Label bleibt erhalten, wenn ein Issue geschlossen wird.    
Über den Milestone "Release 3.x.x" und das Label Cherry-pick (geschlossene Issues) kann vor einem Bugfix festgehalten werden, welche Bugs, die in der Dev-Version bereits korrigiert wurden, in den Bugfix commitet werden. 
+ **server 1.x.x**    
Dieses Issue muss für die SVWS-Release-Version 1.x.x korrigiert werden, damit die kommenden Release-Versionen (Schild und SVWS) zusammen lauffähig sind. Beim Testen ist auf die korrekte SVWS-Server-Version zu achten.
+ **SVWS-versionsabhängig**    
Beim Testen/Korrigieren muss die SVWS-Version beachtet werden. Dieses Label kann verwendet werden, wenn noch nicht feststeht, für welche SVWS-Version die Korrektur vorgesehen ist.
+ **Release 3.4 April 2026**    
Zum Hervorheben, dass ein Issue für das kommende Release korrigiert werden soll. Die eigentliche Terminierung, für welches Release ein Issue vorgesehen ist, wird über den Milestone festgelegt.  

## Workflow mit Milestones
+ Pro Schuljahr sind vier Releases geplant (ca. Juli, Oktober, Januar, April)
+ Für jedes Release existiert ein Milestone
+ Alle korrigierten Issues sind einem Milestone zugeordnet. Das hat den Vorteil, dass nachvollzogen werden kann, welche Bugs in welcher Version korrigiert sind
+ Wird ein Issue korrigiert, welches keinem Milestone zugeordnet ist, so wird der Milestone auf das kommende Release gesetzt

## Informationen zu Releases und Bugfixes
