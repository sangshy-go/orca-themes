**English** · [简体中文](README.zh-CN.md)

# Orca Themes

**Background Opacity 0.65 · Press Enter**　/　**背景不透明度 0.65 · 按回车**

If your wallpaper is missing, search Settings for **Background Opacity**. The default of **1** hides images. Enter **0.65**, press **Enter**, then open a standalone terminal in light mode. Keep an existing value below 1 if it works for you.

![Background Opacity 0.65 and all twelve wallpapers](cover.jpg)

**Themes for Orca** is a community plugin for Orca 1.4.324 and later. Version 1.6.0 adds Santa Claus, Window Cat, Young Mage and Lake Academy to the original eight themes. It runs no plugin code and needs no extra permissions.

[Download the plugin ZIP](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.0/Orca-Themes-plugin-1.6.0.zip) · [Offline gallery](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.0/Orca-Themes-preview-1.6.0.html) · [Checksums](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.0/SHA256SUMS)

## Install once

1. Check **Plugins → Installed** for Themes for Orca, Orca Themes or earlier cards. If present, [update your existing copy](#update-and-restore). Before applying, record appearance mode, light and dark app and terminal themes, terminal matching switch, both sets of custom terminal colors and opacity. A palette change can clear custom colors.
2. Find **Themes for Orca** by **sangshy-go** in Plugins. Check the version and enable it. Alternatively, extract the ZIP to a permanent location, then use **Plugins → Add plugin → From folder** and choose the folder containing `orca-plugin.json`. Confirm its source and click **Enable plugin** if prompted. Choose only one source.
3. Enabling in the UI can select **01 Snow Gate** and its terminal palette. If needed, click **Use** on the plugin card. CLI installation alone does not change the theme. Choose light mode or System while your OS is light.

## Show the wallpaper

In **Settings → Appearance**, search for **Background Opacity**. If it is 1, type **0.65** and press **Enter**. Check the saved value by reopening Settings. This plugin cannot change the setting for you.

![Settings search and the 0.65 field in Orca’s Chinese interface](docs/settings.png)

**Same theme, different opacity.** These crops show the terminal and chat in Orca 1.4.326 on macOS. Chat uses at least 80% opacity. A chat split beside a terminal, the editor and sidebars can stay solid. Reduced effects hides images. Keep accessibility preferences intact.

![Snow Gate in a terminal and chat at opacity 1 and 0.65](docs/opacity.png)

## Choose a different theme

Open **Plugins → Installed → Themes for Orca**. Select **10 Art** to apply Window Cat and the interface colors. To change the terminal palette too, choose **10 ANSI**. Restore any custom terminal colors afterwards. Set the editor to follow the app to use its syntax colors.

Orca lists 12 wallpapers and 12 independent palettes. **Use** on the card pairs the first entries. Separate Art and ANSI labels prevent mix-ups, so the Appearance shortcut that relies on identical names is unavailable. Open [preview.html](preview.html) locally to see each wallpaper once. Switch between English and 简体中文 there. Native labels are fixed and bilingual. The gallery never changes Orca.

## Ask a local assistant to install and apply

The assistant needs existing permission to operate the Orca window and local CLI. With CLI access alone it can install, but cannot complete visual setup.

```text
Install Orca Themes from https://github.com/sangshy-go/orca-themes and show 01 Snow Gate on my Mac using only the official Orca UI and CLI.
Check screen access and run orca plugin list --environment local --json. Check every source for shoreline-eight and shoreline-card-*.
Reuse only a verified enabled sangshy-go.shoreline-eight at 1.6.0. Stop for earlier versions, local copies, cards, ambiguity, missing permissions, approval requests, reduced effects or incomplete backup. Never install duplicates.
First save my appearance mode, both app and terminal themes, matching switch, both custom terminal color sets and Background Opacity locally via the UI.
Only if absent, run orca plugin install sangshy-go/orca-themes --environment local --json. Recheck source, version, data-only execution and idle status.
Click Use on the plugin card once if available. If already active, choose 01 Art and 01 ANSI in details as needed. Use light mode if necessary.
Only if opacity was 1, search Settings for Background Opacity, enter 0.65 and press Enter. Restore any cleared colors. Reopen Settings to verify and confirm the image in a standalone terminal.
On failure restore themes first, then colors, switch, mode and opacity. Report the result and backup location. Never edit private files or change accessibility.
```

## Update and restore

Check `orca plugin list --environment local --json` before and after an update. Keep the original installation source.

- **Community catalog** · Update **sangshy-go.shoreline-eight** once the new version is listed. Automatic updates depend on catalog availability, the plugin being enabled and your auto-update preference.
- **Direct GitHub install** · Run `orca plugin update sangshy-go.shoreline-eight --environment local --json`. Tagged installs follow newer version tags. A pinned commit stays fixed.
- **Local folder** · Back up the original directory, retain local edits, replace the contents in place and run `orca plugin update local.shoreline-eight --environment local --json`. Separate `local.shoreline-card-*` cards cannot upgrade into this pack. Do not install another copy over them.

Immediately after applying the pack, use **Switch back** to undo that selection. Restore separately edited opacity yourself. Later, choose your saved app and terminal themes first, then restore custom colors, matching switch, mode and opacity in **Settings → Appearance** before uninstalling from Plugins.

[MIT](LICENSE) · Illustrations generated with OpenAI image generation. Product names and trademarks belong to their owners. To customize, retain IDs, edit the JPEG and JSON files under `themes/`, then run `orca plugin validate .`, `orca plugin inspect .` and `orca plugin check .`. See the [Orca theme reference](https://github.com/stablyai/orca/blob/v1.4.326/docs/reference/plugin-themes.md#background-image).
