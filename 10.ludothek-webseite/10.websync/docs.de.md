---
title: 'WebSync'
taxonomy:
    category:
        - docs
visible: true
---

Auf der Webseite kann der Ausleihhstatus (verfügbar/reserviert/ausgeliehen) des Spiels angezeigt werden:
![ausleihstatus-website](../../images/ausleihstatus-website.png)

- grün = Spiel ist verfügbar
- rot = Spiel ist ausgeliehen
- orange = Spiel ist reserviert

Der orange Punkt (=Spiel ist reserviert) wird angezeigt, wenn:
- das Spiel ab "sofort" reserviert ist
- das Reservationsdatum des Spiels weniger als 35 Tage in der Zukunft liegt
- Online-Reservationen, die nicht älter als 14 Tage sind (und noch nicht im LUPO erfasst)


Neben dem Ausleihstatus ist das WebSync Programm auch zuständig zur Übermittlung der vom Kunden ausgeliehenen Spiele (für Kundenlogin auf der Webseite) sowie zum Einlesen der durch den Kunden online getätigten Verlängerungen.

## WebSync einrichten

Das WebSync-Programm kann im Fenster **Joomla / Internetexport** konfiguriert und gestartet werden.

![spielliste_exportfenster](../../images/spielliste_exportfenster.png)


![internetexport-websync](../../images/internetexport-websync.png)

Der Knopf <span class="btn-lupo">WebSync starten</span> startet WebSync. Läuft WebSync bereits (auch mit ausgeblendetem Fenster), so heisst der Knopf <span class="btn-lupo">WebSync anzeigen (läuft)</span> und zeigt das WebSync-Fenster an.

Wenn WebSync genutzt wird, sollte es automatisch mit dem LUPO-Programm gestartet werden. Falls im Netzwerk gearbeitet wird, empfiehlt sich, dass das WebSync auf dem "Haupt"-PC ausgeführt wird.

!! Wird im Netzwerk gearbeitet, darf das WebSync-Programm nur einmal gestartet werden. Alle Änderungen vom anderen PC, z.B. Rücknahmen, werden auch vom Haupt-PC erkannt und an die Webseite geschickt.

### Automatische Verbindung mit ludothek.net

Für Webseiten auf ludothek.net muss WebSync nicht von Hand eingerichtet werden. Ist LUPO registriert und das Feld **Website URL** noch leer, sucht LUPO beim Öffnen des Reiters **WebSync** die Ludothek zur LUPO-Lizenz auf ludothek.net. Neben den Feldern steht dabei «Verbindung mit ludothek.net wird gesucht ...». Wird die Ludothek gefunden, trägt LUPO Website URL und Authentifizierungs-Code ein, stellt das Exportformat auf Version 4 und prüft die Verbindung.

Mögliche Meldungen:

| Meldung | Bedeutung |
|---|---|
| Mit … verbunden. | Alles ist eingetragen, WebSync kann gestartet werden. |
| … gefunden. Das Token wird dort schon benutzt … | Die Webseite ist schon mit einem LUPO verbunden. LUPO trägt nur die URL ein. Den Authentifizierungs-Code aus der Verwaltung von ludothek.net kopieren und eintragen. |
| Zu dieser LUPO-Lizenz gibt es noch keine Ludothek auf ludothek.net. | Die Webseite ist noch nicht eingerichtet oder auf eine andere Lizenz angemeldet. |
| Verbindung mit ludothek.net fehlgeschlagen: … | Keine Verbindung, z.B. ohne Internet. Die Felder können auch von Hand ausgefüllt werden. |

Der Link <span class="btn-lupo">Website Administrator öffnen</span> öffnet bei ludothek.net direkt die Verwaltung der Webseite.

Wenn Sie das Gefühl haben, dass die Verfügbarkeitspunkte (grün/rot/orange) online nicht aktuell sind dann kann im Joomla bei Spielliste aktualisieren der letzte Zeitpunkt des Uploads / WebSync nachgeschaut werden:

![spielliste_letzter_upload](../../images/spielliste_letzter_upload.png)

