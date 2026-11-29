# TConvert 社区汉化版

[![版本](https://img.shields.io/badge/版本-1.0.0-0E6A9E.svg)](#版本说明) [![许可证](https://img.shields.io/badge/许可证-GPLv3-blue.svg)](LICENSE) [![平台](https://img.shields.io/badge/平台-Windows%20%7C%20.NET%204.0-lightgrey.svg)](#从源码构建) [![下载](https://img.shields.io/badge/下载-Releases-2ea44f.svg)](https://github.com/HONGWENYADAN/TConvert-zh-CN/releases)

把《泰拉瑞亚》的 `Content` 解包成 png、wav，改完再打包回 xnb；提取出的文件名带中文译名，编号原样保留，方便对照和回写。

核心功能来自上游 [TConvert](https://github.com/trigger-death/TConvert) 1.0.2.1（Robert Jordan / trigger_death）。

> **详细教程** → [教程.md](教程.md)　（提取 / 转换 / 备份 / 脚本 四个页签逐项说明；软件里的「帮助 → 使用教程」打开的就是这一页）

[汉化效果](#汉化效果) · [下载](#下载) · [使用](#使用) · [命名规则](#命名规则) · [二次开发](#开发--二次修改) · [许可](#许可与合规)

---

> [!IMPORTANT]
> 本项目**不包含任何游戏内资源**，使用前请自行安装**正版《泰拉瑞亚》**（Steam / GOG），程序只读取你本机的 `Content` 目录。
>
> 《泰拉瑞亚》的全部内容（贴图、音效、音乐、字体、代码）版权归 **Re-Logic**。提取出的素材仅限本机学习、研究和自用 mod，**请勿再分发、公开传播或商用**。
>
> 本项目不是 Re-Logic 官方作品，也不是 TConvert 官方续作，与 Re-Logic 和上游作者均无隶属关系；使用后果由使用者承担。译名整理自 Terraria Wiki（CC BY-NC-SA），如权利方认为有不妥内容，提 Issue 会及时处理。

---

## 汉化效果

实际提取结果，文件名 = 原始编号 + 中文译名。

<table>
<tr>
<td width="50%"><img src="%E6%B1%89%E5%8C%96%E6%95%88%E6%9E%9C-1-%E7%89%A9%E5%93%81.png" alt="物品"></td>
<td width="50%"><img src="%E6%B1%89%E5%8C%96%E6%95%88%E6%9E%9C-2-%E5%9B%BE%E6%A0%BC%E4%B8%8E%E5%9B%BE%E6%A0%87.png" alt="图格与图标"></td>
</tr>
<tr>
<td colspan="2" align="center"><img src="%E6%B1%89%E5%8C%96%E6%95%88%E6%9E%9C-3-%E9%9F%B3%E6%95%88%E4%B8%8E%E9%9F%B3%E4%B9%90.png" alt="音效与音乐" width="70%"></td>
</tr>
</table>

游戏 1.4.6.1：图片 **15134 / 15134** 带中文，音效 **863 / 863**，音乐 **104 / 104**（双语）。

---

## 下载

在 [Releases](https://github.com/HONGWENYADAN/TConvert-zh-CN/releases) 里按需选择：

| 文件 | 内容 | 适合 |
| :--- | :--- | :--- |
| `TConvert-1.0.0-zh-CN-portable.zip` | 程序 + 使用说明 + 教程 + LICENSE + 11 份对照表 | 只想用工具（推荐） |
| `TConvert-1.0.0-zh-CN.exe` | 只有主程序，单文件，内嵌 ffmpeg | 只要程序 |
| `TConvert-1.0.0-zh-CN-source.zip` | 只有源码，不含 exe，也不含 ffmpeg.exe | 自己编译 |
| `TConvert-1.0.0-zh-CN-dev.zip` | 源码 + ffmpeg + 文档 + 对照表 + 截图 + 交接文档 | 接着改代码（人或 AI） |

> [!NOTE]
> release 页最下方 GitHub 自动生成的 `Source code (zip / tar.gz)` 是**仓库快照**，只有 README、LICENSE、说明和截图，**没有程序**。
>
> 源码包里没有 exe 是正常的：exe 是编译产物，单独发布；`ffmpeg.exe` 有 34 MB，属第三方二进制，需要自己从 [ffmpeg 官网](https://ffmpeg.org/) 取一份放进 `TConvert\Resources\`。

**系统要求**：Windows + .NET Framework 4.0 及以上。首次运行被 SmartScreen 拦时，点「更多信息 → 仍要运行」。

---

## 使用

完整步骤见 [教程.md](教程.md)，这里只列四个页签各自做什么：

| 页签 | 作用 | 关键点 |
| :--- | :--- | :--- |
| **提取** | xnb → png / wav | 文件名带中文译名，编号保留；底部「输出中文名」可关 |
| **转换** | png / wav → xnb | 文件名带中文也能直接转，会自动去名成 `Item_757.xnb` |
| **备份** | 全量备份 / 只补差异还原 | 改图前先备份，改坏了能回滚 |
| **脚本** | 一次跑多步，精确控制输出 | XML 脚本，元素 `File` / `Out` / `Backup` / `Restore` |

首次启动自动读取 Steam 版路径；没读到就点「定位游戏目录」，选到 `...\steamapps\common\Terraria\Content`。

---

## 命名规则

| 情况 | 做法 | 示例 |
| :--- | :--- | :--- |
| 只有编号 | 查中文维基「数据 ID」页，缺条目取英文维基 | `Item_757 泰拉刃`、`Tiles_3 植物` |
| 维基只给「来源」 | 用来源作名字（血污、链条、音效） | `Gore_1 恶魔眼、游荡眼球怪`、`Item_14 爆炸` |
| 英文本身表意 | 英文在前，中文加括号 | `Mount_UFO (坐骑·UFO)`、`Achievements (成就界面)` |
| 只有编号又没有名字 | 补中文类别，不编造译名 | `Background_12 背景图`、`Player_Hair_5 发型` |

同一实体在不同表里统一使用「物品 ID」表的官方译名；字体字形（每个文件是一个字符）不加中文。软件内「帮助 → 汉化说明」有同样的说明。

---

## 开发 / 二次修改

下载 `TConvert-1.0.0-zh-CN-dev.zip`，按这个顺序读：

1. [读我先看.md](开发版/读我先看.md) —— 现状、三条铁律、目录导航、30 分钟上手
2. `交接说明.md` —— 编译、验证、打包发版、踩过的坑
3. `工程概况.md` —— 覆盖统计、决策记录、剩余工作

---

## 版本说明

**1.0.0** 是首个公开版本，基于上游 1.0.2.1：

- 全中文界面，30 张内嵌译名表，可用外部 txt 覆盖
- 提取页的「输出中文名」开关，默认开启
- 「帮助 → 汉化说明」与「帮助 → 使用教程」两个页面；关于页写明性质、上游、授权与免责
- 移除「压缩图像」功能：原实现依赖微软 `xcompress32.dll`，授权不允许再分发，XNB 一律未压缩输出

---

## 许可与合规

- 以 **GNU GPL v3** 发布，见 [LICENSE](LICENSE)；上游 TConvert 同为 GPLv3，作者 Robert Jordan（trigger_death）。
- 依 GPLv3 §5(a)，修改说明在源码包 `对上游的修改.md`；完整源码随 Release 提供。
- 已移除微软 `xcompress32.dll`，不再支持压缩输出；提取功能不受影响，走自带的纯托管 LZX 解码器。
- 本仓库不含游戏素材；《泰拉瑞亚》及相关素材版权归 **Re-Logic**。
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
- 精灵表不自动分帧，整表输出；需要分帧可自行按 16 / 18px 网格处理。
- 表意英文名的括号注释是说明性的，个别用词可能不贴切，欢迎提 Issue。

---

## 致谢

- [TConvert](https://github.com/trigger-death/TConvert) —— Robert Jordan（trigger_death）
- [Terraria Wiki](https://terraria.wiki.gg/) 的中英编辑者 —— 译名与 ID 表
- Re-Logic —— 《泰拉瑞亚》

问题反馈：[Issues](https://github.com/HONGWENYADAN/TConvert-zh-CN/issues)　·　作者：[HONGWENYADAN](https://github.com/HONGWENYADAN)
