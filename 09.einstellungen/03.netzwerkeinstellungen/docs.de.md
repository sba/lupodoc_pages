---
title: Netzwerkeinstellungen
taxonomy:
    category:
        - docs
visible: true
---

In das Fenster **Datenbank wählen (Netzwerkeinstellungen)** gelangen Sie durch die Übersicht mit **Einstellungen → Netzwerkeinstellungen** oder in den Einstellungen mit <span class="btn-lupo">Netzwerk-Einstellungen</span>. Falls Sie mit zwei Computern arbeiten (Mehrplatz / Multiuser), muss der eine PC über das Netzwerk auf die Daten des anderen Computers zugreifen. Vorzugsweise sollten die Daten auf dem Ausleih-Computer gespeichert sein.

#### Einstellung auf dem Ausleih-PC (Server)

![netzwerkeinstellungen-server](../../images/netzwerkeinstellungen-server.png)

#### Einstellung auf dem Rücknahme-PC (Client)

![netzwerkeinstellungen-client](../../images/netzwerkeinstellungen-client.png)


!!! Der Computer, welcher die Daten über das Netzwerk liest (der Rücknahme-PC), kann nur verwendet werden, wenn der „Server" (Ausleih-PC) hochgefahren und angemeldet ist. Ist er beim Start von LUPO nicht erreichbar, erscheint eine Meldung mit **Wiederholen** und **Abbrechen** (siehe [Fehlermeldungen](/anhang/fehlermeldungen#datenbank-nicht-gefunden)). LUPO wechselt dabei nie von sich aus auf eine andere Datenbank.

#### Datenbank

Wählen Sie die LUPO-Datenbank **Lupo13_Daten.accdb** mit <span class="btn-lupo">Datenbank auswählen</span> aus oder schreiben Sie den korrekten Pfad inkl. Datei in das Textfeld. Auch Netzwerkpfade wie **\\\PC-Ausleihe\Lupo_Daten** sind erlaubt.

<span class="btn-lupo">Windows-Explorer starten</span> öffnet den Ordner der Datenbank im Explorer. <span class="btn-lupo">Verknüpfte Tabellen anzeigen</span> zeigt, mit welcher Datenbank die Tabellen verbunden sind. Ist die Übungsversion aktiviert, so wird dies im Fenster rot angezeigt.

#### Spiele ausleihen und zurücknehmen Fenster

Wenn Sie das Kontrollkästchen **Der Ausleih- und Rückgabecomputer unterscheiden sich indem ...** aktivieren, muss der eine Computer als Rücknahme-, der andere als Ausleihstation definiert sein.

Auf der Ausleihstation werden Spiele mit <kbd>Enter</kbd> im Spielnummerfeld immer ausgeliehen (gilt auch beim Einlesen von Barcodes), bei der Rückgabestation immer zurückgenommen.

Ist ein Spiel bereits ausgeliehen (und Sie weisen LUPO trotzdem an, das Spiel auszuleihen), so erscheint folgende Meldung:

![get-back-fenster](../../images/get-back-fenster.png)

Die Knöpfe Ausleihen und Rücknahme funktionieren auf beiden Arbeitsplätzen gleich. Sie können problemlos auf der Ausleihstation Spiele zurücknehmen oder mit dem Rückgabecomputer Spiele ausleihen.

#### Bondrucker

Setzen Sie das Häkchen, wenn auf dem entsprechenden PC ein Bondrucker angeschlossen ist.