### Kundenlogin
Die Zugangsdaten für den Kunden können auf den Ausleih-Bon gedruckt werden. 

Wenn der Kunde sich auf der Webseite anmeldet, sieht er seine ausgeliehenen Spiele und kann diese verlängern (sofern diese Funktion aktiviert ist).

**Webcode (ludothek.net):** Bei Webseiten auf ludothek.net erhält jeder Kunde einen zufälligen Code für die Anmeldung. Er steht auf dem Ausleih-Bon (QR-Code Kundenlogin). Im Fenster **Adressen** zeigt der Link **Webcode** den Code des Kunden an. Ging ein Bon verloren, kann dort ein neuer Code erzeugt werden: Alte Bons und QR-Codes gelten danach nicht mehr. Der neue Code gilt auf der Webseite nach dem nächsten WebSync, in der Regel nach wenigen Minuten.

![kundenlogin](../../images/kundenlogin.png)

Die Verlängerung ist nicht möglich, wenn:
- Das Spiel bereits einmal verlängert wurde
- Das Rückgabedatum kleiner als heute ist (Spiel mit Rückgabedatum heute können noch verlängert werden)
- Eine Reservation in weniger als 35 Tagen nach dem Rückgabedatum vorhanden ist
- Das Spiel im LUPO als nicht verlängerbar gespeichert ist
- Bei den Einstellungen der Joomla LUPO-Komponente verlängern nicht aktiviert ist


### Loginlink in E-Mail  
Im einen Erinnerungs- oder Mahnungs-E-Mail kann der Platzhalter **{{LOGINLINK}}** eingefügt werden. Im E-Mail an den Kunden wird dann dort der Link eingefügt, über welchen der Kunde direkt und ohne Anmeldung auf seinem Kundenprofil landet.

