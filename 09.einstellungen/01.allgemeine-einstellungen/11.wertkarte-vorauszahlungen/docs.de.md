---
title: 'Ausleihkonto'
taxonomy:
    category:
        - docs
visible: true
---

Gutscheine (Gutschriftenkarten) können verwendet werden, wenn auf im Voraus bezahlte Ausleihgebühren ein Rabatt gewährt werden soll oder wenn ein Kunde einen Geschenkgutschein der Ludo einlösen will. Die Einstellungen befinden sich im Register **Ausleihkonto**.

![vorauszahlungen](../../../images/vorauszahlungen.png)

#### Ausleihkonto

Jeder Kunde hat sein «normales» Konto (Bargeld) und ein Ausleihkonto für Vorauszahlungen, in erster Linie, um Ausleihgebühren zu bezahlen. Das Ausleihkonto wird so lange mit den Ausleihgebühren belastet, bis es aufgebraucht (0) ist. Kauft ein Kunde einen Gutschein, so leistet er eine Vorauszahlung für die Ausleihgebühren. Ein Gutschein ist unpersönlich, solange er nicht eingelöst wurde.

Ist das Häkchen bei **Die Ludothek verwendet das Ausleihkonto-System (Anzeigen der Ausleihkonto-Elemente)** nicht gesetzt, so sind die Knöpfe zum Verkauf und Einlösen von Gutscheinen im Ausleihfenster nicht sichtbar.

Ist **Gutscheine direkt auf das Bargeld-Kundenkonto verrechnen** aktiviert, wird ein eingelöster Gutschein dem normalen Kundenkonto gutgeschrieben und das Ausleihkonto wird nicht angezeigt.

Mit **Häkchen zum «sperren» des Ausleihkontos anzeigen** wird beim Kunden ein Häkchen angezeigt, mit welchem das Ausleihkonto gesperrt werden kann.

#### Zur Auswahl stehende Gutscheine

In der Liste werden die Gutscheine erfasst, welche verkauft werden können. Pro Gutschein werden die **Bezeichnung**, der **Verkaufswert** (Preis) und der **Ausleihwert** (Betrag, welcher dem Ausleihkonto gutgeschrieben wird) festgelegt, z. B. eine Karte für Fr. 50.– mit einem Ausleihwert von Fr. 55.–. Die Spalte **Rabatt** zeigt den Mehrwert, die **Reihenfolge** bestimmt die Sortierung.

#### Meldung «Negativer Bar-Kontostand»

Ist das Kontrollkästchen **Eine Meldung beim Verlassen des aktuellen Kunden anzeigen, wenn dessen Bar-Kontostand negativ ist** angewählt, erscheint im Ausleihfenster beim Kundenwechsel eine Meldung (natürlich nur dann, wenn der Kunde auch Schulden hat).

![meldung-kontostand-negativ](../../../images/meldung-kontostand-negativ.png)

#### Meldung «Ausleihkonto aufgebraucht»

Ist das Kontrollkästchen **Eine Meldung beim Ausleihen anzeigen, wenn das Ausleihkonto-Guthaben aufgebraucht ist** angekreuzt, erscheint beim Ausleihen eine Meldung, sobald das Guthaben auf dem Ausleihkonto nicht mehr für die Spielgebühr reicht. Mit <span class="btn-lupo">Ja</span> wird das Spiel trotzdem ausgeliehen und der fehlende Betrag dem Kundenkonto belastet. Mit <span class="btn-lupo">Nein</span> wird das Spiel nicht ausgeliehen, so kann z. B. zuerst ein Gutschein verkauft werden. Die Meldung erscheint nur, wenn der Kunde beim Anzeigen im Ausleihfenster ein Guthaben auf dem Ausleihkonto hat, und pro Kunde nur einmal. Beim Verlängern von Spielen kommt die gleiche Frage:

![meldung-konto-aufgebraucht](../../../images/meldung-konto-aufgebraucht.png)
