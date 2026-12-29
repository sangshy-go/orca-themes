[English](README.md) · **简体中文**

# Orca Themes

**背景不透明度 0.65 · 按回车**　/　**Background Opacity 0.65 · Press Enter**

选了主题却看不到图？在设置中搜索「背景不透明度」。默认值 **1** 会挡住图片，输入 **0.65** 并按 **回车**，在浅色模式打开独立终端。已有小于 1 的合适数值可以保留。

![背景不透明度与 12 幅插画](cover.jpg)

插件显示名为 **Themes for Orca**。这是面向 Orca 1.4.324 及以上版本的社区作品。1.6.0 保留原八款，新增圣诞老人、窗边猫咪、少年魔法师和湖畔魔法学院。纯数据，不运行插件代码，无额外授权。

[下载插件 ZIP](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.0/Orca-Themes-plugin-1.6.0.zip) · [离线预览](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.0/Orca-Themes-preview-1.6.0.html) · [校验值](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.0/SHA256SUMS)

## 只安装一次

1. 在「插件 → 已安装」检查是否已有 Themes for Orca、Orca Themes 或旧八卡版。已有版本请按[原来源更新](#更新与恢复)。应用前记下明暗模式、深浅应用和终端主题、「匹配深色模式」开关、两套终端自定义色值和背景不透明度。换色板可能清空自定义色。
2. 在「插件」搜索 **sangshy-go** 的 **Themes for Orca**，确认版本后安装启用。也可以把 ZIP 解压到固定位置，打开「插件 → 添加插件 → 从文件夹…」，选择直接包含 `orca-plugin.json` 的目录，核对来源后安装。如显示待审查，点「启用插件」。两种来源选一个即可。
3. 界面启用时可自动选中 **01 晴雪城楼** 和配套色板。若尚未选中，点卡片上的「使用」。CLI 安装不选肤。请用浅色模式，或在系统为浅色时跟随系统。

## 第一次显示壁纸

在「设置 → 外观」搜索「背景不透明度」。如果当前为 1，输入 **0.65**，**按回车**，再打开设置确认已保存。插件无法代改这一项。

![设置中的背景不透明度搜索入口与 0.65 输入框](docs/settings.png)

下图是同一款晴雪城楼在 macOS 官方 Orca 1.4.326 的实拍裁切。聊天遮罩至少为 80%。与终端分屏的聊天、编辑器和侧栏可保持实色。开启「减少视觉效果」时壁纸隐藏，请保留自己的辅助功能偏好。

![独立终端与独立聊天在不透明度 1 和 0.65 时的差别](docs/opacity.png)

## 换一款

在「插件 → 已安装 → Themes for Orca」详情页，点 **10 Art 壁纸** 即可换上窗边猫咪和界面配色。需要配套终端色板时，再点 **10 ANSI 终端**。选完后按需回填自定义色。编辑器设为「与应用主题相同」即可跟随语法配色。

Orca 固定分列 12 个壁纸和 12 个色板。卡片上的「使用」只联动第一组。为了便于区分，Art 和 ANSI 名称不同，因此外观页按同名匹配的「使用主题配色」快捷入口不可用。解压后双击 [preview.html](preview.html) 可离线查看原图，每款只列一次。右上角可切换 English 与简体中文。原生条目是固定双语文字，预览不会操作 Orca。

## 复制给本机 AI 安装并应用

仅适用于已经获准操作 Orca 窗口和本机 CLI 的助手。只有终端权限时能安装，无法完成显图步骤。

```text
请在本机 Mac 安装 https://github.com/sangshy-go/orca-themes 并显示 01 晴雪城楼，只用官方 Orca 界面和 CLI。
先确认已有控屏权限，用 orca plugin list --environment local --json 查所有来源的 shoreline-eight 和 shoreline-card-*。
只复用来源明确且已启用的 sangshy-go.shoreline-eight 1.6.0。遇到旧版、本地版、旧卡片、来源冲突、缺权限、需要审批、开启减少效果或无法完整备份时停下说明，不重复安装。
操作前从界面把明暗模式、深浅应用与终端主题、匹配开关、深浅终端自定义色和背景不透明度备份到本地。
仅在尚未安装时执行 orca plugin install sangshy-go/orca-themes --environment local --json。复查来源、版本、纯数据类型和 idle 状态。
如有「使用」按钮，点一次。已在使用中时，从详情按需选 01 Art 和 01 ANSI。必要时选浅色。
仅当原值为 1 时，在设置中搜索「背景不透明度」，输入 0.65 并按回车。补回被清除的自定义色。重开设置核对，并在独立终端确认图片。
失败时先恢复主题，再恢复色值、开关、模式和不透明度。报告结果和备份位置，不改私有文件或辅助功能。
```

## 更新与恢复

更新前后运行 `orca plugin list --environment local --json` 核对来源、版本与状态。沿用原安装来源。

- **社区目录**　目录收录新版后更新 `sangshy-go.shoreline-eight`。只有目录已提供兼容版本、插件已启用且打开了「自动更新插件」，才可能自动获取更新。
- **GitHub 直装**　运行 `orca plugin update sangshy-go.shoreline-eight --environment local --json`。标签安装跟随新版本标签，固定到提交的安装不会自动跟随。
- **本地文件夹**　先备份原目录并保留自己的改动，将新版内容放回原位置，运行 `orca plugin update local.shoreline-eight --environment local --json`。旧八卡版 `local.shoreline-card-*` 不能直接升级成单包，请勿重复叠装。

整包应用后可立即点「切换回去」撤销本次选择。另改的不透明度要自行恢复。提示消失后，在「设置 → 外观」按备份先选回原应用和终端主题，再恢复自定义色、匹配开关、模式和不透明度。最后在「插件 → 已安装」的更多菜单中卸载。

[MIT 许可](LICENSE) · 插画由项目使用 OpenAI 图像生成工具创作。名称和标识归各自权利人。自制皮肤请保留原 ID，修改 `themes/` 下对应的 JPEG 与两份 JSON，运行 `orca plugin validate .`、`orca plugin inspect .` 和 `orca plugin check .`。[Orca 主题规范](https://github.com/stablyai/orca/blob/v1.4.326/docs/reference/plugin-themes.md#background-image)
