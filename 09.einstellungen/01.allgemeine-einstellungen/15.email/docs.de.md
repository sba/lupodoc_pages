---
title: E-Mail
taxonomy:
    category:
        - docs
visible: true
---

Mit LUPO können Mahnungen und Erinnerungen für verspätete Spiele, die Information, dass ein reserviertes Spiel abholbereit ist, Quittungen und eigene Briefe per E-Mail versendet werden. Dazu muss das Häkchen **E-Mail-Funktionen verwenden** gesetzt sein.

![email](../../../images/email.png)

#### E-Mails mit ludothek.net versenden

Für Ludotheken mit einer Webseite auf ludothek.net. Die E-Mails werden über die Webseite versendet: Absender, Antwortadresse und Layout kommen von der Webseite, die Felder für Outlook, Thunderbird und SMTP sind deshalb gesperrt. Voraussetzung ist, dass WebSync mit ludothek.net verbunden ist (Exportformat Version 4, siehe [WebSync](/ludothek-webseite/websync)).

E-Mails und Newsletter über ludothek.net gehen nur mit einem gültigen LUPO-Abo. LUPO prüft das Abo beim Wählen der Option, beim Test-E-Mail, beim Programmstart (einmal pro Tag) und vor dem Versand:

- Ist das Abo abgelaufen, erscheint eine Warnung. Der Versand funktioniert noch 30 Tage weiter.
- Danach ist der Versand gesperrt. LUPO meldet «E-Mail über ludothek.net gesperrt». Das Abo verlängern oder ein anderes Mailprogramm wählen.
- Ist WebSync nicht mit ludothek.net verbunden, meldet LUPO «ludothek.net nicht eingerichtet».

Beim Test-E-Mail wird kein Anhang mitgeschickt.

#### E-Mails mit Outlook versenden

Dazu muss Microsoft Outlook installiert und ein E-Mail-Konto eingerichtet sein. Falls Sie die E-Mails vor dem Versand anschauen möchten, dann kann die Einstellung **Vor dem Senden E-Mail anzeigen** aktiviert werden.

#### E-Mails mit Mozilla Thunderbird versenden

Um E-Mails mit Thunderbird zu versenden, muss der **Programmpfad** zur exe-Datei definiert werden. Thunderbird kann über den angezeigten Link heruntergeladen werden. Beim Versenden wird jedes E-Mail in einem eigenen Fenster geöffnet und muss manuell durch Drücken von **Senden** abgeschickt werden.

#### E-Mails direkt versenden

E-Mails werden direkt aus LUPO an einen SMTP-Server geschickt und von diesem versendet. Sie können dies über den Server smtp.ludothekprogramm.ch tun oder einen eigenen verwenden. Dazu müssen Sie die Server-Adresse, den Port, Benutzername und Passwort kennen. Je nach Server muss **Use SSL** bzw. **Send TLS** aktiviert werden (Angaben des E-Mail-Anbieters).

**E-Mail von** ist die Absenderadresse des E-Mails, **Antwort an** ist optional und kann verwendet werden, wenn Antwort-E-Mails an eine andere Adresse als den Absender geschickt werden sollen. Ist bei **Blindkopie (BCC)** eine Adresse eingetragen, so erhält diese eine Kopie jedes versendeten E-Mails.

Die Signatur wird unten an jede E-Mail angefügt (aber nicht bei Versand mit Outlook oder Thunderbird).


!! Falls der Direkt-Versand von E-Mails nicht klappt, prüfen Sie, ob Ihre Firewall oder der Virenscanner den Port blockt. Je nach System und Aufbau des Netzwerkes kann auch Ihr Internet-Router eine Firewall haben und ausgehende E-Mails blockieren.

#### E-Mail Massenversand

Bei **Anzahl E-Mailadressen pro Paket bei Massenversand** wird festgelegt, wie viele Adressen beim [Massen-E-Mail](/statistik-listen/adressen#e-mail-massenversand) in einem Block aufgelistet werden (Standard 50). Bei ludothek.net werden keine Pakete gebildet, LUPO schickt die Empfängerliste für den Newsletter an die Webseite.

#### Test-E-Mail versenden

Es wird eine Test-E-Mail mit der von Ihnen gewählten Konfiguration versendet. Konnte das E-Mail fehlerfrei von LUPO ausgeliefert werden, wird hinter dem Knopf ein grünes Häkchen angezeigt:

![test-email](../../../images/test-email.png)
