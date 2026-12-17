---
title: 'Tagesjournal speichern'
taxonomy:
    category:
        - docs
visible: true
---

Das Fenster **Journal speichern und ausdrucken** kann beim [Beenden](/start/beenden) (Fenster **Ausleihtag abschliessen**), mit der Übersicht oder dem Menüband geöffnet werden.

![tagesjournal](../../images/tagesjournal_2022.2.2.png)

Nach jedem Ausleihtag sollten Sie den Tag abschliessen. Das Tagesjournal enthält Informationen über den Tageskasseninhalt, die Einnahmen nach Zahlungsart (z. B. TWINT), eingelöste Gutscheine, Arbeitszeiten und Statistiken.

Wenn seit dem letzten Speichern des Tagesjournals neue Buchungen vorhanden sind, kann ein neues Journal gespeichert werden. Es können auch mehrere Tagesjournale an einem Tag gespeichert werden.

#### Gespeicherte Tagesjournale (Liste links)

In dieser Liste werden alle gespeicherten Tagesjournale angezeigt. Die Felder Von und Bis zeigen die Buchungsnummer an.

#### Tagesjournal (Listen rechts)

Die obere Liste fasst die Buchungen des ausgewählten Tagesjournals nach Buchungstext und Konten zusammen (Anzahl und Total). Die Liste **Einzelne Buchungen** darunter zeigt jede Buchung mit Datum, Buchungstexten, Konten, Betrag und Kunde an. Die neuste Buchung steht zuoberst.

#### Journal anzeigen / drucken

<span class="btn-lupo">Anzeigen</span> bzw. <span class="btn-lupo">Drucken</span> gibt das ausgewählte Journal in der Seitenansicht oder auf den Drucker aus. <span class="btn-lupo">Liste aller Buchungen</span> und <span class="btn-lupo">Liste aller Ausleihen und Rückgaben</span> zeigen die entsprechenden Listen zum ausgewählten Journal an.

#### Letzter Abschluss rückgängig

Löscht den zuletzt gespeicherten Tagesabschluss samt Abschluss- und Differenzbuchung. Dies ist nur möglich, solange seit dem Abschluss keine neuen Buchungen erfasst wurden. Danach kann der Tag neu abgeschlossen werden.


## Tagesabschluss

<span class="btn-lupo">Tagesabschluss Buchen...</span> speichert im Tagesjournal alle Buchungen, die seit dem letzten Speichern neu dazugekommen sind. Eine Rückfrage gibt es nicht, es öffnet sich direkt das Fenster **Tagesabschluss buchen**. Beim [Beenden](/start/beenden) wird dieser Schritt im Fenster **Ausleihtag abschliessen** ausgelöst.

![tagesabschluss-buchen](../../images/tagesabschluss-buchen.png)

#### Tagesabschluss

Sie können aus drei verschiedenen Tagesabschlussarten auswählen. Die Auswahl beeinflusst nur das Berechnen des Betrages im Feld **Übertrag von Tageskasse an Hauptkasse**.

Wenn Sie die Tageseinnahmen in der Tageskasse belassen wollen, den Tag aber trotzdem abschliessen, müssen Sie den Betrag Übertrag an Hauptkasse auf 0 abändern. Wählen Sie dazu die Abschlussart Kein Übertrag an Hauptkasse. Das Geld bleibt nun in der Tageskasse und ergibt den Saldovortrag für das nächste Tagesjournal.

Die Einnahmen über TWINT (Konto 1003) werden separat angezeigt, da sie nicht in der Tageskasse liegen.

#### Titel und Buchungstext 2

Der **Titel** des Tagesjournals (z. B. «Tagesjournal») und der **Buchungstext 2** der Abschlussbuchung können vor dem Speichern angepasst werden.

#### Differenz = 0

Wenn die Kasse nicht stimmt (es ist zu viel oder zu wenig Geld in der Kasse), kann eine Differenzbuchung durchgeführt werden. Wenn Sie auf das Kästchen Differenz = 0 klicken, werden Sie gefragt, wie viel Geld Sie aus der Kasse nehmen und wie viel der Kassenstock danach beträgt. Es wird der Betrag, um welchen die Kasse nicht stimmt, berechnet und im Feld Differenzbuchung eingetragen.

#### Speichern

Die Tagesabschlussbuchung wird durchgeführt. Wenn das Häkchen **Tagesjournal nach dem Buchen drucken** gesetzt ist, werden so viele Exemplare, wie in den Einstellungen → [Diverses](/einstellungen/allgemeine-einstellungen/diverses) definiert sind, auf den Drucker ausgegeben. Zusätzlich können die **Liste aller Buchungen** und die **Liste aller Ausleihen und Rückgaben** gedruckt werden, auch sofort mit <span class="btn-lupo">Jetzt drucken</span>. Welche Häkchen standardmässig gesetzt sind, wird in den Einstellungen festgelegt.


! **Einstellung**  
! Der Bestand der Tageskasse sowie der Soll-Tageskasseninhalt kann unter **Einstellungen → [Diverses](/einstellungen/allgemeine-einstellungen/diverses)** angepasst werden.


## Journal-Zusammenzug

Sie können ein Journal über eine beliebige Zeitspanne ausdrucken. Dabei werden unabhängig von bereits gespeicherten Tagesabschlüssen die Daten zusammengefasst und wie auf einem Tagesjournal angezeigt.

Die Zeitspanne wird im Reiter **Nach Datum** oder im Reiter **Nach Journal-Nummer** (von bis gespeichertes Tagesjournal) festgelegt. Mit den Plus- und Minus-Buttons können die Daten monatsweise durchgeblättert werden. <span class="btn-lupo">Anzeigen</span> zeigt das zusammengefasste Journal in der Seitenansicht an.

![journal-zusammenzug](../../images/journal-zusammenzug.png)

Ist das Häkchen **FiBu-/Banana-Export mit Konten-Mapping** aktiviert, so wird im Bericht bzw. der Banana-Importdatei das beim Kontenplan in der Spalte **Export-Konto** hinterlegte Konto verwendet.


#### Banana-Export

Exportiert alle Buchungen der ausgewählten Zeitspanne ins Textdatei-Format des Buchhaltungsprogramms Banana. Diese Datei kann dann anschliessend im Banana über den Menübefehl Daten → Zeilen importieren eingelesen werden.

![banana-import.png](../../images/banana-import.png)

Damit die Konten in Banana mit denen im LUPO korrespondieren, sollte die Buchhaltung auf der bei der LUPO-Installation nach C:\Lupo_Daten kopierten Datei **buchhaltung-lupo.ac2** basieren.


