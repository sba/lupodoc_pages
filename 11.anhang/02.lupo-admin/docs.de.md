---
title: 'LUPO Admin'
taxonomy:
    category:
        - docs
visible: true
---

Das Fenster **LUPO Admin** enthält erweiterte Funktionen und ist für fortgeschrittene Benutzer und Administratoren gedacht. Das Fenster kann mit dem Knopf <span class="btn-lupo">LUPO Admin</span> in den Allgemeinen Programmeinstellungen oder durch Drücken der Tastenkombination <kbd>Ctrl</kbd> + <kbd>F12</kbd> geöffnet werden.

Diese Funktionen sollten nur von erfahrenen LUPO- und Computerbenutzern verwendet werden! Wenn Sie Daten in der Tabellenansicht verändern, sollten Sie sich bewusst sein, was Sie tun. Es sind fast keine Kontrollmechanismen aktiv; Sie können die Daten so verändern, dass das LUPO-Programm danach nicht mehr korrekt funktioniert!

## Zusatzfunktionen
![lupo-admin](../../images/lupo-admin.png)

### Adressen

#### Alte Adressen löschen
Mit dieser Funktion werden alle Adressen, deren Abo-Enddatum kleiner als Ihre Eingabe ist, auf den Status gelöscht gesetzt (ohne Mitarbeiterinnen und die Ludothek-Adresse). Komfortabler geht dies mit der Funktion **Datenschutz** im Fenster [Adressen](/spiele-und-adressen/adressen-erfassen-und-bearbeiten). Gelöschte Adressen können im Kunden-Fenster mit <span class="btn-lupo">Nur Gelöschte Adressen anzeigen</span> angezeigt und wieder aktiviert (wiederhergestellt) werden.

#### Adressen endgültig löschen
Adressen, welche den Status gelöscht haben, werden **ENDGÜLTIG** gelöscht. Dieser Befehl kann ausgeführt werden, nachdem die alten Adressen mit der oberhalb beschriebenen Funktion gelöscht wurden. Ausleihen und Buchungen bleiben für die Statistik erhalten und werden der Ludothek-Adresse zugeordnet.

![adressen-endgueltig-loeschen](../../images/adressen-endgueltig-loeschen.png)

#### Leere Adressnummern finden
Findet alle unbenutzten Nummern zwischen 1 und der grössten, bereits vergebenen. Die gefundenen freien Nummern werden der **manuellen Barcode-Druckliste** hinzugefügt.

#### Adresstabelle öffnen
Zeigt alle Adressdaten in einer Tabelle an. Sie können die Daten **sortieren** und mit dem Menübefehl **Suchen und Ersetzen** mehrere Zeilen auf einmal verändern.

#### Ausleihkonto auf Barkonto umbuchen
Bucht das Guthaben aller Ausleihkonten auf das normale Kundenkonto (Barkonto) um, z. B. wenn die Ludothek das Ausleihkonto nicht mehr verwenden will. Vorher wird die Summe und die Anzahl betroffener Adressen angezeigt.

#### Buchungstabelle öffnen
Zeigt alle Buchungen in einer Tabelle an.


### Spiele

#### Liquidierte Spiele endgültig löschen
Diese Funktion löscht die liquidierten Spiele inkl. aller Ausleihen und statistischen Daten. **Dies ist nicht zu empfehlen. Verwenden Sie stattdessen die Funktion Nummern liquidierter Spiele freigeben im Spiele-Fenster**.

#### Spiele-Fotos Cache löschen
Zu jedem Spielfoto wird automatisch ein kleines Bild in C:\Lupo_Daten\Spiele-Fotos\thumbs gespeichert. Diese Funktion leert den Ordner, damit alle Bilder neu generiert werden.

#### Spiele-Fotos prüfen
Prüft die Dateien im Ordner Spiele-Fotos. Fotos, zu welchen kein Spiel mehr existiert, werden in den Unterordner **deleted** verschoben.

#### Leere Spielnummern finden
Findet alle unbenutzten Nummern zwischen 1 und der grössten, bereits vergebenen. Die gefundenen freien Nummern werden der **manuellen Barcode-Druckliste** hinzugefügt.

#### Spiel-Inventur
Öffnet ein Fenster zum Inventarisieren der Spiele, idealerweise durch Einscannen. Je nach Spielstatus (gefunden, fehlt, liquidiert, lange nicht ausgeliehen) wird ein anderer Sound abgespielt.

Im Inventur-Fenster stehen weitere Funktionen zur Verfügung:

| Funktion | Beschreibung |
|---|---|
| Ausgeliehene Spiele bestätigen | Markiert alle ausgeliehenen Spiele als vorhanden |
| Lagerort automatisch neu setzen auf | Beim Einscannen wird der eingetragene Lagerort gesetzt |
| Beim Einscannen automatisch Liqu-Datum setzen | Eingescannte Spiele werden liquidiert, optional nur, wenn die letzte Ausleihe mehr als x Jahre zurückliegt |
| Inventar-Zusammenfassung | Zeigt die Zahlen der Inventur an |
| Alle Inventur-Daten löschen | Setzt die Inventur zurück, um eine neue zu beginnen |

