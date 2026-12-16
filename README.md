# Arx Libertatis 简体中文汉化补丁

[Arx Fatalis](https://store.steampowered.com/app/1700/) 的社区简体中文本地化补丁。

这是非官方补丁，与 Arkane Studios、Bethesda、Steam 或 Arx Libertatis 开发团队均无关联。

## 适用版本与版本号

| 项目 | 版本 | 说明 |
| --- | --- | --- |
| 原版游戏数据（Arx Fatalis） | 1.21 / 1.22 | Steam 版游戏资源的数据版本 |
| 社区引擎（Arx Libertatis） | 1.2.1（兼容的 1.2.x 通常也可用） | 运行本补丁所需的社区移植引擎 |
| 本汉化补丁 | 1.2.4 | 本项目的发布版本 |

> **版本号提醒**：`1.21 / 1.22` 是原版 Arx Fatalis 的数据版本；`1.2.1 / 1.2.x` 是 Arx Libertatis 引擎的版本。它们属于不同的版本体系，请不要把“Arx Libertatis 1.2.1”和“原版数据 1.21/1.22”当成同一个版本序列。

> 简体中文文本和字体通过独立的语言 ID `simpchinese` 加载，不覆盖原版或其乐繁体汉化补丁的任何文件。

## 前置条件

本补丁只包含简体中文语言资源和字体，**不包含 Arx Libertatis 引擎**。玩家需要自行准备：

1. Steam 版 Arx Fatalis（原版游戏数据版本 1.21 / 1.22）。
2. 将 [Arx Libertatis 1.2.1](https://arx-libertatis.org/download) 安装到游戏目录。
3. 安装界面提供可点击的“官网下载 Arx Libertatis 1.2.1”链接；如果检测到原版目录但缺少引擎，会禁用安装按钮并提示先安装 Arx Libertatis。
4. 安装程序会检查 `data.pak` 与 `bin\x64\arx.exe`（或 `bin\x86\arx.exe`）；如果没有安装 Arx Libertatis，不会继续安装。

<h2 align="center">⚠️ 请先自行安装 <a href="https://arx-libertatis.org/">Arx Libertatis</a>，否则补丁将无法运行！</h2>

## 特性

- **完整简体文本**：以官方繁体中文和其乐社区修正补丁为基准，保留原有措辞与专有名词，共 2166 个段落、3072 条字符串。
- **补全缺失内容**：对照英文、法文文本补齐 39 个缺失段落（42 条文本），包括物品“可被施法”描述、法莲的信、Alotar 对话和光驱提示等。
- **专用简体字库**：使用霞鹜文楷 GB v1.530 制作子集，覆盖 2078 个字符（1852 个汉字），解决原版字库缺失 434 个简体汉字导致的方框和缺字。
- **独立语言资源**：新增语言 `simpchinese`，在“选项 → 语言设置”中显示为“简体中文”，与原有“中文（繁体）”、英语、法语等并存。
- **保留原版语音**：安装程序只把文本语言切到简体中文，语音保持 English，不改动语音包。
- **安装/卸载可逆**：只新增 4 个资源文件；卸载时移除它们并恢复安装前的语言设置，不改动游戏引擎、资源包、存档或其他设置。
- **高 DPI 适配**：安装界面在 150% 等显示缩放下保持正常布局。

## 截图

![语言设置中的简体中文与 English 语音](docs/screenshots/language-menu.png)

![游戏内简体中文](docs/screenshots/ingame.png)

## 下载

请前往本仓库的 **Releases** 页面下载最新版本：

- `ArxLibertatis-zhCN-Setup-1.2.4.exe` — 安装程序
- `ArxLibertatis-zhCN-1.2.4-Release.zip` — 安装程序、说明、许可证和校验值的完整打包
- `SHA256SUMS.txt` — SHA-256 校验值

请优先下载完整的 Release ZIP 并保留其中的 `OFL.txt`。

## 安装

0. 先确认已安装 Steam 版 Arx Fatalis 和 Arx Libertatis 1.2.1（见“前置条件”）。
1. 关闭正在运行的 Arx Libertatis / Arx Fatalis。
2. 运行 `ArxLibertatis-zhCN-Setup-1.2.4.exe`。
3. Windows 会弹出“用户账户控制”（UAC）提示，点击 **是** 允许管理员权限。
4. 确认游戏目录（应包含 `data.pak` 与 `bin\x64\arx.exe`），保持勾选“安装后自动切换到简体中文（保留英文语音）”。
5. 点击 **安装补丁**，启动游戏后在“选项 → 语言设置”中确认文本为“简体中文”、语音为“English”。

安装程序会按以下顺序自动检测游戏目录：

1. `HKCU\Software\ArxLibertatis\DataDir`，其次 `HKLM\Software\ArxLibertatis\DataDir`
2. Steam 的 `SteamPath` 与 `steamapps\libraryfolders.vdf` 中的所有库目录
3. 所有固定磁盘上的常见 Steam 安装路径

找不到时可在安装界面点击“浏览...”手动选择。

### 安装位置

优先安装到游戏目录：

```text
<游戏目录>\data\localisation\utext_simpchinese.ini
<游戏目录>\data\localisation\xtext_simpchinese_001_arxlibertatis.ini
<游戏目录>\data\localisation\languages\simpchinese.ini
<游戏目录>\data\misc\arx_simpchinese.ttf
<游戏目录>\ArxLiSimplifiedChinese\
```

如果游戏目录仍然不可写，会自动改用 Arx Libertatis 的用户数据目录：

```text
%USERPROFILE%\Saved Games\Arx Libertatis\data\...
%USERPROFILE%\Saved Games\Arx Libertatis\ArxLiSimplifiedChinese\
```

用户数据目录是 Arx Libertatis 优先级最高的数据目录，两种安装方式效果相同。

## 卸载

任选其一：

- 在 Windows“设置 → 应用 → 已安装的应用”中卸载“Arx Libertatis 简体中文汉化补丁”；或
- 运行 `<实际安装位置>\ArxLiSimplifiedChinese\Uninstall.exe`；或
- 再次运行安装程序，在安装界面点击“卸载补丁”。

如果“应用和功能”中没有出现条目（部分安全软件会拦截卸载登记），直接运行 `Uninstall.exe` 即可，功能相同。

卸载不会删除原版文件、其乐补丁、存档或其他游戏设置。

## 兼容性

- 使用 Steam 版 Arx Fatalis **1.21/1.22 游戏数据**（原版数据版本）与 **Arx Libertatis 1.2.1 引擎**（社区引擎版本）。两者版本号体系不同，不是同一个版本。
- 安装包与安装后的说明中，“补丁版本 1.2.4”仅指本简体中文补丁的版本。
- 原版 `arx.exe` 不支持动态语言 ID 与新增字体，请通过 Arx Libertatis 启动。
- 不依赖其乐汉化修正补丁；无论是否安装其乐补丁，本补丁都可使用，且不会覆盖其文件。
- 简体文本、字体与 `simpchinese` 资源不修改 `arx.exe`、DLL、`data.pak`、`data2.pak`、`loc.pak`、`SFX.pak`、`speech.pak` 等任何原版文件。

## 常见问题

**语言设置里为什么有两个中文？**

原有“中文”是繁体，本补丁新增的是“简体中文”。二者互不影响，可随时切换。

**切换后没有人物语音？**

请在“选项 → 语言设置”中把语音选为“English”。安装程序默认已将语音设为 `english`。

**出现方框或缺字？**

确认使用 `bin\x64\arx.exe` 启动，并确认安装目录中的 `data\misc\arx_simpchinese.ttf` 完整。

**游戏更新或 Steam 校验后补丁失效？**

重新运行安装程序即可。补丁使用新增文件，不会改动原版数据包。

**安装时提示访问被拒绝？**

在 UAC 提示中点击“是”。如果管理员权限下仍不能写入游戏目录，安装程序会自动改用用户数据目录。

**安装时提示“不是有效的 Arx Libertatis 游戏目录”？**

本补丁不包含 Arx Libertatis 引擎。请先从 https://arx-libertatis.org/download 安装 1.2.1，确认游戏目录中有 `bin\x64\arx.exe`（或 `bin\x86\arx.exe`），再运行安装程序。

## 校验

发布文件的 SHA-256 位于 Release 页面的 `SHA256SUMS.txt` 中。

当前版本（v1.2.4）主要文件：

```text
2ed844bae104659f24f05b52a6053623bb927de75a7ff569c1d494a77997ba03  ArxLibertatis-zhCN-Setup-1.2.4.exe
7a62b6ab1baf156aa36b3d5cb68803ed10034fe64811edee2dae37aea2160d7c  ArxLibertatis-zhCN-1.2.4-Release.zip
```

## 来源与许可

- Arx Fatalis 及其官方中文文本版权归原权利方所有；本补丁是非官方玩家社区本地化适配作品。
- 繁体文本基准：Arx Fatalis 官方繁体中文；其乐社区 137569 的[《Arx Fatalis【地城英雄志】汉化修正补丁》](https://keylol.com/t540291-1-1)。
- 简繁转换：OpenCC（Apache-2.0），只做字形转换以保留原有措辞。
- 字体：[LXGW WenKai GB](https://github.com/lxgw/LxgwWenkaiGB) v1.530，SIL Open Font License 1.1。本补丁使用按游戏用字制作的字体子集（Modified Version），主字体名已按 OFL 要求改为 `Arx Simplified Chinese / Arx 简体中文字体`；原版权声明与许可证保留在字体元数据中。完整许可证与版权声明见 [OFL.txt](OFL.txt)，请勿在再分发时删除。
- 字体子集化：fontTools（MIT）。
- 安装程序：.NET Framework 4 WinForms 单文件工具。

本项目仓库中的说明与构建产物不改变原游戏文本、商标及字体的权利归属。
