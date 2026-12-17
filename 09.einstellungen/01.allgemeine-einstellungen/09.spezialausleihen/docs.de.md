---
title: Spezial-Ausleihen
taxonomy:
    category:
        - docs
visible: true
---

Mithilfe der Spezial-Ausleihe lassen sich die Spielgebühr und das Rückgabedatum einer Ausleihe verändern. Die hier definierten Spezialausleihen lassen sich im Fenster **Spiele ausleihen und zurücknehmen** auswählen, wenn vor dem Ausleihen das Häkchen **Spezial-Ausleihe** angewählt wurde. Das Häkchen wird nur angezeigt, wenn die Option **Spezialausleihe verwenden** aktiviert ist.

![spezial-ausleihen](../../../images/spezial-ausleihen.png)

Die Option **Immer Spezialausleihe verwenden** öffnet bei jeder Ausleihe das Fenster Spezial-Ausleihe. Dies ist meistens nicht notwendig und sollte nur in Ausnahmefällen aktiviert werden.

Falls hier nur eine Spezialausleihe definiert ist, so wird beim Ausleihen mit Spezial-Ausleihe das Fenster mit der Liste der Spezialausleihen nicht angezeigt, sondern direkt die eine Spezialausleihe angewendet. Sonst ist im Fenster die zuletzt verwendete Spezialausleihe vorgewählt.

#### Automatische Spezial-Ausleihen

Eine Spezialausleihe kann entweder einer Kundengruppe (**Immer anwenden bei Kundengruppe**) oder einem oder mehreren Abos (**Nur für Kunden mit Abo**) zugeordnet werden. In der Abo-Liste wird jedes Abo mit einem Klick markiert und mit einem weiteren Klick wieder abgewählt. Sind Abos markiert, kann keine Kundengruppe gewählt werden und umgekehrt. Soll dieselbe Regel für mehrere Kundengruppen gelten, so muss die Spezialausleihe für jede Kundengruppe einzeln erfasst werden.

Die Zuordnung zu Abos gilt für Kunden, welche ein gültiges Abo einer der markierten Abo-Arten haben. Wird ein Abo in den Einstellungen gelöscht, so wird es aus allen Spezialausleihen entfernt. Eine Spezialausleihe, der danach kein Abo mehr zugeordnet ist, wird ebenfalls gelöscht.

Ist bei einer Spezialausleihe mit Abo-Zuordnung das Häkchen **Kein gültiges Abo zum Ausleihen nötig** gesetzt, so können Kunden mit diesem Abo auch dann ausleihen, wenn das Abo abgelaufen ist. Es erscheint keine Aufforderung, ein neues Abo zu lösen.

Es ist auch möglich, eine Spezialausleihe nur für Spiele mit einer bestimmten Gebühr zu definieren. Weiter kann eine maximale Anzahl von Spielen definiert werden, bei welchen die Spezialausleihe gültig ist. Ist die Höchstzahl erreicht, so erscheint beim Ausleihen ein Hinweis und die normale Gebühr wird verrechnet. Mit diesen Möglichkeiten können z. B. verschieden teure Abonnemente angeboten werden, bei welchen die ersten X Ausleihen kostenlos sind.

#### Anzeige

Die definierten Spezialausleihen werden aufsteigend nach der Anzeigereihenfolge sortiert. Falls Definitionen für automatische Spezial-Ausleihen im Ausleihfenster nicht zur Auswahl stehen sollen, dann können diese mit **Anzeigen** = Nein versteckt werden.

#### Buchungstext-Zusatz

Diese optionale Zeichenfolge wird dem Text 1 der Ausleihbuchung angefügt. Dies kann verwendet werden, um später in der Buchhaltung Buchungen von Spezialausleihen zu erkennen.
