# TConvert 社区汉化版

[![版本](https://img.shields.io/badge/版本-1.0.0-0E6A9E.svg)](#版本说明)
[![许可证](https://img.shields.io/badge/许可证-GPLv3-blue.svg)](LICENSE)
[![平台](https://img.shields.io/badge/平台-Windows%20%7C%20.NET%204.0-lightgrey.svg)](#从源码构建)

TConvert 的社区简体中文版：把《泰拉瑞亚》的 `Content` 解包成 png、wav，改完再打包回 xnb。提取出的文件名带中文译名，编号原样保留，方便对照和回写。

核心功能来自上游 [TConvert](https://github.com/trigger-death/TConvert) 1.0.2.1（Robert Jordan / trigger_death）。

---

## 使用前

- 需要自备正版《泰拉瑞亚》（Steam / GOG 等正规渠道）。本工具只读你自己机器上已装游戏的 `Content` 目录。
- 本工具不含游戏素材：仓库和发布包里没有贴图、音效、音乐、字体或游戏代码，只有程序本体和译名文本。
- 游戏内容（贴图、音效、音乐、字体、代码）版权归 Re-Logic。提取出的素材仅限本机学习、研究和自用 mod，不要再分发、公开传播或商用。
- 不是 Re-Logic 官方作品，也不是 TConvert 官方续作，与 Re-Logic 和上游作者均无隶属关系；使用后果由使用者承担。
- 译名整理自 Terraria Wiki（CC BY-NC-SA），仅供参考。权利方认为有不妥内容，提 Issue 会处理。

---

## 汉化效果

实际提取结果，文件名 = 原始编号 + 中文译名。

![物品](汉化效果-1-物品.png)

![图格与图标](汉化效果-2-图格与图标.png)

![音效与音乐](汉化效果-3-音效与音乐.png)

游戏 1.4.6.1：图片 15134/15134 带中文，音效 863/863，音乐 104/104（双语）。

---

## 下载

在 [Releases](https://github.com/HONGWENYADAN/TConvert-zh-CN/releases) 里：

| 文件 | 内容 |
| --- | --- |
| `TConvert-1.0.0-zh-CN-portable.zip` | 程序 + 使用说明 + LICENSE + 11 份对照表，解压即用 |
| `TConvert-1.0.0-zh-CN.exe` | 只有主程序，单文件，内嵌 ffmpeg |
| `TConvert-1.0.0-zh-CN-source.zip` | 只有源码，不含 exe，也不含 ffmpeg.exe |
| `TConvert-1.0.0-zh-CN-dev.zip` | 开发包：源码 + ffmpeg + 文档 + 对照表 + 截图 + 交接文档，给要接着改的人或 AI |

release 页最下方 GitHub 自动生成的 `Source code (zip / tar.gz)` 是仓库快照，只有 README、LICENSE、说明和截图，没有程序。

源码包为什么没有 exe：exe 是编译产物，单独发布；`ffmpeg.exe` 有 34 MB，属第三方二进制，源码包不附带，自己从 [ffmpeg 官网](https://ffmpeg.org/) 取一份放进 `TConvert\Resources\` 就能编译。

系统要求：Windows + .NET Framework 4.0 及以上。首次运行被 SmartScreen 拦时，点「更多信息 → 仍要运行」。

---

## 使用

### 定位游戏目录

首次启动会自动读取 Steam 版《泰拉瑞亚》的路径。没读到就点「定位游戏目录」，选到：

```
...\steamapps\common\Terraria\Content
```

### 提取

在**提取**页选好输入（`Content` 或其子目录）和输出目录，勾选图像 / 音效 / 字体 / 音乐，点「提取」。

输出镜像原目录：

```
D:\Terraria解包\
├─ Images\    Item_757 泰拉刃.png、Tiles_3 植物.png、Armor\Armor_45 海盗衣.png
├─ Sounds\    Item_14 爆炸.wav、Custom\dd2_betsy_death_1 双足翼龙·死亡1.wav
├─ Fonts\     战斗数字等位图字体的图集页
└─ 01 森林、白天 - Overworld Day.wav …（音乐 104 首）
```

提取页底部的「输出中文名」默认开启；取消后文件名与英文原版一致（`Item_757.png`），设置会记住。

### 转换

在**转换**页选好输入（改过的资源）和目标 `Content` 目录（先备份），点「转换」。文件名里的中文会自动去掉，`Item_757 泰拉刃.png` 会写成 `Item_757.xnb`。

本版不支持输出 LZX 压缩格式的 XNB（原因见[许可与合规](#许可与合规)）。输出的是未压缩 XNB，XNA / MonoGame / FNA 都能读，体积略大。

### 音乐

勾选「音乐」后导出 104 首 wav，文件名是 `编号 中文曲名 - English Name`。编号对应游戏里的 `Music_N`，已用音频指纹逐首核对。

### 命令行

```powershell
# 提取整个 Content
TConvert-1.0.0-zh-CN.exe -e -i "C:\Program Files (x86)\Steam\steamapps\common\Terraria\Content" -o "D:\out"

# 只提取图像与音效
TConvert-1.0.0-zh-CN.exe -e -i "...\Content" -o "D:\out" -images -sounds

# 转换回去
TConvert-1.0.0-zh-CN.exe -c -i "D:\out" -o "...\Terraria\Content"
```

完整参数用 `--help` 查看。

### 游戏更新后

命名只认编号，新版本的资源会保留英文原名，不会套错译名；也可能出现其他问题。想补译名，在源码 `TConvert\Resources\*Names.txt` 里加一行 `编号<TAB>中文名`，或者把同名 txt 放在 exe 旁边覆盖内嵌表（不用重新编译，空文件表示禁用该表）。

---

## 命名规则

| 情况 | 做法 | 示例 |
| --- | --- | --- |
| 只有编号 | 查中文维基「数据 ID」页，缺条目取英文维基 | `Item_757 泰拉刃`、`Tiles_3 植物` |
| 维基只给来源 | 用来源作名字（血污、链条、音效） | `Gore_1 恶魔眼、游荡眼球怪`、`Item_14 爆炸` |
| 英文本身表意 | 英文在前，中文加括号 | `Mount_UFO (坐骑·UFO)`、`Achievements (成就界面)` |
| 只有编号又无名 | 补中文类别，不编造译名 | `Background_12 背景图`、`Player_Hair_5 发型` |

同一实体在不同表里统一用「物品 ID」表的官方译名。字体字形（每个文件是一个字符）不加中文。

软件里「帮助 → 汉化说明」有同样的说明。

---

## 开发 / 二次修改

要接着改这个工具（人或 AI）：下载 `TConvert-1.0.0-zh-CN-dev.zip`，先读里面的 **`读我先看.md`**（现状、三条铁律、目录导航、30 分钟上手），再读 `交接说明.md`（编译/验证/发版流程）和 `工程概况.md`（决策记录）。仓库里的 [开发版/读我先看.md](开发版/读我先看.md) 是同一份。

---

## 版本说明

1.0.0 是首个公开版本，基于上游 1.0.2.1：

- 全中文界面，30 张内嵌译名表，可用外部 txt 覆盖
- 提取页的「输出中文名」开关，默认开启
- 「帮助 → 汉化说明」页；关于页写明性质、上游、授权与免责
- 移除「压缩图像」功能：原实现依赖微软 `xcompress32.dll`，授权不允许再分发，XNB 一律未压缩输出

---

## 许可与合规

- 以 GNU GPL v3 发布，见 [LICENSE](LICENSE)；上游 TConvert 同为 GPLv3，作者 Robert Jordan（trigger_death）。
- 依 GPLv3 §5(a)，修改说明在源码包 `对上游的修改.md`；完整源码随 Release 提供。
- 已移除微软 `xcompress32.dll`，不再支持压缩输出；提取不受影响，走自带的纯托管 LZX 解码器。
- 本仓库不含游戏素材；《泰拉瑞亚》及相关素材版权归 Re-Logic。
- 译名整理自 [中文维基](https://terraria.wiki.gg/zh/wiki/数据_ID) 和 [英文维基](https://terraria.wiki.gg/wiki/Data_IDs)，CC BY-NC-SA，仅供非商业参考。

---

## 从源码构建

```powershell
cd TConvert-1.0.0-zh-CN-source
copy "你的 ffmpeg.exe" TConvert\Resources\ffmpeg.exe   # 源码包未附带
C:\Windows\Microsoft.NET\Framework64\v4.0.30319\MSBuild.exe TConvert.sln /t:Rebuild /p:Configuration=WinRelease "/p:Platform=Any CPU"
```

产物在 `TConvert\bin\WinRelease\TConvert.exe`。`ffmpeg.exe` 是内嵌依赖，缺了会编译失败。

---

## 已知限制

- 只有 Windows 版（上游是 WPF 程序）。
- 不支持输出压缩 XNB。
- 精灵表不自动分帧，整表输出；需要分帧可自行按 16/18px 网格处理。
- 表意英文名的括号注释是说明性的，个别用词可能不贴切，欢迎提 Issue。

---

## 致谢

- [TConvert](https://github.com/trigger-death/TConvert) — Robert Jordan（trigger_death）
- [Terraria Wiki](https://terraria.wiki.gg/) 的中英编辑者 — 译名与 ID 表
- Re-Logic — 《泰拉瑞亚》

问题反馈：[Issues](https://github.com/HONGWENYADAN/TConvert-zh-CN/issues)　作者：[HONGWENYADAN](https://github.com/HONGWENYADAN)
