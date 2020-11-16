Wenn beim Build Vorgang der Typescript Datei ein Fehler auftaucht: Die Datei "..." kann nicht geladen werden, da die Ausführung von Skripts auf diesem System deaktiviert ist.

einfach folgendes in der Powershell als Administrator (Windowstaste + x) (nicht cmd!) eingeben:

Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope LocalMachine

Dann noch einmal den Build Vorgang starten
