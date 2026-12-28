[简体中文](README.md) | [English](README.en.md)

# Orca Themes · 八款浅色主题与终端背景

给 Orca IDE 换一幅插画，配上同色系的界面、编辑器和终端配色。安装后在插件列表中显示为 **Themes for Orca**。这是非官方纯数据插件，不运行插件代码。**v1.5.2** 适用 Orca **1.4.324 及以上**。

| 01 晴雪城楼 | 02 烟雨江南 | 03 海风花野 | 04 圣诞 |
| :---: | :---: | :---: | :---: |
| ![晴雪城楼，蓝天下覆雪的古城与朱红城楼](themes/snowfall.jpg) | ![烟雨江南，柳树、石桥和水乡小船](themes/jiangnan.jpg) | ![海风花野，海岬灯塔旁的彩色花田](themes/meadow.jpg) | ![圣诞，雪地里的圣诞树、礼物与雪橇](themes/christmas.jpg) |
| **05 元旦** | **06 春节** | **07 羊羊羊** | **08 边牧** |
| ![元旦，海上日出与热气球](themes/newyear.jpg) | ![春节，红墙灯笼下的舞狮](themes/spring.jpg) | ![羊羊羊，草地上依偎的三只小羊](themes/sheep.jpg) | ![边牧，山间草地上戴橙色领巾的边境牧羊犬](themes/collie.jpg) |

## 复制给 AI 安装

**只安装，保留当前外观**。适合能在本机运行 Orca CLI 的 AI。

```text
请只在本机安装 Orca Themes，不改外观。
以下命令都追加 --environment local。
先运行 orca plugin list --json。
发现 shoreline-eight 或 shoreline-card-* 就只报告来源、版本和状态，不重复安装。
确认没有才运行 orca plugin install sangshy-go/orca-themes --json
再查列表，核对来源 github.com/sangshy-go/orca-themes，报告 sangshy-go.shoreline-eight 的版本和启用状态（idle）。
查重失败、缺权限或需要审批就停下告诉我，不代我授权。
```

**一次装好并应用「01 晴雪城楼」**。AI 还需要你允许它查看和操作 Orca 窗口。只有终端权限时，请用上面那段，再按下文手动换肤。

```text
请在本机给 Orca 应用「01 晴雪城楼」。
以下命令都追加 --environment local。
先确认有控屏权限，运行 orca plugin list --json 查重。
已有 shoreline-eight 或 shoreline-card-* 不重装。
只复用来源明确、已启用且含 01 的单包。
遇八卡版、来源冲突、缺权限、需审批、无法查重或无法备份就停下说明。
先在本地备份明暗模式、深浅应用和终端主题、“匹配深色模式”开关、深浅两套终端自定义色及背景不透明度。
未安装才运行 orca plugin install sangshy-go/orca-themes --json
复查列表、来源和启用状态。
确认无误后，在“插件 → 已安装 → Themes for Orca”点“使用”，确认浅色应用和终端都是 01 晴雪城楼。
在“设置 → 外观”搜索“背景不透明度”，输入 0.65 并按回车。
填回被清空的自定义色。
重开设置核对两处主题、0.65 和色值，在独立终端确认图片。
不改辅助功能。
若验证失败，报告差异并说明如何按备份先恢复主题，再还原颜色、开关、模式和不透明度。
```

## 手动安装插件

打开 Orca，确认插件功能已开启。先运行 `orca plugin list --json`。已有单包（`shoreline-eight`）或旧八卡版（`shoreline-card-*`）就跳过安装，避免重复。**首次安装**选一种方式即可。

```sh
orca plugin install sangshy-go/orca-themes --json
```

用 `orca plugin list --json` 复核来源、版本和状态。GitHub 版的键为 `sangshy-go.shoreline-eight`。纯数据包的 `idle` 表示已启用，`disabled` 表示已关闭。CLI 安装不会替你换肤。若连接了远程主机，给每条命令加 `--environment local` 指定本机。Mac 找不到 `orca` 时，可将命令开头的 `orca` 换成 `/Applications/Orca.app/Contents/Resources/bin/orca`。

也可以先按下文备份，再进入「插件 → 添加插件」，核对来源和版本后安装。

