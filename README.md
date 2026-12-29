<p align="center">
  <img src="docs/media/deytransfer-banner.svg" alt="DeyTransfer — direct file transfers for Windows and Android" width="100%">
</p>

<p align="center">
  <a href="https://github.com/lingkaan-art/DeyTransfer-Releases/releases"><strong>Download DeyTransfer</strong></a> ·
  <a href="#features">Features</a> ·
  <a href="#deutsch">Deutsch</a>
</p>

# DeyTransfer

**Move files between your own devices, without uploading them to a file-storage cloud.**

DeyTransfer is a free file transfer app for Windows and Android. It is designed around encrypted, direct device-to-device transfers, simple pairing, and practical control over large files.

## Downloads

| Platform | Download |
| :--- | :--- |
| Windows x64 | [Windows Setup – releases](https://github.com/lingkaan-art/DeyTransfer-Releases/releases) |
| Android ARM64 | [Android APK – releases](https://github.com/lingkaan-art/DeyTransfer-Releases/releases) |
| Android Universal | [All release files and checksums](https://github.com/lingkaan-art/DeyTransfer-Releases/releases) |

Use the official release page for the current version, supported packages, release notes and SHA-256 checksums. Existing installations can check for updates in the app. Android may require system approval for APK installation. The Windows setup is currently not Authenticode-signed; use the published checksums to verify the download.

## Features

| Feature | What it does |
| :--- | :--- |
| **Direct encrypted transfers** | Connect Windows and Android devices over supported local networks or the internet, when a direct route is available. |
| **Large files and folders** | Designed for direct transfers up to 250 GB per job, subject to available storage and connection conditions. |
| **Simple pairing** | Devices nearby, invitation links, QR codes and remembered devices. |
| **Transfer control** | File preview, queue, progress, pause/resume on the receiving device and cancellation. |
| **Connection recovery** | Accepted interrupted jobs can resume from their confirmed progress when connectivity returns. |
| **Windows workflow** | Drag and drop files and folders, with a choice of destination device. |
| **Updates** | In-app update checks, signed update manifests and Windows differential update support for compatible installations. |

## How it works

<p align="center"><img src="docs/media/connection-flow.svg" alt="Three-step workflow: select files, connect, receive" width="100%"></p>

1. Open DeyTransfer on both devices.
2. Select the destination or share an invitation, and choose the files.
3. Accept the transfer on the receiving device. Monitor its progress in Downloads.

When both devices are on the same local network, DeyTransfer can transfer files directly without using the internet connection for file data. Actual throughput depends on network equipment, hardware and the negotiated route. Direct internet connections are not possible on every mobile network; TURN relay is not enabled in the current public version.

## Privacy and integrity

- File transfer data is encrypted between devices; a supported direct connection does not require cloud file storage.
- File integrity checks and signed update manifests help verify transfers and updates.
- Device pairing and file acceptance remain separate steps.
- Mobile data usage may be subject to your mobile plan. DeyTransfer itself is free to download.

This public repository contains release files, update information and product documentation. The application source code is not published here.

---

<a id="deutsch"></a>

## Deutsch

**Dateien direkt zwischen deinen Geräten übertragen.** DeyTransfer verbindet Windows-PCs und Android-Geräte über unterstützte direkte Netzwerkverbindungen. Dateien und Ordner lassen sich auswählen, übertragen und bei einer geeigneten Verbindung nach einer Unterbrechung fortsetzen.

- Kostenlos herunterladen
- Lokale Übertragungen und unterstützte direkte Internetverbindungen
- Geräte merken, Links und QR-Codes nutzen
- Unter Windows Dateien per Drag-and-drop auswählen
- Downloads und Updates über die App verwalten

[**Aktuelle Version und Prüfsummen herunterladen →**](https://github.com/lingkaan-art/DeyTransfer-Releases/releases)

<p align="center">DeyTransfer · Windows &amp; Android</p>
