---
title: Buha Einführung
taxonomy:
    category:
        - docs
visible: true
---

Die in LUPO integrierten Buchhaltungsfunktionen genügen, um eine einfache Vereinsbuchhaltung zu führen. Dieser Programmteil will keiner professionellen Buchhaltung Konkurrenz machen. Mit den gebotenen Möglichkeiten können Sie eine korrekte Buchhaltung erstellen. Genügt dies nicht, können die LUPO Daten von einem professionellen Buchhaltungsprogramm übernommen werden.

Es wird immer davon ausgegangen, dass der Kunde etwas zahlen muss. Wenn dies nicht der Fall ist, muss der Betrag negativ eingegeben werden.

#### Buchungsarten

##### Automatische Buchungen

Wie Ausleihgebühren, Mahnungen, Reservationskosten, Verlängerungen.

##### Manuelle Buchungen im Fenster Spiele ausleihen und zurücknehmen

Wie Verkauf von Spiel an Kunde, Kosten für Reparaturen verursacht durch Kunde, ... (Fenster **Einnahmen und Rückerstattungen**). Diese Buchungen beziehen sich auf den angezeigten Kunden.

##### Manuelle Buchungen aus dem Fenster **Übersicht → Buchhaltung → Manuell buchen**

Ähnlich wie die manuellen Buchungen im Ausleihfenster, ausser dass aus anderen vordefinierten Buchungssätzen ausgewählt werden kann. Vorgeschlagen wird die Ludothek-Adresse, es kann aber auch eine andere Adresse gewählt werden (jede Buchung muss mit einer Adresse verbunden sein). Der Kontostand des Kunden wird dabei nicht verändert.

#### Kunden- und Ausleihkonto

Jeder Kunde hat ein Kundenkonto und ein (optionales) Ausleihkonto. Ein negativer Kontostand bedeutet, dass der Kunde Schulden hat, ein positiver Betrag, dass er ein Guthaben bei der Ludothek hat.

##### Kundenkonto

Der Betrag auf dem Kundenkonto ist meistens negativ oder Null und selten positiv. Alle Buchungen werden auf dieses Konto verrechnet. Ausgenommen davon sind die Ausleih- und Verlängerungsgebühren bei einem positiven Ausleihkontostand. Schulden des Kunden (negativer Kontostand) sind auf dem Debitorenkonto (1100) aufgeführt. Bezahlt der Kunde, wird der Betrag vom Debitorenkonto auf das Tageskassenkonto gebucht.

##### Ausleihkonto

Das Ausleihkonto kann nur einen positiven Stand haben. Es kann «aufgeladen» werden, indem ein Gutschein bzw. eine Gutschriftenkarte eingelöst oder ein Guthaben umgebucht wird (Konto 2031 Vorauszahlung Ausleihkonto). Solange Geld auf dem Ausleihkonto vorhanden ist, werden die Gebühren bei Ausleihen und Verlängerungen diesem Konto abgezogen.

#### Soll und Haben

Zu jeder Buchung sind ein Soll- und ein Habenkonto gespeichert. Das heisst, immer wenn der Inhalt eines Kontos vergrössert wird, muss derselbe Betrag an einem anderen Konto weggenommen werden. Das Sollkonto kann als **Einnahmenspalte**, das Habenkonto als **Ausgabenspalte** verstanden werden.
