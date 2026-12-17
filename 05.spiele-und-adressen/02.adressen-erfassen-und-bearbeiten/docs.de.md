---
title: 'Adressen erfassen und bearbeiten'
taxonomy:
    category:
        - docs
visible: true
---

Das Fenster **Adressen** können Sie mit der **Übersicht** oder dem **Menüband** öffnen.

![adressen-erfassen-bearbeiten](../../images/adressen-erfassen-bearbeiten.png)

#### Adressen suchen

Tippen Sie die Adressnummer oder einen Teil des Nachnamens in das gelbe Suchfeld ein. Auf der rechten Seite im Fenster wird die gefundene Adresse angezeigt. Ist der Suchbegriff nur ein oder zwei Zeichen lang, so werden nur Namen gefunden, welche damit beginnen.

#### Mitarbeiterin

Wenn das Feld angewählt ist, dann ist die Adresse eine Mitarbeiterin. Eine Mitarbeiterin zahlt z. B. keine Spielgebühren (wenn so eingestellt). Nur Mitarbeiterinnen können bei den **Arbeitszeiten** erfasst werden.

#### Kürzel

Das Kürzel / Visum der Mitarbeiterin welches bei der Spielausleihe, Rückgabe oder Buchung angezeigt wird. Ist nichts eingetragen, wird das Kürzel automatisch aus den Initialen erstellt.

#### Gönner/Vereinsmitglied

Kennzeichnet Gönner oder Mitglieder des Vereins. Das Häkchen dient z. B. zum Filtern der Adressliste.

#### Haftungserklärung akzeptiert

Der Kunde hat die Haftungserklärung der Ludothek akzeptiert. Ist in den Einstellungen definiert, dass die Haftungserklärung zum Ausleihen akzeptiert sein muss, können ohne dieses Häkchen keine Spiele ausgeliehen werden.

#### Kein gültiges Abo zum Ausleihen nötig

Der Kunde kann auch ohne gültiges Abo Spiele ausleihen (z. B. Schulen oder Institutionen).

#### Bon nicht drucken

Beim Bezahlen wird für diesen Kunden kein Bon gedruckt.

#### Keine Mahngebühr verrechnen

Falls bei gewissen Kunden (z. B. Institutionen) keine Mahngebühr verrechnet werden soll, kann dies hier definiert werden.

#### Keine Werbung

Falls der Kunde keine Werbe-Newsletter auf seine E-Mailadresse wünscht.

#### Anzahl Spiele / Anzahl eSpiele

Falls die maximale Anzahl ausgeliehener Spiele (pro Kunde) beschränkt ist, dann kann dies mit den Feldern Az. Spiele und Az. e-Spiele erreicht werden. Das Feld Az. Spiele ist die Gesamtanzahl und enthält die eSpiele. Ist nur bei Az. e-Spiele etwas eingetragen, sind nur diese beschränkt und es können beliebig viele andere Spiele ausgeliehen werden.

!! Die Az. Spiele können beim Abo vordefiniert werden. Wird dem Kunden ein Abo verkauft, dann werden die Zahlen zum Kunden **kopiert**. Nachträgliche Änderungen in der Abo-Definition wirken sich nicht auf Kunden mit bereits zuvor erfassten Abos aus.

#### Konto

Das Konto des Kunden. Ist der Kontostand negativ, hat der Kunde bei der Ludothek Schulden. Der Kunde kann auch einen positiven Kontostand haben (Er hat eine Vorauszahlung geleistet und somit ein Guthaben). Der Button **Buchungen anzeigen** zeigt ein Fenster mit allen Buchungen des Kunden an.


!! Änderungen am Kontostand verursachen keine Buchung im Journal. Um den Kontostand korrekt zu ändern, muss dies mit einer Buchung im Fenster **Einnahmen und Rückerstattungen** (im Ausleihfenster) oder **Manuell buchen** erledigt werden.

#### Ausleihkonto

Das Ausleihkonto kann keinen negativen Kontostand haben. Solange ein positiver Ausleihkontostand vorhanden ist, werden die Spielgebühren (beim Ausleihen und Verlängern) abgebucht.

#### Kinder

In dieses Feld können die Kinder mit Vorname und Geburtsdatum / Jahrgang oder die Anzahl Familienmitglieder eingegeben werden.


