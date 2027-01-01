# Orca Themes

[English](README.md) · **简体中文**

把午后的街机房、窗边的唱片桌，或草地上的边牧带进 Orca。**17 款浅色主题**各有一幅原创壁纸，标签栏、侧栏和代码高亮跟随画面配色。在「设置 → 外观」先切到**浅色模式**，再从**浅色主题（Light theme）**中选场景，保留现有终端色板。

**[下载 17 款主题](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.2/Orca-Themes-plugin-1.6.2.zip)** · [画廊](#画廊) · [安装](#安装) · [AI 快速安装](#ai-快速安装) · [可选终端配色](#可选终端配色)

![Orca 独立终端中的复古街机房，搭配蓝绿色侧栏](docs/arcade-days.jpg)

*项目留存的 Arcade Days 独立终端实拍，背景不透明度为 0.65。*

## 安装

**1.6.2** · [主题主包](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.2/Orca-Themes-plugin-1.6.2.zip) · [终端色板选装包](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.2/Orca-Terminal-Colors-1.6.2.zip) · [离线画廊](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.2/Orca-Themes-preview-1.6.2.html) · [SHA-256](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.2/SHA256SUMS)

1. 先备份外观设置。已安装请先看[版本切换](#版本切换)。首次安装请先按第 2 步安装并启用主包，再按第 3 步切到**浅色模式**，选择**浅色主题（Light theme）**。
2. 在 Orca 插件中查找 **sangshy-go** 的 **Themes for Orca**，确认显示 **1.6.2** 后安装。也可将正式发布的主题主包解压到固定位置，从**插件 → 添加插件 → 从文件夹**选择含有 `orca-plugin.json` 的 **Orca-Themes-plugin-1.6.2**。任选一种方式，启用主包即可。
3. 在「设置 → 外观」确认已切到**浅色模式**，再从**浅色主题（Light theme）**选 **Golden Collie**。也可以在插件详情点选同名场景。保留原终端色板即可。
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

可以沿用现有终端色板，也可另行[下载终端色板](https://github.com/sangshy-go/orca-themes/releases/download/v1.6.2/Orca-Terminal-Colors-1.6.2.zip)，解压后在「从文件夹」中选择 **Orca-Terminal-Colors-1.6.2**，启用 **Terminal Colors for Orca**。在它的详情中点选同名色板，也能让 **Fuji Dawn** 壁纸搭配 **Coast Run** 色板。手动切换色板可能清除自定义颜色，请先备份，选定后再补回。

## AI 快速安装

将下面的请求复制给有权操作本机 Orca 界面和 CLI 的助手，仅安装壁纸主包。

```text
仅限首次安装。请使用正式发布的主包 https://github.com/sangshy-go/orca-themes/releases/download/v1.6.2/Orca-Themes-plugin-1.6.2.zip
先查插件列表和 orca plugin list --environment local --json。若已有 shoreline-eight、shoreline-card-*、Landscapes 或其他副本，或缺少操作权限，请停止并说明。
在本地备份明暗两套应用主题、终端色板、自定义颜色、匹配开关、明暗模式与不透明度。
解压至新的固定目录，用 orca plugin validate 校验 Orca-Themes-plugin-1.6.2 根目录，确认是纯数据的 shoreline-eight 1.6.2，含 17 款应用主题，无终端色板。
只从文件夹安装该根目录，确认完整键 local.shoreline-eight 和版本 1.6.2 后启用。在「设置 → 外观」先切换到浅色模式，再在浅色主题（Light theme）中选 Golden Collie。保留终端色板和辅助功能设置。
如果背景不透明度为 1，输入 0.65 并回车。在独立终端确认效果，失败时恢复原设置，最后告知结果和备份位置。
```

## 版本切换

从 [1.6.1](https://github.com/sangshy-go/orca-themes/releases/tag/v1.6.1) 或其他旧版更新前，先确认原来源能否恢复所用版本。需要回退却无法确认时请停止。社区可能不提供旧版，历史锁记录和 Git 指定 ref 都不能证明社区支持回退。

- **记录与备份**。用插件列表和 `orca plugin list --environment local --json` 记录原来源、完整键和版本。文件夹安装要把整个旧目录备份到插件目录外。记下明暗两套应用主题、终端色板、自定义颜色、匹配开关、模式和不透明度。替换前切回内置主题和色板。
- **沿原来源更新一份主包**。等原来源提供 1.6.2。文件夹安装请用正式主包完整替换原路径内容，执行 `orca plugin update local.shoreline-eight --environment local`。Git 或社区安装请走原渠道，不换源、不叠装。启用前检查有无重复的独立卡片或 Landscapes 补充包。
- **需要回退时**，先切回内置项。文件夹安装请把完整备份恢复到原路径，再执行上述更新命令。Git 或社区安装仅在原渠道支持时从该渠道恢复已记录的版本。无法恢复时停止，保留现有副本和备份。
- **核对后再重选**。更新或回退后核对来源、完整键和目标版本。文件夹为 `local.shoreline-eight`，Git 和社区为 `sangshy-go.shoreline-eight`。不一致时停止。确认后按名称重选明暗应用主题和终端色板，再恢复自定义颜色、匹配开关、模式和不透明度。Santa Claus、Young Mage 和 Lake Academy 仅在 12 款版提供。旧色板来自 `shoreline-eight`，独立色板包标识为 `shoreline-palettes`。

**解压根目录**。主题主包为 `Orca-Themes-plugin-1.6.2/`，独立选装色板包为 `Orca-Terminal-Colors-1.6.2/`。

## 兼容与许可

适用于 **Orca 1.4.324 及以上版本**的浅色模式。两个插件均为纯数据，无需额外权限。

[MIT 许可证](LICENSE) · 原创插画使用 OpenAI 图像生成工具制作。本项目由社区独立维护。