Wird bei **Loginlink-Text** der Wert "Spiele online verlängern" eingefügt, so erscheint der Link als [Spiele online verlängern](https://example.com/sortiment/kundenlogin?ll=0-LULU), ansonsten wird nur die URL angezeigt: [https://example.com/sortiment/kundenlogin?ll=0-LULU](https://example.com/sortiment/kundenlogin?ll=0-LULU) 

Der **Loginlink** wird im Fenster **Joomla / Internetexport** im Reiter **WebSync** eingetragen. Derselbe Link wird auch für den QR-Code auf dem Ausleih-Bon und im Adressfenster verwendet.

!!! **Webseiten auf ludothek.net** (Exportformat Version 4): Der Loginlink wird automatisch aus der Webseite URL gebildet, z.B. https://ludothek-zofingen.ch/konto, und kann nicht verändert werden. Der Kunde meldet sich dort mit Kundennummer und Passwort an. Ein früher eingetragener Loginlink bleibt gespeichert und gilt wieder, wenn auf Version 3 zurückgestellt wird.

![](../../images/email-erinnerung-einstellungen.png?classes=caption "E-Mailkonfiguration im Fenster Briefeinstellungen")


![](../../images/email-erinnerung.png?classes=caption "E-Mail mit ersetzten Platzhalter")


#### WebSync Fenster beim automatischen Öffnen nicht anzeigen

Ist diese Option aktiviert erscheint, so erscheint das WebSync nicht als Reiter neben dem Übersicht-Reiter. Falls WebSync läuft, wird in der Übersicht links unten ein Icon angezeigt.

![websync-icon](../../images/websync-uebersichticon.png?classes=caption "Mit einem Klick auf das Icon öffnet sich das WebSync-Fenster")


![websync](../../images/websync.png?classes=caption "WebSync-Fenster mit Log-Anzeige")

### WebSync Einstellungen

Alle Einstellungen von WebSync befinden sich im Fenster **Joomla / Internetexport** im Reiter **WebSync**. Der Button <span class="btn-lupo">Einstellungen</span> im WebSync-Fenster öffnet direkt diesen Reiter (Bild oben).

Änderungen werden beim Verlassen des Feldes gespeichert. Nach einer Änderung von Webseite URL oder Authentifizierungs-Code prüft LUPO die Verbindung zur Webseite und zeigt das Ergebnis neben den Feldern an: ein grüner Haken, wenn die Webseite erreichbar ist und den Code akzeptiert, sonst ein rotes Kreuz mit der Fehlermeldung. Fährt man mit der Maus über die Meldung, wird sie vollständig angezeigt. Läuft WebSync gerade, wird es nach einer Änderung von Webseite URL, Authentifizierungs-Code oder Aktualisierungsintervall automatisch neu gestartet und überträgt die Daten sofort. Ein gestopptes WebSync bleibt gestoppt.

Fehlen beim Start von WebSync die Webseite URL oder der Authentifizierungs-Code, so öffnet sich der Reiter WebSync automatisch. Sobald die URL eingetragen ist, startet WebSync.

**Auf diesem PC WebSync automatisch beim Start von LUPO ausführen**  
Diese Einstellung gilt nur für den PC, an dem sie gesetzt wird (siehe Hinweis zum Netzwerk oben).

**Verlängerungen**  
Es kann definiert werden ob Online-Verlängerungen kostenlos sind. Ist die Verlängerung nicht kostenlos, zählt dieselbe Logik, wie wenn im Ausleihfenster das Spiel manuell für den Kunden verlängert wird. 

Die Anzahl Verlängerungs-Tage sind in den [Einstellungen](/einstellungen/allgemeine-einstellungen/ausleihen#spiele-verlängern) definiert. Es werden die Tage der untersten Option verwendet (altes Rückgabedatum + x Tage). Beim Einlesen und Verarbeiten der verlängerten Spiele in LUPO wird der Ferienplan berücksichtigt. 

**Aktualisierungsintervall in Minuten**  
In diesem Intervall werden die Daten auf den WebServer geladen bzw. von diesem abgerufen. Der Mindestwert beträgt 5 Minuten.

**Webseite URL**  
Tragen Sie hier die Adresse Ihrer Webseite ein, z.B. https://ludothek-zofingen.ch. Fehlt https://, wird es ergänzt. Wird die URL geändert, überträgt WebSync beim nächsten Durchlauf alle Daten neu.

**Authentifizierungs-Code**  
Dies ist das "Passwort" für den Dienst zum Schreiben und Lesen der Daten auf Ihrer Webseite. Ist das Feld leer, erzeugt LUPO beim Eintragen der URL einen zufälligen Code.
Derselbe Wert muss im Joomla-Administrator bei den LUPO-Optionen gespeichert werden (siehe Einstellungen in Joomla weiter unten).

**Sperrtage für Retouren**  
Falls bei Sperrtage eine Zahl eingetragen ist, gelten zurückgebrachte Spiele auf der Webseite für die Anzahl eingetragener Tage über das Rückgabedatum hinaus als ausgeliehen.

**Datenschutzfreundlicher Modus**  
Ist das Häkchen gesetzt, werden Telefonnummer und E-Mail-Adresse der Kunden nicht an die Webseite übermittelt.

**Beim WebSync auch Änderungen am Spiele-Katalog übermitteln**  
Nur für Webseiten auf ludothek.net (Exportformat Version 4), standardmässig ausgeschaltet. Ist das Häkchen gesetzt, lädt WebSync bei jedem Durchlauf zusätzlich die seit dem letzten Upload geänderten Spiele und Spielfotos auf die Webseite. Der <span class="btn-lupo">Web-Upload</span> im Reiter **Katalog auf Webseite aktualisieren** ist dann nur noch selten nötig. Der erste Durchlauf überträgt den ganzen Katalog und kann länger dauern. Das Ergebnis steht im Log des WebSync-Fensters, bei einem Fehler wird die WebSync-Anzeige in der Übersicht rot.


## Einstellungen in Joomla  

Im Joomla-Administrator kann unter **System → Konfiguration → LUPO Spielliste** im Reiter **Online-Dienste** folgendes definiert werden:

![websync-online](../../images/websync-online_j4.png)

Der Auth-Code muss mit dem im LUPO eingetragenen Wert korrespondieren. 

