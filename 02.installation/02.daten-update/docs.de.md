---
title: 'Daten Update'
taxonomy:
    category:
        - docs
visible: true
---

## Daten einer alten LUPO Installation übernehmen

LUPO 2026 kann nicht mit den Original-Daten einer Vorgängerversion arbeiten. Deshalb muss die Daten-Datei einmalig ins aktuelle Datenbank-Format (accdb-Datei) konvertiert werden.
Starten Sie dazu das LUPO Update Programm (Windows-Taste <kbd>⊞</kbd> drücken, dann nach LUPO Daten-Update suchen):

![daten-konvertieren](../../images/tabellen-konvertieren.png)

Normalerweise müssen hier keine Einstellungen angepasst werden. Klicken Sie auf <span class="btn-lupo"> Tabellenupdate STARTEN</span>, um den Vorgang auszuführen.
Erscheint nachstehende Meldung und Sie bestätigen diese mit <span class="btn-lupo">Ja</span>, dann wird eine bereits vorhandene LUPO 2026 Daten-Datei überschrieben.

![tabelle-konvertieren-warning](../../images/tabellen-konvertieren-msg-warning.png)

!! Beachten Sie das Updateprotokoll. Dort werden allfällige Probleme oder Fehler aufgelistet. Da LUPO 2026 die Daten teilweise etwas anders speichert als bisher, kann es vorkommen, dass einige Datensätze nicht importiert werden können. Dabei handelt es sich meistens um verwaiste und somit nicht mehr benötigte Daten (z. B. enthält die Tabelle ‚Adressen Kinder‘ oftmals solche Datensätze).

Nun sollten Sie das LUPO-Programm starten und kontrollieren, ob Ihre Daten übernommen wurden und ob es sich dabei um die aktuelle Datenbank handelt.

!!! Überprüfen Sie, ob auch wirklich alle alten LUPO 10/11/12 Desktop-Verknüpfungen entfernt wurden. Falls die alte Version beim Start von Windows automatisch gestartet wurde, muss die Verknüpfung im Autostart-Programmordner angepasst werden.

## Neue Felder bei einem Update

Bringt ein LUPO-Update neue Felder in der Datenbank mit, so werden diese beim Start von LUPO automatisch der Daten-Datei hinzugefügt. Dazu muss das Daten-Update Programm nicht ausgeführt werden.
