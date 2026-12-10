🌍 Languages: [🇺🇸 English](README.md) | [🇩🇪 Deutsch](README.de.md)

<div align="center">

# 💠 GLX Auto-Upload

### Never upload files by hand again.

*GLX Auto-Upload watches the output folders on your PC and brings every new version of your programs, plugins and apps to your server and to GitHub.* ⚡

![Platform](https://img.shields.io/badge/Platform-Windows-0078D6) ![License](https://img.shields.io/badge/License-Trial_14_days-success) ![Languages](https://img.shields.io/badge/Languages-DE_|_EN-blue) ![made by](https://img.shields.io/badge/made_by-Dreamdancer100-ff69b4)

</div>

---

## ⬇️ Download

👉 Latest version: [Releases](../../releases/latest)  
👉 Shop and licences: [glx-tools.de](https://glx-tools.de/product/glx-auto-upload/)

---

## 📖 About GLX Auto-Upload

### Never upload files by hand again

You build a new setup, plugin or app, and GLX Auto-Upload does the rest. The program sits in the notification area, watches your program folders on the PC and notices as soon as a new version is ready. Then it uploads it to the folders on your server that you have chosen. Afterwards you get a short report of what went where.

### For programs, plugins and apps

Windows programs with an output folder and setup (EXE or MSI).

Companion files such as version.json, What's new and PAD files (XML) for download portals go along too, filtered per folder if you like.

Packages such as Zip, XPI or APK: WordPress plugins, Firefox extensions, Nextcloud apps, Android apps, web applications.

GLX Auto-Upload finds the version number by itself: in the folder name, in version.json, in the EXE, in the file name or inside the Zip. Under "What is available locally" you see right away which version was detected.

### Uploads only what is really finished

A setup only counts once it has been completely written. Uploading starts only when nothing has changed in the folder for a while. Half-written files never reach the server.

Folders such as "_zu_loeschen", "Papierkorb" or "backup" are never taken as a new version.

Just before uploading the folder is checked once more. If something has changed, the program waits.

If the same or a newer version is already on the server, nothing is uploaded.

If you like, it asks first: Upload, Later or Skip.

### Every common way to your server

SFTP with password or key (.ppk or OpenSSH). Works for any website, whether WordPress, Joomla, TYPO3, PHPKIT or without any CMS.

FTPS and FTP if your host does not offer SFTP. The server certificate is remembered, and if a different one shows up later, the program warns you.

GLX-FTP-Seite: straight into the download folders of your WordPress site with just an upload key, no FTP access needed. Checksum and version number are entered at the same time.

WordPress media library with an application password.

Joomla 4 and 5 with an API token.

Nextcloud and WebDAV with an app password.

You can create several connections, and every program may have its own.

### New version straight to GitHub

Every new version can also appear as a release where many people look for software. There is a separate "Publish" page with an expandable section per provider. Your server folders and categories stay untouched.

GitHub: a release with tag and title is created for every version, for example tag "2.9.5" and title "My Program v2.9.5". The text comes from your Whats-new or Was-ist-neu file, plus the EXE and the text files.

Connecting is easy: paste a token, the button to create one is right there.

Folder name, tag and title are set with placeholders such as {version} and {programm}, and you see an example right away. Which files go into the release (for example EXE and text files) is chosen with one click.

"Sync now" sends the current version to GitHub right away without delivering to your own server again.

The "On the server" column also shows which version was last released on GitHub.

### One upload, many target folders

Every new version can go to several folders at once, for example download and update.

Replace content: everything is uploaded and checked first, then the old content is removed. If the setup is missing, nothing is deleted.

Add only: new files are added, existing ones stay untouched.

Archive subfolders with version number, the newest versions are kept.

Setup archive: every setup EXE with the version number in its name, nothing is ever deleted.

Per folder you choose which files go in (for example only EXE or only JSON) or only a subfolder such as "update".

Several programs are uploaded at the same time, you set how many (1 to 5). Uploads into the same folders wait for each other.

With SFTP the program uploads only once and lets the server copy the other folders itself. That saves a lot of time with large setups.

### You always see what is on the server

The "On the server" column shows which version really is in the target folders. It is checked at start, every 15 minutes and at the push of a button.

All messages are stacked in a single window at the bottom right, like copying in Windows: progress with folder, file, speed and remaining time, questions and reports. From three messages on, the rest folds away. The window never steals your focus and can be collapsed into a slim progress bar.

Every report names the source folder on your PC and all targets. "Try again" reads the folder afresh.

All uploads are listed in the history, plus a detailed log.

### Safety built in

Target folders must lie inside the registered main folder, so nothing is ever deleted in the wrong place by mistake.

Passwords are stored encrypted by Windows, only your Windows user can read them.

If the login is rejected, the program does not keep trying, so your server does not lock you out.

Your list is backed up automatically at every start and when saving. Export and import work too, without passwords.

### Easy to use

A round button at the top shows whether the program is working in the background: green ring on, red ring off.

Programs in categories that you can rename or delete right in the overview. A server explorer to click the target folders.

12 designs, German and English, help with search right in the program.

Updates with one click, checked with a checksum first. You get an older version back simply via its setup, and your settings are kept.

### Licence

Free and fully usable for 14 days. After that you activate the program with your GLX token (Settings › Licence). Your list is kept during the trial and afterwards. To move to another PC, remove the token and enter it there.

---

## 📸 Overview & Screenshots

### 1️⃣ Overview of all watched programs

<p align="center"><img src="screenshots/01.png" alt="Overview of all watched programs" width="850"></p>

### 2️⃣ Server access (SFTP, FTP, WordPress, Nextcloud ...)

<p align="center"><img src="screenshots/02.png" alt="Server access (SFTP, FTP, WordPress, Nextcloud ...)" width="850"></p>

### 3️⃣ Publish to GitHub

<p align="center"><img src="screenshots/03.png" alt="Publish to GitHub" width="850"></p>

### 4️⃣ Upload history

<p align="center"><img src="screenshots/04.png" alt="Upload history" width="850"></p>

### 5️⃣ Settings, licence and update

<p align="center"><img src="screenshots/05.png" alt="Settings, licence and update" width="850"></p>

### 6️⃣ Built-in help

<p align="center"><img src="screenshots/06.png" alt="Built-in help" width="850"></p>

---

## ✨ Features

- 🚀 **Finds new versions by itself:** Reads the version from the folder name, version.json, the EXE, the file name or the content of a zip, for setups, plugins, Firefox add-ons, Nextcloud and Android apps.
- 🧩 **Uploads only finished files:** A folder is uploaded only when nothing has changed for a while and it is checked again just before the upload. Folders like backup or recycle bin are ignored.
- ⚙️ **All common server types:** SFTP with password or key (.ppk or OpenSSH), FTP and FTPS, WordPress media library, Joomla 4/5, Nextcloud and WebDAV, with several accounts.
- 🔒 **GitHub releases:** Every new version can become a GitHub release with tag, title, notes and files.
- 📂 **Works with GLX FTP-Seite:** Uploads straight into the download folders of your WordPress site with an upload key, no FTP account needed. Checksum and version are filled in too.
- ⚡ **One upload, many folders:** Send a version to download and update folders at once, choose replace, add-only or archive mode and filter which files go where.
- 🎨 **Parallel uploads:** Upload several programs at the same time (1 to 5). With SFTP large setups are uploaded once and copied on the server.
- 🌍 **Always know what is online:** The "On the server" column shows the version that is really in the target folders, including GitHub, checked every 15 minutes.
- 🛠️ **Safe by design:** Passwords are encrypted with Windows, target folders must lie inside the configured base folder, and rejected logins are not retried endlessly.
- 📊 **Comfortable to use:** Stacked progress window that never steals focus, upload history and log, automatic backup of your list, 12 designs, German and English, help with search.

---

<!-- glx-inhalt:start -->
## 🔍 What's inside

Based on GLX Auto-Upload **0.7.2** (08 Dec 2026).

### 🌍 11 connection types

| Type | Sign-in | Special feature |
|---|---|---|
| 🔐 SFTP (default) | password or private key (.ppk or OpenSSH) | the server copies further target folders itself |
| 🔒 FTPS | user and password | server certificate is remembered |
| 📡 FTP | user and password | unencrypted |
| 💠 GLX FTP-Seite | upload key | plugin version 1.8.8 or newer, no FTP account needed |
| 📰 WordPress media library | application password | files are only added |
| 🧩 Joomla 4 and 5 | API token | media storage selectable |
| ☁️ Nextcloud | app password | |
| 🗄️ WebDAV (other cloud) | app password | |
| 📦 SourceForge | own SSH key, created by the program | optional release API key for the "latest" download |
| 🐙 GitHub | token or "Connect with GitHub" in the browser | every version becomes a release |
| ▶️ Google Play | service account (JSON key file) | AAB to internal, closed or open testing or production |

Under **Targets ▾** you can switch off any connection temporarily with one tick – without error messages.

### 🔎 How it finds the new version

<details>
<summary>5 search locations and 10 places for the version number</summary>

**Where is the new version?**
- In an output folder (name contains "Ausgabe")
- In a subfolder named after the version
- In subfolders, up to 3 levels deep
- File in the folder itself or a subfolder
- Directly in the chosen folder

**The version number is …**
- in the folder name
- in `version.json`
- in the EXE (file version)
- in the EXE's name
- in the Zip's name
- inside the Zip (`version.json`, `manifest.json`, plugin header, Was-ist-neu)
- in the XPI's name
- in the APK's name
- in the DMG's name
- in the TGZ's name

</details>

- **Two program types:** program (output folder with setup) or package (Zip, XPI, APK)
- **Name filter** with `*` when several programs share one folder
- **"What is there locally"** shows the detected version at once and every file with "OK" (goes along) or "stays"
- Never uploaded: folders such as `_zu_loeschen`, `Papierkorb`, `alt`, `backup` and source archives such as `…-Quelle.zip` or `…-source.zip`

### 📂 Target folders and rules

| Rule | What happens |
|---|---|
| Replace contents | upload and check everything first, then remove the old contents – without a setup nothing is deleted |
| Add only | new files are added, existing ones stay |
| Archive subfolder | subfolder named after the version, the newest ones are kept |
| Setup archive | only the setup EXE with the version in its name, nothing is deleted |

**12 file types selectable per folder:** All · EXE · MSI · ZIP · XPI · APK · AAB · DMG · TGZ · JSON · TXT · XML (PAD) – plus any number of your own extensions via "+". The PAD file (`…_pad.xml`) always goes along, except into update folders.

### 🐙 Publishing on GitHub, SourceForge and Google Play

- **GitHub:** release with tag and title from placeholders such as `{version}` and `{programm}`; the description comes from `Whats-new.txt`, otherwise from `Was-ist-neu.txt`
- **SourceForge:** every version in its own folder, folder name with placeholders
- **Google Play:** AAB from the version folder, release notes from `Was-ist-neu.txt` (German) and `Whats-new.txt` (English), at most 500 characters each
- **"Find existing …"** finds your existing GitHub repositories and SourceForge projects and links them to your programs
- **"Sync now"** uploads the current version there afterwards, your server is not touched
- GLX Auto-Upload never creates repositories or projects itself

### ⚙️ Settings

<details>
<summary>Behaviour, sounds, licence, backup</summary>

- **Theme** – 12 of them: GLX · Dark · Light · OLED · Ocean · Forest · Evening · Ruby · Sand · Lavender · Silbermuschel · Contrast
- **Language** – German or English
- **Simultaneous uploads** – 1 to 5 (default 2); uploads into the same folders wait for each other
- **Quiet time in seconds** – how long the folder must stay unchanged before uploading
- **Check every … seconds** – how often the program folders are checked
- **Versions kept in the archive**
- **Only in the taskbar at Windows start**
- **Sounds** – one for "uploaded successfully" and one for "failed": 7 confirmation sounds, 8 alarm and error sounds, 20 sounds from GLX Mail, the Windows sound, your own WAV file or no sound
- **Back up list** – programs, categories and target folders as a file, without passwords; plus automatic backups at every start and save, the newest 30 are kept
- **Licence** – 14 days fully usable, then activation with a GLX token; without internet a licence keeps working for 14 days
- **Update** – only from glx-tools.de, verified with a checksum before it starts

</details>

### 🖥️ Everyday use

- **Round button at the top right:** green ring = working in the background, red ring = off
- **"Auto" column:** ticked = upload right away, unticked = ask first (Upload, Later, Skip)
- **"On the server" column:** the real version in the target folders, checked at start, every 15 minutes and on demand
- **One message window at the bottom right** for progress (folder, file, speed, time left), questions and reports; done messages close after 5 seconds
- **History** of all uploads and a detailed log
- **Categories** you rename or delete right in the overview, server explorer to pick target folders
- **New file in an already uploaded version** (e.g. the PAD file) is detected and uploaded
- **SSH key moved?** The program finds it again by itself
- **Splash screen** in the chosen theme with real loading progress (new in 0.7.2)
- **Searchable help** in German and English

### 🔗 Working together with GLX Installer Builder and GLX FTP-Seite

1. **[GLX Installer Builder](https://github.com/Dreamdancer100/GLX-Installer-Builder)** places new versions in the folder `<Program> <Date> Ausgabe <Version>`.
2. **GLX Auto-Upload** detects the output folder, waits until the builder has finished writing and uploads the setup, `version.json`, Was-ist-neu/Whats-new and the PAD file.
3. **[GLX FTP-Seite](https://github.com/Dreamdancer100/GLX-FTP-Seite)** receives the files directly into its download folders using the upload key, records checksum and version number and reports the version to GLX-Lizenz – then the programs offer the update to your customers.
<!-- glx-inhalt:end -->

---

## 🧩 Requirements

- Windows 10 or Windows 11 (64-bit)
- Microsoft WebView2 (included in Windows 11)
- Access to your server, website or cloud

---

## 🧪 Trial & License

Free and fully usable for 14 days. After that you unlock it with your GLX token (Settings > Licence). Your list is kept during and after the trial. Licence at [glx-tools.de](https://glx-tools.de).

---

## 🔐 Privacy

Passwords are stored encrypted with Windows (DPAPI) and can only be read by your Windows user. Exports of your list never contain passwords.

---

## 🔗 More about this product

👉 [glx-tools.de](https://glx-tools.de/product/glx-auto-upload/)  
For support: **info@glx-tools.de**

---

<!-- glx-family:start -->
## 🧭 The GLX program family

GLX Auto-Upload belongs to these GLX program groups:

**Developer tools** · [show group](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-developer&type=repositories)
- [GLX Installer Builder](https://github.com/Dreamdancer100/GLX-Installer-Builder) – build Windows setups in 12 languages
- [GLX FTP Seite](https://github.com/Dreamdancer100/GLX-FTP-Seite) – WordPress plugin that turns your site into a download server
- [GLX Node-RED Converter](https://github.com/Dreamdancer100/NodeRed-Converter) – converts ioBroker Node-RED nodes to WebSocket nodes

🔎 [All GLX programs on GitHub](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-tools&type=repositories)
<!-- glx-family:end -->

---

## 📄 License

Copyright © 2026 GLX Tools – Gordon Lehmann. All rights reserved.  
This is proprietary commercial software. No open-source license is granted. This repository contains release downloads and documentation only; the source code is not published.

---

<div align="center">Made with ❤️ by **Dreamdancer100**</div>
