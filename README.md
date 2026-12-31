# <img src="media/lucent.png" width="34" align="absmiddle" alt=""> Lucent · Windows 本地图像工作台

[**下载 Windows x64 版**](https://github.com/WuYuMist/Lucent-Releases/releases/latest/download/Lucent-win-x64.zip) · [更新说明](https://github.com/WuYuMist/Lucent-Releases/releases/latest) · [Agent 接入](#用-agent-控制-lucent) · [快速上手](#从安装到第一张图) · [使用指南](GUIDE.md) · [作品画廊](#作品画廊)

[![Lucent 2.0.0.103 工作台，左侧是作品库，中间预览单张作品，底部胶卷可切换同组图片，右侧展示单张参数](media/workspace.webp)](https://github.com/WuYuMist/Lucent-Releases/raw/refs/heads/main/media/Lucent-4K60.mp4)

[**下载 4K · 60 fps 界面演示（29 秒）**](https://github.com/WuYuMist/Lucent-Releases/raw/refs/heads/main/media/Lucent-4K60.mp4)　·　[本次更新](https://github.com/WuYuMist/Lucent-Releases/releases/tag/v2.0.0.103)

## 浏览与整理作品

<p align="center"><img src="media/library.gif" width="25%" alt="收起作品库工具区，指针经过时缩略图依次放大，标题浮现"> <img src="media/compare.gif" width="72%" alt="在分屏视图拖动分隔线，对照赤狐毛发的超分细节"></p>

点左上角的山峰图标收起搜索和项目，给缩略图留出空间。指针靠近时，封面放大并显示作品名。展开工具区，按住 **Ctrl** 多选或 **Shift** 连选，整组拖到目标项目。打开有原图的作品后，点「分屏」拖动分隔线，对照原图与结果。

## 生成、编辑、扩图与超分

<p><img src="media/pick.gif" width="33%" alt="批量挑图"><img src="media/mask.gif" width="33%" alt="圈选灯塔"><img src="media/extend.gif" width="33%" alt="向左右扩图"></p>

[批量生成](GUIDE.md#挑选作品)　一次生成或编辑 1–16 张，点开总览中的单张，沿胶卷切换并勾选。<br>
[局部编辑](GUIDE.md#局部编辑与扩图)　圈出要修改的灯塔，写下新颜色。复杂轮廓可用套索或画笔细调。<br>
[扩展画幅](GUIDE.md#扩展画幅)　拖动画布边缘或填写边距，青色区域标出需要补画的范围。<br>
[超分导出](GUIDE.md#超分与导出)　导入图片或文件夹，选择放大倍率和输出格式。

## 用 Agent 控制 Lucent

**说清楚想要什么就能开工。** 接入支持 MCP 的 AI 助手后，你不用自己写模型提示词、挑 LoRA 或逐张改参数。Agent 可以读取本机可用的模型和已有作品，把要求拆成任务，交给 Lucent 在本机执行。

### 从一张花卉小样到一组作品

> 喜欢这张橙色花的逆光。换两种花和背景，保持近景、浅景深，画面干净一点。你看过以后，把最自然的留下。

<p><img src="media/poppy.webp" width="33%" alt="起点，深蓝背景的橙色花朵"><img src="media/cosmos.webp" width="33%" alt="同种子变体，浅绿背景的粉色波斯菊"><img src="media/lily.webp" width="33%" alt="更换种子，雾林中的红色彼岸花"></p>

这组作品用的是同一个写实 LoRA，强度保持在 **0.81**。从橙花到波斯菊，Agent 沿用种子 `631262`，改写花型、配色和背景。到了彼岸花，换用种子 `639276`，让细长花丝在雾里舒展开。你只需要决定喜欢哪种感觉。

### 让 Agent 批量执行，也让它看图返修

- **挑模型、配风格**　告诉它要插画还是照片，或直接指定一张喜欢的作品。它可以读取作品参数，在已安装的模型和 LoRA 中挑选组合，调整强度与触发词。
- **批量跑多步任务**　生成多组候选、挑图、局部修改、扩成横幅、超分导出，可以放在同一次委托里。已确定的步骤按顺序执行，前一步的成图直接交给下一步。
- **自主监修**　能看图的 Agent 获准读取成图后，可以检查主体是否清楚、边缘有没有瑕疵、系列风格是否一致。让它只重做不合格的图，并提前约定重试次数和需要你拍板的步骤。

> **试试这样交代**　给我做三款旅行横幅，每款先出两张，右侧留白放标题。你自己看图筛选，每款最多重做一次。先给我看三张小样，我选定后再放大两倍。

### 接入自己的 AI 助手

<p><img src="media/connect.gif" width="33%" alt="从模型库打开 MCP 配置"><img src="media/models.webp" width="33%" alt="检查本机模型和配套权重"><img src="media/lora.webp" width="33%" alt="按模型与用途选择 LoRA"></p>

1. 在「程序设置 → 模型库」打开 **MCP 配置**，复制配置指令，交给可信的 AI 客户端。
2. 使用 Codex 时，配置完成后**新建会话**，确认能看到 Lucent 工具。日常直接描述需求，也可以复制 **AI 指令** 补充创作偏好。
3. 可以先让助手检查连接，列出可用模型和 LoRA。确认后，再交给它具体的创作任务。

[接入与权限说明](GUIDE.md#连接-ai-助手) · [批量执行与监修](GUIDE.md#批量执行与监修) · [模型库](GUIDE.md#模型与-lora) · [LoRA 管理](GUIDE.md#调整-lora)

## 功能面板

<p><img src="media/generate.webp" width="33%" alt="文生图参数"><img src="media/scale.webp" width="33%" alt="超分设置"><img src="media/personalize.gif" width="33%" alt="个性化设置"></p>

[生成图片](GUIDE.md#生成第一张图)　描述主体和光线，选择画幅、张数和种子。<br>
[超分设置](GUIDE.md#超分与导出)　预览放大后的目标尺寸，调整细节重建强度。<br>
[个性化](GUIDE.md#工作区与个性化)　调整主题色、玻璃效果、检查器和胶卷尺寸。

演示使用 2.0.0.103 的独立作品库和示例路径，按原生界面动画逐帧录制。片中展示已有作品和操作过程，实际生成耗时取决于模型与设备。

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
