# Once Upon a Jester 简体中文汉化

**0.1.6-rc.1 公开测试版 · 2026-12-03 · Steam / GOG Windows x64**

[下载双平台安装包](https://github.com/newbility/Once_Upon_a_Jester_CN/releases/download/v0.1.6-rc.1/OnceUponAJester_zh-CN_0.1.6-rc.1.zip) · [SHA-256](https://github.com/newbility/Once_Upon_a_Jester_CN/releases/download/v0.1.6-rc.1/OnceUponAJester_zh-CN_0.1.6-rc.1.zip.sha256) · [Release](https://github.com/newbility/Once_Upon_a_Jester_CN/releases/tag/v0.1.6-rc.1) · [完整使用说明](docs/使用说明.txt)

本版新增真正的 GOG 资源适配：在 GOG 原始 data.win 上重新回填汉化，并为四份不同的 CSV 保留该版本原文、其他语言及控制列。安装器根据必要资源自动选择平台配置，匹配的 GOG 原版可正常安装，无需强制安装。保留 GOG 初始化、原版存档代码、平台 DLL 和合法启动入口。

| 已验证资源配置 | 发行版本 |
|---|---|
| Steam Windows x64 | Build 12603347，EXE 1.0.1.0，App ID 1668190 |
| GOG Windows x64 | Build 55968595268649580，EXE 0.1.1.0，gameId 1974801979 |

已提取的 3029 条文本沿用此前独立校对成果；GOG 的三条等义拼写变体复用已校对译文，致谢名单按该版本原文保留。中文字体、图字、保存提示及 33 条新增字幕移植到 GOG 自身资源上。修复了旧 GOG 引擎在脚本重编译后出现的函数绑定加载错误，保持原有动态调用方式；不引入 Steam DLL 或伪造平台函数。Steam 游戏资源与上一版保持一致。

## 安装、检查与恢复

退出游戏，完整解压 ZIP，运行 `JesterChineseInstaller.exe`，浏览选择或粘贴游戏目录。先“检查状态”，确认显示的 Steam/GOG 配置后安装；游戏内选择 **Options → Language → 第七项“简体中文”**。

恢复时退出游戏，使用同一安装器选择相同目录并点击“恢复原版”。请保留 `OnceUponAJester_zh-CN_Backup_v2` 备份和事务记录，以及旧版 Steam 的 `OnceUponAJester_zh-CN_Backup_12603347`。旧 Steam 测试包可识别同一资源目标，建议先恢复原版再升级；旧备份的两种格式均测试过恢复。若曾手工将 Steam data.win 放入 GOG，请先恢复 GOG 原版 data.win，不能混用两平台资源。

安装器提供兼容四级判定及“导出兼容日志”。日志记录资源名、大小、SHA-256、配置和失败原因，不含存档内容或账户信息。非差分文件不按旧版完整哈希拒装；必要的 x64 平台插件需存在。未知源须明确确认后才允许同一平台配置的临时试构建，默认取消；必须通过固定目标长度、SHA-256 与结构校验，否则不提交。风险包括漏译、显示或启动异常及存档/新内容不兼容。安装/恢复不会覆盖未知修改。

下载约 **18 MiB**（18,857,419 字节）；基线安装额外占用约 257 MiB，主要是玩家实际安装前备份，临时可用空间建议至少 1 GiB。安装器按实际源大小显示需求；重复失败尝试保留备份可能增加占用。不复制整套游戏，不需要 Python、共享开发工具库或联网下载；运行要求 .NET Framework 4.8。

## 本版验证范围

最终包通过 Steam/GOG 各 12 项核心用例、两种旧 Steam 版本恢复、错误目标长度拒绝和真实图形界面测试。GOG 图形测试覆盖目录浏览、手动输入、安装、检查、恢复及风险默认取消；双平台最终目标逐文件核验。

使用 GOG 自带引擎，在隔离副本中完成 720p/1080p 的菜单、设置、开场对白及告示显示回归。为保护真实数据，测试副本关闭平台 API 并隔离存档；正式目标保留原 GOG 开关。最终 ZIP 安装产物与这份实测资源逐字节一致，按本轮实机上限未再额外启动一次。Steam 复用此前代表场景验证及相同游戏目标。

玩家资源保留 `%LOCALAPPDATA%/Theatre_Game` 的原版命名、格式及平台身份；原生存档代码和目录标识静态比对一致，安装器不写进度、配置或云数据。玩家主动选择语言使用原生设置。**本轮 GOG 原版/汉化双向读档未额外实测；Galaxy/Steam 客户端、成就、时长及云同步配置和端到端往返未验证。**不能将本地路径保留当作云同步通过。

尚未完整通关、未遍历全部自然分支、演出种子、胜负结果及海报组合。直接进场景/显示回归不代表完整流程通过。FindBody 自然可达性及越界天数护栏自然触发仍未确认。新增无字幕语音使用识别转录及原文/场景核对，**未直接听校**；扬末句和酒吧片段仍有识别歧义。GOG 的 8 个新增字幕音频资产与原校对依据的组/索引及实际音频字节一致，三段不同的原生歌曲音频保留。原歌词异常时码未凭推测改动。其他发行版本、新增内容及混合补丁未作完整兼容承诺。

## 实机演示

前四张为此前已验证且保留原字节的 Steam 共享内容演示；第五张为本次 GOG 自带引擎的实际渲染。均来自隔离测试副本，含受控显示入口，不代表自然通关。

演出选项与观众字幕

![演出选项与观众字幕](screenshots/performance-choice.png)

港口选项与中文招牌

![港口选项与中文招牌](screenshots/harbor-choice.png)

广播歌词字幕

![广播歌词字幕](screenshots/radio-lyrics.png)

告示与对白排版

![告示与对白排版](screenshots/notice.png)

GOG 原引擎隔离副本：720p 简体中文设置

![GOG 原引擎隔离副本：720p 简体中文设置](screenshots/gog-options.png)

## 翻译与组件

底稿为随包英文 CSV；初译 GPT-6 Luna（max），冻结后校对 GPT-6.1 Sol（high）。已有字幕只翻译文本，不安排全量配音核听。字体为 Adobe Source Han Sans SC Regular（思源黑体 SC Regular）2.005，SIL Open Font License 1.1；xdelta3 3.2.2 为 Apache License 2.0，其 BLAKE3/XZ 等许可随包保留。UndertaleModTool 0.9.2.0 仅用于开发，识别工具及模型不在玩家包中分发。[版权与致谢](docs/版权与致谢.txt)

## 版权与免责声明

1. 本补丁仅供学习与交流使用，不得用于任何商业用途，请在已购买正版游戏的前提下使用。
2. 游戏文本及资源的版权归开发者/发行商所有；中文译文采用CC BY-NC-SA 4.0 协议；字体使用 Source Han Sans SC Regular（思源黑体 SC Regular）2.005，遵循 SIL Open Font License 1.1。如有侵权，请联系移除。
3. 本汉化包为非官方汉化程序，对于使用汉化包而造成的任何损失，本人不负任何责任。
4. 您肯定已经详细阅读并已理解本协议，并同意严格遵守免责声明的各条款和条件。如不同意，请勿使用。
