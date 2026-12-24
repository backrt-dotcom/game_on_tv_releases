# Game on TV 第三方声明

本工程派生自仓库中的 MIT 许可代码。原始版权及许可保存在仓库 LICENSE；分发时同时保留该文件。

| 依赖 | 许可 | 使用位置 |
| --- | --- | --- |
| Mozilla GeckoView 128.0.20240725162350 | MPL 2.0 | 下载的 runtime 组件，未修改 Mozilla 源码 |
| GeckoView ExoPlayer / AndroidX / Google Play Services FIDO | Apache 2.0 | 下载的 runtime 组件 |
| ZXing Core 3.3.3 | Apache 2.0 | 局域网控制器二维码 |
| AndroidAutoSize 1.2.1 | Apache 2.0 | 主应用屏幕尺寸适配 |
| AndroidX ConstraintLayout 2.2.2 | Apache 2.0 | 游戏中心响应式布局 |
| AndroidX Leanback 1.0.0 / RecyclerView 1.3.2 | Apache 2.0 | 电视游戏列表与焦点导航 |
| SnakeYAML 2.2 | Apache 2.0 | Gecko 配置依赖 |
| Kotlin 标准库 | Apache 2.0 | Gecko 传递依赖 |
| Night Run 网页游戏与截图 | MIT | 霓虹夜赛入口及展示图 |
| Driftline 网页游戏与截图 | BSD 2-Clause | 漂移赛道入口及展示图 |
| Cinderwatch 网页游戏与截图 | MIT | 烽火守望入口及展示图 |
| Starter Kit Racing 网页游戏与截图 | MIT | 竞速游戏入口及展示图 |
| Mastermind 3D 网页游戏与截图 | MIT | 解谜游戏入口及展示图 |

构建时保留依赖随附的 NOTICE 与 LICENSE。组件部署脚本同时附带仓库 LICENSE、
Mozilla-MPL-2.0.txt 与 Apache-2.0.txt。Mozilla 对应版本源码可从其官方 Maven 发布的
`org.mozilla.geckoview:geckoview:128.0.20240725162350:sources` 获取。

卡丁车由远程网站提供，本工程分发入口适配及控制器，不复制分发该网站的游戏画面或素材。

Night Run、Driftline、Cinderwatch 的游戏页面分别由原作者网站提供。
本工程只分发入口、手机控制页面和原仓库截图；原始许可文本分别保存在
`licenses/NightRun-MIT.txt`、`licenses/Driftline-BSD-2-Clause.txt` 和 `licenses/Cinderwatch-MIT.txt`。

以下游戏由各作者网站提供。本工程分发游戏入口、手机控制页面及展示图。起跑线竞速的分发说明见 `licenses/StarterKitRacing-SOURCE-NOTICE.txt`。

| 游戏 | 原始仓库 | 许可文本 |
| --- | --- | --- |
| Starter Kit Racing | [PlayChive](https://github.com/MahanKenway/PlayChive) | `licenses/StarterKitRacing-MIT.txt` |
| Mastermind 3D | [mastermind-3d](https://github.com/joeseesun/mastermind-3d) | `licenses/Mastermind-MIT.txt` |

### 首批精品网页游戏

本工程分发以下两款游戏的入口、手机控制页面和游戏实测截图。游戏程序、字体及音频
由作者站点提供。上游 README 和核对版本记录保存在 `licenses/`。

| 游戏 | 许可与归档 |
| --- | --- |
| KUZUSHI | MIT，保留 `licenses/Kuzushi-MIT.txt` 及 `licenses/PixiJSOpenGames-MIT.txt`。上游记录指出音乐和音效为程序合成，远程网页另使用 GSAP 标准许可及 SIL OFL 字体。 |
| The Last Lantern | MIT，见 `licenses/LastLantern-MIT.txt`。 |

### 首页九宫格精品网页游戏

桌面九宫格收录九款游戏的入口与 WebP 实机截图。网页程序和音频由各在线站点提供。Night Run、Driftline、Cinderwatch、KUZUSHI 和 The Last Lantern 的许可见前文。固定核对提交见[游戏来源](docs/game-sources.md#首页九宫格精品游戏)。

| 游戏 | 上游许可与归档 |
| --- | --- |
| Puzzling Potions、Bubbo Bubbo | 两款游戏的 MIT 许可与 `licenses/PixiJSOpenGames-MIT.txt` 逐字一致。上游 README 对各自 Figma 设计文件中的素材复用另有限制。 |
| Mini Golf Mania | 代码 MIT，见 `licenses/MiniGolfMania-MIT.txt`。上游音效使用 CC0 1.0 与 CC BY 3.0，来源和作者见 `licenses/MiniGolfMania-AUDIO-CREDITS.md`。 |
| Chess Arena 3D | 作者为 [Razel Tech](https://razeltech.github.io)。上游许可含强制署名条款，见 `licenses/ChessArena-MIT-Attribution.txt`。 |
