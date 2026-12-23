# 游戏管理器（ONEMenu）· 简体中文分支

> 本仓库是上游 [ONElua/ONEMenu-for-PSVita](https://github.com/ONElua/ONEMenu-for-PSVita) 的**下游汉化分支**，默认分支 `main`。
> 界面、菜单、弹窗、说明文字全部译为简体中文，内置 CJK 字库；功能与上游一致，自带可直接安装的成品 VPK。

## 一、这个软件做什么

PS Vita / PSTV 上的一体化管理器，可替代 LiveArea 作为游戏启动器，主要模块：

- **应用管理**：分类浏览 Vita / PSM / PSP / PS1 / Adrenaline 游戏，改气泡标题、备份还原存档、卸载、移动应用
- **文件管理**：浏览、复制、移动、解压、压缩、重命名、安装 VPK
- **刷新数据库**：Update DB（不丢气泡布局）/ Rebuild DB（会清空布局，慎用）
- **主题管理**：切换本地 ONEMenu 主题、安装 LiveArea 自定义主题；**内置完整在线主题库（10 款），无需联网即可浏览、预览、安装（勿点「在线主题搜索」，会卡死）**
- **FTP / USB**：内置文件传输
- **多媒体**：视频播放、音乐播放、导出多媒体文件
- **二维码下载**、收藏夹、电源重启关机等

## 二、与上游的区别

| 项目 | 上游原版 | 本中文分支 |
|---|---|---|
| 界面语言 | 英文 | 菜单/弹窗/说明 243 条全部简体中文 |
| 中文显示 | 不支持 | 内置 `cjk.ttf`（精简 CJK 子集，7249 字） |
| 字体加载 | 系统默认 PVF | 完整 `font.pgf` 内置 + `themes.lua` 兜底，避免缺字/下斜杠/被默认字体覆盖 |
| 在线主题 | 依赖 `raw.githubusercontent.com`，国内不可达 | 内置 10 款主题库（database + 预览图 + zip），`themes.lua` 改为本地优先、联网兜底，离线可用 |
| 功能逻辑 | — | 除上述字体/主题修复外完全不变 |

## 三、安装

1. 已破解的 PS Vita / PSTV，装 VitaShell，有 HENkaku / Enso 环境。
2. 下载仓库根目录 `ONEMenu_v3.22（游戏管理器_数据库刷新_简体中文汉化版）.vpk`（或 Release 附件）。
3. 用 VitaShell 的 USB/FTP 把 VPK 拷进机器，任意目录。
4. VitaShell 中选中 VPK → 叉键 → 安装（需要 Unsafe 模式）。
5. 回 LiveArea 打开新气泡。旧版直接覆盖安装即可。

## 四、按键

| 场景 | 按键 |
|---|---|
| 菜单导航 | 十字键 / 左摇杆 |
| 确认 / 执行 | 叉键（X） |
| 返回 / 取消 | 圆圈键（O） |
| 子菜单 | 三角键（△） |
| 关闭 FTP | 开始键（START） |

## 五、重要提醒

- **「更新数据库 / Update DB」不丢气泡分类布局**；**「重建数据库 / Rebuild DB」会清空 `iconlayout` 和你的文件夹分类**，务必分清，别点错。
- 需要 **Unsafe 模式**；安装 VPK 时若提示高风险，自行确认来源。
- 本汉化版保留上游的自动更新功能；若更新覆盖了汉化文件，请重新安装本中文版 VPK。
- **在线主题已内置**：进入「主题管理 → 在线主题」即可看到 10 款主题，无需联网；**不要点「在线主题搜索」或联网拉主题，会卡死**，直接用内置列表或「本地主题」。
- 语言文件会在首次运行时复制到 `ux0:data/ONEMENU/lang/`，如需自定义可改那里的 `english_us.txt`。

## 六、来源与许可

- 上游：https://github.com/ONElua/ONEMenu-for-PSVita （release 3.22）
- 上游许可：Creative Commons Attribution-ShareAlike 4.0（CC BY-SA 4.0）
- 汉化内容：语言文件全量翻译 + 内置中文字体 + 字体加载适配，详见 [汉化说明.md](汉化说明.md)。
- 本仓库沿用上游 CC BY-SA 4.0 许可。

## 七、文件说明

- `ONEMenu_v3.22（游戏管理器_数据库刷新_简体中文汉化版）.vpk` — 成品，直接安装
- `ONEMenu_汉化主题包_10款.zip` — 实机提取的 10 款主题资源包（136 个文件），用法见 [数据包使用说明.md](数据包使用说明.md)
- `汉化说明.md` — 汉化范围、字体方案、构建方法
- `汉化源码/script.lua`、`汉化源码/init.lua`、`汉化源码/system/themes.lua`、`汉化源码/system/lang/english_us.txt` — 汉化与主题修复源码

## 八、主题资源包

`ONEMenu_汉化主题包_10款.zip` 解压后把 `ONEMENU` 文件夹整个拷到 **`ux0:data/`**（即 `ux0:data/ONEMENU/themes/<主题ID>/`），再到「主题管理 → 本地主题」切换。详见 [数据包使用说明.md](数据包使用说明.md)。

VPK 已内置同样的 10 款在线主题库，「在线主题」无需联网即可浏览安装；此包供直接放进 `ux0:data/` 或自定义主题使用。

## 九、源码与增量刷新

- 上游源码：https://github.com/ONElua/ONEMenu-for-PSVita
- 本汉化分支源码：本仓库 `汉化源码/` 目录（含 `script.lua`、`system/themes.lua`、`system/lang/english_us.txt` 等）。
- 「更新数据库 / Update DB」为**增量刷新**，保留 `iconlayout.ini` 与文件夹分类布局，不必像 VitaShell/工具箱「重建数据库」那样全量重扫；NoNpDrm 游戏多时省时明显。注意别误点「重建数据库 / Rebuild DB」。
