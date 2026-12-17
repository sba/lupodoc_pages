---
title: 'Spiele ausleihen'
taxonomy:
    category:
        - docs
visible: true
---

Die Spiele, welche Sie ausleihen, werden der Spielliste des aktuellen Kunden hinzugefügt.

#### Ausleihen Button

Leiht das in das Spielnummerfeld eingetragene Spiel aus. Klicken Sie dazu auf den <span class="btn-lupo">Ausleihen</span> Button oder drücken Sie die <kbd>Enter</kbd>-Taste.

Falls Sie mit Barcodes arbeiten, kann beim Einscannen irgendein Feld im Ausleihfenster aktiv sein. Der Cursor muss vor dem Scannen nicht in das Spiel-Suchfeld gesetzt werden. Statt der Nummer kann auch der Spielname eingetippt werden.

! **Verhalten der Enter-Taste**  
! Ob Spiele mit <kbd>Enter</kbd> ausgeliehen oder zurückgenommen oder immer ausgeliehen werden kann unter **Einstellungen → Ausleihen → [Spiele Ausleihen / Zurücknehmen](/einstellungen/allgemeine-einstellungen/ausleihen#spiele-ausleihen-zurücknehmen)** definiert werden.

#### Einschränkung Anzahl Spiele

Die maximale Anzahl Spiele und / oder eSpiele pro Kunde kann eingeschränkt werden. Die Anzahl ist beim Abo vorgegeben und wird beim Verkauf eines solchen beim Kunden gespeichert. Beim Überschreiten der definierten Anzahl erscheint folgende Meldung:

![max-spiele](../../images/max-spiele.png)

#### Spezial-Ausleihe

Mit Hilfe einer Spezial-Ausleihe kann ein Spiel mit einer **veränderten Ausleihdauer und einer veränderten Gebühr** in einem Schritt ausgeliehen werden.

Durch Drücken auf den Knopf <span class="btn-lupo">Spezial-Ausleihe</span> oder wenn das Häkchen **Spezial-Ausleihe** aktiviert ist, wird vor der Spielausleihe folgendes Fenster angezeigt. Knopf und Häkchen sind nur sichtbar, wenn in den Einstellungen die Spezial-Ausleihe eingeschaltet ist.

![ausleihoptionen](../../images/ausleihoptionen.png)

Die zur Auswahl stehenden Spezial-Ausleihen können in den Einstellungen definiert werden. Ist nur eine aktive Spezial-Ausleihe definiert, so wird diese beim Ausleihen automatisch angewandt und das Fenster nicht angezeigt.

Spezial-Ausleihen können auch automatisch für eine Kundengruppe oder ein Abo gelten. Ist dabei eine maximale Anzahl Spiele definiert und erreicht, so erscheint ein Hinweis und für die weiteren Spiele gilt die normale Ausleihe. Wird eine Spezial-Ausleihe manuell gewählt, deren Höchstzahl erreicht ist, erscheint eine Warnung.

#### Einzelteil Ausleihe

Wenn beim Spiel die Eigenschaft Einzelteil gesetzt ist, erscheint beim Ausleihen folgender Dialog:

![einzelteile](../../images/einzelteile.png)

Geben Sie die Anzahl Stück ein und drücken Sie <span class="btn-lupo">Ausleihen</span>. Die Spielgebühr wird mit der Stückzahl multipliziert und dem Kunden verrechnet. Die Anzahl wird ins Spielkind-Memo geschrieben.

#### Stempeldatum manuell ändern

Manchmal ist es notwendig, das Rückgabedatum zu verändern, ohne das Spiel zu verlängern (eine Verlängerung ist normalerweise kostenpflichtig). Ein Doppelklick auf das Ausleih- oder Rückgabedatum oder auf den Spielnamen in der Spielliste öffnet das Fenster **Ausleihdaten manuell ändern**:

![stempeldatum-manuell-aendern](../../images/stempeldatum-manuell-aendern.png)

Nachdem Sie das Rückgabedatum verändert haben, wird das Mahndatum automatisch neu berechnet.

Im Fenster werden zudem die Mahnstufe, das Mahndatum, ob das Spiel verlängert wurde, ob eine Erinnerung gesendet wurde, die verwendete Spezial-Ausleihe und die total verrechnete Spielgebühr angezeigt. Im Feld **Bemerkung Ausleihe** kann eine Notiz zu dieser Ausleihe erfasst werden. Die Bemerkung wird im Ausleihfenster hinter dem Spielnamen angezeigt. Wird ein reserviertes Spiel ausgeliehen, so wird die Bemerkung der Reservation automatisch als Ausleihbemerkung übernommen.

Aktivieren Sie **Alle Spiele mit diesem Rückgabedatum ändern**, um die restlichen Ausleihdaten des aktuellen Kunden auch anzupassen. Hat ein Spiel eine spezielle Mahnfrist, so wird dies berücksichtigt.
