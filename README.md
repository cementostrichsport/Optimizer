<a id="top"></a>

<div align="center">

# Optimizer

**One EXE. A faster, cleaner, more private Windows.**

Tweak services, shut down telemetry, remove preinstalled apps and manage startup — everything in one
window, with a short explanation for every switch.

[![Version](https://img.shields.io/badge/version-16.9-2ea043?style=for-the-badge&labelColor=0d1117)](#download)
[![License](https://img.shields.io/badge/license-GPL--3.0-2ea043?style=for-the-badge&labelColor=0d1117)](#license)
[![Platform](https://img.shields.io/badge/platform-Windows%207%20%E2%80%93%2011-1f6feb?style=for-the-badge&labelColor=0d1117)](#download)

[![Download](https://img.shields.io/badge/⬇_Download_for_Windows-2ea043?style=for-the-badge&logo=windows&logoColor=white)](../../releases/latest)

[English](#top) · [Deutsch](#deutsch) · [Français](#francais)

</div>

---

## What is Optimizer

Optimizer is a configuration utility for a freshly installed Windows. Instead of a dozen registry files
and forum guides, it groups the tweaks that actually matter into one window with checkboxes and a short
explanation for each.

Every change is logged. Anything you enable can be turned off again — the app keeps a backup of the
values it replaces.

## Tweaks

### Privacy

- Disable telemetry, advertising ID, activity history, location tracking
- Turn off Cortana, web search in Start, and online speech recognition
- Remove suggested apps and "tips" from the Start menu
- Block Microsoft telemetry hosts through the hosts file (optional, with restore)

### Performance

- Disable unnecessary services (Fax, Xbox, Print Spooler if unused, Remote Registry)
- Trim startup entries and scheduled tasks
- Adjust visual effects for older hardware
- Disable Windows Defender's sample submission (keep real-time protection)

### Cleanup

- Uninstall OneDrive, Cortana, Edge sidebar, Xbox Game Bar
- Remove UWP apps in bulk (with a restore list)
- Clear temp files, DNS cache, thumbnails, event logs
- Find and delete large leftovers in `%TEMP%` and `C:\Windows\Temp`

### Tools

- Startup manager with per-user and per-machine entries
- Services panel with recommended states
- Hosts file editor
- DNS switcher (Cloudflare, Quad9, Google, custom)
- Ping and traceroute
- Windows Update control (pause, defer, manual)
- System restore point creation before changes

## Download

| Format | File | Best for |
| --- | --- | --- |
| **Installer** | `Optimizer-16.9-Setup.exe` | Start menu shortcut, uninstall entry, auto-update check |
| **Portable** | `Optimizer-16.9-portable.zip` | USB stick, no installation, no traces in the registry |

Get the latest build: **[Releases →](../../releases/latest)**

## Install

**Installer**

1. Download `Optimizer-16.9-Setup.exe` and run it.
2. Accept the UAC prompt (administrator rights are required).
3. Launch **Optimizer** from the Start menu.

**Portable**

1. Download `Optimizer-16.9-portable.zip`.
2. Unpack anywhere and run `Optimizer.exe` as administrator.

## How to use it

1. Work through the tabs: *Windows*, *Privacy*, *Startup*, *Services*, *Tools*.
2. Hover any option for a one-line explanation; right-click for the default value.
3. Press **Apply** and reboot if the app asks for it.

Before a large batch of changes, use **Tools → Create restore point**. A log of every applied tweak is
written to `optimizer.log` next to the EXE.

## FAQ

<details>
<summary><b>Why does my antivirus flag Optimizer?</b></summary>
Heuristic scanners react to a small unsigned tool that edits the registry, services and the hosts file —
the exact behaviour of a "system tweaker". This is a known false positive: uploading the EXE to
VirusTotal usually shows a handful of generic heuristic hits and no named malware. Allow the file in your
AV if needed.
</details>

<details>
<summary><b>Can I undo the changes?</b></summary>
Yes. Each tweak stores its previous value; toggle it off to restore. For bulk changes, use the restore
point created before applying.
</details>

<details>
<summary><b>Does it break Windows updates?</b></summary>
The Windows Update tab only pauses or defers updates; nothing is uninstalled. Reverting the setting
returns the default behaviour.
</details>

<details>
<summary><b>Is it safe on a work laptop?</b></summary>
Changes apply to the local machine and need admin rights. On domain-joined machines some policies are
managed centrally and the tweak will have no visible effect.
</details>

<details>
<summary><b>Which Windows versions are supported?</b></summary>
Windows 7 SP1, 8.1, 10 and 11, x64.
</details>

<details>
<summary><b>Does it phone home?</b></summary>
No. There is no telemetry, no account and no update server. The only network features are the optional
DNS switch, ping and traceroute.
</details>

## Feedback

Report a broken tweak with your Windows build number (Win+R → `winver`) in [Issues](../../issues).

## License

GPL-3.0. Based on the original [Optimizer](https://github.com/hellzerg/optimizer) project by hellzerg.

---

<a id="deutsch"></a>
## 🇩🇪 Deutsch

**Optimizer — eine EXE für ein schnelleres, saubereres und privatieres Windows.**

Dienste anpassen, Telemetrie abschalten, vorinstallierte Apps entfernen, Autostart verwalten. Alles in
einem Fenster, jederzeit umkehrbar.

**Bereiche**

- 🔒 Datenschutz: Telemetrie, Werbe-ID, Cortana, Websuche im Startmenü
- ⚡ Leistung: Dienste, Autostart, geplante Aufgaben, visuelle Effekte
- 🧹 Bereinigung: OneDrive, UWP-Apps, Temp-Dateien, Verlaufsdaten
- 🛠 Werkzeuge: Dienste, Hosts-Datei, DNS, Ping, Windows Update

**Installation**

1. Installer oder portables ZIP von den **[Releases](../../releases/latest)** laden.
2. Installieren bzw. entpacken und als Administrator starten.
3. Änderungen auswählen, **Apply** drücken, bei Bedarf neu starten.

> Ein Virenscanner meldet eventuell einen Heuristik-Treffer — das ist bei Registry- und
> Dienst-Anpassungen üblich.

[⬆️ English](#top) · [Français](#francais)

---

<a id="francais"></a>
## 🇫🇷 Français

**Optimizer — un seul EXE pour un Windows plus rapide, plus propre et plus discret.**

Ajustez les services, coupez la télémétrie, supprimez les applis préinstallées et gérez le démarrage.
Tout dans une fenêtre, réversible à tout moment.

**Sections**

- 🔒 Confidentialité : télémétrie, ID publicitaire, Cortana, recherche web du menu Démarrer
- ⚡ Performances : services, démarrage, tâches planifiées, effets visuels
- 🧹 Nettoyage : OneDrive, applis UWP, fichiers temporaires, historiques
- 🛠 Outils : services, fichier hosts, DNS, ping, Windows Update

**Installation**

1. Téléchargez l'installateur ou le ZIP portable depuis les **[Releases](../../releases/latest)**.
2. Installez, ou décompressez et lancez en administrateur.
3. Choisissez les réglages, cliquez sur **Apply**, redémarrez si demandé.

> Un antivirus peut signaler un faux positif heuristique — courant pour un outil qui modifie le registre
> et les services.

[⬆️ English](#top) · [Deutsch](#deutsch)
 
 
 
 
 
 
 
 
 
 
 
 
 
