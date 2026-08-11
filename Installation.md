**English** · [한국어](Installation-(Korean))

---

# Installation

## Requirements

- **Obsidian Desktop** on **Windows** with Bluetooth LE support (for scale features)
- **Acaia Pearl S** scale
- Mobile installs work too, but only the record-keeping features are available — see [Home](Home#platform-support)

> macOS/Linux support depends on [@stoprocent/noble](https://github.com/stoprocent/noble) platform compatibility and is not tested yet.

## 1. Download the latest release

Download the `cubicj-brewing-x.y.z.zip` asset from the [latest release](https://github.com/cubicj/CubicJ-Brewing/releases/latest). Keep the folder structure inside the zip intact.

## 2. Extract the plugin

Extract the `cubicj-brewing` folder into `<your-vault>/.obsidian/plugins/`. Make sure `main.js`, `manifest.json`, `styles.css`, and `noble/` sit together inside it.

<img src="https://raw.githubusercontent.com/wiki/cubicj/CubicJ-Brewing/images/install-zip-extract.png" alt="Extracted CubicJ Brewing plugin folder with main.js, manifest.json, styles.css, and noble" width="720">

*Keep every file and the noble folder together inside the extracted plugin folder.*

The `noble/` folder contains the native BLE addon. Do not omit it: the plugin can load without it, but scale connection will be unavailable.

## 3. Enable CubicJ Brewing

Restart Obsidian. Open **Settings → Community plugins**, find **CubicJ Brewing**, and switch it on.

<img src="https://raw.githubusercontent.com/wiki/cubicj/CubicJ-Brewing/images/en-install-enable.png" alt="CubicJ Brewing enabled in Obsidian Community plugins settings" width="720">

*Enable CubicJ Brewing from the Community plugins list.*

## 4. What you should see

Open **Settings → CubicJ Brewing** and press the **Open** button next to **Open Brewing View**. The brewing panel should appear in the right sidebar. The **Open Brewing View** command and the ribbon coffee icon (when the ribbon is visible) work too.

Continue with [Getting Started](Getting-Started) to connect your scale and make your first brew.