Der Rückgabedatum-Ferien-Rechner befindet sich neu in den Einstellungen im Register [Ferien](/einstellungen/allgemeine-einstellungen/ferien).

#### Online-Spieledatenbank herunterladen
Lädt die aktuelle Liste der Online-Spieledatenbank herunter. Sie wird beim Erfassen neuer Spiele verwendet.

#### Spieltabelle öffnen

Zeigt alle Spieldaten in einer Tabelle an. Sie können die Daten **sortieren** und mit dem Menübefehl **Suchen und Ersetzen** mehrere Zeilen auf einmal verändern.

#### Ausleihtabelle öffnen
Zeigt alle Ausleihen in einer Tabelle an.


### LUPO_Daten.accdb

#### Windows-Explorer starten
Öffnet den Windows-Explorer und zeigt den LUPO-Datenordner **(C:\Lupo_Daten)** an. Der Windows-Explorer wird zum Kopieren und Verwalten von Dateien verwendet.

#### Abfrage ausführen / SQL-Datei ausführen
Führt eine SQL-Abfrage bzw. eine SQL-Datei direkt in der Datenbank aus, z. B. auf Anweisung des Supports.

#### Verknüpfte Tabellen anzeigen
Zeigt, mit welcher Datendatei die Tabellen verbunden sind.

#### Reparieren und komprimieren
Repariert und verkleinert die Datendatei. Dafür darf kein anderer PC im Netzwerk LUPO geöffnet haben.

#### Tabellen-Editor
Mit dem Tabellen-Editor kann jede im LUPO verwendete Tabelle angezeigt und deren Inhalt verändert werden.

![tabellen-editor](../../images/tabellen-editor.png)

### Oberfläche
![oberflaeche](../../images/lupo-admin-oberflaeche.png)

Hier können die Hintergrundfarbe und die Grafikdatei (Übersicht-Logo) in der Übersicht definiert werden. Die ideale Abmessung der Grafikdatei ist **394 x 382** Pixel (Breite x Höhe).

Mit **Fragen, ob LUPO wirklich beendet werden soll** erscheint beim Schliessen von LUPO wieder eine Sicherheitsfrage.

Das **Microsoft Office 2010 Farbschema** wirkt nur mit Access 2010. So sieht das Fenster mit Silber aus:

![oberflaeche-silver](../../images/oberflaeche-silver.png)

### Übersetzung
![uebersetzung](../../images/lupo-admin-uebersetzung.png)

#### Sprache wechseln
Mit diesem Befehl werden alle sprachbasierten Texte neu initialisiert. Einstellungen, welche einen Text enthalten (z. B. der Infotext für den Spielinhalt), werden mit dem Standard überschrieben. Um nur die Sprache der Oberfläche zu wechseln nutzen Sie die entsprechende Funktion in den Einstellungen (Reiter Diverses).

#### Benutzerdefinierte Texte
Mit dieser Funktion können Texte und Wörter umbenannt werden, z.B. wenn anstelle von Tragtasche das Wort Stofftasche angezeigt werden soll. Achten Sie auf die exakte Schreibweise. Es muss immer der gesamte Text eingetragen werden, das Beispiel unterhalb ändert nur den Text Tragtasche im Ausleihfenster, aber nicht Häkchen ‚Tragtasche' anzeigen in den Einstellungen.

![benutzerdefinierte-texte](../../images/benutzerdefinierte-texte.png)

#### Translation Tools
Für Übersetzer der Software nützliche Funktionen und Listen.

### Barcode / POS-Printer
![pos-printer](../../images/lupo-admin-pos-printer.png)

#### Barcode
Scanner von Datalogic (Touch / QuickScan Mobile / Gryphon) können so programmiert werden, dass die LUPO Steuerzeichen für Barcodes ($=preamble, %=postamble) automatisch beim Scannen eines Barcodes gesendet werden. Für andere Scanner, die diese Funktion nicht unterstützen, können diese Steuerzeichen direkt in den Barcode kodiert werden.

Mit dem Barcode-Handler kann das Verhalten von LUPO beim Verarbeiten von gescannten Barcodes definiert werden. Ist Freier Code gesetzt, können beliebige Codes mit einem Kunden oder Spiel gepaart werden (z.B. der EAN Produktecode eines Spieles oder der Migros-Cumulus Strichcode zur Identifikation des Kunden). In diesem Modus muss der Barcodescanner so konfiguriert werden, dass neben dem $ auch noch das Zeichen X als Preamble gesendet wird.

Der Knopf <span class="btn-lupo">Barcode-Befehle anzeigen</span> druckt die verfügbaren Barcode-Befehle auf Etiketten im Format Zweckform 3664 (LUPO-Standardgrösse).

#### Bondrucker
Wird der Bondrucker synchron angesteuert (Syncmode=True), dann ist das LUPO während des Druckvorgangs blockiert. Verwenden Sie diese Option nur, wenn Probleme mit der asynchronen Ansteuerung auftreten.

