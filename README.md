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

### Changing from an older version

- **Windows:** Use the [Windows 0.1.32 setup and checksum](https://github.com/lingkaan-art/DeyTransfer-Releases/releases/tag/v0.1.32). Verified installations of 0.1.26, 0.1.27, 0.1.30 and 0.1.31 can check for updates in the app. For 0.1.24, open the new setup manually. The installer has no Authenticode signature. Stop if Windows shows a security warning.
- **Windows 0.1.20 or an unknown installation:** The earlier Defender detection remains unresolved. Do not start the old app or uninstaller, restore quarantined files, or delete installation markers. Check Windows Security → Protection history. Use the new setup only on a verified clean system. It blocks 0.1.20 traces. There is no automatic migration from that version. For other recognized remnants, read the manual setup warning before consenting. Resetting requires pairing again.
- **Android:** [Android 0.1.32 and checksums](https://github.com/lingkaan-art/DeyTransfer-Releases/releases/tag/v0.1.32) are available for manual installation. Versions 0.1.26 and 0.1.31 can check for updates in the app. Choose the matching APK and confirm the upgrade in Android. Stop on a security warning. Do not uninstall just to update.
- **Archive:** The old Windows and combined update channels (`Windows.jws` and `Update.jws` on main) have been retired. Older apps may report an unavailable update source. Windows downloads through 0.1.20 have been removed. Historical release notes and mixed `Update.jws` attachments may still name retired files. They are historical records only. Use the current downloads above. The separate `Windows-ab27.jws` and `Android.jws` channels remain active.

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

### Wechsel von einer älteren Version

- **Windows:** [Setup 0.1.32 und Prüfsumme](https://github.com/lingkaan-art/DeyTransfer-Releases/releases/tag/v0.1.32). Bei bestätigten Installationen von 0.1.26, 0.1.27, 0.1.30 und 0.1.31 kannst du in der App nach Updates suchen. Für 0.1.24 das neue Setup manuell öffnen. Das Setup ist nicht Authenticode-signiert. Bei einer Sicherheitswarnung abbrechen.
- **Windows 0.1.20 oder unklarer Zustand:** Der frühere Defender-Fund ist ungeklärt. Alte App und alte Deinstallation geschlossen lassen. Keine Dateien aus der Quarantäne wiederherstellen und keine Installationsmerkmale löschen. In Windows-Sicherheit den Schutzverlauf prüfen. Das neue Setup nur auf einem überprüften, sauberen System verwenden. Es sperrt Spuren von 0.1.20. Von dort gibt es keine automatische Migration. Bei anderen eindeutig erkannten Resten die Warnung im manuell geöffneten Setup lesen. Nach einem Zurücksetzen ist eine neue Kopplung nötig.
- **Android:** [Android 0.1.32 und Prüfsummen](https://github.com/lingkaan-art/DeyTransfer-Releases/releases/tag/v0.1.32) sind verfügbar. Ab 0.1.26 kannst du in der App nach Updates suchen. Wähle die passende APK und bestätige das Update in Android. Bei Warnung abbrechen. Für ein Update ist keine vorherige Deinstallation vorgesehen.
- **Archiv:** Die bisherigen Kanäle `Windows.jws` und `Update.jws` auf main sind eingestellt. Alte Apps können eine nicht erreichbare Updatequelle melden. Windows-Downloads bis einschließlich 0.1.20 wurden entfernt. Alte Hinweise und gemischte `Update.jws`-Anhänge können zurückgezogene Dateien nennen. Sie dienen nur als historischer Beleg. Für Installationen die aktuellen Links oben verwenden. `Windows-ab27.jws` und `Android.jws` bleiben aktiv.

[**Alle Veröffentlichungen →**](https://github.com/lingkaan-art/DeyTransfer-Releases/releases)

<p align="center">DeyTransfer · Windows &amp; Android</p>