! **Einstellung**  
! Falls Sie die Kinder der Familie nicht erfassen möchten oder nur die Anzahl Familienmitglieder, so kann dies unter **Einstellungen → [Diverses](/einstellungen/allgemeine-einstellungen/diverses)** ausgeblendet werden.

#### Neue Adresse

Beim Erfassen einer neuen Adresse wird automatisch die nächstgrössere Nummer vorgeschlagen, jedoch kann auch eine andere, nicht bereits vergebene Nummer der neuen Adresse zugeteilt werden.

#### Weitere Felder und Knöpfe

| Feld / Knopf | Funktion |
|---|---|
| Abo-Kaufdatum, eSpiel-Abo | Kaufdatum des Abos und Enddatum des eSpiel-Abos |
| Bezirk | Optionales Feld, wird in den Einstellungen (Register Diverses) eingeblendet |
| Tragtasche | Der Kunde hat eine Tragtasche der Ludothek |
| keine Werbung | Der Kunde wünscht keine Werbe-Newsletter per E-Mail |
| Barcode paaren | Verbindet einen beliebigen Barcode (z. B. eine bestehende Kundenkarte) mit der Adresse |
| Abokarten Drucken | Fügt den Kunden der Abokarten-Druckliste hinzu |
| Kunde auf Webseite öffnen | Öffnet das Kundenkonto auf der Ludothek-Webseite (bei Webseiten mit Kundenlogin) |
| Webcode | Nur bei Webseiten auf ludothek.net: zeigt den Code des Kunden für die Anmeldung auf der Webseite und erzeugt auf Wunsch einen neuen (siehe [WebSync](/ludothek-webseite/websync#kundenlogin)) |

#### Adresse Löschen / Wiederherstellen

Adressen können mit **Adresse löschen** gelöscht bzw. deaktiviert werden. Wenn Sie eine Adresse löschen, verschwindet diese aus allen Adresslisten. Sie wird aber nur komplett aus der Datenbank gelöscht, wenn mit dieser Adresse nie ein Spiel ausgeliehen wurde, ansonsten wird die Adresse nur versteckt (aus statistischen Gründen).

Versteckte Adressen können Sie anzeigen, indem Sie den Knopf <span class="btn-lupo">Nur&nbsp;gelöschte&nbsp;Adressen&nbsp;anzeigen</span> unterhalb der Suchliste drücken. Um die Adresse wiederherzustellen drücken Sie den Knopf <span class="btn-lupo">Adresse&nbsp;wiederherstellen</span>.

#### Datenschutz: Alte Adressen löschen

Aus Gründen des Datenschutzes sollten Adressen von Kunden, welche schon lange nicht mehr in der Ludothek waren, gelöscht werden. Im Bereich **Datenschutz** wird bei **Löschen wenn inaktiv seit mehr als:** festgelegt, nach wie vielen Jahren (bis zu 10 Jahre) eine Adresse als inaktiv gilt. Mit <span class="btn-lupo">Alte Adressen löschen (Vorschau)</span> werden die betroffenen Adressen zuerst angezeigt und können dann gelöscht werden.

Nicht gelöscht werden Adressen, welche neuer sind, Schulden oder Guthaben haben oder bei welchen **Kein gültiges Abo zum Ausleihen nötig** gesetzt ist.

#### Adresse endgültig löschen

Eine als gelöscht markierte Adresse wird mit <span class="btn-lupo">Adresse endgültig löschen</span> komplett aus der Datenbank entfernt. Die Ausleihen und Buchungen bleiben für die Statistik erhalten und werden der Ludothek-Adresse zugeordnet. Reservationen, Kinder und Arbeitszeiten der Adresse werden gelöscht. Auch im [LUPO-Admin](/anhang/lupo-admin) steht eine Funktion zum endgültigen Löschen der Adressen zur Verfügung.

#### Automatische Prüfung auf doppelte Adressen

Wenn Sie eine Adresse erfassen und Name, Vorname und Strasse der neuen Adresse identisch mit einer bereits gespeicherten Adresse sind, erscheint bereits während der Eingabe der Daten folgende Meldung:

![adress-duplikat](../../images/adress-duplikat.png)
