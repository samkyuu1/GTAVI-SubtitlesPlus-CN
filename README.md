# GTAVI-SubtitlesPlus-CN

> **GTA VI《Subtitles Plus 1.0.0》简体中文精校版 (zh-Hans)**  
> 基于 [nemojinn/subtitles-plus](https://github.com/nemojinn/subtitles-plus) 1.0.0 与 [liusihang/Veyra-LocalizationPlus](https://github.com/liusihang/Veyra-LocalizationPlus) 制作的 **GTA VI** 简体中文扩展字幕包。  
> 为游戏原版未配字幕的 **电台播客、脱口秀、DJ 串场、新闻广告、电视与手机视频、警用无线电、街头行人及双主角自由漫游台词** 提供完整的简体中文字幕与中文菜单界面。

---

## 内容概览

| 模块 | 文件 | 覆盖范围 | 说明 |
| :--- | :--- | :---: | :--- |
| **街头与主角对话** | `plugins/SubtitlesPlus/street.txt` | **418,442** 条 (`100.0%`) | 杰森、露西娅自由漫游对话与街头路人、店员、帮派及现场警察台词；保留原味粗口与地道街头俚语表达 |
| **警用无线电** | `plugins/SubtitlesPlus/police.txt` | **56,553** 条半句 (`100%`) | 覆盖 106 万+ 动态无线电呼叫组合；全中文自然警务口吻，地名与术语统一规范 |
| **电台与播客** | `plugins/SubtitlesPlus/subtitles.txt` | **30,807** 条 (`99.92%`) | 全部 20 期播客、脱口秀、DJ 串场、台标、新闻与广告；121 个电台说话人名称全部中文化并保留独立配色（仅少量台标/歌名保留原文） |
| **电视与手机视频** | `plugins/SubtitlesPlus/tv.txt` | **3,458** 条 (`99.97%`) | 144 个电视节目与手机视频完整中文字幕（仅 1 条电话号码保留原文） |
| **内置标签与菜单** | `plugins/SubtitlesPlus.asi` | 9 标签 + 43 菜单项 | 内置说话人标签（调度台、直升机、警员、警察、塔台、杰森、露西娅、女子、男子）与 VISE 菜单全部简体中文；兼容原版 `SubtitlesPlus.ini` 英文配置键名 |
| **指纹索引** | `fingerprints.bin` / `police.bin` / `street.bin` | 原版一致 | 与上游原版完全一致的音频指纹索引文件 |

> **本地化风格**：全包统一使用 `罪恶城`、`雷奥奈达`、`自由市`、`大草泽`、`大洋海滩`、`调度台`、`嫌犯`、`塞勒丽卡`、`露西娅`、`红心杰克` 等译名；`VCPD`、`NOOSE`、`FIB`、`IAA`、`K-9`、`SWAT`、`DJ`、`Snapmatic`、`RideMe` 等品牌与缩写保留原文。

---

## 运行环境

- **游戏版本**：GTA VI Build `1.0.2.1`（Vodka / Tequila 等启动器）
- **前置框架**：[VISE](https://github.com/letilav0/VISE/releases) `0.9.10` 或更高版本
- **游戏内设置**：
  - 语言设为 **简体中文**
  - 开启 **字幕**（勿设为“仅任务”或“关闭”）
  - 建议开启 **说话人名称**

---

## 安装与卸载

> 安装或更新前请先完全关闭游戏（确保 `tequila.exe` / `vodka.exe` 未在运行）。

### 方法一：自动安装（推荐）

1. **完整解压**压缩包 `GTAVI-SubtitlesPlus-CN-1.0.0-2026-12-31.zip`（请勿直接在压缩包内双击运行）。
2. 双击 **`Install.cmd`**（全中文引导）：
   - 自动识别 Vodka / Tequila 启动器的 VISE 目录（支持根目录、`mods\` 与 `native\` 子目录）。
   - 若未自动检测到，可将包含 `vodka.exe` 或 `tequila.exe` 的启动器文件夹直接拖入窗口并按回车。
   - 自动检测冲突插件 `radio-subs.asi` / `Overheard.asi`，确认后将其移至 `.disabled` 目录禁用（不直接删除）。
3. 看到“已安装到……”提示后按任意键关闭，正常启动游戏即可。

### 方法二：手动安装

1. 解压发布包 `GTAVI-SubtitlesPlus-CN-1.0.0-2026-12-31.zip`。
2. 将压缩包内 `plugins\SubtitlesPlus.asi` 与 `plugins\SubtitlesPlus\` 文件夹 **一同复制** 到实际生效的 VISE `plugins\` 目录（与实际加载的 `vise_core.dll` 同级）：
   - 使用 **Tequila 中文启动器（native 模式）** 时，通常为：`<启动器目录>\native\plugins\`
   - 其他启动器通常为：`<启动器目录>\plugins\` 或 `<启动器目录>\mods\plugins\`
3. 若曾安装 `radio-subs.asi` 或旧版 `Overheard.asi`，请先移走或禁用，以免字幕重复或冲突。

### 卸载方法

- 双击 **`Uninstall.cmd`**（可选择是否保留 `SubtitlesPlus.ini` 个人配置），或手动删除 `plugins\SubtitlesPlus.asi` 与 `plugins\SubtitlesPlus\` 文件夹。

> **菜单字体提示**：`SubtitlesPlus.asi` 的中文菜单依赖 VISE 本体菜单字体是否包含中文字形。若早期纯英文 VISE 菜单出现方块或问号，可升级支持中文的 VISE，或换回上游原版 `SubtitlesPlus.asi`（不影响任何字幕文本显示）。

---

## 推荐设置

游戏内按 **`F4`** 或 **`Insert`** 打开 VISE 菜单 → **`Extensions & Custom Menus`** → **`字幕增强`**（英文原版 VISE 为 `Subtitles Plus`），菜单改动即时生效并自动写入 `SubtitlesPlus\SubtitlesPlus.ini`：

1. **做任务或看剧情时不让路人插嘴**：  
   关闭 **街头与警用字幕并排显示**（`next_to_game_lines = no`）。开启避让后，只要游戏本体出现字幕，街头路人和警用无线电就会自动退让；不影响游戏原版自带的任何台词。
2. **减少闹市刷屏**：  
   将 **街头距离(米)**（`street_distance`）从默认的 `4` 调小为 **`2`** 或 **`1`**。普通路人按设定距离触发，**警察、杰森、露西娅及大喊仍按 2 倍距离生效**。
3. **仅看主角与原生字幕**：  
   可直接关闭 **街头路人**（`street = no`），不影响主角任务台词和游戏原版自带字幕的路人对话。

也可以在关闭游戏后，用记事本直接编辑 `plugins\SubtitlesPlus\SubtitlesPlus.ini`：

```ini
next_to_game_lines = no
street_distance = 2
```

---

## 目录结构

```text
GTAVI-SubtitlesPlus-CN-1.0.0-2026-12-31.zip
├── Install.cmd                  # 中文自动安装脚本
├── Uninstall.cmd                # 中文自动卸载脚本
├── installer/
│   └── install.ps1              # 安装/卸载核心脚本（支持中文）
├── plugins/
│   ├── SubtitlesPlus.asi        # 内置中文说话人标签与 VISE 中文菜单
│   └── SubtitlesPlus/
│       ├── fingerprints.bin     # 音频指纹索引（原版）
│       ├── police.bin           # 警用无线电索引（原版）
│       ├── street.bin           # 街头对话索引（原版）
│       ├── police.txt           # 警用无线电字幕
│       ├── street.txt           # 街头行人及双主角字幕
│       ├── subtitles.txt        # 电台/播客/新闻/广告字幕
│       └── tv.txt               # 电视与手机视频字幕
├── README.md                    # 项目介绍
├── README-zh-CN.txt             # 中文简明说明
├── README.txt                   # 上游原版英文说明
├── credits.txt                  # 上游作者与数据源致谢
└── LICENSE.txt                  # GNU GPL v3.0
```

文件完整性校验值见 Release 附带的 `SHA256SUMS.txt`。

---

## 开源协议与致谢

本项目遵循 **GNU General Public License v3.0 (GPL-3.0)** 协议发布，详见 [LICENSE.txt](LICENSE.txt) 与 [credits.txt](credits.txt)。  
仅作玩家非商业本地化学习与交流，台词版权归 Rockstar Games 及其编剧与演员所有，与 Rockstar Games / Take-Two 无关；压缩包内不包含任何游戏本体文件。

特别感谢以下上游开源项目与社区贡献者：
- [nemojinn/subtitles-plus](https://github.com/nemojinn/subtitles-plus)（Subtitles Plus 1.0.0 原作，GPL-3.0）
- [liusihang/Veyra-LocalizationPlus](https://github.com/liusihang/Veyra-LocalizationPlus) & [GTAVI-LocalizationPlus-Translations](https://github.com/liusihang/GTAVI-LocalizationPlus-Translations)（GPL-3.0）
- [Kronik19/radio-subs](https://github.com/Kronik19/radio-subs)（GPL-3.0-or-later）
- [holdmysocks/SixNG](https://github.com/holdmysocks/SixNG)（GPL-3.0）
- [letilav0/VISE](https://github.com/letilav0/VISE) & [ViceHook](https://vicehook.com)（MIT）
- [LeonidaPedia](https://leonidapedia.wiki/downloads/)、`Likely7/Veyra-NRVideo`、`jimokulou2-ops/gamesub-overlay`、`ZackBeal/radio305-ps5`、`michaelpopi1/GTA-VI-Rich-Presence`
