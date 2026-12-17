---
title: 'Kunden- und Ausleihkonto'
taxonomy:
    category:
        - docs
visible: true
---

Jeder Kunde hat zwei Konten, ein Kundenkonto und ein Ausleihkonto. Das Geld auf dem Ausleihkonto wird über das Einlösen eines Gutscheins deponiert und in erster Linie für Ausleihgebühren verwendet. Der Kundenkontostand kann mit dem Knopf Kunde bezahlt auf 0 gesetzt werden, z. B. wenn der Kunde bar bezahlt.

![kontostand](../../images/kontostand.png)

! **Einstellung**  
! Das Feld Ausleihkonto und die Knöpfe <span class="btn-lupo">Gutschein verkaufen</span> und <span class="btn-lupo">Gutschein einlösen</span> können in den **Einstellungen → [Ausleihkonto](/einstellungen/allgemeine-einstellungen/wertkarte-vorauszahlungen)** ein- bzw. ausgeblendet werden. Mit dem Häkchen **Sperren** wird das Ausleihkonto des Kunden nicht belastet, auch wenn Geld darauf ist (wenn in den Einstellungen eingeblendet).

### Kunde bezahlt

![kunde-bezahlt](../../images/kunde-bezahlt.png)

Der Kunde bezahlt 20.00 Fr. Sein Kontostand wird wieder zu 0.00. Bezahlt er einen anderen Betrag, so können Sie diesen in das Textfeld eintragen. Bezahlt er zu wenig, wird diese Zahlung als Teilzahlung, bezahlt er zu viel, als Vorauszahlung im Journal eingetragen.

Normalerweise bezahlt der Kunde in Bar und es wird vom Kunden-Debitorenkonto (1100) in die Tageskasse (1000) gebucht. Wurde das Geld aber z. B. per TWINT oder Überweisung bezahlt, so kann in der Liste **Konto Soll** ein anderes Konto gewählt werden. Es stehen zusätzlich die Konten 1003, 1004 und 1009 zur Auswahl:

| KONTO |  |
| --- | --- | 
| 1000 | Tageskasse |
| 1003 | TWINT |
| 1004 | SumUp |
| 1009 | Bankkonto / Postkonto |
| 2031 | Ausleihkonto (nur wenn das Ausleihkonto in den Einstellungen aktiviert ist) |

Mit dem Ausleihkonto (2031) können Schulden direkt vom Ausleihkonto-Guthaben des Kunden abgebucht werden. Hat der Kunde ein Guthaben auf dem Kundenkonto, so kann dieses auch auf das Ausleihkonto umgebucht werden.

**Rückgeld-Rechner**  
Ist der Rückgeld-Rechner in den Einstellungen aktiviert, so kann im Feld **Kunde gibt** der erhaltene Betrag eingetragen werden. LUPO zeigt dann das Rückgeld an.

**Differenz als Spende verbuchen**  
Möchte der Kunde das Rückgeld der Ludothek schenken, so wird mit diesem Häkchen die Differenz als Spende verbucht.

**Nach dem Bezahlen Bon ausdrucken**  
Falls ein Bondrucker eingerichtet ist, besteht die Möglichkeit, direkt nach dem Bezahlen den Bon auszudrucken. Ist beim Kunden **Bon nicht drucken** gesetzt, wird kein Bon gedruckt.


!!!! Wenn z.B. das Bondrucker-Papier ausgegangen ist, so kann der aktuelle Zustand des Häkchens durch Klicken auf das kleine Diskettenbild gespeichert werden.

### Einnahmen und Rückerstattungen

Mit dem Button <span class="btn-lupo">Einnahmen und Rückerstattungen</span> öffnen Sie das Fenster **Buchung für Kunde**.

In diesem Fenster kann dem Kunden (z.B. für ein verlorenes Spiel) ein Betrag verrechnet oder gutgeschrieben werden.

![buchung-kunde](../../images/buchung-kunde.png)

Die Buchungen, welche Sie erfassen werden dem Kunden- oder Ausleihkonto belastet bzw. gutgeschrieben.

Um dem Kunden eine Gutschrift zu machen, wählen Sie im Auswahlfeld rechts des Betrages **Betrag dem Kundenkonto gutschreiben** oder schreiben Sie eine negative Zahl in das Feld. Das Ausleihkonto kann dabei nicht ins Negative belastet werden.

Im Feld **Buchungstext 2** kann ein Zusatztext erfasst werden, im Feld **Beleg Datum** ein anderes Buchungsdatum. Soll- und Haben-Konto werden mit ihren Bezeichnungen angezeigt.

<span class="btn-lupo">Buchen</span> speichert die Buchung und verrechnet den Betrag dem Kunden. Mit dem Häkchen **Buchungstext ins Memofeld eintragen** wird der Buchungstext ins Kundenmemo übertragen.

