<b>Wiki</b>

# GraphZ auf dem Raspberry Pi 5 verwenden 
GraphZ ist kein Programm für Linux, kann aber mit Wine emuliert werden.

## Schritt 1: Pi-Apps installieren

Öffne ein Terminal und gib folgende Befehle ein:

`cd ~/Downloads`\
`wget https://github.com/Botspot/pi-apps/raw/refs/heads/master/install`\
`chmod a+x install`\
`mv install pi-apps-setup.sh` \
`./pi-apps-setup.sh`

## Schritt 2: Box64 installieren

Öffne Pi-Apps mit dem Befehl pi-apps.\
Gehe auf **die Lupe** und gib **Box64** ein.\
Klicke auf **Install** und befolge die Anweisungen von deiner Terminal-App.\
Bleibe in Pi-Apps um die nächsten 2 Schritte auszuführen.

## Schritt 3: Box86 installieren

Führe die gleiche Aktionen (wie beim Schritt 2) aus, aber Suche statdessen **Box86**.\
Bleibe in Pi-Apps um den nächsten Schritt auszuführen.

### Schritt 4: Wine (x64) installieren

Führe die gleiche Aktionen (wie bei den Schritten 2 und 3) aus, aber Suche statdessen **Wine (x64)**.

### Schritt 5: GraphZ installieren

Schließe Pi-Apps um das Terminal zu verwenden.\
Führe folgende Befehle aus:

`wget https://github.com/viktor-chiarcos/GraphZ/raw/refs/heads/main/programms/graphz-setup.exe`\
`wine graphz-setup.exe`

Führe alle Schritte aus.\
Gehe anschließend in dein Anwendungsmenü und gehe unter Wine.\
Dann gehe zu Programms und wähle GraphZ aus.

**INFORMATION: Wine braucht Zeit um das Programm zu starten. Es kann mehrere Sekunden dauern bis das Fenster erscheint.**\
**INFORMATION: Um die Sprache zu wechseln benutze die Pfeil-Oben und die Pfeil-Unten Taste.**
