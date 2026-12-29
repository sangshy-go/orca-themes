# Orca Themes

**English** · [Simplified Chinese](README.zh-CN.md)

Bring a sunlit arcade, a quiet record room or a pair of meadow collies to Orca. Each of the **17 light themes** pairs an original wallpaper with matching tabs, sidebars and syntax colors. Pick a scene with one click and keep your terminal palette.

**[Download 17 themes](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.1/Orca-Themes-plugin-1.6.1.zip)** · [Gallery](#gallery) · [Install](#install) · [AI setup](#ai-setup) · [Optional terminal colors](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.1/Orca-Terminal-Colors-1.6.1.zip)

![Arcade Days in Orca with a turquoise sidebar, a sunlit arcade cabinet and a working terminal](docs/arcade-days.jpg)

*Arcade Days in a standalone Orca terminal with Background Opacity set to 0.65.*

## Install

**1.6.1** · [Themes](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.1/Orca-Themes-plugin-1.6.1.zip) · [Optional terminal palettes](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.1/Orca-Terminal-Colors-1.6.1.zip) · [Offline gallery](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.1/Orca-Themes-preview-1.6.1.html) · [SHA-256](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.1/SHA256SUMS)

1. Save your appearance settings. Already installed? Read [Switch editions](#switch-editions) before updating.
2. In Plugins, find **Themes for Orca** by **sangshy-go** and check for **1.6.1**. Install it there or extract the themes ZIP to a permanent location and use **Plugins → Add plugin → From folder**. Select **Orca-Themes-plugin-1.6.1**, the folder containing `orca-plugin.json`. Choose one source and enable the plugin.
3. Open the plugin details and click a scene such as **Golden Collie**. Use **Light** mode or **System** with a light desktop.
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

Keep your current palette or install [Terminal Colors for Orca](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.1/Orca-Terminal-Colors-1.6.1.zip) from its own ZIP. Extract it and select **Orca-Terminal-Colors-1.6.1** via **From folder**. Select the palette by name in its own plugin details. You can pair **Fuji Dawn** with **Coast Run** or use the same name for both. Save custom terminal colors first. Selecting a palette can clear them.

## AI setup

Copy this into a local assistant with access to the Orca UI and CLI. It installs only the wallpaper plugin.

```text
Install Golden Collie from https://github.com/sangshy-go/orca-themes/releases/download/v1.6.1/Orca-Themes-plugin-1.6.1.zip in Orca.
Check Plugins and orca plugin list --environment local --json first. Stop if shoreline-eight, shoreline-card-*, Landscapes or another copy is present, or if you lack access.
Save my light and dark app and terminal themes, custom colors, matching, mode and opacity locally.
Extract to a new permanent folder. Validate the root with orca plugin validate. Require shoreline-eight 1.6.1, data only, 17 app themes and no terminal palettes.
Use From folder on the root only. Enable Themes for Orca, choose Golden Collie and use light mode. Keep my terminal colors and accessibility settings.
If Background Opacity is 1, enter 0.65 and press Enter. Verify in a standalone terminal. On failure restore my saved settings. Report the result and backup location.
```

## Switch editions

Upgrading from [1.6.0](https://github.com/sangshy-go/orca-themes/releases/tag/v1.6.0)? After backing up and selecting built-ins, update through your original source when 1.6.1 is available. For a folder install, replace the old contents with the extracted main pack and run `orca plugin update local.shoreline-eight --environment local`. Keep the backup outside the plugin folder.

- **Back up** the old folder and source, appearance mode, light and dark app themes, terminal palettes, custom colors for both modes, terminal matching and opacity.
- **Use one copy.** Switch to built-in app and terminal themes before removing the previous plugin if changing sources. Remove overlapping standalone cards or Landscapes before enabling the main pack. Folder installs use `local.shoreline-eight`. Git and catalog installs use `sangshy-go.shoreline-eight`.
- **Reselect by name.** Santa Claus, Young Mage and Lake Academy remain in the 12-theme edition. Their IDs do not map to new scenes. Old palettes belonged to `shoreline-eight`. The separate plugin uses `shoreline-palettes`, so even a matching palette name needs manual selection. Reapply custom colors last.
- **Restore** by switching to built-ins, removing the replacement and reinstalling the saved edition from its original source. Restore both sets of themes and palettes, then custom colors, matching, mode and opacity.

## Compatibility and license

Orca **1.4.324+** · Light mode · Both plugins contain data only and request no extra permissions.

[MIT](LICENSE) · Original illustrations created with OpenAI image generation. This is an independent community project.
