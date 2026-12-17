---
title: 'Update anzeigen'
taxonomy:
    category:
        - docs
visible: true
---

Mehrmals im Jahr erscheint ein Update mit Fehlerkorrekturen und neuen Funktionen. Ist der Computer mit dem Internet verbunden, so prüft LUPO beim Start im Hintergrund, ob ein Update verfügbar ist. LUPO kann während dieser Prüfung normal verwendet werden. Ist ein Update vorhanden, wird im Übersichtsfenster ein Hinweis eingeblendet:

![Image](../../images/update-available.png)

![Image](../../images/update-download.png)

Mit dem ersten <span class="btn-lupo">Download</span> Button kann die Update-Datei **direkt** aus LUPO heruntergeladen werden. Klappt der Download nicht, so wird automatisch die Download-Webseite im Browser geöffnet.

Mit dem zweiten Button wird im Browser die Download-<span class="btn-lupo">Webseite</span> geöffnet, auf welcher die Update-Installationsdatei heruntergeladen werden kann. Zudem kann online die komplette Liste aller Korrekturen und Neuerungen (Release-Notes) gelesen werden.

Je nach Browser und Windows-Sicherheitseinstellungen muss noch die eine oder andere Warnung bestätigt werden, bevor die Installationsdatei **Update_Lupo_de.exe** ausgeführt werden kann. Für die 64-Bit Version von LUPO gibt es eine eigene Update-Datei.

Läuft LUPO noch mit Access 2010, obwohl auf dem PC bereits Microsoft 365 mit Access 64 Bit installiert ist, so fragt LUPO beim Download, ob statt des Updates das 64-Bit-Setup (**Setup64_Lupo_de.exe**) heruntergeladen werden soll. Nach dessen Installation startet LUPO mit Access 365. Mit **Nein** wird das normale Update heruntergeladen.

Manuell kann jederzeit im Menüband mit **Update suchen** nach einem Update gesucht werden. Mit **Version** wird die Liste aller Änderungen der installierten Version angezeigt.

**Dieses Update ignorieren**   
Falls Sie in den Release-Notes erkennen, dass das Update keine Änderungen bringt, welche Sie aktuell benötigen, kann das Update ignoriert werden. Dann wird bis zum nächsten Update der grüne Knopf in der Übersicht nicht mehr angezeigt. 

!! Das Update kann nur installiert werden, wenn LUPO geschlossen ist. Falls LUPO im Netzwerk verwendet wird, dann muss das Update auf jedem PC installiert werden. Das Update-Programm prüft, ob LUPO auf dem zweiten PC noch geöffnet ist (nur wenn der Pfad zur Datenbank im UNC-Format wie \\\PC-Ausleihe\Lupo_Daten angegeben ist).
