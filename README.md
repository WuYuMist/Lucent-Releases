<p align="center"><img src="media/lucent.png" width="84" alt="Lucent 图标"></p>
<h1 align="center">Lucent</h1>
<p align="center"><strong>Windows 本地图像工作台</strong><br>从一句描述到一组作品，在同一张画布上生成、局部编辑、扩图和超分。</p>

<p align="center">
  <a href="https://github.com/WuYuMist/Lucent-Releases/releases/latest/download/Lucent-win-x64.zip"><strong>下载 Windows x64 版 ↓</strong></a>　 · 　<a href="https://github.com/WuYuMist/Lucent-Releases/releases/latest">更新说明</a>　 · 　<a href="GUIDE.md">图解指南</a>　 · 　<a href="#作品画廊">作品画廊</a>
</p>

![Lucent 工作台内的白阶入海。左侧按项目整理作品，右侧查看生成参数和 LoRA](media/workspace.webp)

## 在一张画布上挑图

<p align="center"><img src="media/film.gif" width="640" alt="红帆穿过海洞，收起胶卷时画布自动放大，展开后恢复缩略图"></p>

从批量总览点开一张图，沿胶卷切换构图。收起胶卷看大图，展开后勾选想继续处理的几张。喜欢某一版的构图，可以**沿用种子**，只换光线、配色或 LoRA。

| 想做什么 | 在 Lucent 里这样操作 |
| --- | --- |
| [比较多个版本](GUIDE.md#挑选作品) | 一次生成或编辑 1–16 张。在「作品信息」复用参数，用「分屏」拖动分隔线比较修改前后。 |
| [只改画面的一部分](GUIDE.md#局部编辑与扩图) | 点「继续编辑」，用矩形、椭圆、套索或画笔圈出范围。需要更多留白时，切到「扩图」拖动画布边缘。 |
| [放大并导出](GUIDE.md#超分与导出) | 将图片或文件夹交给超分模型，选择倍率和格式。处理完成后点「定位文件」。 |
| [整理工作区](GUIDE.md#工作区与个性化) | 多选作品拖入项目，按习惯调整两侧面板、胶卷和工具栏。 |
| [交给 AI 助手](GUIDE.md#连接-ai-助手) | 用 MCP 连接本机 Agent，让它查询可用模型、准备参数、提交任务并跟踪结果。 |

## 从安装到第一张图

1. **解压启动**　[下载 ZIP](https://github.com/WuYuMist/Lucent-Releases/releases/latest/download/Lucent-win-x64.zip)，完整解压到可写的本地目录，双击 `Lucent.exe`。需要 Windows x64、.NET Framework 4.8 和兼容的显卡驱动。
2. **准备环境**　按首次启动提示安装，无需预装 Python。运行环境下载约 2.1 GiB，建议至少预留 7 GiB 空间。**模型、LoRA 和作品另计。**
3. **选一个模型**　打开右上角「程序设置 → 模型库 → 下载模型」，选择版本并点「下载并导入」。程序会准备配套文件。试构图可先选 Krea 2 Turbo，需要编辑或扩图可选 Qwen Image 2.1，超分选 Kandinsky ImageSR。
4. **生成第一张图**　在「创作参数 → 生成」选择模型，写下主体、环境和光线，选好画幅，张数设为 1，点「生成图片」。初次加载模型需要一些时间。

环境和模型就绪后，基础创作可离线进行。已安装的用户可直接在「程序设置」中检查更新，无需登录 GitHub。遇到问题可查看[安装与更新排障](GUIDE.md#安装与更新排障)。

## 作品画廊

以下 14 张作品均由 Lucent 使用 Krea 2 Turbo 生成。各组使用不同的提示词和 LoRA 组合，点击图片可放大查看。

### 夏日插画

![白阶入海 · 石拱门框住蓝色海湾，黄裙旅人站在台阶上](media/arch.webp)

<p align="center">
  <img src="media/lemons.webp" width="49%" alt="夏日采摘 · 柠檬树下的蓝裙旅人">
  <img src="media/summer.webp" width="49%" alt="盛夏向日葵 · 海边花田与积雨云"><br>
  <img src="media/sail.webp" width="49%" alt="洞口红帆 · 从海洞望向红帆船">
  <img src="media/lotus.webp" width="49%" alt="红伞白莲 · 荷塘栈道上的纸伞">
</p>

### 人物、自然与静物

<p align="center">
  <img src="media/traveler.webp" width="49%" alt="海上旅人 · 甲板上的红衣人像">
  <img src="media/amber.webp" width="49%" alt="琥珀光影 · 斜阳下的香水瓶"><br>
  <img src="media/kingfisher.webp" width="49%" alt="晨光翠鸟 · 枝头侧影">
  <img src="media/cosmos.webp" width="49%" alt="晨露波斯菊 · 浅粉花瓣上的水珠"><br>
  <img src="media/poppy.webp" width="49%" alt="逆光花瓣 · 深蓝天空下的橙色花朵">
  <img src="media/lily.webp" width="49%" alt="雾中彼岸花 · 林间红色花丝">
</p>

### 山海之间

<p align="center">
  <img src="media/tide.webp" width="49%" alt="落潮 · 黄昏海岸与崖壁">
  <img src="media/rice.webp" width="49%" alt="夏末稻田 · 田埂尽头的红顶谷仓">
</p>

![湖畔清晨 · 远山、村落和岸边的小船](media/lake.webp)

<p align="center"><a href="https://github.com/WuYuMist/Lucent-Releases/releases/latest/download/Lucent-win-x64.zip"><strong>下载 Lucent</strong></a>　 · 　<a href="GUIDE.md#模型与-lora">导入模型与 LoRA</a>　 · 　<a href="GUIDE.md#安装与更新排障">更新与修复</a></p>
