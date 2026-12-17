---
title: 'Spiele reservieren'
taxonomy:
    category:
        - docs
visible: true
---

Sie können Spiele auf den im Fenster **Spiele ausleihen und zurücknehmen** angezeigten Kunden reservieren. Geben Sie die Spielnummer in das Feld ein, um dann mit dem <span class="btn-lupo">Reservieren</span> Button die Reservation mit den unterhalb definierten Daten zu speichern.

![spiele-reservieren](../../images/spiele-reservieren.png)

**Spielnummer**  
Die Nummer der Spielfamilie. Verwenden Sie das Spielsuchfenster, um eine Spielnummer aus der Liste auszuwählen. Wurde in der Suche ein bestimmtes Spielkind gewählt, so wird dieses zur Reservation markiert. Liquidierte Spiele können nicht reserviert werden.

**Vorhandene Reservationen der Spielfamilie**  
Zeigt an, ob und von wem das Spiel bereits reserviert ist.

**Reservieren ab**  
Aktuelles Datum (voreingestellt = heute) oder **sofort**. Ab diesem Datum beginnt die Reservation. Wird ein reserviertes Spiel ausgeliehen und das Rückgabedatum liegt zwei Wochen vor diesem Datum, gilt es als nicht reserviert und es erscheint auch keine Meldung beim Ausleihen. Ist ein Spiel mehrmals reserviert, wird die Reservation mit dem ältesten Reservationsdatum zuerst berücksichtigt.

**Reservieren bis**  
Optional. Ist in den Einstellungen die Option **Rückgabedatum bei Ausleihe = Reserviert-Bis Datum** aktiviert, so ergibt dieses Datum beim Ausleihen das Rückgabedatum, auch in Kombination mit Spezial-Ausleihen. Dasselbe Spiel kann mit verschiedenen Daten mehrfach auf denselben Kunden reserviert werden.

**Kosten**  
Die Kosten für die Reservation beim Erstellen der Reservation. Neben diesem kann auch ein Betrag beim Ausleihen des reservierten Spiels verrechnet werden.

**Bemerkung**  
Eine Notiz zur Reservation. Die Bemerkung wird auf den Reservationslisten und im E-Mail angezeigt. Beim Ausleihen des reservierten Spiels wird sie als Bemerkung zur Ausleihe übernommen.

**Ändern / Als weitere Reservation speichern**  
Eine bestehende Reservation kann in der Liste markiert und bearbeitet werden. <span class="btn-lupo">Ändern</span> speichert die Änderungen. Dabei wird gefragt, ob die anderen Reservationen des Kunden auch angepasst werden sollen. <span class="btn-lupo">Als weitere Reservation speichern</span> erstellt mit den geänderten Daten eine zusätzliche Reservation.

**Reservation löschen**  
Löscht die in der Liste markierte Reservation.

**Alle löschen**  
Löscht alle Reservationen des Kunden.

**Ausleihen**  
Leiht das in der Liste markierte reservierte Spiel dem aktiven Kunden aus.

**Bon drucken**  
Druckt den Bon mit den Reservationsdaten, welcher am Spiel befestigt werden kann.

**Liste anzeigen / Liste drucken**  
Zeigt die Liste mit den Reservationen in der Seitenansicht an bzw. druckt sie aus.

**E-Mail senden**  
Sendet dem Kunden eine E-Mail mit den Reservationsdaten. Hat der Kunde keine gültige E-Mailadresse, so wird ein Hinweis angezeigt.

#### Reserviertes Spiel trifft ein

Sobald ein reserviertes Spiel eintrifft, erscheint eine Meldung auf dem Bildschirm:

![reserviertes-spiel-eingetroffen](../../images/reserviertes-spiel-eingetroffen.png)

Wenn Sie diese Meldung mit Ja bestätigen, kann ab jetzt der Mitteilungsbrief (Spiel ist eingetroffen) an den Kunden gedruckt werden. Das Spiel gilt so lange als reserviert, wie in den **Einstellungen → [Ausleihen](/einstellungen/allgemeine-einstellungen/ausleihen)** eingetragen ist.

Falls ein Bondrucker angeschlossen ist, kann jetzt ein Bon mit Informationen zur Spielreservation ausgedruckt und am Spiel befestigt werden.

![bon-drucken ](../../images/bon-drucken.png)

Die Reservationen des Kunden werden auch direkt im Ausleihfenster angezeigt (siehe [Ausleihen und zurücknehmen](/spiele-ausleihen/ausleihen_zurucknehmen#buchungen-und-reservationen-des-kunden)).
