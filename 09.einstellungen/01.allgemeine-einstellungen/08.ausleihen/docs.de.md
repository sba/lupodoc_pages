---
title: Ausleihen
taxonomy:
    category:
        - docs

visible: true
---

Bei den Ausleih-Einstellungen kann das Aussehen und Verhalten von Funktionen im Fenster **Spiele ausleihen und zurücknehmen** definiert werden.

![ausleihen2](../../../images/ausleihen2.png)

#### Normal-Ausleihdauer

Beim Öffnen des Fensters **Spiele ausleihen und zurücknehmen** berechnet sich das automatisch vorgeschlagene Stempeldatum aus [heute] + [Ausleihdauer in Tagen]. Wird das Datum verändert (z. B. wenn Ferien sind), werden alle Spiele, deren Ausleihdauer der Normal-Ausleihdauer entsprechen, auf das angepasste Datum ausgeliehen. Bei Spielen mit einer Ausleihdauer von z. B. nur 7 Tagen (anstatt normal 28 Tage) wird das Rückgabedatum stur aus heute + 7 Tage berechnet.

**Warnung anzeigen, wenn ... Spiele dasselbe Rückgabedatum haben:** Werden an einem Tag viele Spiele auf dasselbe Rückgabedatum ausgeliehen, so erscheint ab der eingetragenen Anzahl eine Warnung. So kann z. B. vermieden werden, dass an einem Tag zu viele Spiele zurückkommen.

#### Anzeigen

Falls Ihre Ludothek eine Stofftasche zum Transport der Spiele dem Kunden mitgibt und Sie im LUPO die Kontrolle darüber haben wollen, kann bei jedem Kunden ein Häkchen dafür gesetzt werden. Das Häkchen dazu sollte ausgeblendet werden, wenn Sie keine Tragtaschen ausleihen.

Auch der Knopf **Alle zurück** (zum Zurücknehmen aller ausgeliehenen Spiele des aktuellen Kunden mit einem Knopfdruck) kann versteckt werden.

Ist das Häkchen **Haftungserklärung muss akzeptiert werden zum Ausleihen** aktiviert, können Spiele nur ausgeliehen werden, wenn beim Kunden das Häkchen gesetzt ist.

Mit **Rückgeldrechner im Kunde bezahlt Fenster anzeigen** wird beim Bezahlen ein Rechner für das Rückgeld angezeigt.

**Tabelle mit Buchungen und Reservationen anzeigen** blendet im Ausleihfenster die Liste mit den Buchungen und Reservationen des Kunden ein.

#### Reservieren

Falls Reservationen möglich sind, muss das Kontrollkästchen **Reservieren zulassen (Knopf anzeigen)** aktiviert sein.

Möglichkeiten zur Verrechnung der Gebühr:

![reservieren](../../../images/reservieren.png)

Die Reservation dauert vom Berechnen der Reservation (das Spiel ist eingetroffen) + [Reservationsdauer], bis das Spiel wieder frei zur Ausleihe zur Verfügung steht.

Weitere Optionen:

| Option | Bedeutung |
|---|---|
| Ausleihgebühr auf Reservationsbrief anzeigen | Die Gebühr des Spiels wird im Brief bzw. E-Mail genannt |
| Rückgabedatum bei Ausleihe = Reserviert-Bis Datum | Beim Ausleihen eines reservierten Spiels wird das Datum **Reservieren bis** als Rückgabedatum verwendet |
| Reservationsdaten «sofort» deaktivieren | Beim Reservieren steht die Option **sofort** nicht zur Verfügung |
| Sich überschneidende Reservationen nicht zulassen | Ein Spiel kann für denselben Zeitraum nicht mehrfach reserviert werden |

#### Spiele Verlängern

Ist **Verlängern zulassen (Knopf anzeigen)** aktiviert, können Spiele verlängert werden. Für das verlängerte Rückgabedatum stehen vier Rechnungsarten zur Auswahl:

- altes Rückgabedatum + Anzahl Ausleihtage des Spiels
- aktuelles Rückgabedatum (Stempeldatum)
- heute + X Tage
- altes Rückgabedatum + X Tage