- **从 Git URL…** 粘贴 `https://github.com/sangshy-go/orca-themes.git`，默认选最新版本标签。要安装指定版本，可粘贴 [v1.5.2 发布页](https://github.com/sangshy-go/orca-themes/releases/tag/v1.5.2)的地址。
- **从文件夹…** 将[单包 ZIP](https://github.com/sangshy-go/orca-themes/releases/download/v1.5.2/Orca-Themes-plugin-1.5.2.zip)解压到固定位置，选择直接包含 `orca-plugin.json` 的目录。保留该目录供后续更新。

## 如何显示终端背景图

1. **先备份。** 在「设置 → 外观」记下明暗模式、深浅应用与终端主题、「匹配深色模式」开关、两套终端自定义色和背景不透明度。界面启用或整包「使用」可能切到浅色、单独启用浅色终端并清空浅色自定义色。
2. **选同号的两项。** 在「插件 → 已安装 → Themes for Orca」点卡片上的「使用」可应用首款 **01 晴雪城楼**。想选 **08 边牧**，在浅色模式下打开详情，在「立即使用」先点双色方块旁的 08 换界面和插画，再点终端图标旁的 08 换终端配色。只换图和界面可跳过第二项。编辑器要跟随时，将浅色编辑器主题设为「与应用主题相同」，侧栏选默认。
3. **输入 `0.65` 并按回车。** 在「设置 → 外观 → 终端主题 → 高级」修改背景不透明度。只点步进按钮可能显示已改，重开却仍是 `1`。填回自定义色，重开设置核对，再打开独立终端看图。文字偏淡时可提高不透明度。

**仍然看不到图？** 确认浅色模式、两处主题和不透明度。保留「减少视觉效果」会隐藏插画。聊天遮罩至少为 0.8，同标签与终端分屏的聊天、侧栏和编辑器保持实色。主题 JSON 的 `opacity` 只控制图片层。

## 更新、恢复与卸载

先查 `orca plugin list --json`，按原来源更新，完成后再查一次。旧版可能显示为「岸线」或「Orca Themes」，可按插件键识别。

| 安装来源 | 怎样获取新主题 |
| --- | --- |
| GitHub 直装 | 手动运行 `orca plugin update sangshy-go.shoreline-eight --json`。标签安装查找更新的版本标签，单改 `main` 或替换 ZIP 不会升级。显式分支跟随分支，完整提交 SHA 保持固定。 |
| 本地文件夹 | 不会从 GitHub 拉取。备份原目录，合并本地修改，将新版放回原路径，避免多嵌一层文件夹。单包运行 `orca plugin update local.shoreline-eight --json`。旧八卡版按实际的 `local.shoreline-card-*` 键逐个更新，新增卡需另装。 |
| 社区目录 | 仅在插件已被收录、从该目录安装、已启用且打开「自动更新插件」时，才可能自动获取兼容更新。新增权限需复核。请以目录实际条目为准，Git 和本地安装不会自动转为目录来源。 |

**先恢复，再卸载。** 整包应用后可立即点「切换回去」，恢复上一步主题和颜色覆盖。另改的不透明度需手动恢复。若提示已消失或用了分项按钮，按备份先选回原应用和终端主题，再还原自定义色、开关、模式和不透明度。最后在「插件 → 已安装 → ⋯」移除对应插件。卸载会删除插件数据，无法找回原色值。

## 验证范围与许可

在 macOS 的独立配置中用 Orca 1.4.324 实测了 v1.5.2 的 Git 安装、整包应用与撤销、回填自定义色、重开后保留 0.65 和独立终端显图。Git 更新检查返回 `up-to-date`。新增主题只做过本地模拟升级，未实测跨标签升级、社区目录迁移与自动更新、八卡升级或其他平台。参见 [Orca 插件安装与更新文档](https://orca.dev/docs/plugins/overview)。

每款含一幅 JPEG、一份应用主题 JSON 和一份终端配色 JSON。修改时保留原 ID 和文件名，运行 `orca plugin validate .`、`orca plugin inspect .` 和 `orca plugin check .`。发布新版本时递增清单版本，提交后用 `orca plugin release-entry . --json` 核对提交、版本与哈希，仅给该提交打新标签，保留旧标签。

八幅插画由项目使用 OpenAI 图像生成工具制作，[封面](cover.jpg)由原图排版。主题和插画采用 [MIT 许可](LICENSE)。Orca 名称和标识归各自权利人。
