# Orca Themes

给 Orca 换上八套浅色插画主题，包含界面、编辑器和终端配色。插件里显示为 **Themes for Orca**。非官方作品，纯数据，无运行代码。适用 Orca 1.4.324 及以上。

## 复制给 AI 安装

打开 Orca，把下面这段发给能操作本机终端的 AI 即可。安装会自动启用，保留当前配色。

```text
请在本机安装 https://github.com/sangshy-go/orca-themes
先查 orca plugin list --json，已有 shoreline-eight 或 shoreline-card-* 就只报告现状。
没有才执行 orca plugin install sangshy-go/orca-themes --json
再查列表，确认 sangshy-go.shoreline-eight 已启用（idle）并报告版本。遇审批就停，不改外观。
```

**想马上看图？** 先[备份外观和终端自定义色值](#换肤前先备份)。打开「插件 → 已安装 → Themes for Orca」，在卡片上点 **使用** 套用第一款。到「设置 → 外观」搜索「背景不透明度」，把默认的 **1** 改为 **0.65** 并回车，打开单独的终端看插画。

## 也可以自己运行一条命令

仅限首次安装。已装本地单包或八卡版时请跳过，Git 版会另外装一份。打开 Orca，在本机终端运行下面的命令。

```sh
orca plugin install sangshy-go/orca-themes
```

Mac 提示找不到 `orca` 时，可直接用官方应用内的命令。

```sh
/Applications/Orca.app/Contents/Resources/bin/orca plugin install sangshy-go/orca-themes
```

用 `orca plugin list --json` 核对。当前版本为 **1.5.2**，来源应为 `github.com/sangshy-go/orca-themes`。纯数据插件显示 `idle` 表示已启用，`disabled` 表示已关闭。若插件功能已关闭，请先在 Orca 设置里开启。安装成功后仍由你选择主题和不透明度。

## 换肤前先备份

在「设置 → 外观」截图或记下明暗模式、浅色应用主题、深浅终端主题、是否单独使用浅色终端、两槽自定义颜色值和背景不透明度。若改过本地文件，另存整个来源目录。**在界面启用或点整包「使用」可能切到浅色、开启单独浅色终端并清空浅色颜色覆盖。**

![八款浅色主题编号索引](cover.jpg)

## 以 08 边牧为例

在「插件 → 已安装」搜 **Themes for Orca**，打开详情。先确认当前为浅色。「立即使用」中的两个同名按钮各改一项。

| 第一步 · 双色方块 | 第二步 · 终端图标 |
| --- | --- |
| 点 **08 边牧**，切换界面和插画 | 点 **08 边牧**，匹配终端配色并清空该槽覆盖 |

只想换图可停在第一步。整包「使用」取首项，分项按钮没有同等的即时撤销。要让编辑器跟随，在浅色编辑器主题选「与应用主题相同」，侧栏选默认。

**看不到图时**，检查浅色模式、背景不透明度和单独的终端。减少视觉效果会隐藏图片，可保留此偏好。聊天遮罩至少 0.8，同标签与终端分屏的聊天、侧栏和编辑器保持实色。主题 JSON 的 opacity 仅调图片层。文字偏淡时可提高不透明度。

## 不用终端的安装方式

先按上文备份，再从「插件 → 添加插件」选择一种来源，核对来源和版本后安装、启用。

- **从 Git URL…**　粘贴 `https://github.com/sangshy-go/orca-themes.git`。默认安装最新版标签。要固定版本，可粘贴 [v1.5.2 发布页](https://github.com/sangshy-go/orca-themes/releases/tag/v1.5.2)的地址。
- **从文件夹…**　[下载单包 ZIP](https://github.com/sangshy-go/orca-themes/releases/download/v1.5.2/Orca-Themes-plugin-1.5.2.zip)，解压到固定位置，选择含 `orca-plugin.json` 的目录。不要选 ZIP。Mac 可用 ⌥⌘C 复制路径。

Git 版的键为 `sangshy-go.shoreline-eight`，本地单包为 `local.shoreline-eight`。兼容八卡版「Orca Themes · 款式名」仅供本地分发，不参与社区收录。它们不会自动互转，建议只装一种。

## 升级、恢复与卸载

- 1.5.0 可按「岸线」、1.5.1 可按「Orca Themes」找到原插件。保留原 ID 和主题 ID。本地先备份原目录，比较并合并自定义修改，把新版内容放回**原安装目录**，确保清单没有多嵌一层。运行 `orca plugin update local.shoreline-eight --environment local`，核对版本和来源。新路径可能要求重新审批，先核对差异。Git 安装从原仓库更新，固定提交不会自动前移。
- 整包操作后立即点提示中的「切换回去」，可撤销该次选择并带回上一步覆盖。提示消失、分项选择或手动改动后，按备份先选原应用和终端主题，再填回颜色覆盖，复原分开选项、模式和不透明度。
- **先恢复再卸载**。从「插件 → 已安装」更多菜单卸载。移除只清理插件引用，不能找回丢失的覆盖或原不透明度。

## 源码与许可

本目录即完整源码。每款包含一幅 JPEG 和两份 JSON。保留文件名与 ID，修改后运行 `orca plugin validate .`、`orca plugin inspect .`、`orca plugin check .`。发布新版本时在根清单递增版本，提交后运行 `orca plugin release-entry . --json`，核对提交、版本与内容哈希。仅对已核对的同一提交打对应版本标签，勿移动旧标签。

八幅原创插画（含晴雪城楼）由项目使用 OpenAI 图像生成工具制作，封面由这些原画排版。主题和插画随附 [MIT 许可](LICENSE)。Orca 名称和标识归各自权利人。
