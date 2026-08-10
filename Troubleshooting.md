**English** · [한국어](Troubleshooting-(Korean))

---

# Troubleshooting

## Scale connection

### The scan doesn't find my scale

- Make sure the scale is **on** and awake
- Close the Acaia mobile app and any other app connected to the scale — the Pearl S accepts **one connection at a time**
- Check that Bluetooth is enabled in Windows and your adapter supports Bluetooth LE
- Move the scale closer to your computer

### "Connect Scale" is missing or BLE never works

The `noble/` folder from the release zip is probably missing. Open `<vault>/.obsidian/plugins/cubicj-brewing/` and verify the folder exists next to `main.js`. If not, re-extract the release zip and copy **all** contents — see [Installation](Installation).

Also note: BLE is **Windows desktop only**. On mobile the brewing sidebar is intentionally unavailable.

### The connection drops during brewing

The plugin reconnects automatically (up to 3 attempts with backoff). If it gives up, click **Reconnect** or run the **Connect / Disconnect Scale** command. The Pearl S auto-sleeps to save battery — a scale that fell asleep needs to be woken before reconnecting.

## Data

### My brew records disappeared

If `cubicj-brewing/brew-records.json` becomes unreadable, the plugin backs up the raw file as `cubicj-brewing/brew-records.<timestamp>.bak` and starts with an empty list — nothing is deleted. Inspect the `.bak` file to recover records manually, and consider filing an issue with the file attached.

### A bean doesn't show up in the inventory

The `beans` block lists notes discovered via frontmatter. Check that the note has `type: bean` in its frontmatter and that the frontmatter is valid YAML.

### The `brews` / `brew-day` block shows an error

- `brews` only works in notes with `type: bean` frontmatter
- `brew-day` only works in daily notes named exactly `YYYY-MM-DD.md`

## Debug logging

For bug reports, enable **Settings → Debug Log**. The plugin writes to `plugin-debug.log` inside the plugin folder (`.obsidian/plugins/cubicj-brewing/`). Attach the relevant portion to your [GitHub issue](https://github.com/cubicj/CubicJ-Brewing/issues).
