---
title: 'Etikettendrucker Brother'
taxonomy:
    category:
        - docs
visible: true
---

#### Druckertreiber und «P-touch Editor»-Software installieren

!! Installieren Sie als Erstes die Etikettendrucker-Software, welche den Druckertreiber und den P-touch Editor enthält.

Die Setupdatei kann von unserer Webseite heruntergeladen werden:
[Download Brother Druckertreiber und P-touch](https://www.ludothekprogramm.ch/brother)

#### Software b-PAC

Um den Drucker aus LUPO anzusteuern, wird neben dem Druckertreiber auch noch die b-PAC Software benötigt.
Diese kann zusammen mit dem LUPO-Setup installiert (Komponente **Brother b-PAC**) oder einzeln heruntergeladen und installiert werden:

[Download Brother b-PAC](https://www.ludothekprogramm.ch/download/item/brother-b-pac)

! Läuft LUPO mit 64-Bit-Access (64-Bit-Installer), wird die 64-Bit-Version von b-PAC benötigt (**Brother b-PAC3 Client Component (64bit)**). Fehlt sie, meldet LUPO beim Drucken «Fehler beim Drucken auf DYMO LabelWriter / P-touch» und nennt die benötigte Software.

#### Software P-touch Editor

LUPO nutzt zum Drucken Etiketten, welche in der «P-touch Editor»-Software gestaltet wurden. Damit besteht maximale Freiheit beim Layout der Barcode-Etikette. Beispielsweise kann eine eigene Schriftart verwendet oder das Logo der Ludothek auf dem Etikett platziert werden.

Bei der Installation von LUPO werden Etiketten-Vorlagedateien (Endung .lbx) in den Ordner `C:\Lupo_Daten\Etiketten` kopiert:

![brother-lbx-dateien](../../images/brother-lbx-dateien.png)

Die Vorlagen sind für Endlosetiketten mit 50 mm und 62 mm Breite. Selbstverständlich kann jedes beliebige andere Etikettenformat verwendet werden. Die früher mitgelieferten Vorlagen für Etiketten 62 mm x 29 mm werden nicht mehr installiert, bereits vorhandene Dateien bleiben aber erhalten.

!! Die .label-Dateien sind für den DYMO-Drucker und können gelöscht werden.

Öffnen Sie mit der P-touch Editor Software eine Label-Datei:

![brother-p-touch-editor](../../images/brother-p-touch-editor.png)

Unter dem Reiter Einfügen können Sie frei Texte und Bilder dem Etikett hinzufügen oder bestehende Elemente anpassen.

#### Etiketten einrichten

Damit LUPO den Barcode oder Spielnamen mit Inhalt füllen kann, müssen die Objekte mit dem korrekten Objektnamen versehen werden. 
Klicken Sie dazu im **Einfügen-Modus** mit der rechten Maustaste auf ein Objekt, dann wählen Sie **Eigenschaften**.

![p-touch-editor-eigenschaften](../../images/brother-p-touch-editor-eigenschaften.png)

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
URL und URL-BESCHREIBUNG enthalten den Link und die Beschreibung des beim Spiel hinterlegten Erklärvideos. Ist beim Spiel ein Erklärvideo hinterlegt, so wird auf der Endlos-Etikette mit dem Spielinhalt ein QR-Code zum Video gedruckt (Vorlagedateien lupo_qrcode_…).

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

Unter **Übersicht → Einstellungen → Programmeinstellungen** im Register **Spiel-Barcode** beim Etikettendrucker DYMO/P-touch die Label-Datei wählen. Am Dateityp (.lbx) erkennt LUPO, dass auf einen Brother-Drucker gedruckt wird. Mit dem Knopf für den Testdruck kann die Einstellung gleich geprüft werden.

Mit der Option **P-touch: Etiketten automatisch schneiden (Auto-Cut = On)** werden Endlosetiketten nach dem Drucken automatisch abgeschnitten.

![einstellungen-spieletiketten](../../images/brother-einstellungen-spieletiketten.png)

Und für die Kunden-Barcodes im Register **Kunden, Barcodes & Abokarten**:

![einstellungen-kundenetiketten](../../images/brother-einstellungen-kundenetiketten.png)

#### Einzelne Etikette drucken

Die Etikette eines Spiels kann durch Klicken auf den Barcode-Knopf im Fenster **Spiele** gedruckt werden. Dort kann auch eine andere Etikettendatei (z. B. für den Spielinhalt) gewählt werden:

![brother-spielfenster](../../images/brother-spielfenster.png)

Im **Adressfenster** befindet sich hinter der Adressnummer ein Barcode-Knopf zum Drucken des Etiketts.

Ebenfalls kann im Fenster **Neue Adresse** direkt nach dem Eintippen der Adresse ein Etikett gedruckt werden:

![neue_adresse_erfassen](../../images/neue_adresse_erfassen.png)

Auch die Barcodes mehrerer Spiele (**Übersicht → Etiketten und Briefe drucken → Spiel Barcode-Etiketten drucken**) und die Adressetiketten der gemahnten Kunden (Fenster **Mahnungen**) können auf den Etikettendrucker gedruckt werden.

!! Der QL-800 Etikettendrucker druckt mit dem Thermodirekt-Verfahren. 
Ein Nachteil von Thermopapier ist, dass die Etiketten mit der Zeit etwas verblassen. Hitze, direktes Sonnenlicht, aber auch die Kunststoffausdünstung von Plastikfolien können diesen Prozess noch beschleunigen. 
Deshalb sollten die Etiketten nicht mit einer Schutzfolie überklebt werden.
