---
title: 'Mahnungen drucken'
taxonomy:
    category:
        - docs
visible: true
---

Das Fenster **Mahnungen drucken** kann mit der **Übersicht** oder beim **Beenden** von LUPO (Fenster **Ausleihtag abschliessen**) geöffnet werden.

Neue Mahnungen können für Spiele erstellt werden, deren Mahndatum in der Vergangenheit liegt.
Erinnerungen werden erstellt, wenn das Rückgabedatum in weniger als die bei den Einstellungen definierte Anzahl Tage liegt.
Bis eine Erinnerung oder Mahnung gedruckt oder per E-Mail versendet werden kann, sind vier Schritte vorzunehmen. Die Zähler im Fenster zeigen an, wie viele Erinnerungen und Mahnungen erstellt wurden und wie viele Briefe zu drucken bzw. E-Mails zu senden sind.


!! Mahnungen müssen nach dem Ausleihtag erstellt werden. Sonst ist der Kunde bereits gemahnt, auch wenn er das Spiel noch am selben Tag zurückbringt.

### 1\. Mahnliste aktualisieren

Beim Aktualisieren der Mahnliste werden alle fälligen Spiele gefunden und nach Kunden gruppiert aufgelistet.

**ACHTUNG**: Beim Aktualisieren der Mahnliste werden die bestehenden Mahnungen überschrieben! Wurden noch nicht alle verrechneten Mahnungen versendet, so erscheint vorher eine Warnung.

Online-Verlängerungen von der Ludothek-Webseite werden vor dem Aktualisieren eingelesen.

![mahnungen-drucken](../../images/mahnungen-drucken.png)

### 2\. Mahnliste kontrollieren

Alle Kunden in der oberen Liste erhalten eine Mahnung. Soll ein Kunde nicht gemahnt werden, so muss ein Häkchen in der Spalte **Nicht mahnen** gesetzt werden. Die Spalte **Memo** zeigt das Kundenmemo an.

In der unteren Liste stehen die fälligen Spiele des markierten Kunden. Ein pinkfarbenes Soll-Rückgabedatum bedeutet, dass das Spiel verlängert wurde. Das Memo des Spiels ist rot hinterlegt, wenn das Spiel reserviert ist, orange, wenn das Memo mit einem «!» beginnt, und gelb, wenn beim Spiel Ersatzteile vermerkt sind.

Mit <span class="btn-lupo">Vorschau Mahnungen</span> kann die Liste vor dem Mahnlauf in der Seitenansicht kontrolliert werden. Ist **Nur Erinnerungen erstellen** angewählt, so werden nur die Erinnerungen erstellt und keine Mahnungen.

### 3\. Mahnlauf starten

<span class="btn-lupo">Mahnlauf starten</span> verrechnet die Mahngebühren und entfernt die Kunden mit dem Häkchen **Nicht mahnen** aus der Liste. Danach können die Briefe angezeigt und E-Mails gesendet werden.

![mahnungen-drucken](../../images/mahnungen-drucken-2.png)

### 4\. Mahnbriefe drucken / E-Mails senden

<span class="btn-lupo">Briefe anzeigen</span> zeigt die berechneten Mahnungen (Briefe) in der Seitenansicht an. <span class="btn-lupo">E-Mails senden</span> sendet die Mahnungen an die Kunden, welche per E-Mail gemahnt werden. Bei Thunderbird oder bei Outlook mit E-Mail-Vorschau wird nach je 20 E-Mails eine Pause eingelegt. Das Aussehen des Briefes und der Mahntext können im Fenster **Briefeinstellungen** angepasst werden.

#### Mahnung eines einzelnen Kunden

Für den in der Liste markierten Kunden stehen folgende Knöpfe zur Verfügung:

| Knopf | Funktion |
|---|---|
| Brief anzeigen | Zeigt die Mahnung dieses Kunden in der Seitenansicht an |
| E-Mail senden | Sendet die Mahnung nur an diesen Kunden |
| Im Ausleihfenster öffnen | Wechselt ins Fenster **Spiele ausleihen und zurücknehmen** zu diesem Kunden |
| Etiketten drucken | Druckt Adressetiketten auf dem Etikettendrucker |

Nach dem Mahnlauf öffnet ein Doppelklick auf die Mahnstufe eines Kunden seinen Mahnbrief in der Seitenansicht, z.B. um ihn nochmals zu drucken. Ein Doppelklick auf den Namen öffnet die Adresse.

#### Mahnliste anzeigen

Zeigt eine Liste mit allen neu gemahnten Kunden und eine Liste der gemahnten Spiele in Seitenansicht an.


!!! Die Anzahl Tage, bis eine (weitere) Mahnung erstellt wird, ist in den **Einstellungen → [Mahnen](/einstellungen/allgemeine-einstellungen/mahnfristen-und-gebuhren)** definiert. Eine erstellte Mahnung kann kein zweites Mal berechnet werden. Eine weitere (z. B. 2. Mahnung) wird erst nach Ablauf der Toleranztage (die 2. Mahnung ist fällig) erstellt.
