---
title: 'Ausleihen und zurücknehmen'
taxonomy:
    category:
        - docs
visible: true
---

Das **Spiele ausleihen und zurücknehmen** Fenster können Sie via Übersicht oder mit dem Menüband (Ausleihen Rücknahme) öffnen.

**Die wichtigsten Aktionen in diesem Fenster sind:**
* Spiele ausleihen und zurücknehmen
* Spiele verlängern
* Spiele reservieren
* Abonnement (Mitgliederbeitrag) verkaufen
* Dem Kunden einen Betrag verrechnen oder zurückerstatten
* Gutschein (Vorauszahlung) verkaufen und einlösen
* Die Adressdaten des Kunden verändern
* Einen neuen Kunden erfassen

![spiele-ausleihen-zuruecknehmen](../../images/spiele-ausleihen-zuruecknehmen.png)

#### Rückgabedatum bestimmen (Stempeldatum)

Die Spiele, welche Sie ausleihen, erhalten das im Feld **Aktuelles Rückgabedatum** eingetragene Datum. Das Rückgabedatum wird standardmässig auf **[heute] + [Anzahl eingestellte Tage]** vorgeschlagen. Die Anzahl der vorgeschlagenen Ausleihtage können Sie in den **Einstellungen → [Ausleihen](/einstellungen/allgemeine-einstellungen/ausleihen)** ändern. Sie können das vorgeschlagene Rückgabedatum auf ein beliebiges Datum ändern. Doppelklicken Sie auf das Datum, um den **Kalender** zu öffnen.

Unter dem Rückgabedatum wird die Anzahl Spiele angezeigt, welche heute ausgeliehen wurden. In der zweiten Zeile bei Rückgabedatum heute wird die Summe der Spiele angezeigt, welche theoretisch am heutigen Tag zurückgebracht werden.

!!! Wenn ein Spiel nicht die Normalausleihdauer (meistens 28 Tage) hat, wird das Rückgabedatum immer aus **[heute] + [Anzahl Ausleihtage des Spiels]** berechnet.

In den Einstellungen kann definiert werden, dass eine Warnung erscheint, wenn bereits eine bestimmte Anzahl Spiele dasselbe Rückgabedatum hat. So lässt sich vermeiden, dass an einem einzelnen Ausleihtag sehr viele Spiele zurückkommen.

#### Rückgabedatum fällt in die Ferien

Wenn das automatisch berechnete Rückgabedatum in die Ferien fällt, erscheint eine Meldung.

! **Einstellung Ferienplan**  
! Der Ferienplan kann in den Programmeinstellungen im Register [Ferien](/einstellungen/allgemeine-einstellungen/ferien) definiert werden.

#### Ausleihen und Rücknahmen vom …

Dieser Knopf zeigt eine Liste mit den Spielausleihen und -rücknahmen eines bestimmten Datums an.

#### Theoretische Spiel-Rückgaben

Zeigt jedes Rückgabedatum und die Anzahl der zu erwartenden Spiel-Rückgaben an.

#### Mitarbeiterin

Die am PC arbeitende Mitarbeiterin. Die hier eingetragene Person wird zu jeder Ausleihe, Rückgabe oder Buchung gespeichert. Die Mitarbeiterin kann auch durch Einscannen ihres Barcodes gewählt werden (siehe [Mitarbeiterinnen](/einstellungen/allgemeine-einstellungen/mitarbeiterinnen)).

Ist in den Einstellungen im Register Mitarbeiterinnen die Option **Erfassen welche Mitarbeiterin Spiele ausleiht und zurücknimmt** aktiviert, dann ist diese Information Pflicht. Wenn keine Person ausgewählt ist, dann erscheint vor der Ausleihe folgendes Fenster:

![mitarbeiter](../../images/mitarbeiter.png)

#### Spiel suchen

Im Feld **SpielNr** kann neben der Spielnummer auch der Name eines Spiels eingegeben werden. LUPO sucht dann das passende Spiel und setzt dessen Nummer ein. Mit **Spieldetails anzeigen** werden alle Informationen zum eingetragenen Spiel angezeigt.

#### Letzter Kunde

Mit **Letzter Kunde** und den Pfeiltasten daneben kann zwischen den zuvor angezeigten Kunden hin und her gewechselt werden. So kann z. B. nach einer Rücknahme rasch wieder der vorherige Kunde bedient werden.

#### Spielliste des Kunden

Die Liste mit den ausgeliehenen Spielen des aktuellen Kunden zeigt verschiedene Farbcodes an.

![spielliste-kunde](../../images/spielliste-kunde.png)

| **Farbe** |  **Status** |
| --- |---				  |
| Ausleihdatum blau |  Das Spiel wurde heute ausgeliehen |  
| Ausleihdatum pink |  Die Ausleihfrist wurde verlängert |  
| Rückgabedatum orange |  Die Ausleihfrist ist abgelaufen, es wurde aber noch nicht gemahnt |  
| Rückgabedatum rot |  Das Spiel wurde gemahnt |  
| Spielname grün |  Dies ist ein eSpiel |  
| Memo gelb |  Ersatzteile sind vorhanden |  
| Memo rot |  Das Spiel ist reserviert | 

Ist zu einer Ausleihe eine Bemerkung erfasst, so wird diese hinter dem Spielnamen angezeigt. Die Bemerkung kann mit einem Doppelklick auf das Ausleihdatum oder den Spielnamen bearbeitet werden (siehe [Ausleihdaten manuell ändern](/spiele-ausleihen/spiele-ausleihen#stempeldatum-manuell-ändern)).

#### Buchungen und Reservationen des Kunden

Unterhalb der Spielliste werden die Buchungen und die Reservationen des aktuellen Kunden angezeigt.

In der Liste der Reservationen sind das reservierte Spiel, das Reservationsdatum (ab / bis), die Bemerkung und das Datum, an welchem der Kunde informiert wurde, ersichtlich. Ein Klick auf eine Reservation überträgt die Spielnummer ins Feld SpielNr, mit einem Doppelklick wird das reservierte Spiel direkt ausgeliehen. Ein Doppelklick auf die Bemerkung oder das Datum öffnet die Reservation zur Bearbeitung.

! **Einstellung**  
! Auf kleinen Bildschirmen können diese Tabellen in den Einstellungen im Register Ausleihen ausgeblendet werden (**Tabelle mit Buchungen und Reservationen anzeigen**).

#### Tragtasche und Haftungserklärung

Mit dem Häkchen **Tragtasche** kann vermerkt werden, dass der Kunde eine Tragtasche der Ludothek mitgenommen hat. Das Häkchen **Haftungserklärung akzeptiert** zeigt an, ob der Kunde die Haftungserklärung unterschrieben hat. Ist in den Einstellungen definiert, dass die Haftungserklärung zum Ausleihen akzeptiert sein muss, können ohne dieses Häkchen keine Spiele ausgeliehen werden. Beide Häkchen können in den Einstellungen ausgeblendet werden.

#### Heute bezahlt / Heute bezogen

**Heute bezahlt** zeigt den Betrag an, welchen der Kunde heute bezahlt hat, **Heute bezogen** den Betrag, welcher heute von seinem Ausleihkonto abgebucht wurde.
