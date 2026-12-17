---
title: 'Setup ausführen'
taxonomy:
    category:
        - docs
visible: true
---

!!! Der Windows-Benutzer, mit welchem LUPO später verwendet wird, muss während der Installation über Administrator-Rechte verfügen.

Starten Sie die Datei **Setup_Lupo_de.exe**, um mit der Installation zu beginnen. Falls die Windows-Benutzerkontensteuerung nachfragt, ob die Software installiert werden soll, beantworten Sie dies mit Ja. Folgen Sie nun den Anweisungen des Setup-Assistenten, welcher Sie durch die Installation führt.

![Install](../../images/install-welcome.png)

Klicken Sie auf <span class="btn-lupo">Weiter ></span>, bis folgendes Fenster angezeigt wird:

![Install](../../images/install-components.png)

Folgende Komponenten können gewählt werden:

| Komponente | Funktion |
|---|---|
| LUPO 12 entfernen | Der Programmordner einer älteren LUPO-Installation (z. B. C:\\Lupo12) wird vor der Installation entfernt. Benutzerdateien (Datenbank und Logos) bleiben dabei erhalten. Wird nur angezeigt, wenn LUPO 12 installiert ist. |
| MS Access 365 Runtime | Die Access Runtime wird während der Installation von Microsoft heruntergeladen und installiert (Internetverbindung erforderlich). Ist bereits ein Microsoft Access installiert, so ist das Häkchen nicht gesetzt. |
| Access 2010 Runtime deinstallieren | Entfernt die alte Microsoft Access 2010 Runtime. Nur wählen, wenn Access 365 oder die Access 365 Runtime installiert ist oder mit installiert wird. Wird nur angezeigt, wenn die Access 2010 Runtime installiert ist. |
| LUPO 2026 | Das LUPO-Programm (erforderlich) sowie auf Wunsch die Verknüpfungen im Startmenü (**Startmenü-Icons**) und auf dem Desktop (**Desktop Icons**) |
| EPSON Bondrucker | Die Software zum Ansteuern eines EPSON Bondruckers (EPSON OPOS ADK). Detaillierte Informationen dazu sind in der [Anleitung EPSON Bondrucker](/installation/epson-bondrucker) zu finden. |
| Brother b-PAC | Die Software zum Drucken auf Brother P-touch Etikettendrucker |
| WinRAR | Ein Programm, um LUPO-Datensicherungen manuell zu öffnen |

#### Microsoft Access Runtime

LUPO ist eine Microsoft Access Datenbank und benötigt deshalb ein installiertes Microsoft Access oder die kostenlose Access Runtime. Das LUPO-Setup installiert bei Bedarf die aktuelle Microsoft 365 Access Runtime. Die Runtime kann auch selbst von Microsoft heruntergeladen und installiert werden:
https://support.microsoft.com/de-de/office/herunterladen-und-installieren-von-microsoft-365-access-runtime-185c5a32-8ba9-491e-ac76-91cbe3ea09c9

![Install](../../images/download-access-runtime.png)

#### 32-Bit oder 64-Bit

LUPO gibt es in einer 32-Bit und einer 64-Bit Version. Entscheidend ist, welches Microsoft Office bzw. welche Access Runtime auf dem Computer installiert ist:

| Installiertes Office / Access | LUPO-Setup |
|---|---|
| Kein Office oder Office 32-Bit | **Setup_Lupo_de.exe** (32-Bit) |
| Office 64-Bit | **Setup64_Lupo_de.exe** (64-Bit) |

Ist ein 64-Bit Office installiert, so kann die 32-Bit Version von LUPO nicht installiert werden. Das Setup bricht in diesem Fall mit einer Meldung ab. Die Bitversion des installierten Office wird z. B. in Word unter **Datei → Konto → Info zu Word** angezeigt.

! Bei der 64-Bit Version wird der Bondrucker über das Hilfsprogramm OposPrintBridge.exe angesteuert, welches mit LUPO installiert wird. Für den Benutzer ändert sich dabei nichts.

#### Der Installationsassistent erstellt folgende Ordner:

| Ordner                               | Funktion                                                                                                                                                                      |
|--------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| C:\Lupo13        | Das Programmverzeichnis: Hier sind alle von LUPO benötigten Dateien gespeichert.                                                                                               |
| C:\Lupo13\Backup | Der Ordner für die Datensicherungen                                                                                                                                            |
| C:\Lupo_Daten                        | Das Datenverzeichnis mit Ihren persönlichen Daten: Die Datenbank mit den Adressen, Ausleihen, Spielen usw. Lupo13_Daten.accdb und die Logo-Dateien sind hier gespeichert. |
| C:\Lupo_Daten\Etiketten              | Ordner für die Etiketten-Vorlagen der DYMO- und P-touch Etikettendrucker                                                                                                      |
| C:\Lupo_Daten\Spiele-Fotos           | In diesem Unterordner werden die Fotos der Spiele gespeichert                                                                                                                 |
| C:\Lupo_Daten\Spiele-Fotos-Web       | In diesem Unterordner werden die alternativen Fotos für die Webseite gespeichert                                                                                              |
| C:\Lupo_Daten\Spiele-Fotos-Kategorie | In diesem Unterordner werden die Fotos für Spielarten und Alterskategorien gespeichert                                                                                        |
| C:\Lupo_Daten\Spielanleitungen       | In diesem Unterordner werden die Spielanleitungen (z. B. pdf) gespeichert                                                                                                     |
