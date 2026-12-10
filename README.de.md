🌍 Sprachen: [🇺🇸 English](README.md) | [🇩🇪 Deutsch](README.de.md)

<div align="center">

# 💠 GLX Auto-Upload

### Nie wieder Dateien von Hand hochladen.

*GLX Auto-Upload überwacht die Ausgabeordner auf deinem PC und bringt jede neue Version deiner Programme, Plugins und Apps auf deinen Server und zu GitHub.* ⚡

![Platform](https://img.shields.io/badge/Platform-Windows-0078D6) ![License](https://img.shields.io/badge/License-Test_14_Tage-success) ![Languages](https://img.shields.io/badge/Languages-DE_|_EN-blue) ![made by](https://img.shields.io/badge/made_by-Dreamdancer100-ff69b4)

</div>

---

## ⬇️ Download

👉 Neueste Version: [Releases](../../releases/latest)  
👉 Shop und Lizenzen: [glx-tools.de](https://glx-tools.de/product/glx-auto-upload/)

---

## 📖 Über GLX Auto-Upload

### Nie wieder Dateien von Hand hochladen

Du baust ein neues Setup, ein neues Plugin oder eine neue App, und GLX Auto-Upload erledigt den Rest. Das Programm sitzt unten rechts im Infobereich, schaut in deine Programmordner auf dem PC und merkt, sobald dort eine neue Version fertig ist. Dann lädt es sie in die Ordner auf deinem Server, die du dafür festgelegt hast. Danach bekommst du einen kurzen Bericht, was wohin gegangen ist.

### Für Programme, Plugins und Apps

Windows-Programme mit Ausgabe-Ordner und Setup (EXE oder MSI).

Auch Begleitdateien wie version.json, Was-ist-neu und PAD-Dateien (XML) für Download-Portale gehen mit, auf Wunsch je Ordner gefiltert.

Pakete wie Zip, XPI oder APK: WordPress-Plugins, Firefox-Erweiterungen, Nextcloud-Apps, Android-Apps, Webanwendungen.

Die Versionsnummer findet GLX Auto-Upload selbst: im Ordnernamen, in der version.json, in der EXE, im Dateinamen oder im Inhalt der Zip. Unter „Was gerade lokal da ist“ siehst du sofort, welche Version erkannt wird.

### Lädt nur, was wirklich fertig ist

Ein Setup zählt erst, wenn es vollständig geschrieben ist. Hochgeladen wird erst, wenn sich im Ordner eine Weile nichts mehr ändert. Halbe Dateien kommen nie auf den Server.

Ordner wie „_zu_loeschen“, „Papierkorb“ oder „backup“ werden nie als neue Version genommen.

Kurz vor dem Hochladen wird der Ordner noch einmal geprüft. Hat sich etwas geändert, wartet das Programm.

Liegt auf dem Server schon dieselbe oder eine neuere Version, wird nichts hochgeladen.

Auf Wunsch fragt es vorher nach: Hochladen, Später oder Überspringen.

### Alle gängigen Wege auf deinen Server

SFTP mit Passwort oder Schlüssel (.ppk oder OpenSSH). Passt für jede Webseite, egal ob WordPress, Joomla, TYPO3, PHPKIT oder ganz ohne CMS.

FTPS und FTP, wenn dein Hoster kein SFTP anbietet. Das Zertifikat des Servers wird gemerkt, meldet sich später ein anderes, warnt das Programm.

GLX-FTP-Seite: direkt in die Download-Ordner deiner WordPress-Seite, nur mit einem Upload-Schlüssel, ganz ohne FTP-Zugang. Prüfsumme und Versionsnummer werden dabei gleich mit eingetragen.

WordPress-Mediathek mit Anwendungspasswort.

Joomla 4 und 5 mit API-Token.

Nextcloud und WebDAV mit App-Passwort.

Du kannst mehrere Zugänge anlegen. Jedes Programm darf seinen eigenen haben.

### Neue Version gleich auf GitHub

Jede neue Version kann zusätzlich als Release erscheinen, dort, wo viele Leute nach Software suchen. Dafür gibt es oben eine eigene Seite „Veröffentlichen“ mit einem aufklappbaren Bereich je Anbieter. Deine Server-Ordner und Kategorien bleiben davon unberührt.

GitHub: Für jede Version wird ein Release mit Tag und Titel angelegt, zum Beispiel Tag „2.9.5“ und Titel „Mein Programm v2.9.5“. Der Text kommt aus deiner Whats-new- bzw. Was-ist-neu-Datei, dazu die EXE und die Textdateien.

Ordnername, Tag und Titel stellst du mit Platzhaltern wie {version} und {programm} ein und siehst sofort ein Beispiel. Welche Dateien ins Release kommen (zum Beispiel EXE und Textdateien), wählst du mit einem Klick.

### Ein Upload, viele Ziel-Ordner

Jede neue Version kann in mehrere Ordner gleichzeitig gehen, zum Beispiel Download und Update.

Inhalt ersetzen: Erst wird alles hochgeladen und geprüft, dann kommt der alte Inhalt weg. Fehlt das Setup, wird nichts gelöscht.

Nur dazulegen: Neue Dateien kommen dazu, vorhandene bleiben unangetastet.

Archiv-Unterordner mit Versionsnummer, die neuesten Versionen bleiben stehen.

Setup-Archiv: Jede Setup-EXE mit Versionsnummer im Namen, es wird nie etwas gelöscht.

Je Ordner wählst du, welche Dateien hineinkommen (zum Beispiel nur EXE oder nur JSON) oder nur einen Unterordner wie „update“.

Mehrere Programme werden gleichzeitig hochgeladen, wie viele, stellst du selbst ein (1 bis 5). Uploads in dieselben Ordner warten aufeinander.

Bei SFTP lädt das Programm nur einmal hoch und lässt den Server die weiteren Ordner selbst kopieren. Das spart bei großen Setups viel Zeit.

### Du siehst immer, was auf dem Server liegt

Die Spalte „Auf dem Server“ zeigt, welche Version wirklich in den Ziel-Ordnern liegt. Das wird beim Start, alle 15 Minuten und auf Knopfdruck nachgesehen.

Alle Meldungen liegen gestapelt in einem einzigen Fenster unten rechts, wie beim Kopieren in Windows: Fortschritt mit Ordner, Datei, Tempo und Restzeit, Rückfragen und Berichte. Ab drei Meldungen klappt der Rest ein. Das Fenster nimmt dir nie den Fokus weg und lässt sich auf eine schmale Fortschrittsleiste einklappen.

Jeder Bericht nennt den Quellordner auf deinem PC und alle Ziele. „Erneut versuchen“ liest den Ordner frisch ein.

Alle Uploads stehen im Verlauf, dazu ein ausführliches Protokoll.

### Sicher eingebaut

Ziel-Ordner müssen im eingetragenen Hauptordner liegen, damit nie versehentlich an der falschen Stelle gelöscht wird.

Passwörter werden mit Windows verschlüsselt gespeichert, nur dein Windows-Benutzer kann sie lesen.

Wird die Anmeldung abgelehnt, versucht das Programm es nicht immer wieder, damit dein Server dich nicht sperrt.

Deine Liste wird bei jedem Start und beim Speichern automatisch gesichert. Exportieren und Importieren geht auch, ohne Passwörter.

### Bequem zu bedienen

Ein runder Knopf oben zeigt, ob das Programm im Hintergrund arbeitet: grüner Ring an, roter Ring aus.

Programme in Kategorien, die du direkt in der Übersicht umbenennen oder löschen kannst. Server-Explorer zum Anklicken der Ziel-Ordner.

12 Designs, Deutsch und Englisch, Hilfe mit Suche direkt im Programm.

Updates mit einem Klick, vorher mit Prüfsumme geprüft. Eine ältere Version bekommst du einfach über ihr Setup zurück, deine Einstellungen bleiben.

### Lizenz

14 Tage kostenlos und voll nutzbar. Danach schaltest du das Programm mit deinem GLX-Token frei (Einstellungen › Lizenz). Deine Liste bleibt in der Probezeit und danach erhalten. Zum Umzug auf einen anderen PC entfernst du den Token und trägst ihn dort ein.

---

## 📸 Überblick & Screenshots

### 1️⃣ Übersicht aller überwachten Programme

<p align="center"><img src="screenshots/01.png" alt="Übersicht aller überwachten Programme" width="850"></p>

### 2️⃣ Server-Zugänge (SFTP, FTP, WordPress, Nextcloud ...)

<p align="center"><img src="screenshots/02.png" alt="Server-Zugänge (SFTP, FTP, WordPress, Nextcloud ...)" width="850"></p>

### 3️⃣ Auf GitHub veröffentlichen

<p align="center"><img src="screenshots/03.png" alt="Auf GitHub veröffentlichen" width="850"></p>

### 4️⃣ Verlauf der Uploads

<p align="center"><img src="screenshots/04.png" alt="Verlauf der Uploads" width="850"></p>

### 5️⃣ Einstellungen, Lizenz und Update

<p align="center"><img src="screenshots/05.png" alt="Einstellungen, Lizenz und Update" width="850"></p>

### 6️⃣ Integrierte Hilfe

<p align="center"><img src="screenshots/06.png" alt="Integrierte Hilfe" width="850"></p>

---

## ✨ Funktionen

- 🚀 **Findet neue Versionen selbst:** Liest die Version aus Ordnername, version.json, EXE, Dateiname oder dem Inhalt einer ZIP, für Setups, Plugins, Firefox-Add-ons, Nextcloud- und Android-Apps.
- 🧩 **Lädt nur fertige Dateien hoch:** Ein Ordner wird erst hochgeladen, wenn sich eine Weile nichts mehr ändert, und direkt vor dem Upload noch einmal geprüft. Ordner wie Backup oder Papierkorb werden ignoriert.
- ⚙️ **Alle gängigen Servertypen:** SFTP mit Passwort oder Schlüssel (.ppk oder OpenSSH), FTP und FTPS, WordPress-Mediathek, Joomla 4/5, Nextcloud und WebDAV, mit mehreren Zugängen.
- 🔒 **GitHub-Releases:** Jede neue Version kann ein GitHub-Release mit Tag, Titel, Hinweisen und Dateien werden.
- 📂 **Arbeitet mit GLX FTP-Seite:** Lädt mit einem Upload-Schlüssel direkt in die Download-Ordner deiner WordPress-Seite, ganz ohne FTP-Zugang. Prüfsumme und Version werden gleich mit eingetragen.
- ⚡ **Ein Upload, viele Ordner:** Schicke eine Version gleichzeitig in Download- und Update-Ordner, wähle Ersetzen, Nur hinzufügen oder Archivieren und filtere, welche Dateien wohin gehen.
- 🎨 **Parallele Uploads:** Mehrere Programme gleichzeitig hochladen (1 bis 5). Per SFTP werden große Setups nur einmal hochgeladen und auf dem Server kopiert.
- 🌍 **Immer wissen, was online ist:** Die Spalte „Auf dem Server“ zeigt die Version, die wirklich in den Zielordnern liegt, auch bei GitHub, geprüft alle 15 Minuten.
- 🛠️ **Sicher gebaut:** Passwörter werden von Windows verschlüsselt, Zielordner müssen im eingestellten Basisordner liegen, und abgelehnte Anmeldungen werden nicht endlos wiederholt.
- 📊 **Bequem zu bedienen:** Gestapeltes Fortschrittsfenster, das nie den Fokus stiehlt, Upload-Verlauf und Protokoll, automatische Sicherung deiner Liste, 12 Designs, Deutsch und Englisch, Hilfe mit Suche.

---

<!-- glx-inhalt:start -->
## 🔍 Was steckt drin

Stand: GLX Auto-Upload **0.7.2** (08.12.2026).

### 🌍 11 Verbindungsarten

| Art | Anmeldung | Besonderheit |
|---|---|---|
| 🔐 SFTP (Standard) | Passwort oder privater Schlüssel (.ppk oder OpenSSH) | weitere Ziel-Ordner kopiert der Server selbst |
| 🔒 FTPS | Benutzer und Passwort | Server-Zertifikat wird gemerkt |
| 📡 FTP | Benutzer und Passwort | unverschlüsselt |
| 💠 GLX FTP-Seite | Upload-Schlüssel | ab Plugin-Version 1.8.8, ohne FTP-Konto |
| 📰 WordPress-Mediathek | Anwendungspasswort | Dateien kommen nur dazu |
| 🧩 Joomla 4 und 5 | API-Token | Medien-Speicher wählbar |
| ☁️ Nextcloud | App-Passwort | |
| 🗄️ WebDAV (andere Cloud) | App-Passwort | |
| 📦 SourceForge | eigener SSH-Schlüssel, vom Programm erzeugt | optional Release-API-Schlüssel für den „Latest“-Download |
| 🐙 GitHub | Token oder „Mit GitHub verbinden“ im Browser | jede Version wird ein Release |
| ▶️ Google Play | Dienstkonto (JSON-Schlüsseldatei) | AAB in Interner Test, Geschlossener Test, Offener Test oder Produktion |

Unter **Ziele ▾** schaltest du jeden Zugang mit einem Haken vorübergehend ab – ohne Fehlermeldung.

### 🔎 So findet es die neue Version

<details>
<summary>5 Suchorte und 10 Fundstellen für die Versionsnummer</summary>

**Wo liegt die neue Version?**
- In einem Ausgabe-Ordner (Name enthält „Ausgabe“)
- In einem Unterordner mit Versionsnummer
- In Unterordnern, bis 3 Ebenen tief
- Datei im Ordner selbst oder einem Unterordner
- Direkt im gewählten Ordner

**Die Versionsnummer steht …**
- im Ordnernamen
- in der `version.json`
- in der EXE (Dateiversion)
- im Namen der EXE
- im Namen der Zip
- in der Zip (`version.json`, `manifest.json`, Plugin-Kopf, Was-ist-neu)
- im Namen der XPI
- im Namen der APK
- im Namen der DMG
- im Namen der TGZ

</details>

- **Zwei Programmarten:** Programm (Ausgabe-Ordner mit Setup) oder Paket (Zip, XPI, APK)
- **Namensfilter** mit `*`, wenn mehrere Programme in einem Ordner liegen
- **„Was gerade lokal da ist“** zeigt sofort die erkannte Version und jede Datei mit „OK“ (geht mit) oder „bleibt“
- Nie hochgeladen werden Ordner wie `_zu_loeschen`, `Papierkorb`, `alt`, `backup` und Quellcode-Archive wie `…-Quelle.zip` oder `…-source.zip`

### 📂 Ziel-Ordner und Regeln

| Regel | Was passiert |
|---|---|
| Inhalt ersetzen | erst alles hochladen und prüfen, dann den alten Inhalt entfernen – ohne Setup wird nichts gelöscht |
| Nur dazulegen | neue Dateien kommen dazu, vorhandene bleiben |
| Archiv-Unterordner | Unterordner mit Versionsnummer, die neuesten bleiben stehen |
| Setup-Archiv | nur die Setup-EXE mit Versionsnummer im Namen, nichts wird gelöscht |

**12 Dateiarten je Ordner wählbar:** Alle · EXE · MSI · ZIP · XPI · APK · AAB · DMG · TGZ · JSON · TXT · XML (PAD) – dazu beliebig viele eigene Endungen über „+“. Die PAD-Datei (`…_pad.xml`) geht immer mit, außer in Update-Ordner.

### 🐙 Veröffentlichen bei GitHub, SourceForge und Google Play

- **GitHub:** Release mit Tag und Titel aus Platzhaltern wie `{version}` und `{programm}`; die Beschreibung kommt aus `Whats-new.txt`, sonst aus `Was-ist-neu.txt`
- **SourceForge:** jede Version in einem eigenen Ordner, Ordnername mit Platzhaltern
- **Google Play:** AAB aus dem Versionsordner, Hinweise aus `Was-ist-neu.txt` (Deutsch) und `Whats-new.txt` (Englisch), je höchstens 500 Zeichen
- **„Vorhandene suchen …“** findet deine schon bestehenden GitHub-Repositories und SourceForge-Projekte und ordnet sie deinen Programmen zu
- **„Jetzt synchronisieren“** lädt die aktuelle Version nachträglich nur dorthin hoch, dein Server bleibt unberührt
- Repositories und Projekte legt GLX Auto-Upload nie selbst an

### ⚙️ Einstellungen

<details>
<summary>Verhalten, Töne, Lizenz, Sicherung</summary>

- **Design** – 12 Stück: GLX · Dunkel · Hell · OLED · Ozean · Wald · Abend · Rubin · Sand · Lavendel · Silbermuschel · Kontrast
- **Sprache** – Deutsch oder Englisch
- **Gleichzeitige Uploads** – 1 bis 5 (Standard 2); Uploads in dieselben Ordner warten aufeinander
- **Ruhezeit in Sekunden** – so lange muss der Ordner still liegen, bevor hochgeladen wird
- **Nachsehen alle … Sekunden** – wie oft die Programmordner geprüft werden
- **Versionen im Archiv behalten**
- **Beim Windows-Start nur in der Taskleiste**
- **Töne** – je ein Ton für „Erfolgreich hochgeladen“ und „Gescheitert“: 7 Bestätigungstöne, 8 Alarm- und Fehlertöne, 20 Töne aus GLX Mail, Windows-Ton, eigene WAV-Datei oder kein Ton
- **Liste sichern** – Programme, Kategorien und Ziel-Ordner als Datei, ohne Passwörter; dazu automatische Sicherungen bei jedem Start und Speichern, die neuesten 30 bleiben
- **Lizenz** – 14 Tage voll nutzbar, danach Freischaltung mit GLX-Token; ohne Internet läuft eine Lizenz 14 Tage weiter
- **Update** – nur von glx-tools.de, vor dem Start mit Prüfsumme geprüft

</details>

### 🖥️ Bedienung

- **Runder Knopf oben rechts:** grüner Ring = arbeitet im Hintergrund, roter Ring = aus
- **Spalte „Auto“:** mit Haken sofort hochladen, ohne Haken vorher fragen (Hochladen, Später, Überspringen)
- **Spalte „Auf dem Server“:** echte Version in den Ziel-Ordnern, geprüft beim Start, alle 15 Minuten und auf Knopfdruck
- **Ein Meldungsfenster unten rechts** für Fortschritt (Ordner, Datei, Tempo, Restzeit), Rückfragen und Berichte; Fertig-Meldungen schließen sich nach 5 Sekunden
- **Verlauf** aller Uploads und ausführliches Protokoll
- **Kategorien** zum Umbenennen und Löschen direkt in der Übersicht, Server-Explorer zum Anklicken der Ziel-Ordner
- **Neue Datei in einer schon hochgeladenen Version** (z. B. die PAD-Datei) wird erkannt und nachgeladen
- **SSH-Schlüssel verschoben?** Das Programm sucht ihn selbst wieder
- **Startbildschirm** im eingestellten Design mit echtem Ladefortschritt (neu in 0.7.2)
- **Hilfe mit Suche** auf Deutsch und Englisch

### 🔗 Zusammenspiel mit GLX Installer Builder und GLX FTP-Seite

1. **[GLX Installer Builder](https://github.com/Dreamdancer100/GLX-Installer-Builder)** legt neue Fassungen im Ordner `<Programm> <Datum> Ausgabe <Version>` ab.
2. **GLX Auto-Upload** erkennt den Ausgabe-Ordner, wartet, bis der Builder fertig geschrieben hat, und lädt Setup, `version.json`, Was-ist-neu/Whats-new und PAD-Datei hoch.
3. **[GLX FTP-Seite](https://github.com/Dreamdancer100/GLX-FTP-Seite)** nimmt die Dateien per Upload-Schlüssel direkt in ihre Download-Ordner an, trägt Prüfsumme und Versionsnummer ein und meldet die Version an GLX-Lizenz – dann bieten die Programme beim Kunden das Update an.
<!-- glx-inhalt:end -->

---

## 🧩 Systemanforderungen

- Windows 10 oder Windows 11 (64-Bit)
- Microsoft WebView2 (in Windows 11 enthalten)
- Zugang zu deinem Server, deiner Website oder Cloud

---

## 🧪 Testzeitraum & Lizenz

14 Tage kostenlos und voll nutzbar. Danach wird es mit deinem GLX-Token freigeschaltet (Einstellungen > Lizenz). Deine Liste bleibt während und nach der Testzeit erhalten. Lizenz auf [glx-tools.de](https://glx-tools.de).

---

## 🔐 Datenschutz

Passwörter werden mit Windows (DPAPI) verschlüsselt und können nur von deinem Windows-Benutzer gelesen werden. Exporte deiner Liste enthalten nie Passwörter.

---

## 🔗 Mehr zu diesem Produkt

👉 [glx-tools.de](https://glx-tools.de/product/glx-auto-upload/)  
Support: **info@glx-tools.de**

---

<!-- glx-family:start -->
## 🧭 Die GLX Programmfamilie

GLX Auto-Upload gehört zu diesen GLX Programmgruppen:

**Werkzeuge für Entwickler** · [Gruppe anzeigen](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-developer&type=repositories)
- [GLX Installer Builder](https://github.com/Dreamdancer100/GLX-Installer-Builder) – Windows-Setups in 12 Sprachen bauen
- [GLX FTP Seite](https://github.com/Dreamdancer100/GLX-FTP-Seite) – WordPress-Plugin, das deine Seite zum Download-Server macht
- [GLX Node-RED Converter](https://github.com/Dreamdancer100/NodeRed-Converter) – wandelt ioBroker-Node-RED-Nodes in WebSocket-Nodes um

🔎 [Alle GLX Programme auf GitHub](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-tools&type=repositories)
<!-- glx-family:end -->

---

## 📄 Lizenz

Copyright © 2026 GLX Tools – Gordon Lehmann. Alle Rechte vorbehalten.  
Dies ist proprietäre kommerzielle Software. Es wird keine Open-Source-Lizenz gewährt. Dieses Repository enthält nur Release-Downloads und Dokumentation; der Quelltext wird nicht veröffentlicht.

---

<div align="center">Mit ❤️ gemacht von **Dreamdancer100**</div>