Mit **EPSON POS-Printer mit OposPrintBridge.exe ansteuern** wird der EPSON-Bondrucker über das Hilfsprogramm OposPrintBridge.exe angesteuert. Dies ist bei 64-Bit-Access nötig, da es das OCX von EPSON nur in 32 Bit gibt (siehe [EPSON Bondrucker](/installation/epson-bondrucker)).

Wird von einem Computer ohne Bondrucker ein Bon gedruckt, landet dieser in einer Warteschlange, welche vom PC mit angeschlossenem Bondrucker in einem bestimmten Intervall abgefragt wird. Bei einem kleinen Abfrageintervall (< 1000ms) kann das System spürbar träge werden, bei einem grossen Wert (>5000ms) dauert es zu lange vom Befehl zum Drucken des Bons bis zur tatsächlichen Ausgabe. Ein guter Wert ist 1500ms.

Der Knopf <span class="btn-lupo">TEST-printout full ASCII</span> druckt einen Bon mit dem gesamten Zeichensatz des Bondruckers. Diese Funktion ist hilfreich, wenn Sonderzeichen wie z.B. Umlaute falsch dargestellt werden.

Die **SetupPOS** Software für einen EPSON oder Bixolon Bondrucker kann durch Drücken des entsprechenden Knopfes gestartet werden. Eine detaillierte Anleitung zum Konfigurieren der OPOS-Druckertreiber entnehmen Sie bitte der separaten Anleitung.

### Diverses
![diverses](../../images/lupo-admin-diverses.png)

#### Datensicherung
Die Datensicherungsdatei (LupoSave2014-08-11_10-41.rar), welche am eingestellten Ort (z.B. der Laufwerksbuchstabe des USB-Sticks) gespeichert wird, ist stets eine Kopie der zuvor im Backup-Arbeitsverzeichnis erstellten Sicherung.

Ohne einen eingetragenen Wert wird der Ordner C:\\Lupo13\backup verwendet. Es kann ein beliebiger verfügbarer Pfad eingetragen werden, z.B. ein Dropbox- oder OneDrive Ordner, um so die Sicherungs-Dateien automatisch neben der USB-Stick Sicherung noch Ihrem Cloud-Storage Account hinzuzufügen.

Unter Run Shell Command kann ein benutzerdefiniertes Script, z. B. ein Batch (.bat) oder eine VBScript-Datei (.vbs) definiert werden. Ist ein Pfad zu einer Datei eingetragen, so wird dieser Befehl beim Sichern ausgeführt anstelle der LUPO Sicherung per WinRAR.

Der erste Knopf hinter dem Textfeld kann zu Testzwecken das Script ausführen, der zweite öffnet es in einem Texteditor.

#### Bildersuche
Diese Adressen (**Google Images Search**, **Google Video Search**) werden im Browser geöffnet, wenn im Spielfenster die Web-Suche nach Bildern bzw. Erklärvideos gestartet wird. Es können die Platzhalter %LANGUAGE%, %NAME% und %HERSTELLER% verwendet werden.

#### Grafikprogramm
Das Grafikprogramm, mit welchem Bilddateien geöffnet werden, wenn auf den entsprechenden Button geklickt wird. Geben Sie den ganzen Pfad zur ausführbaren Datei an.

#### Serienbrief
Die Word-Vorlagendatei für den Serienbrief (siehe [Adressen](/statistik-listen/adressen#serienbrief-in-word)).

#### Access Sicherheitsmeldung entfernen
Trägt den LUPO-Ordner als vertrauenswürdigen Speicherort ein, damit beim Start keine Sicherheitsmeldung erscheint (siehe [Fehlermeldungen](/anhang/fehlermeldungen#sicherheitsmeldung-beim-start)).


### Experimentell
![diverses](../../images/lupo-admin-experimentell.png)


Hier befinden sich Funktionen, welche noch getestet werden, z. B. Darstellung für Screenreader optimieren, beim Ausleihen nach dem EAN-Code des Spiels fragen, Zip-Dateien mit PowerShell erstellen oder eine QR-Rechnung (QR-Bill) erstellen und senden. Diese Optionen sollten nur nach Rücksprache mit dem Support aktiviert werden.

### Entwicklung
Hier sind für Entwickler und Programmierer gedachte Funktionen enthalten (Debug-Modus, Log-Datei, Kontenplan bearbeiten usw.).

### Startdateien (für Fortgeschrittene)

Liegt im LUPO-Programmordner (**C:\Lupo13**) oder im Datenordner (**C:\Lupo_Daten**) eine Datei **startup.cmd**, so wird sie beim Start von LUPO ausgeführt. LUPO wartet, bis sie beendet ist. Eine Datei **startup.sql** wird beim Start nach dem Öffnen der Daten ausgeführt. Sie kann mehrere SQL-Anweisungen enthalten, jede Anweisung endet mit einem Semikolon am Zeilenende. Damit können z. B. Einstellungen auf mehreren Computern gleich gesetzt werden.

!! SQL-Anweisungen verändern die Daten direkt und ohne Rückfrage. Diese Funktion sollte nur nach Rücksprache mit dem Support verwendet werden.
