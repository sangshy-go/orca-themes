# Orca Themes

[English](README.md) · **简体中文**

把午后的街机房、窗边的唱片桌，或草地上的边牧带进 Orca。**17 款浅色主题**各有一幅原创壁纸，标签栏、侧栏和代码高亮跟随画面配色。点一次就能切换场景，继续用你喜欢的终端配色。

**[下载 17 款主题](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.1/Orca-Themes-plugin-1.6.1.zip)** · [画廊](#画廊) · [安装](#安装) · [AI 快速安装](#ai-快速安装) · [可选终端配色](#可选终端配色)

![Orca 独立终端中的复古街机房，搭配蓝绿色侧栏](docs/arcade-days.jpg)

*Arcade Days 在 Orca 独立终端中的实拍，背景不透明度为 0.65。*

## 安装

**1.6.1** · [主题主包](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.1/Orca-Themes-plugin-1.6.1.zip) · [终端色板选装包](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.1/Orca-Terminal-Colors-1.6.1.zip) · [离线画廊](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.1/Orca-Themes-preview-1.6.1.html) · [SHA-256](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.1/SHA256SUMS)

1. 先备份外观设置。已安装旧版请先看[版本切换](#版本切换)，避免重复安装。
2. 在 Orca 插件中查找 **sangshy-go** 的 **Themes for Orca**，确认显示 **1.6.1** 后安装。也可将主题主包解压到固定位置，从**插件 → 添加插件 → 从文件夹**选择含有 `orca-plugin.json` 的 **Orca-Themes-plugin-1.6.1**。任选一种方式，启用主包即可。
3. 在插件详情中点选 **Golden Collie** 等英文名。使用浅色模式，或在系统为浅色时跟随系统。
4. 在设置中搜索**背景不透明度**。[该值](docs/settings.png)为 **1** 时壁纸不可见。输入 **0.65** 并**按回车**，打开独立终端查看。如果原值已小于 1 且效果合适，可以保留。

开启「减少视觉效果」会隐藏壁纸。编辑器和侧栏可能保持不透明，窄窗口会裁切部分画面边缘。

## 画廊

点击图片查看原画。双击解压目录中的 `preview.html` 可离线浏览并切换语言。

| 金白边牧 · Golden Collie | 黑白边牧 · Border Collie |
|:---:|:---:|
| [![Golden Collie](themes/golden-collie.jpg)](themes/golden-collie.jpg) | [![Border Collie](themes/collie.jpg)](themes/collie.jpg) |

| 复古街机房 · Arcade Days | 黑胶小屋 · Lo-Fi Room | 机甲整备库 · Mecha Bay |
|:---:|:---:|:---:|
| [![Arcade Days](themes/arcade.jpg)](themes/arcade.jpg) | [![Lo-Fi Room](themes/lofi.jpg)](themes/lofi.jpg) | [![Mecha Bay](themes/mecha.jpg)](themes/mecha.jpg) |

| 海岸飞驰 · Coast Run | 太平洋浪花 · Pacific Break | 海风花野 · Coastal Meadow |
|:---:|:---:|:---:|
| [![Coast Run](themes/coast.jpg)](themes/coast.jpg) | [![Pacific Break](themes/pacific.jpg)](themes/pacific.jpg) | [![Coastal Meadow](themes/meadow.jpg)](themes/meadow.jpg) |

| 晨光富士 · Fuji Dawn | 烟雨江南 · Misty Jiangnan | 晴雪城楼 · Snow Gate |
|:---:|:---:|:---:|
| [![Fuji Dawn](themes/fuji.jpg)](themes/fuji.jpg) | [![Misty Jiangnan](themes/jiangnan.jpg)](themes/jiangnan.jpg) | [![Snow Gate](themes/snowfall.jpg)](themes/snowfall.jpg) |

| 窗边猫咪 · Window Cat | 羊羊羊 · Three Lambs | 轨道晨光 · Orbital Morning |
|:---:|:---:|:---:|
| [![Window Cat](themes/cat.jpg)](themes/cat.jpg) | [![Three Lambs](themes/sheep.jpg)](themes/sheep.jpg) | [![Orbital Morning](themes/orbital.jpg)](themes/orbital.jpg) |

| 圣诞 · Christmas Tree | 元旦 · New Year | 春节 · Lunar New Year |
|:---:|:---:|:---:|
| [![Christmas Tree](themes/christmas.jpg)](themes/christmas.jpg) | [![New Year](themes/newyear.jpg)](themes/newyear.jpg) | [![Lunar New Year](themes/spring.jpg)](themes/spring.jpg) |

## 可选终端配色

可以沿用现有终端色板，也可另行[下载终端色板](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.1/Orca-Terminal-Colors-1.6.1.zip)，解压后在「从文件夹」中选择 **Orca-Terminal-Colors-1.6.1**，启用 **Terminal Colors for Orca**。在它的详情中点选同名色板，也能让 **Fuji Dawn** 壁纸搭配 **Coast Run** 色板。手动切换色板可能清除自定义颜色，请先备份，选定后再补回。

## AI 快速安装

将下面的请求复制给有权操作本机 Orca 界面和 CLI 的助手，仅安装壁纸主包。

```text
请从 https://github.com/sangshy-go/orca-themes/releases/download/v1.6.1/Orca-Themes-plugin-1.6.1.zip 安装 Orca Themes 并应用 Golden Collie。
先查插件列表和 orca plugin list --environment local --json。若已有 shoreline-eight、shoreline-card-*、Landscapes 或其他副本，或缺少操作权限，请停止并说明。
在本地备份明暗两套应用主题、终端色板、自定义颜色、匹配开关、明暗模式与不透明度。
解压至新的固定目录，用 orca plugin validate 校验根目录，确认是纯数据的 shoreline-eight 1.6.1，含 17 款应用主题，无终端色板。
仅从文件夹安装根目录，启用 Themes for Orca，选中 Golden Collie 并使用浅色模式。保留现有终端配色和辅助功能设置。
如果背景不透明度为 1，输入 0.65 并回车。在独立终端确认效果，失败时恢复原设置，最后告知结果和备份位置。
```

## 版本切换

从 [1.6.0](https://github.com/sangshy-go/orca-themes/releases/tag/v1.6.0) 升级时，先备份并切回内置主题和色板，等原安装来源提供 1.6.1 后再更新。从文件夹安装的用户请将备份移到插件目录外，用新版主包完整替换原目录内容，执行 `orca plugin update local.shoreline-eight --environment local`。

- **备份**原文件夹和来源，记下明暗模式、明暗两套应用主题、终端色板和自定义色，以及终端匹配开关与背景不透明度。
- **只保留一份主包**。先切换到内置应用主题与内置终端色板，若更换安装来源，再移除旧插件。启用主包前也要移除内容重叠的旧独立卡片或 Landscapes 补充包。从文件夹安装的标识是 `local.shoreline-eight`，Git 和社区安装的是 `sangshy-go.shoreline-eight`。
- **按名称重选**。Santa Claus、Young Mage 和 Lake Academy 保留在 12 款版，旧标识不会自动映射到新场景。旧色板来自 `shoreline-eight`，独立色板插件为 `shoreline-palettes`，同名色板也要手动选择。最后补回自定义颜色。
- **恢复旧版**。先换回内置主题和内置色板，移除替代插件，从原来源恢复备份的版本。重新选择原明暗主题和终端色板，再恢复自定义颜色、匹配开关、明暗模式和不透明度。

## 兼容与许可

适用于 **Orca 1.4.324 及以上版本**的浅色模式。两个插件均为纯数据，无需额外权限。

[MIT 许可证](LICENSE) · 原创插画使用 OpenAI 图像生成工具制作。本项目由社区独立维护。
