# Orca Themes

**English** · [Simplified Chinese](README.zh-CN.md)

Bring a sunlit arcade, a quiet record room or a pair of meadow collies to Orca. Each of the **17 light themes** pairs an original wallpaper with matching tabs, sidebars and syntax colors. In **Settings → Appearance**, switch to **Light** mode first, then choose a scene under **Light theme**. Keep your terminal palette selected.

**[Download 17 themes](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.2/Orca-Themes-plugin-1.6.2.zip)** · [Gallery](#gallery) · [Install](#install) · [AI setup](#ai-setup) · [Optional terminal colors](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.2/Orca-Terminal-Colors-1.6.2.zip)

![Arcade Days in Orca with a turquoise sidebar, a sunlit arcade cabinet and a working terminal](docs/arcade-days.jpg)

*Archived project capture of Arcade Days in a standalone Orca terminal at 0.65 Background Opacity.*

## Install

**1.6.2** · [Themes](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.2/Orca-Themes-plugin-1.6.2.zip) · [Optional terminal palettes](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.2/Orca-Terminal-Colors-1.6.2.zip) · [Offline gallery](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.2/Orca-Themes-preview-1.6.2.html) · [SHA-256](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.2/SHA256SUMS)

1. Save your current settings. Already installed? Follow [Switch editions](#switch-editions) before making changes. For a first install, open **Settings → Appearance** and switch to **Light** mode before selecting a **Light theme**.
2. In Plugins, find **Themes for Orca** by **sangshy-go** and confirm **1.6.2**. Install there or extract the official themes ZIP to a permanent location and use **Plugins → Add plugin → From folder**. Select **Orca-Themes-plugin-1.6.2**, the folder containing `orca-plugin.json`. Enable one copy only.
3. In **Settings → Appearance**, confirm **Light** mode, then select **Golden Collie** under **Light theme**. You can also select the scene in the plugin details. Leave your terminal palette unchanged.
4. Search Settings for **Background Opacity**. At **1** the wallpaper is hidden. Type **0.65** and **press Enter**. Check a standalone terminal. Keep a lower value if you already like it.

Reduced effects hides images. The editor and sidebars can stay opaque, and narrow windows crop the edges of the artwork.

## Gallery

Open a picture for the full wallpaper. For an offline gallery, open `preview.html` in the extracted folder.

| Golden Collie | Border Collie |
|:---:|:---:|
| [![Golden Collie](themes/golden-collie.jpg)](themes/golden-collie.jpg) | [![Border Collie](themes/collie.jpg)](themes/collie.jpg) |

| Arcade Days | Lo-Fi Room | Mecha Bay |
|:---:|:---:|:---:|
| [![Arcade Days](themes/arcade.jpg)](themes/arcade.jpg) | [![Lo-Fi Room](themes/lofi.jpg)](themes/lofi.jpg) | [![Mecha Bay](themes/mecha.jpg)](themes/mecha.jpg) |

| Coast Run | Pacific Break | Coastal Meadow |
|:---:|:---:|:---:|
| [![Coast Run](themes/coast.jpg)](themes/coast.jpg) | [![Pacific Break](themes/pacific.jpg)](themes/pacific.jpg) | [![Coastal Meadow](themes/meadow.jpg)](themes/meadow.jpg) |

| Fuji Dawn | Misty Jiangnan | Snow Gate |
|:---:|:---:|:---:|
| [![Fuji Dawn](themes/fuji.jpg)](themes/fuji.jpg) | [![Misty Jiangnan](themes/jiangnan.jpg)](themes/jiangnan.jpg) | [![Snow Gate](themes/snowfall.jpg)](themes/snowfall.jpg) |

| Window Cat | Three Lambs | Orbital Morning |
|:---:|:---:|:---:|
| [![Window Cat](themes/cat.jpg)](themes/cat.jpg) | [![Three Lambs](themes/sheep.jpg)](themes/sheep.jpg) | [![Orbital Morning](themes/orbital.jpg)](themes/orbital.jpg) |

| Christmas Tree | New Year | Lunar New Year |
|:---:|:---:|:---:|
| [![Christmas Tree](themes/christmas.jpg)](themes/christmas.jpg) | [![New Year](themes/newyear.jpg)](themes/newyear.jpg) | [![Lunar New Year](themes/spring.jpg)](themes/spring.jpg) |

## Optional terminal colors

Keep your current palette or install [Terminal Colors for Orca](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.2/Orca-Terminal-Colors-1.6.2.zip) from its own ZIP. Extract it and select **Orca-Terminal-Colors-1.6.2** via **From folder**. Select the palette by name in its own plugin details. You can pair **Fuji Dawn** with **Coast Run** or use the same name for both. Save custom terminal colors first. Selecting a palette can clear them.

## AI setup

Copy this into a local assistant with access to the Orca UI and CLI. It installs only the wallpaper plugin.

```text
For a first install only, use the official Themes for Orca 1.6.2 ZIP at https://github.com/sangshy-go/orca-themes/releases/download/v1.6.2/Orca-Themes-plugin-1.6.2.zip
Check Plugins and orca plugin list --environment local --json first. Stop if shoreline-eight, shoreline-card-*, Landscapes or another copy is present, or if you lack access.
Save my light and dark app and terminal themes, custom colors, matching, mode and opacity locally.
Extract to a permanent folder. Validate Orca-Themes-plugin-1.6.2 with orca plugin validate. Require shoreline-eight 1.6.2, data only, 17 app themes and no terminal palettes.
Use From folder on that root only. Verify local.shoreline-eight 1.6.2, then enable it. In Settings → Appearance, switch to Light mode first and then select Golden Collie under Light theme. Keep my terminal palette and accessibility settings.
If Background Opacity is 1, enter 0.65 and press Enter. Verify in a standalone terminal. On failure restore my saved settings. Report the result and backup location.
```

## Switch editions

Before updating from [1.6.1](https://github.com/sangshy-go/orca-themes/releases/tag/v1.6.1) or another edition, confirm that your original source can restore your exact version. If you need rollback and cannot verify it, stop. The community catalog may not offer older versions. A historical lock or Git ref does not establish catalog rollback.

- **Record and back up.** Save the original source, full key and version from Plugins and `orca plugin list --environment local --json`. Back up the entire original folder outside the plugin directory for folder installs. Save both app themes and terminal palettes, custom colors, matching, mode and opacity. Switch to built-in themes and palettes before replacing anything.
- **Update one copy.** Wait for the original source to offer 1.6.2. For folder installs, replace the contents at the original path with the official main pack and run `orca plugin update local.shoreline-eight --environment local`. For Git or community installs, use the original channel. Do not switch sources or add another copy. Check for overlapping standalone cards or Landscapes before enabling.
- **Roll back if needed.** Switch to built-ins first. For a folder, restore the entire backup at its original path and run the same update command. For Git or community, restore the saved version only if that original source supports it. If unavailable, stop and keep the existing copy and backup.
- **Verify before reselecting.** Check the source, full key (`local.shoreline-eight` for folders or `sangshy-go.shoreline-eight` for Git and community) and target version after an update or rollback. Stop on a mismatch. Reselect both app themes and terminal palettes by name, then restore custom colors, matching, mode and opacity. Santa Claus, Young Mage and Lake Academy remain in the 12-theme edition. Old palettes belonged to `shoreline-eight`, while the separate pack uses `shoreline-palettes`.

**Archive roots.** The main ZIP contains `Orca-Themes-plugin-1.6.2/`. The separate optional palette ZIP contains `Orca-Terminal-Colors-1.6.2/`.

## Compatibility and license

Orca **1.4.324+** · Light mode · Both plugins contain data only and request no extra permissions.

[MIT](LICENSE) · Original illustrations created with OpenAI image generation. This is an independent community project.
