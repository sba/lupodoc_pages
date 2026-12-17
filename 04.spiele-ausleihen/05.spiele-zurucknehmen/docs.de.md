---
title: 'Spiele zurücknehmen'
taxonomy:
    category:
        - docs
visible: true
---

Tragen Sie die Spielnummer in das Spielnummernfeld ein und drücken Sie dann den Button <span class="btn-lupo"> Rücknahme</span> oder <kbd>Enter</kbd>. Es wird automatisch zum Kunden gewechselt, welcher das Spiel ausgeliehen hat.

#### Zurücknehmen

Die Spiele können auch durch „Abhaken" in der **Kundenspielliste** einzeln zurückgenommen werden oder indem Sie die Spielnummer ins Spielnummernfeld schreiben und auf den Knopf Rücknahme drücken.

![spiele-zuruecknehmen](../../images/spiele-zuruecknehmen.png)

Ist das Spiel an einen anderen Kunden als den aktuell angezeigten ausgeliehen, so wechselt LUPO automatisch zum Kunden, welcher das Spiel ausgeliehen hat.

![spielruecknahme-auswahl](../../images/spielruecknahme-auswahl.png)

  
! Wenn Sie die Spielnummer in das Spielnummernfeld eingetragen haben, drücken Sie <kbd>Enter</kbd>. Je nachdem, ob das Spiel ausgeliehen ist oder in der Ludo liegt, wird durch <kbd>Enter</kbd> der Ausleihen- oder der Zurücknehmen-Button betätigt. (Gilt nur, wenn in den Einstellungen unter **Einstellungen → [Ausleihen](/einstellungen/allgemeine-einstellungen/ausleihen)** die <kbd>Enter</kbd>-Taste zum Zurücknehmen von Spielen erlaubt ist.)

#### Alle zurück

Es werden alle Spiele des aktuellen Kunden zurückgenommen (es gibt eine Einstellung, um diesen Knopf auszublenden). Hat der Kunde nur ein Spiel ausgeliehen, so wird nur dieses abgefragt. Sind Spiele dabei, welche heute ausgeliehen wurden, so können diese storniert werden. Die Ausleihgebühr wird dabei zurückerstattet. Überfällige Tage werden verrechnet, wenn dies in den Einstellungen so definiert ist.

#### Rückgabedatum entspricht dem Ausleihdatum

Wenn Sie ein Spiel am gleichen Tag zurücknehmen, an welchem Sie dieses ausgeliehen haben, dann erscheint folgende Meldung:

![ausleihgebuehr-zurueckerstatten](../../images/ausleihgebuehr-zurueckerstatten.png)

Wenn Sie auf Ja klicken, wird das Spiel zurückgenommen und die Ausleihgebühr dem Kunden zurückerstattet. Klicken Sie auf Nein, wird das Spiel ebenfalls zurückgenommen, jedoch bleibt die verrechnete Ausleihgebühr dem Kundenkonto belastet. Mit Abbrechen bleibt das Spiel ausgeliehen.

!!! Soll eine Ausleihgebühr zu einem späteren Zeitpunkt zurückerstattet werden, so wird die Buchung im Ausleihfenster unter **Einnahmen und Rückerstattungen → Alle Buchungen** storniert (siehe [Kunden- und Ausleihkonto](/spiele-ausleihen/kunden-und-ausleihkonto#markierte-buchung-stornieren)).

#### Überfällige Tage verrechnen

Ist in den Einstellungen im Register Ausleihen die Option **Beim Retournieren die überfälligen Tage verrechnen** aktiviert, so wird bei einer zu späten Rückgabe für die überfälligen Tage eine Gebühr verrechnet.

#### Retour-Bon

Beim Zurücknehmen kann ein Bon mit Informationen zur Spielkontrolle gedruckt werden, z. B. mit dem Spielmemo (Ersatzteile) und dem Spielkind-Memo (Fehlliste). Der Retour-Bon wird gedruckt, wenn dies bei der Spielkategorie oder beim Spiel selbst definiert ist. Mit einer Einstellung im Register Bondrucker wird der Bon auch gedruckt, wenn das Spielkind-Memo mit einem Ausrufezeichen (!) beginnt.

#### Kontrolladresse (Retour-Adresse)

Je Spielkategorie kann in den Einstellungen eine **Retour-Adresse** definiert werden, z. B. eine Adresse «Spielkontrolle». Ein Spiel dieser Kategorie wird beim Zurücknehmen automatisch an diese Adresse ausgeliehen (Rückgabedatum heute + 7 Tage). So ist ersichtlich, welche Spiele noch kontrolliert werden müssen. Nach der Kontrolle wird das Spiel von der Kontrolladresse zurückgenommen. Ausleihen an die Kontrolladresse werden in den Statistiken und bei den theoretischen Rückgaben nicht gezählt.
