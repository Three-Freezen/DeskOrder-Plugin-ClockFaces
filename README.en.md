# Clock Faces · Classic Four

**Four analog faces for DeskOrder's built-in clock** · [中文说明](README.md)

A declarative `appearance` pack with **Orbit / Instrument / Aurora / Void** faces.
It is pure data, executes no code, and takes effect immediately after enabling — no restart.

![Orbit](screenshots/01-orbit.png)

## Faces

| Face | Second hand | Character |
|------|-------------|-----------|
| **01 Orbit** | An arc sweeping from 12 o'clock | Twelve dots and four cardinal ticks; time becomes a visible progress |
| **02 Instrument** | Rotating hand with end dot | Concentric rings, crosshair, monospaced 12/3/6/9 |
| **03 Aurora** | Rotating hand with end dot | Top-lit ticks and a cool gradient, fading toward the bottom |
| **04 Void** | A light dot travelling around the dial | Four cardinal marks and eight resting points, maximum negative space |

## Runtime screenshots

> Captured from an actually running DeskOrder clock window (Windows 11, 125% DPI, DeskOrder 1.2.3). A matching dark blurred test wallpaper was placed behind the clock to make the faces easy to compare.

### 01 Orbit

![Orbit runtime screenshot](screenshots/01-orbit.png)

### 02 Instrument

![Instrument runtime screenshot](screenshots/02-instrument.png)

### 03 Aurora

![Aurora runtime screenshot](screenshots/03-aurora.png)

### 04 Void

![Void runtime screenshot](screenshots/04-void.png)

## Installation

Requires **DeskOrder 1.2.3 or newer**.

1. Install **Clock Faces · Classic Four** from the plugin market, or download `appearance-clockfaces-1.0.0.dopkg` from [Release v1.0.0](https://github.com/Three-Freezen/DeskOrder-Plugin-ClockFaces/releases/tag/v1.0.0) and use **Plugin Market → Import from file…**.
2. Confirm the installation and **enable** the appearance pack.
3. Right-click the clock → **Settings** → **Basic** section → **Analog face**.
4. Pick a face. Each clock instance can use a different one.

**Back to the default:** the first item in the picker is always **Meridian (built-in)**. Select it to return to the built-in face; uninstalling the pack is not required.

## Details

- **Seconds:** follows the clock's **Show seconds** switch. When off, the second hand / arc / dot is hidden for all four faces.
- **Colors:** each face keeps its designed tick and hand colors. The second hand/dot follows the clock's **Second hand color**, and the Orbit arc follows **Accent color**. Card fill, glass and background image remain controlled by the clock's normal appearance settings.
- **Tile mode:** the faces render correctly inside the circular analog tile, including the second hand/arc.
- **Fallback:** disabling or uninstalling the pack falls back to the built-in Meridian face; the per-clock `AnalogFace` choice is kept and restored when the pack is enabled again.
- **No code:** the package contains JSON face data, icons and preview images only. It does not load a DLL or create windows.

## Package layout

```
manifest/plugin.json      # kind=appearance, apiVersion=0, payload.faces
faces/*.json              # four 220×220 vector faces
previews/*.png            # 16:10 marketplace previews
screenshots/*.png         # runtime screenshots used by this README
icon.png
LICENSE
```

The face format is documented in the host repository at `plugin-community/PLUGIN-SPEC.md` §4.1. It supports `path` / `circle` / `line` / `text`, gradients, `ink/accent/signal` tokens, and `rotate` / `orbitArc` / `dot` second-hand modes.

## Compatibility

- DeskOrder **1.2.3+**, Windows 10/11.
- Appearance-pack API: `apiVersion: 0`; declarative, no signature and no restart.
- Compatible with existing material and preset appearance packs.

## Version

- **1.0.0** — first release: Orbit, Instrument, Aurora and Void; normal window and circular tile.

## License

Apache-2.0 · Author: Three-Freezen