! **Einstellung**  
! Die Buchungs-Vorgaben können im Fenster **Übersicht → Buchhaltung → [Buchungstexte bearbeiten](/buchhaltung/buchungstexte-bearbeiten#buchungstext)** definiert werden.

### Liste aller Buchungen

Klicken Sie auf den Reiter **Alle Buchungen**, um die Journaleinträge des aktuellen Kunden anzuzeigen. Der Buchungstext 2 kann hier nachträglich bearbeitet werden. Der Reiter **Zusammenfassung** zeigt die Summen der Buchungen des Kunden.

![liste-buchungen-kunden](../../images/liste-buchungen-kunden.png)

Bei Buchungen von heute wird das Buchungsdatum blau dargestellt.

#### Kassenzettel Drucken

Druckt alle Buchungen eines definierten Zeitraums auf den Bondrucker aus.

#### Markierte Buchung stornieren

Markieren Sie eine Buchung in der Liste und klicken Sie auf den Knopf <span class="btn-lupo">Markierte Buchung stornieren</span> um die ausgewählte Buchung zu stornieren.

![buchung-stornieren](../../images/buchung-stornieren.png)

Wird eine Buchung storniert, welche den Kunden- oder Ausleihkontostand des aktuellen Kunden betrifft, so wird dieser angepasst. Eine bereits stornierte Buchung oder die Stornobuchung selbst kann nicht nochmals storniert werden. Ob die stornierte Buchung gelöscht oder mit einer Gegenbuchung ausgeglichen wird, hängt von der Einstellung **Beim Stornieren die Buchung nie löschen** (Register Diverses) ab.


!!!! Anstatt eine Buchung zu stornieren, kann auch eine neue Buchung mit einer Gutschrift erfasst werden.

### Gutscheine verkaufen und einlösen

Jeder Kunde hat ein 'normales' Konto mit Bargeld-Schulden oder -Guthaben und ein Ausleih-Konto für vorausbezahlte Ausleihgebühren. Das Ausleih-Konto wird solange mit den Ausleihgebühren belastet bis es aufgebraucht (0) ist. Kauft ein Kunde einen Gutschein, so leistet er eine Vorauszahlung für die Ausleihgebühren. Der Gutschein ist unpersönlich, solange er nicht eingelöst wird.

! **Einstellung**  
! Das Ausleihkonto und die Funktionen zum Verkaufen und Einlösen von Gutscheinen können in den Einstellungen deaktiviert werden.

#### Gutschein verkaufen

Aktivieren Sie das Kontrollkästchen **Direkt dem Ausleihkonto von Kunde xxx verrechnen**, um den Gutschein direkt dem Ausleihkonto des aktuellen Kunden gutzuschreiben. Der Knopf <span class="btn-lupo">Verkaufen & Einlösen</span> führt beides in einem Schritt aus.

![gutschriftenkarte](../../images/gutschriftenkarte.png)

Falls der Kunde Schulden auf seinem Kundenkonto hat (die Spiele wurden bereits ausgeliehen und erst jetzt will der Kunde eine Gutscheinkarte kaufen) und diese nachträglich mit dem Ausleihkonto bezahlt werden sollen, aktivieren Sie das Kontrollkästchen **Bar-Kontostand (Schulden) direkt dem Ausleihkonto abziehen**.

Im Bereich **Konten ausgleichen** kann ein Ausleihkonto-Guthaben auf das Kundenkonto (Bargeld-Konto) überwiesen werden.

**Gutschein stornieren**  
Der zuletzt verkaufte Gutschein kann im Ausleihfenster mit dem Symbolknopf **Verkauften Gutschein stornieren** rückgängig gemacht werden, solange vom Guthaben noch nichts gebraucht wurde.

#### Gutschein einlösen

Drücken Sie **Gutschein einlösen**, um dem Kunden eine Gutschrift auf sein Ausleihkonto zu buchen. Geben Sie den effektiven Wert (also inkl. Rabatt) der Karte ein.

![gutschriftenkarte-einloesen](../../images/gutschriftenkarte-einloesen.png)

#### Manuelle Sammelbuchung für Wertkarten-Verkauf

Sie haben (z.B. am Weihnachtsmarkt) 12 Karten als Geschenk verkauft, Sie wissen also noch nicht wer die Gutschrift einlöst. Wenn Sie diese Einnahmen in die Tageskasse legen, müssen Sie das Geld auch verbuchen.

Öffnen Sie dazu das Fenster **Übersicht → Buchhaltung → [Manuell buchen (mit Vorgaben)](/buchhaltung/manuell-buchen-mit-vorgaben)** und führen Sie folgende Buchung durch.

![einzelbuchung](../../images/einzelbuchung.png)
