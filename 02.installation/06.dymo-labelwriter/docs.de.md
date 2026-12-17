---
title: 'DYMO LabelWriter'
taxonomy:
    category:
        - docs
visible: true
---

#### Druckertreiber und «DYMO Label v.8»-Software installieren

Installieren Sie – bevor Sie den Drucker am PC anschliessen – die Software DYMO Label v.8.7.4

[Download DYMO Label v.8.7](https://www.ludothekprogramm.ch/download/item/dymo)

!! Die Software **DYMO Connect for Desktop** wird von LUPO nicht unterstützt

! Läuft LUPO mit 64-Bit-Access (64-Bit-Installer), muss auch die DYMO-Software als 64-Bit-Version installiert sein. Sonst meldet LUPO beim Drucken «Fehler beim Drucken auf DYMO LabelWriter / P-touch» und nennt die benötigte Software (DYMO Label Software 64 Bit).

Bei der Installation von LUPO werden Etiketten-Vorlagedateien (Endung .label) in den Ordner C:\\Lupo_Daten\\Etiketten kopiert:

![dymo_vorlagedateien](../../images/dymo_vorlagedateien.png)

Dies sind alles Vorlagen der Etikettengrösse 32 mm x 57 mm (Art. N° 11354). Selbstverständlich kann jedes beliebige andere Etikettenformat verwendet werden.

Öffnen Sie mit der DYMO Label v.8 Software eine Label-Datei:

![dymo_label](../../images/dymo_label.png)

Unter dem Reiter Einfügen können Sie frei Texte und Bilder dem Etikett hinzufügen oder bestehende Elemente anpassen.

#### Etiketten einrichten

Damit LUPO den Barcode oder Spielnamen mit Inhalt füllen kann, müssen die Objekte mit dem korrekten Objektnamen versehen werden. Klicken Sie dazu im **Einfügen-Modus** mit der rechten Maustaste auf ein Objekt, dann wählen Sie **Eigenschaften**.

![dymo_etiketten](../../images/dymo_etiketten.png)

Gültige Objektnamen, welche von LUPO mit Inhalt gefüllt werden können:

**Spiel-Barcode**
```
LUDOTHEK
BARCODE
SPNR
GEBÜHR
SPIELNAME
AUSFÜHRUNG
SPIELNAME-AUSFÜHRUNG
ART
ARTKURZ
ALTER
ALTERKURZ
LAGERORT
INHALT
LIEFERANT
HERSTELLER
AZSPIELER
SPIELDAUER
AUSLEIHTAGE
KAUFPREIS
KATALOGPREIS
BESCHREIBUNG
BESCHREIBUNG_TITEL
BESCHREIBUNG-TITEL
URL
URL-BESCHREIBUNG
```
URL und URL-BESCHREIBUNG enthalten den Link und die Beschreibung des beim Spiel hinterlegten Erklärvideos (z. B. für einen QR-Code).

**Kunden-Barcode**
```
LUDOTHEK
BARCODE
ADRNR
VORNAME
NACHNAME
VORNAME_NACHNAME
VORNAME-NACHNAME
GRUPPE
STRASSE
PLZ
ORT
PLZ-ORT
ABOENDDAT
```

#### LUPO-Einstellungen

Unter **Übersicht → Einstellungen → Programmeinstellungen** im Register **Spiel-Barcode** beim Etikettendrucker DYMO/P-touch die Label-Datei wählen. Am Dateityp (.label) erkennt LUPO, dass auf einen DYMO-Drucker gedruckt wird. Mit dem Knopf für den Testdruck kann die Einstellung gleich geprüft werden.

![einstellungen](../../images/einstellungen.png)

Und für die Kunden-Barcodes im Register **Kunden, Barcodes & Abokarten**:

![einstellungen_etiketten](../../images/einstellungen_etiketten.png)

#### Einzelne Etikette drucken

Die Etikette eines Spiels kann durch Klicken auf den Barcode-Knopf im Fenster **Spiele** gedruckt werden. Dort kann auch eine andere Etikettendatei (z. B. für den Spielinhalt) gewählt werden:

![etiketten_drucken](../../images/etiketten_drucken.png)

Im **Adressfenster** befindet sich hinter der Adressnummer ein Barcode-Knopf zum Drucken des Etiketts.

Ebenfalls kann im Fenster **Neue Adresse** direkt nach dem Eintippen der Adresse ein Etikett gedruckt werden:

![neue_adresse_erfassen](../../images/neue_adresse_erfassen.png)

!! Die DYMO-LabelWriter drucken mit dem Thermodirekt-Verfahren. Ein Nachteil von Thermopapier ist, dass die Etiketten mit der Zeit etwas verblassen. Hitze, direktes Sonnenlicht, aber auch die Kunststoffausdünstung von Plastikfolien können diesen Prozess noch beschleunigen. Deshalb sollten die Etiketten nicht mit einer Schutzfolie überklebt werden.
