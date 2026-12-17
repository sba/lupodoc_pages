---
title: Adressen
taxonomy:
    category:
        - docs
visible: true
---

Die Liste zeigt alle aktiven Adressen. Gelöschte Adressen werden nicht angezeigt.

![aktive-adressen](../../images/statistik-adressliste.png)

!!!! In allen Listen können Sie die Datensätze sortieren und filtern und in die Zwischenablage kopieren. Um den Listeninhalt zu kopieren, markieren Sie alle Datensätze, indem Sie auf die linke Ecke oben in der Liste klicken. Danach drücken Sie <kbd>Ctrl</kbd>+<kbd>c</kbd>, um die Daten in die Zwischenablage zu kopieren. Anschliessend können sie in ein anderes Programm wie z. B. Word oder Excel eingefügt und von dort formatiert ausgedruckt, als Serienbrief-Datenquelle oder anderweitig genutzt werden.

### Datentabelle speichern

Die im Tabellenblatt angezeigten Daten können mit den Knöpfen <span class="btn-lupo">Excel Export</span> oder <span class="btn-lupo">HTML Export</span> als entsprechende Datei gespeichert werden. Sortierung und Filter des Datenblattes werden dabei beachtet. Auch können die Datensätze markiert und via Zwischenablage in ein anderes Programm eingefügt werden.

### E-Mail Massenversand

Wenn Sie auf <span class="btn-lupo">Massen-E-Mail versenden</span> klicken, werden alle E-Mailadressen der Adressliste in Blöcken aufgelistet. Die meisten E-Mailanbieter akzeptieren nur eine bestimmte Anzahl E-Mail-Adressen in einem E-Mail (zum Schutz vor Spamversand). Die Paketgrösse (Standard 50, empfohlen kleiner als 100) wird unter **Einstellungen → [E-Mail](/einstellungen/allgemeine-einstellungen/email)** festgelegt. Erstellen Sie für jeden Block eine einzelne E-Mail. Mit <span class="btn-lupo">Kopieren</span> werden die Adressen in die Zwischenablage kopiert. Die E-Mailadressen sollten Sie in das BCC-Feld (Blindkopie) einfügen.

Ist im Adress-Datenblatt im Statistik-Fenster ein Filter gesetzt, so wird dieser hier berücksichtigt. So können z. B. einfach alle Adressen ausgewählt werden, welche aktuell ein gültiges Abonnement haben.

![massenemail-versenden](../../images/massenemail-versenden.png)

#### Newsletter mit ludothek.net

Ist in den Einstellungen **E-Mails mit ludothek.net versenden** gewählt, werden im Fenster keine Pakete und keine Versandknöpfe angezeigt. Stattdessen schickt <span class="btn-lupo">Liste an ludothek.net</span> die angezeigten Adressen als Empfängerliste für den Newsletter an die Webseite. Die bisherige Liste auf ludothek.net wird dabei ganz ersetzt. Adressen mit dem Häkchen **keine Werbung** werden immer weggelassen, ebenso Adressen ohne gültige E-Mail-Adresse.

Den Newsletter schreiben und versenden Sie auf ludothek.net unter **E-Mails → Newsletter**. Meldet sich ein Kunde dort vom Newsletter ab, setzt WebSync in LUPO bei seiner Adresse das Häkchen **keine Werbung**.

Der Versand ist nur mit einem gültigen LUPO-Abo möglich (siehe [E-Mail-Einstellungen](/einstellungen/allgemeine-einstellungen/email)).

### Personalisierte E-Mails verschicken

Anstelle der BCC-Variante kann je Kunde ein Mail erstellt werden. Es wird dabei der in den Briefeinstellungen bei «Eigener Brief» definierte Text genommen und eingesetzte Platzhalter werden mit den kundenspezifischen Werten ersetzt. Ist beim Eigenen Brief ein E-Mail-Anhang definiert, so wird dieser mitgesendet (z. B. ein Newsletter als PDF).
Der Knopf <span class="btn-lupo">Sende E-Mail 1 - 25 von Total xx (Eigener Brief)</span> erstellt je Kunde über das in den LUPO-Einstellungen konfigurierte Mailprogramm ein E-Mail. Mit <span class="btn-lupo">Vorschau</span> wird zuerst ein Test-E-Mail angezeigt (nicht bei SMTP). Wenn mit Thunderbird gearbeitet wird, so muss für jedes E-Mail noch der Senden-Knopf geklickt werden. Bei Outlook und SMTP kann das Mail direkt versendet werden.

Unabhängig von der E-Mail-Blockgrösse werden hier E-Mails in 25er-Blöcken generiert. Nachdem die Mails 1 - 25 verschickt wurden, ist im Dropdown 26 - 50 auszuwählen usw.

Mit <span class="btn-lupo">Briefe anzeigen (Eigener Brief)</span> wird der Eigene Brief für die Adressen als Brief in der Seitenansicht angezeigt.

### Serienbrief in Word

Bei der Installation von LUPO wird die Serienbrief-Vorlage **C:\Lupo_Daten\Serienbrief.dotx** kopiert. Der Knopf <span class="btn-lupo">Word Serienbrief öffnen</span> exportiert alle angezeigten Adressen (gesetzte Filter werden beachtet) in die Datei **C:\Lupo_Daten\Serienbrief_Datenquelle.xls** und öffnet ein neues Dokument basierend auf der Vorlage in Microsoft Word (sofern installiert).

Je nach Word-Einstellung erscheint vor dem Anzeigen des Serienbriefs folgende Frage. Sie muss mit Ja bestätigt werden:

![serienbrief-anzeigen](../../images/serienbrief-anzeigen.png)

### Adressetiketten
Mit <span class="btn-lupo">Adress-Etiketten Zweckform 3664</span> werden alle angezeigten Adressen (definierter Filter wird beachtet!) in Seitenansicht zum Drucken auf Etiketten angezeigt.

### Adressliste drucken

Das Fenster **Adressen drucken** kann mit <span class="btn-lupo">Adressliste drucken</span> geöffnet werden:

![adressen-drucken](../../images/adressen-drucken.png)

Bestimmen Sie durch Ankreuzen der entsprechenden Optionen, welche Adressen angezeigt werden sollen. Gewisse Optionen können miteinander kombiniert werden.
