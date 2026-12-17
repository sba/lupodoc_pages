---
title: 'Kundenkarten'
taxonomy:
    category:
        - docs
visible: true
---

Im Register **Kunden, Barcodes & Abokarten** wird festgelegt, wie die Kundenbarcodes gedruckt werden: auf Etiketten, in Kreditkartengrösse (auch zum Falten), auf A4-Vorlagen mit integrierter Karte (Card-in-Fold) oder auf einen Etikettendrucker (DYMO/P-touch).

![card-in-fold](../../../images/card-in-fold.png)

#### Etikettenformat

Wählen Sie das passende Etikettenformat. Oberhalb des Barcodes kann ein Text definiert werden. Dieser wird allerdings nicht bei jedem Etikettenformat ausgegeben. Weiter kann festgelegt werden, ob das Ablaufdatum des Abos bzw. eAbos und eine Umrisslinie gedruckt werden und ob linksbündig gedruckt wird.

#### Abokarte auf Papier

Bei den Abokarten in Kreditkartengrösse kann eine Grafik mit dem Seitenverhältnis 1:4 angezeigt werden und es stehen Ihnen zwei Textfelder zur Verfügung. Die Karten können auf handelsübliche vorperforierte A4-Bögen ausgedruckt werden.

In den beiden Textfeldern können die Platzhalter der Ludothek verwendet werden, z. B. **{{LUDOTHEK}}**, **{{LUDOTEL}}**, **{{LUDOWEBSITE}}** oder **{{ÖFFNUNGSZEITEN}}** (siehe [Platzhalter](/einstellungen/briefeinstellung#platzhalter)). Beim Drucken der Karte werden sie durch die Angaben der Ludothek ersetzt. Die Öffnungszeiten erscheinen ohne Formatierung, mit den Zeilenumbrüchen aus den Briefeinstellungen. Auf der Karte haben pro Textfeld etwa vier Zeilen Platz, längerer Text wird abgeschnitten. Deshalb lohnt sich ein Blick in die Seitenansicht, bevor die Karten gedruckt werden.

#### Druckerjustierung

Damit der Ausdruck auf das Raster der Etiketten passt, ist es manchmal notwendig, das Druckbild senkrecht zu verschieben. Tragen Sie eine positive Zahl ein, wenn der Aufdruck im Etikett oben abgeschnitten wird, eine negative, wenn er zu tief ist.

Der Wert Vertikale Druckerkorrektur gilt für alle Kunden-Etiketten und Abokarten und beeinflusst den oberen Seitenrand. Für die A4-Abokarte kann zusätzlich zu dieser Einstellung noch die Position (Y-Offset und X-Offset) des Barcodes und Kundennamens konfiguriert werden, denn je nach Fabrikat unterscheidet sich die Lage der integrierten Karte.

#### Neue Adressen automatisch der Abokarten-Druckliste anfügen

Jede neu erfasste Adresse wird automatisch in die Abokarten-Druckliste aufgenommen.

#### Adressnummern fortlaufend vergeben

Ist diese Option aktiviert, so wird neuen Kunden automatisch die nächste freie Adressnummer ab der bei **Adressnummern ab** eingetragenen Zahl vorgeschlagen.
