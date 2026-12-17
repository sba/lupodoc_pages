---
title: 'Datensicherung'
taxonomy:
    category:
        - docs
visible: true
---

## Backup erstellen

Standardmässig speichert LUPO alle Benutzer-Daten im Ordner **C:\\Lupo_Daten**. In diesem Verzeichnis sind die Datenbank **Lupo13_Daten.accdb**, die Logo-Dateien, Spiel-Fotos und Spielanleitungen abgelegt. Die Datensicherung, welche beim Beenden (Fenster **Ausleihtag abschliessen**) durchgeführt wird, enthält nur die Daten-Datei, ausser das Häkchen **Komplettes Backup** ist gesetzt. Eine Sicherung kann auch jederzeit manuell erstellt werden. Klicken Sie dazu im Menüband auf den Knopf Datensicherung:

![datensicherung](../../images/ribbon_sicherung.png)

![datensicherung](../../images/datensicherung.png)

Im Fenster wird angezeigt, wann die letzte Datensicherung und das letzte komplette Backup erstellt wurden. Bei **Sicherung speichern unter** steht der in den Einstellungen definierte Sicherungspfad (z. B. USB-Stick); mit dem Knopf daneben wird der Ordner im Explorer angezeigt. <span class="btn-lupo">Jetzt sichern!</span> startet die Sicherung.

Die ausgewählten Dateien werden komprimiert in einem RAR-Archiv gespeichert. WinRAR wird mit dem LUPO-Setup installiert. Um den Inhalt von RAR-Dateien auf einem anderen PC zu extrahieren, kann die Software [WinRAR](https://www.rarlab.com/) (Shareware) verwendet werden.

#### Komplettes Backup

Sichert alle Dateien im Ordner **[Lupo_Daten]** sowie alle Unterverzeichnisse und deren Dateien (rekursive Sicherung). Nicht gesichert werden die Ordner **deleted** und **thumbs** im Ordner Spiele-Fotos (gelöschte Fotos und verkleinerte Vorschaubilder) sowie weitere accdb-Dateien.

Ist in den Einstellungen → [Diverses](/einstellungen/allgemeine-einstellungen/diverses) die Option **Automatisch jeden Monat ein komplettes Backup erstellen** aktiviert, so wird das Häkchen **Komplettes Backup** beim Beenden einmal im Monat automatisch gesetzt.

Im Backup-Arbeitsverzeichnis (**C:\Lupo13\Backup**) werden grosse Sicherungen (über 20 MB), welche älter als drei Monate sind, automatisch gelöscht.

#### HTML-Sicherung beim Schliessen des Ausleihfensters

Beim Schliessen des Fensters **Spiele ausleihen und zurücknehmen** werden die Ausleihen und Rückgaben, die Buchungen und die neuen Adressen des Tages zusätzlich als HTML-Dateien gespeichert, für jedes Jahr in einem eigenen Ordner im Backup-Arbeitsverzeichnis (z. B. **C:\Lupo13\Backup\Html_2027**). Die Dateinamen enthalten das Datum (z. B. **Aus_Rueck_2027_01_15.html**, **Journal_2027_01_15.html**). Diese Dateien können ohne LUPO im Browser oder in Excel geöffnet werden, z. B. wenn die Datenbank beschädigt ist. In der Übungsversion werden keine HTML-Sicherungen erstellt.

!!! Um die Backup-Dateigrösse möglichst klein zu halten, sollten nicht mehr benötigte Dateien aus dem Ordner Lupo_Daten gelöscht werden. 


## Backup zurücklesen 

Die Datensicherung kann nicht direkt aus LUPO zurückgelesen werden. Auf diese Funktion wurde bewusst verzichtet, da die aktuellen Daten dabei überschrieben werden. Sie müssen die Sicherung mit dem Programm **LUPO Datensicherung** zurücklesen.

Öffnen Sie dieses durch Drücken der Windows-Taste und anschliessendem Suchen nach **LUPO Datensicherung**:

![lupo-backup](../../images/lupo-backup.png)

Falls die LUPO-Einstellung **Jeder Sicherung auf dem USB-Stick einen anderen Namen geben** aktiviert ist, wird die Sicherungsdatei mit dem Datum und der Uhrzeit im Dateinamen abgespeichert. Solche Dateien haben auf der Festplatte oder dem USB-Stick Dateinamen wie **LupoSave2020-02-10_15-31.rar**

Der erste Button (USB-Stick) öffnet den in LUPO als externes Speichermedium definierten Pfad.

Der zweite Knopf (Smiley) öffnet das lokale Standard-Backupverzeichnis **C:\\Lupo13\Backup**.

Mit dem dritten Knopf (Ordner) wird das Fenster zur Auswahl eines Ordners angezeigt. Wählen Sie z. B. unter „Dieser PC" den USB-Speicherstick mit Ihren Sicherungen.

Wenn im angegebenen Ordner LUPO-Sicherungen vorhanden sind, so werden diese aufgelistet. Wählen Sie eine Datei aus der Liste aus oder klicken Sie auf den Durchsuchen-Knopf, um eine Sicherungsdatei auszuwählen.

Mit <span class="btn-lupo">Datensicherung zurücklesen</span> wird die aktuelle LUPO-Datendatei mit den Daten aus dem RAR-Archiv der Sicherungsdatei überschrieben.


!!! Beim Zurücklesen der Datensicherung wird ein Backup der vorhandenen Datei erstellt, bevor diese überschrieben wird.

!! Es können nur Sicherungen der aktuellen LUPO-Version eingelesen werden. Sicherungen einer früheren LUPO-Version müssen nach dem Zurücklesen mit dem Programm [Daten-Update](/installation/daten-update) ins aktuelle Format konvertiert werden.
