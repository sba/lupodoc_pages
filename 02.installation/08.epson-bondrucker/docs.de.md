---
title: 'EPSON Bondrucker'
taxonomy:
    category:
        - docs
visible: true
---

## EPSON Bondrucker installieren

Diese Installationsanleitung gilt für die EPSON-Drucker **TM-U220D / TM-T88III / TM-T88IV / TM-T88V / TM-T20 / TM-T20II / TM-T20III / TM-T20IV**. Der Bondrucker wird direkt über die OPOS / UPOS Schnittstelle angesteuert und muss nicht als Windows-Drucker installiert werden. Der Drucker muss bei den Windows-Einstellungen unter **Drucker & Scanner** nicht aufgelistet sein.

#### EPSON OPOS ADK 3.0 installieren

Die Bondrucker-Software (EPSON OPOS ADK) kann zusammen mit den LUPO-Programmdateien installiert werden. Wählen Sie dazu im LUPO Installationsassistent das Häkchen **EPSON Bondrucker** an:

![installation_bondrucker](../../images/installation_bondrucker.png)

Falls bereits eine aktuelle LUPO-Version installiert ist, dann kann das Programm zur Ansteuerung des Druckers auch von unserer Webseite heruntergeladen werden (Menüband **Hilfe & mehr → Downloads**).

!! **SetupPOS Version 2.5 oder älter**  
!! Wenn eine ältere Version des Bondrucker-Treibers installiert ist, z.B. für den TM-T210D Drucker, dann muss diese zuerst deinstalliert werden. Das «darüber installieren» der Version 3.0 funktioniert nicht.



!! **Windows Drucker**  
!! Der Drucker wird direkt aus LUPO über spezielle Drucker-Kommandos angesteuert. Es muss NICHT als Windows-Drucker (unter Drucker und Scanner) installiert werden.

#### Druckertreiber konfigurieren

Nach erfolgreicher Installation muss der Bondrucker konfiguriert werden. Starten Sie dazu das Programm **SetupPOS** 
(Windows-Taste <kbd>⊞</kbd> drücken, dann **SetupPOS** schreiben / suchen)

![drucktreiber_konfigurieren](../../images/drucktreiber_konfigurieren.png)

Mit einem Klick auf das Symbol ganz links (Add New Device) öffnet sich folgendes Fenster. Wählen Sie **POSPrinter** als DeviceClass falls Sie danach gefragt werden.

![Druckmodell_hinzufuegen](../../images/Druckmodell_hinzufuegen.png)

1. **Ihr Druckermodell auswählen:** z. B. TM-T20III
2. **Ihr Druckermodell schreiben:** genau gleich wie das gewählte Modell, z. B. TM-T20III
3. **Weiter mit Next**

![druckmodell_testen](../../images/druckmodell_testen.png)

4. **Drucker testen.** <span class="btn-lupo">CheckHealth Interactive</span> öffnet ein Fenster zum Testen des Druckers. Werden beim Klicken auf <span class="btn-lupo">Start</span> einige Zeilen gedruckt, so ist der Druckertreiber korrekt installiert.

!! Wenn bei TMPORT Settings „(none)" steht, dann muss ein Port ausgewählt werden oder mit <span class="btn-lupo">Make Port</span> ein neuer erstellt werden. 

5. Mit <span class="btn-lupo">Finish</span> wird die Installation abgeschlossen.


#### 64-Bit Version von LUPO

Die Druckertreiber von EPSON (OCX) gibt es nur in einer 32-Bit Version. Wird LUPO mit einem 64-Bit Access verwendet, steuert LUPO den Bondrucker deshalb über das mitgelieferte Hilfsprogramm **OposPrintBridge.exe** an. Installation und Konfiguration des Druckertreibers sind gleich wie bei der 32-Bit Version.

#### LUPO konfigurieren

Nach der Installation und Konfiguration des Druckertreibers muss im LUPO bei den [Bondrucker-Programmeinstellungen](../../einstellungen/allgemeine-einstellungen/bondrucker) noch das Druckermodell bestimmt werden. Wählen Sie dazu im Auswahlfeld POS-Printer Ihr Bondruckermodell aus.

![lupo_drucker_konfigurieren](../../images/bondrucker.png)

Wenn im Netzwerk gearbeitet wird, muss auf dem PC mit angeschlossenem Bondrucker das Häkchen **An diesem Computer ist ein Bondrucker angeschlossen** aktiviert sein. Die Option **Drucken via Netzwerk aktivieren** muss auf beiden Computern aktiviert sein. Der Druckertreiber (Setup-POS) muss nur auf dem PC, an welchem der Bondrucker angeschlossen ist, installiert werden.

#### Bondrucker-Modelle (EPSON)

Wenn Sie nicht sicher sind, welchen Bondrucker Sie verwenden, können Sie anhand der folgenden Bilder Ihr Druckermodell bestimmen:

![bondrucker_modelle](../../images/bondrucker_modelle.png)
