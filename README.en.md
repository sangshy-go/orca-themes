[简体中文](README.md) | [English](README.en.md)

# Orca Themes · Eight light themes and terminal backgrounds

Eight Orca IDE themes pair illustrated terminal backgrounds with matching app, editor and ANSI terminal colors. The installed plugin appears as **Themes for Orca**. This unofficial, data-only plugin runs no code. **v1.5.2** requires Orca **1.4.324 or later**.

| 01 Snowy Gatehouse | 02 Misty Jiangnan | 03 Coastal Meadow | 04 Christmas |
| :---: | :---: | :---: | :---: |
| ![A red gatehouse above snow-covered rooftops under a blue sky](themes/snowfall.jpg) | ![A boat passing willows and a stone bridge in a misty canal town](themes/jiangnan.jpg) | ![Wildflowers on a coastal path leading to a lighthouse](themes/meadow.jpg) | ![A decorated Christmas tree, presents and a sled in the snow](themes/christmas.jpg) |
| **05 New Year’s Day** | **06 Lunar New Year** | **07 Three Lambs** | **08 Border Collie** |
| ![Hot air balloons over the sea at sunrise](themes/newyear.jpg) | ![Lion dance costumes beneath red lanterns at a palace gate](themes/spring.jpg) | ![Three lambs nestled together in a sunny meadow](themes/sheep.jpg) | ![A border collie in an orange bandana on a mountain hillside](themes/collie.jpg) |

Orca shows the original Chinese theme names. Use the numbers above to match them.

## Ask an AI assistant to install the plugin

**Install only and keep your current appearance.** Copy this request to an assistant that can run the Orca CLI on your computer.

```text
Install Orca Themes locally without changing my appearance settings.
Append --environment local to every command.
Run orca plugin list --json first.
If you find shoreline-eight or shoreline-card-*, report the source, version and status and stop.
Do not install a second copy.
Only if none is present, run orca plugin install sangshy-go/orca-themes --json
List plugins again.
Verify the source is github.com/sangshy-go/orca-themes and report the version and enabled status (idle) of sangshy-go.shoreline-eight.
Stop and tell me if you cannot check for duplicates, lack permission or see an approval prompt.
Do not approve it for me.
```

**Install and apply 01 晴雪城楼 (Snowy Gatehouse) in one request.** This also requires permission to see and control the Orca window. With terminal access alone, use the first prompt and follow the manual steps below.

```text
Set up 01 晴雪城楼 in Orca on this computer.
Append --environment local to every command.
Check that you can control the window.
Run orca plugin list --json to look for shoreline-eight or shoreline-card-*.
Do not reinstall an existing copy.
Reuse only one enabled bundle from a verified source that includes 01.
Stop and explain if you find individual cards, conflicting sources, missing permissions, an approval prompt, or cannot check or back up settings.
Back up the appearance mode, light and dark app and terminal themes, Match dark mode, both sets of custom terminal colors and background opacity locally.
Only if the plugin is absent, run orca plugin install sangshy-go/orca-themes --json
List plugins again and verify the source and enabled status.
In Plugins → Installed → Themes for Orca, click Use.
Check that both the light app and terminal themes are 01 晴雪城楼.
In Settings → Appearance, search for Background opacity, type 0.65 and press Enter.
Restore any custom colors that were cleared.
Reopen Settings to check both themes, 0.65 and the colors.
Verify the image in a standalone terminal.
Leave accessibility preferences alone.
If verification fails, report the mismatch and explain how to restore themes first, then colors, switches, mode and opacity.
```

## How to install the Orca plugin manually

Open Orca and check that plugins are enabled. Run `orca plugin list --json` first. Skip installation if you already have the bundle (`shoreline-eight`) or the older individual cards (`shoreline-card-*`). For a **first install**, choose one method.

```sh
orca plugin install sangshy-go/orca-themes --json
```

Run `orca plugin list --json` again to check the source, version and status. The GitHub plugin key is `sangshy-go.shoreline-eight`. For this data-only plugin, `idle` means enabled and `disabled` means off. The CLI leaves your appearance unchanged. If you use remote hosts, append `--environment local` to each command to target this computer. On macOS, if `orca` is missing from your PATH, replace it with `/Applications/Orca.app/Contents/Resources/bin/orca`.

To install through the UI, back up your settings as described below, then open **Plugins → Add plugin**. Check the source and version before installing.

