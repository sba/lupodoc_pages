---
title: Bondrucker
taxonomy:
    category:
        - docs
visible: true
---

Der Bon wird mit den von Ihnen ausgewählten Informationen und eingegebenen Texten ausgedruckt. Ein Bon soll den Kunden über seine aktuell ausgeliehenen Spiele informieren und nicht als Kassenzettel gelten.

![bondrucker](../../../images/bondrucker.png)

#### POS-Printer

Wählen Sie hier das von Ihnen verwendete Modell aus: EPSON TM-U220D, TM-T88III, TM-T88IV, TM-T88V, TM-T20, TM-T20II, TM-T20III, TM-T20IV, Bixolon SRP-350 / SRP-350plus oder Metapace T-2 / T-3. Mit <span class="btn-lupo">Test</span> wird ein Testbon gedruckt. Die Installation des Bondruckers ist unter [EPSON Bondrucker](/installation/epson-bondrucker) beschrieben.

Das Modell wird pro PC gespeichert (in der Datei `lupo.ini`). So können im Netzwerk an verschiedenen PCs verschiedene Bondrucker angeschlossen sein.

Druckt LUPO über das Programm `OposPrintBridge.exe` (immer bei 64-Bit-Access), zeigt ein Symbol neben dem Knopf <span class="btn-lupo">Test</span> das Ergebnis des Testdrucks: grüner Haken = gedruckt, Warnzeichen = gedruckt mit Hinweis oder keine Antwort, rotes Kreuz = Fehler. Bei einer Warnung oder einem Fehler erscheint zusätzlich die Meldung des Druckers, z.B. wenn das Papier fehlt.

#### Netzwerkeinstellungen

Falls Sie mit zwei PCs im Netzwerk arbeiten und vom PC ohne Bondrucker auf den anderen gedruckt werden soll, dann muss das Häkchen **Drucken via Netzwerk aktivieren** gesetzt werden. Die Einstellung **An diesem Computer ist ein Bondrucker angeschlossen** muss auf jedem PC im Netzwerk entsprechend gesetzt werden.

#### Logo auf dem Bon

Das Logo wird bei **Logo-Datei** ausgewählt. Es sollte eine monochrome (schwarz/weiss) Bitmap-Datei sein und wird immer auf die volle Breite des Bons ausgedruckt. Eine Änderung des Logos wird ohne Neustart von LUPO übernommen. Soll das Logo verkleinert ausgedruckt werden, so wird dies durch Hinzufügen eines weissen Randes auf der linken und rechten Seite der Grafik erreicht.

#### Text oben (unter dem Logo)

Der Text wird zentriert unter dem Logo ausgedruckt, optional fett. Wenn eine Zeile Text mit grosser Schrift gedruckt werden soll, dann kann als erstes Zeichen ein ^ geschrieben werden.

#### Text am Ende des Bons

Dieser Text wird am Ende des Bons gedruckt. Falls Sie ein zweifarbiges (schwarz/rot) Druckerband verwenden (nur Nadeldrucker), kann der Text in der zweiten Farbe gedruckt werden. Bei einem Thermodrucker kann der Text optional fett ausgegeben werden.


!!!! Die Texte werden zentriert ausgegeben. Möchten Sie den Text links oder rechts ausgerichtet haben, so kann dies durch Auffüllen mit Leerzeichen erreicht werden.

#### Abo Ablauf-Datum anzeigen

Das Datum, an welchem der Kunde sein Abo erneuern muss, wird ausgedruckt.

#### Bezahlten Betrag anzeigen

Wenn der Kunde bezahlt, wird auf dem anschliessend ausgedruckten Bon der bezahlte Betrag ausgewiesen.

#### «Sie wurden bedient von» anzeigen

Der Name der Mitarbeiterin wird auf den Bon gedruckt.

#### Kundenkontostand anzeigen

Der Kundenkontostand wird ausgedruckt. Diese Information sollte nicht ausgedruckt werden, wenn bereits der bezahlte Betrag angezeigt wird.

#### Ausleihkontostand anzeigen

Falls der Kunde Geld auf seinem Ausleihkonto hat, wird der Betrag auf den Bon gedruckt.

#### Liste der ausgeliehenen Spiele anzeigen

Definieren Sie hier die Darstellung der Liste mit den ausgeliehenen Spielen: Spielname und Rückgabedatum auf einer Zeile, Ausleihgebühr, Spielnummer, Ausführung, Leerzeile zwischen den Spielen und den Text über dem Rückgabedatum.

#### Retour-Bon

Bei **Anzahl Ausdrucke des Retour-Bons** wird festgelegt, wie oft der Bon zur Spielkontrolle beim Zurücknehmen gedruckt wird. Mit **Retour-Bon auch drucken bei ! im Spielkind-Memo** wird der Retour-Bon auch gedruckt, wenn das Memo des Spielkindes mit einem Ausrufezeichen beginnt (siehe [Spiele zurücknehmen](/spiele-ausleihen/spiele-zurucknehmen#retour-bon)).

#### Website Kundenlogin-Informationen

Dieser Text wird dem Schlusstext angefügt. Es können die Platzhalter {{ADRNR}} und {{PASSWORT}} verwendet werden, um die Login-Informationen auf den Bon zu drucken. Das kleine grüne Icon oberhalb des Textfeldes lädt den Standard-Text inkl. Platzhalter. 

#### QR-Code

Falls der Bon mit einem Thermodrucker (ausgenommen EPSON TM-T88III) gedruckt wird, besteht die Möglichkeit, einen QR-Code zum Erstellen eines Eintrages im Kalender des Smartphones zu drucken (**iCalendar QR-Code mit Spiele-Rückgabedatum drucken**). Die Uhrzeit des Termins wird aus den Öffnungszeiten im Register [Ferien](/einstellungen/allgemeine-einstellungen/ferien) genommen.

**Bon mit QR-Code:**

![bon-mit-qr-code](../../../images/bon-mit-qr-code.png)

**QR-Code Reader:**

![qr-code-reader](../../../images/qr-code-reader.png)

**Kalendereintrag:**

![kalendereintrag](../../../images/kalendereintrag.png)

Der QR-Code enthält das Rückgabedatum und eine Liste mit den Namen aller ausgeliehenen Spiele des Kunden. Mit **Spielnamen nicht in QR-Code integrieren** wird der Code kleiner. Bei verschiedenen Rückgabedaten wird pro Datum ein QR-Code gedruckt. Unter dem Code kann ein **QR-Code Hinweis** gedruckt werden.

Mit **QR-Code für automatisches Kundenlogin auf Webseite** wird ein QR-Code gedruckt, mit welchem sich der Kunde direkt auf der Webseite der Ludothek anmelden kann (bei Webseiten mit Kundenlogin). Die beiden QR-Codes (Kalender und Kundenlogin) können unabhängig voneinander gewählt und auch beide zusammen gedruckt werden.

Der Code besteht aus einem im iCalendar-Format codierten Termin und kann mit der Kamera bzw. einer QR-Reader-App unter Android und iOS gelesen werden.