Mit **Immer die beim Spiel hinterlegte Gebühr verrechnen** wird beim Verlängern die Gebühr des Spiels verrechnet, auch wenn bei der Ausleihe eine andere (z. B. durch eine Spezial-Ausleihe) verrechnet wurde. Ist **Verlängerung ohne gültiges Abo möglich** aktiviert, so können Spiele auch verlängert werden, wenn das Abo des Kunden abgelaufen ist.

#### Spiele ausleihen / Zurücknehmen

Um Spiele im Fenster **Spiele ausleihen und zurücknehmen** auszuleihen oder zurückzunehmen, können Sie die Nummer ins Spielfeld schreiben und <kbd>Enter</kbd> drücken. Je nachdem wird das Spiel zurückgenommen oder ausgeliehen. Dies gilt auch für das Einlesen von Nummern mit dem Barcodeleser.

Wenn Sie nun wollen, dass Spiele nur durch Drücken des Ausleihen-Knopfes ausgeliehen werden können, müssen Sie das Kontrollkästchen **Spiele Ausleihen/Zurücknehmen mit [Enter] zulassen** deaktivieren.

Ist das Kontrollkästchen **Mit [Enter] Spiele immer Ausleihen** aktiviert, wird bei <kbd>Enter</kbd> immer versucht, das Spiel auszuleihen.

Wenn Sie mit dem Barcodeleser arbeiten und die <kbd>Enter</kbd>-Taste deaktiviert ist, muss nach dem Scannen der Nummer noch der entsprechende Barcode-Befehl (Ausleihen oder Rücknahme) eingelesen werden bzw. Ausleihen oder Rücknahme geklickt werden.

! **Einstellung**  
! Falls Sie mit zwei Computern arbeiten (Netzwerkversion) und in den Netzwerkeinstellungen definiert ist, dass sich die beiden PCs als Ausgabe- und Rücknahmestation unterscheiden, gilt die <kbd>Enter</kbd>-Taste so wie in den Netzwerkeinstellungen eingestellt.

**Nachfragen bevor das Spiel mit «abhaken» zurückgenommen wird** betrifft das Häkchen vorne in der Liste der ausgeliehenen Spiele:

![ausgeliehene-spiele](../../../images/ausgeliehene-spiele.png)

Ist diese Option aktiviert, so wird beim ‚abhaken' im Ausleihfenster folgende Frage gestellt:

![spiel-zuruecknehmen](../../../images/spiel-zuruecknehmen.png)

#### Ausleihgebühren

Werden generell keine Ausleihgebühren verrechnet, kann das Häkchen **Beim Ausleihen keine Gebühren verrechnen** gesetzt werden. Um nur gewissen Kundengruppen oder Abonnenten eine kostenlose Ausleihe zu ermöglichen, kann dies mit Spezial-Ausleihen erreicht werden.

Ist das Kontrollkästchen **Die Ausleihgebühren sind abhängig von der Ausleihdauer** angewählt, so muss der Kunde für jede Ausleiheinheit (**Anzahl Tage pro Ausleiheinheit**) die Spielgebühr bezahlen. Am Tag, an welchem Sie das Spiel ausleihen, wird keine Ausleihgebühr verrechnet. Die Gebühr wird erst beim Zurückbringen des Spiels nach der Anzahl der ausgeliehenen Tage berechnet und belastet, ausser es ist **Direkt beim Ausleihen die Gebühr berechnen und belasten** aktiviert. Mit **Angebrochene Woche (oder Tage) verrechnen** wird auch eine angebrochene Einheit verrechnet.

Unabhängig von dieser Einstellung funktioniert der Mahnverlauf. Überschreitet das ausgeliehene Spiel das Rückgabedatum, so wird normal eine Mahnung erstellt und die Mahngebühren dem Kunden verrechnet.

**Beim Retournieren die überfälligen Tage verrechnen:** Wird ein Spiel zu spät zurückgebracht, so wird beim Zurücknehmen eine Gebühr für die überfälligen Tage verrechnet.

**Alle Ausleihen und Rücknahmen als Buchung im Journal speichern:** Jede Ausleihe und Rücknahme wird zusätzlich als Buchung im Journal gespeichert, auch wenn keine Gebühr anfällt.
