# <img src="media/lucent.png" width="34" align="absmiddle" alt=""> Lucent · Windows 本地图像工作台

[**下载 Windows x64 版**](https://github.com/WuYuMist/Lucent-Releases/releases/latest/download/Lucent-win-x64.zip) · [更新说明](https://github.com/WuYuMist/Lucent-Releases/releases/latest) · [快速上手](#从安装到第一张图) · [使用指南](GUIDE.md) · [作品画廊](#作品画廊)

![Lucent 工作台，左侧按项目整理作品，右侧查看生成参数和 LoRA](media/workspace.webp)

## 画布操作

<p><img src="media/pick.gif" width="33%" alt="批量挑图"><img src="media/mask.gif" width="33%" alt="圈选白帆"><img src="media/extend.gif" width="33%" alt="向左右扩图"></p>

[批量挑图](GUIDE.md#挑选作品)　一次生成或编辑 1–16 张，点开总览中的单张，沿胶卷切换并勾选。<br>
[局部编辑](GUIDE.md#局部编辑与扩图)　圈出要修改的白帆，写下新颜色。复杂轮廓可用套索或画笔细调。<br>
[扩展画幅](GUIDE.md#扩展画幅)　拖动画布边缘或填写边距，青色区域标出需要补画的范围。

## 功能面板

<p><img src="media/generate.webp" width="33%" alt="文生图参数"><img src="media/scale.webp" width="33%" alt="超分设置"><img src="media/personalize.gif" width="33%" alt="个性化设置"></p>

[生成图片](GUIDE.md#生成第一张图)　描述主体和光线，选择画幅、张数和种子。<br>
[超分导出](GUIDE.md#超分与导出)　导入图片或文件夹，选择放大倍率和输出格式。<br>
[个性化](GUIDE.md#工作区与个性化)　调整主题色、玻璃效果、检查器和胶卷尺寸。

<p><img src="media/models.webp" width="33%" alt="下载模型和配套权重"><img src="media/lora.webp" width="33%" alt="按模型与模式配置 LoRA"><img src="media/agent.webp" width="33%" alt="连接 AI 助手"></p>

[模型库](GUIDE.md#模型与-lora)　选择权重版本，自动准备文本编码器和 VAE。<br>
[LoRA](GUIDE.md#调整-lora)　按模型和创作模式分别设置强度与触发词。<br>
[AI 助手](GUIDE.md#连接-ai-助手)　通过 MCP 查询可用模型、提交任务并跟踪进度。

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
