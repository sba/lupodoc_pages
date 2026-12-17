---
title: Diverses
taxonomy:
    category:
        - docs
visible: true
---

![diverses](../../../images/diverses.png)

#### Datensicherung

Tragen Sie beim **Sicherungspfad** den kompletten Pfad mit Laufwerk ein. Beim Erstellen einer Datensicherung wird die USB-Sicherungsdatei (rar-Archiv) an diesem Ort gespeichert. Ohne Häkchen bei **Vor dem Sichern auf Speichermedium eine Meldung zur Bestätigung anzeigen** wird beim Sichern über das Beenden-Fenster keine Meldung mit der Info „USB-Stick an Laufwerk E: anschliessen" angezeigt. Diese Meldung kann deaktiviert werden, wenn das Speichermedium immer verfügbar ist, z. B. bei einer Sicherung auf eine stets angeschlossene externe Harddisk.

Weitere Optionen:

| Option | Bedeutung |
|---|---|
| Jeder Sicherung auf dem USB-Stick einen anderen Namen geben | Ältere Sicherungen werden nicht überschrieben |
| Automatisch eine Sicherung beim Beenden von LUPO erstellen | Beim Beenden wird automatisch gesichert (gilt für diesen Computer) |
| Automatisch jeden Monat ein komplettes Backup erstellen | Ist die letzte komplette Sicherung älter als einen Monat, so ist im Fenster **Ausleihtag abschliessen** das Häkchen **Komplettes Backup** automatisch gesetzt |

Siehe auch [Datensicherung](/anhang/datensicherung).

#### Adressengruppe / Anreden

Im Adressfenster stehen Ihnen die durch ein Semikolon getrennten Einträge zur Auswahl. Im Feld Adressgruppe sowie im Feld Anrede (im Adressfenster) kann anstelle einer Vorgabe auch ein freier Text erfasst werden.

#### Feld «Bezirk» anzeigen

Blendet im Adressfenster das Feld Bezirk ein.

#### Kinder-Tabelle anzeigen

Hier definieren Sie, ob und wenn ja, welche Informationen Sie beim Kunden erfassen möchten: nur den Jahrgang der Kinder, das Geburtsdatum der Kinder oder nur die Anzahl der Familienmitglieder.

#### Ludothek-Adresse

Hier muss die Adresse der Ludothek ausgewählt sein. Alle System-Buchungen (z. B. Tagesabschluss) werden diesem Datensatz zugeordnet.

#### Sprache

Wählen Sie, ob die Texte in LUPO auf Deutsch, Französisch, Italienisch oder Englisch angezeigt werden. Die Sprache wird ohne Neustart gewechselt. Texte von Access selbst (z. B. Meldungen von Access oder das Menüband «Datei») erscheinen in der Sprache der installierten Access-Runtime.

#### Währung

Bei **Währungs-Abkürzung** stehen Fr., € und TZS (Tansania-Schilling) zur Auswahl.

#### Tagesabschluss und Kassenstock

Beim Drucken des Tagesjournals nach der Tagesabschlussbuchung werden so viele Exemplare ausgedruckt, wie bei **Anzahl Ausdrucke Tagesjournal** eingestellt. Mit **Tagesjournal nach dem Buchen drucken**, **Liste aller Buchungen drucken** und **Liste aller Ausleihen und Rückgaben drucken** wird festgelegt, welche Häkchen im Fenster Tagesabschluss buchen standardmässig gesetzt sind.

Definieren Sie bei **Vorgeschlagene Buchung beim Tagesabschluss**, was standardmässig mit den Tageseinnahmen geschehen soll (kein Übertrag an Hauptkasse, Tageseinnahmen an Hauptkasse oder auf Tageskassenstock buchen). Der Betrag, welcher an die Hauptkasse gebucht wird, kann bei jedem Tagesabschluss beliebig angepasst werden. Bei **Tageseinnahmen buchen an Konto** kann statt der Hauptkasse (1001) auch das Bankkonto (1009) gewählt werden. **Kassenstock nach Tagesabschluss** ist der Betrag, welcher in der Tageskasse bleiben soll.

Bei der vereinfachten Darstellung der Einnahmen und Ausgaben wird im Tagesjournal nur der Saldo der einzelnen Konten angezeigt, sonst werden auch das Soll und Haben ausgegeben.

Mit **Buchungen an dieses Konto auflisten** werden im Tagesjournal die Buchungen auf das gewählte Konto separat aufgeführt (z. B. TWINT).

Die beiden Optionen **Übersicht: Tageseinnahmen-Summe ...** bestimmen, ob die Tageseinnahmen in der Übersicht nach dem Tagesabschluss auf 0 gesetzt werden und ob nur die Einnahmen der Tageskasse (ohne TWINT) gezählt werden.

#### Buchhaltung

Ist **Beim Stornieren die Buchung nie löschen** aktiviert, so wird eine Buchung immer mit einer Gegenbuchung storniert. Sonst wird eine Buchung, welche noch in keinem gespeicherten Tagesjournal enthalten ist, beim Stornieren gelöscht.
