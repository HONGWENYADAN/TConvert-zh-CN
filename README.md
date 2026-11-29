# TConvert 社区汉化版

[![版本](https://img.shields.io/badge/版本-1.0.0-0E6A9E.svg)](#版本说明)
[![许可证](https://img.shields.io/badge/许可证-GPLv3-blue.svg)](LICENSE)
[![平台](https://img.shields.io/badge/平台-Windows%20%7C%20.NET%204.0-lightgrey.svg)](#从源码构建)

《泰拉瑞亚》资源提取 / 转换工具的**简体中文汉化构建**，基于上游 [TConvert](https://github.com/trigger-death/TConvert) 1.0.2.1（作者 **Robert Jordan / trigger_death**）。

提取出来的贴图、音效、音乐、增益图标、血污、链条、配饰等，文件名会自动带上**中文译名**，编号原样保留，方便对照与回写。

---

## ⚠️ 使用前提与版权声明（务必先读）

- **本工具不包含任何《泰拉瑞亚》游戏素材**：仓库与发布包中都没有游戏贴图、音效、音乐、字体或游戏代码，只包含程序本体与中文译名文本。
- **使用前请确保你已在本地安装正版《泰拉瑞亚》**（Steam / GOG 等正规渠道购买）。本工具只读取**你自己机器上已购买游戏**的 `Content` 目录，不会下载、提供或传播游戏内容。
- **《泰拉瑞亚》游戏内容（贴图、音效、音乐、字体、代码等）的版权归 Re-Logic 所有**，相关权利受法律保护。
- 提取/修改出的游戏素材**仅供你个人在本机学习、研究、制作自用 mod 使用**；**禁止再分发、公开传播、商用或用于任何侵犯 Re-Logic 权益的用途**。
- 本工具为社区汉化，**不是 Re-Logic 官方作品，也不是 TConvert 官方续作**，与 Re-Logic、上游作者均无隶属或合作关系；因使用本工具产生的任何后果由使用者自行承担。
- 中文译名整理自 Terraria Wiki（CC BY-NC-SA），仅供参考；若权利方认为本仓库有不妥内容，请提 Issue，会立即处理。

---

## 汉化效果

> 以下为实际提取结果（文件名 = 原始编号 + 中文译名）。

![物品](汉化效果-1-物品.png)

![图格与图标](汉化效果-2-图格与图标.png)

![音效与音乐](汉化效果-3-音效与音乐.png)

覆盖率（游戏 1.4.6.1）：图片 **15134/15134** 全部带中文，音效 **863/863**，音乐 **104/104**（双语）。

---

## 下载（看这里，三个文件别搞混）

到 [Releases](https://github.com/HONGWENYADAN/TConvert-zh-CN/releases) 下载，**普通用户只需要第一个**：

| # | 文件 | 里面有什么 | 谁需要 |
| --- | --- | --- | --- |
| ① | **`TConvert-1.0.0-zh-CN-portable.zip`** | **程序 exe + 使用说明 + LICENSE + README + 11 份对照表 CSV**，解压即用 | **普通用户下载这个** |
| ② | `TConvert-1.0.0-zh-CN.exe` | 只有主程序本体（单文件、内嵌 ffmpeg） | 只想拿 exe 的人 |
| ③ | `TConvert-1.0.0-zh-CN-source.zip` | **只有源码**（.sln / .cs / .xaml / 30 张译名表 / 修改说明），**不含 exe，也不含 ffmpeg.exe** | 开发者、想自己编译的人 |

> ⚠️ 页面最下面 GitHub 自动生成的 **`Source code (zip)` / `Source code (tar.gz)`** 是**仓库快照**（只有 README、LICENSE、说明和截图），**里面没有程序**，不要下这个当软件用。
>
> 为什么 ③ 的源码包里没有 exe？因为 GPLv3 要求「源码」与「可运行程序」分开提供：exe 是编译产物（见 ①/②），源码留给人编译（见 ③）；而 `ffmpeg.exe` 有 34 MB，属于第三方二进制，源码包按惯例不附带，自行从 [ffmpeg 官网](https://ffmpeg.org/) 取一份放进 `TConvert\Resources\` 即可编译。

系统要求：Windows + .NET Framework 4.0 及以上（Win7 及以上自带或可装）。首次运行若被 SmartScreen 拦，点「更多信息 → 仍要运行」。

---

## 使用教程

### 1. 让软件找到游戏

首次启动会自动读取 Steam 的《泰拉瑞亚》安装路径；若没读到，点右上角文件夹按钮，手动选到：

```
...\steamapps\common\Terraria\Content
```

### 2. 提取（xnb → png / wav）

切到**提取**页：

- **输入文件夹**：`...\Terraria\Content`（也可以只选 `Content\Images`、`Content\Sounds` 等子目录）
- **输出文件夹**：任意空目录，例如 `D:\Terraria解包`
- 勾选要提取的类型：**图像 / 音效 / 字体 / 音乐**
- 点 **提取**

输出结构会镜像原目录：

```
D:\Terraria解包\
├─ Images\        Item_757 泰拉刃.png、Tiles_3 植物.png、Armor\Armor_45 海盗衣.png …
├─ Sounds\        Item_14 爆炸.wav、Custom\dd2_betsy_death_1 双足翼龙·死亡1.wav …
├─ Fonts\         战斗数字等位图字体的图集页
└─ 01 森林、白天 - Overworld Day.wav …（音乐 104 首，双语名）
```

底部「**输出中文名（汉化）**」默认勾选：取消后输出文件名与英文原版完全一致（`Item_757.png`），设置会被记住。

### 3. 转换（png / wav → xnb）

切到**转换**页，输入指向你改过的资源目录，输出指向目标 `Content` 目录（建议先备份），点 **转换**。

文件名里的中文会自动去掉（`Item_757 泰拉刃.png` → `Item_757.xnb`），所以可以放心在带中文名的目录里改图。

> 注意：本版**不支持**输出 LZX 压缩格式的 XNB（原因见[许可与合规](#许可与合规)）。生成的 XNB 为未压缩格式，XNA / MonoGame / FNA 均可正常读取，只是体积略大。

### 4. 音乐

勾选「音乐」后，波形库会被导出为 104 首 `.wav`，文件名为 `编号 中文曲名 - English Name`，编号与游戏内 `Music_N` 一一对应（已用音频指纹逐首核对）。

### 5. 命令行（可选）

```powershell
# 提取整个 Content 到 out 目录
TConvert-1.0.0-zh-CN.exe -e -i "C:\Program Files (x86)\Steam\steamapps\common\Terraria\Content" -o "D:\out"

# 只提取图像与音效
TConvert-1.0.0-zh-CN.exe -e -i "...\Content" -o "D:\out" -images -sounds

# 转换回去
TConvert-1.0.0-zh-CN.exe -c -i "D:\out" -o "...\Terraria\Content"
```

完整参数：`TConvert-1.0.0-zh-CN.exe --help`。

### 6. 换了新版本游戏怎么办

文件名规则只看编号，游戏更新后新资源会**保留默认（英文）名称**，不会误套旧译名；也可能出现其它未知问题。想补译名：把 `源码\TConvert\Resources\*Names.txt` 里加一行 `编号<TAB>中文名`，或者直接**用同名的 txt 覆盖 exe 旁边的内嵌表**（无需重新编译，空文件 = 禁用该表）。

---

## 汉化规则

| 类型 | 做法 | 示例 |
| --- | --- | --- |
| **按 ID 表** | 只有编号的贴图/音效，逐条查中文维基「数据 ID」页 | `Item_757 泰拉刃`、`Tiles_3 植物`、`Armor_45 海盗衣` |
| **按「来源」列** | 维基只给来源不给名字的（血污/链条/音效） | `Gore_1 恶魔眼、游荡眼球怪`、`Chain2 链球`、`Item_14 爆炸` |
| **表意英文** | 英文本身已表意的，英文在前、中文加括号 | `Mount_UFO (坐骑·UFO)`、`Achievements (成就界面)` |
| **只有编号又无名** | 补中文类别，不编造译名 | `Background_12 背景图`、`Player_Hair_5 发型` |

译名来源：① 中文维基各 ID 页 → ② 中文页缺条目时取英文维基 → ③ 同一实体在不同表里统一用「物品 ID 表」的官方译名。

软件里 **帮助 → 汉化说明** 有同样的说明（含示例），提取页开关旁边也有直达链接。

---

## 版本说明

- **1.0.0**：首个公开版本（基于上游 1.0.2.1）
  - 全中文界面；四类命名的中文译名（30 张内嵌表，可外部覆盖）
  - 中文名开关（提取页，默认开启）
  - 「帮助 → 汉化说明」页；关于页写明性质、上游、授权与免责
  - **移除「压缩图像」功能**：原实现依赖微软 `xcompress32.dll`，授权不允许再分发，因此连功能一起删除，XNB 一律未压缩输出

---

## 许可与合规

- 本项目以 **GNU GPL v3** 发布（见 [LICENSE](LICENSE)），上游 [TConvert](https://github.com/trigger-death/TConvert) 亦为 GPLv3，作者 Robert Jordan（trigger_death）。
- 依 GPLv3 §5(a)，修改说明见源码包内 `对上游的修改.md`；**完整源码随 Release 提供**。
- 依授权合规要求**移除了微软 `xcompress32.dll`**，因此不再支持输出压缩格式的 XNB；提取功能不受影响（提取走自带的纯托管 LZX 解码器）。
- **本仓库不包含任何游戏素材**（见顶部声明）；《泰拉瑞亚》及相关素材版权归 **Re-Logic** 所有。
- 译名整理自 [Terraria Wiki（中文）](https://terraria.wiki.gg/zh/wiki/数据_ID) 与 [Terraria Wiki（英文）](https://terraria.wiki.gg/wiki/Data_IDs)，以 CC BY-NC-SA 发布，此处仅作非商业参考使用。

---

## 从源码构建

```powershell
# 需要 .NET Framework 4.0+ 与 MSBuild（VS 或 .NET Framework 自带的 msbuild）
cd TConvert-1.0.0-zh-CN-source
copy "你的 ffmpeg.exe" TConvert\Resources\ffmpeg.exe   # 源码包未附带，34MB
C:\Windows\Microsoft.NET\Framework64\v4.0.30319\MSBuild.exe TConvert.sln /t:Rebuild /p:Configuration=WinRelease "/p:Platform=Any CPU"
```

产物：`TConvert\bin\WinRelease\TConvert.exe`。`ffmpeg.exe` 是内嵌依赖，缺了会编译失败，可从 [ffmpeg 官网](https://ffmpeg.org/) 获取。

---

## 已知限制

- 只有 Windows 版（上游就是 WPF 程序）。
- 不支持输出压缩 XNB（见上）。
- 图格/墙壁/UI 的**精灵表不自动分帧**，整表输出；需要分帧可自行按 16/18px 网格处理。
- 语义英文名的中文括号注释是"说明性"的，个别用词可能不够贴切，欢迎提 Issue 指正。

---

## 致谢

- [TConvert](https://github.com/trigger-death/TConvert) — Robert Jordan（trigger_death），本项目的全部核心功能
- [Terraria Wiki](https://terraria.wiki.gg/) 的中英编辑者 — 译名与 ID 表来源
- Re-Logic — 《泰拉瑞亚》

问题反馈：[Issues](https://github.com/HONGWENYADAN/TConvert-zh-CN/issues)　·　作者：[HONGWENYADAN](https://github.com/HONGWENYADAN)