- **From a Git URL…** Paste `https://github.com/sangshy-go/orca-themes.git` for the latest version tag. To install a specific version, paste its release URL, such as the [v1.5.2 release page](https://github.com/sangshy-go/orca-themes/releases/tag/v1.5.2).
- **From a folder…** Extract the [plugin ZIP](https://github.com/sangshy-go/orca-themes/releases/download/v1.5.2/Orca-Themes-plugin-1.5.2.zip) to a permanent location. Select the folder directly containing `orca-plugin.json` and keep it for updates.

## How to show the terminal background

1. **Back up your settings first.** In **Settings → Appearance**, record the appearance mode, light and dark app and terminal themes, **Match dark mode**, custom terminal colors for both modes and background opacity. Enabling the plugin in the UI or clicking **Use** can switch Orca to light mode, enable a separate light terminal theme and clear custom light colors.
2. **Match the two numbers.** Click **Use** on the **Plugins → Installed → Themes for Orca** card to apply **01 晴雪城楼**. For **08 边牧** (Border Collie), open the details in light mode. Under **Use now**, choose 08 beside the two-tone square for the app and illustration, then 08 beside the terminal icon for its palette. Skip the second choice to keep your terminal colors. To match the editor, set **Light editor theme** to **Same as app theme** and leave the sidebar at its default.
3. **Type `0.65` and press Enter.** Change **Background opacity** under **Settings → Appearance → Terminal Theme → Advanced**. The stepper alone can show a new value that reverts to `1` when you reopen Settings. Restore any custom colors, reopen Settings to check the values, then look in a standalone terminal tab. Raise the opacity if text is hard to read.

**No image?** Check light mode, both theme selections and opacity. **Reduce visual effects** hides the illustration. Chat has a minimum overlay opacity of 0.8. The sidebar and editor stay opaque, as does a chat pane sharing a tab with a terminal. The theme JSON’s `opacity` controls only the image layer.

## Updates, recovery and removal

Check the source with `orca plugin list --json` before updating and verify it again afterward. Older versions may appear as **岸线** or **Orca Themes**. Identify them by plugin key.

| Installed from | How to get new themes |
| --- | --- |
| GitHub directly | Run `orca plugin update sangshy-go.shoreline-eight --json` manually. Tag installs look for a newer version tag. Editing `main` or replacing a ZIP alone will not update them. An explicit branch tracks that branch. A full commit SHA stays pinned. |
| Local folder | Orca does not fetch from GitHub. Back up the folder, merge any local edits and put the new files at the original path without nesting an extra folder. For the bundle, run `orca plugin update local.shoreline-eight --json`. Update older cards individually using each actual `local.shoreline-card-*` key. Install new cards separately. |
| Community catalog | Automatic updates require a listing, installation from that catalog, an enabled plugin and **Update plugins automatically** turned on. Only compatible releases qualify. New permissions require review. Check the live catalog for availability. Git and folder installs keep their original source. |

**Restore your appearance before removing the plugin.** Immediately after applying the bundle, click **Switch back** to restore the previous themes and color overrides. Restore any separate opacity change manually. If the prompt has closed or you used individual buttons, reselect your original app and terminal themes from the backup, then restore custom colors, switches, mode and opacity. Finally, open **Plugins → Installed → ⋯ → Remove…** on the correct card. Removal deletes plugin data and cannot recover lost colors.

## Test coverage and license

Tests used a separate Orca 1.4.324 profile on macOS with v1.5.2. They covered Git installation, applying and undoing the bundle, restoring custom colors, confirming that 0.65 persisted after reopening Settings and seeing the illustration in a standalone terminal. The Git update check returned `up-to-date`. Adding a theme was tested only in a simulated local upgrade. Cross-tag upgrades, catalog migration and automatic updates, individual card upgrades and other platforms were not tested. See [Orca’s plugin guide](https://orca.dev/docs/plugins/overview).

Each theme includes one JPEG, one app theme JSON file and one terminal palette JSON file. Keep IDs and filenames stable when editing. Run `orca plugin validate .`, `orca plugin inspect .` and `orca plugin check .`. For a release, bump the manifest version, commit and verify the commit, version and hash with `orca plugin release-entry . --json`. Tag that commit with a new version and leave previous tags intact.

The project created the eight illustrations with OpenAI image generation tools and arranged them into the [cover](cover.jpg). The themes and illustrations use the [MIT License](LICENSE). The Orca name and marks belong to their respective owners.
