<p align="center"><img src="media/lucent.png" width="84" alt="Lucent 图标"></p>
<h1 align="center">Lucent</h1>
<p align="center"><strong>Windows 本地图像工作台</strong><br>从一句描述到一组作品，在同一张画布上生成、局部编辑、扩图和超分。</p>

<p align="center">
  <a href="https://github.com/WuYuMist/Lucent-Releases/releases/latest/download/Lucent-win-x64.zip"><strong>下载 Windows x64 版 ↓</strong></a>　 · 　<a href="https://github.com/WuYuMist/Lucent-Releases/releases/latest">更新说明</a>　 · 　<a href="#功能面板">功能面板</a>　 · 　<a href="GUIDE.md">图解指南</a>　 · 　<a href="#作品画廊">作品画廊</a>
</p>

![Lucent 工作台内的白阶入海。左侧按项目整理作品，右侧查看生成参数和 LoRA](media/workspace.webp)

## 画布上的操作

<table>
<tr>
<td width="51%" align="center" valign="middle"><img src="media/pick.gif" alt="四张图总览切换至向日葵与柠檬单图" width="100%"></td>
<td width="49%" valign="middle"><strong>批量生成，逐张挑选</strong><br><br>一次生成或编辑 1–16 张。点开总览中的一张，再沿胶卷切换。勾选喜欢的几张，就能继续批量处理。<br><br><a href="GUIDE.md#挑选作品" title="批量生成，逐张挑选"><img src="media/details.svg" width="110" alt="详细信息 · 批量生成，逐张挑选"></a></td>
</tr>
<tr>
<td width="51%" align="center" valign="middle"><img src="media/mask.gif" alt="在海面上用椭圆圈选白帆" width="100%"></td>
<td width="49%" valign="middle"><strong>局部编辑，圈出要改的地方</strong><br><br>用椭圆圈住远处的白帆，写下希望它变成的颜色。遇到轮廓复杂的对象，还可以用套索和画笔细调选区。<br><br><a href="GUIDE.md#局部编辑与扩图" title="局部编辑，圈出要改的地方"><img src="media/details.svg" width="110" alt="详细信息 · 局部编辑，圈出要改的地方"></a></td>
</tr>
<tr>
<td width="51%" align="center" valign="middle"><img src="media/extend.gif" alt="原图保持居中，左右两侧的青色区域随边距增加而展开" width="100%"></td>
<td width="49%" valign="middle"><strong>扩图，把横幅再拉宽</strong><br><br>拖动画布边缘，或直接填入左右边距。青色区域就是待补画的范围，可以先确认构图，再让模型延伸海面和天空。<br><br><a href="GUIDE.md#扩展画幅" title="扩图，把横幅再拉宽"><img src="media/details.svg" width="110" alt="详细信息 · 扩图，把横幅再拉宽"></a></td>
</tr>
</table>

## 功能面板

<table>
<tr>
<td width="50%" align="center" valign="top">
<p><strong>文生图</strong></p>
<img src="media/generate.webp" width="216" alt="Lucent 文生图面板">
<p>描述主体与光线，选画幅、张数和种子。</p>
<a href="GUIDE.md#生成第一张图" title="文生图"><img src="media/details.svg" width="110" alt="详细信息 · 文生图"></a>
</td>
<td width="50%" align="center" valign="top">
<p><strong>超分与导出</strong></p>
<img src="media/scale.webp" width="224" alt="Lucent 超分与导出面板">
<p>单张或整批放大，确认输出尺寸和格式。</p>
<a href="GUIDE.md#超分与导出" title="超分与导出"><img src="media/details.svg" width="110" alt="详细信息 · 超分与导出"></a>
</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">
<p><strong>模型库</strong></p>
<img src="media/models.webp" width="224" alt="Lucent 模型库面板">
<p>选择权重版本，自动准备编码器和 VAE。</p>
<a href="GUIDE.md#模型与-lora" title="模型库"><img src="media/details.svg" width="110" alt="详细信息 · 模型库"></a>
</td>
<td width="50%" align="center" valign="top">
<p><strong>LoRA 管理</strong></p>
<img src="media/lora.webp" width="254" alt="Lucent LoRA 管理面板">
<p>按模型和模式分别设置强度与触发词。</p>
<a href="GUIDE.md#调整-lora" title="LoRA 管理"><img src="media/details.svg" width="110" alt="详细信息 · LoRA 管理"></a>
</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">
<p><strong>工作区与个性化</strong></p>
<img src="media/personalize.gif" width="224" alt="Lucent 工作区与个性化面板">
<p>切换主题色，调节玻璃效果与面板尺寸。</p>
<a href="GUIDE.md#工作区与个性化" title="工作区与个性化"><img src="media/details.svg" width="110" alt="详细信息 · 工作区与个性化"></a>
</td>
<td width="50%" align="center" valign="top">
<p><strong>连接 AI 助手</strong></p>
<img src="media/agent.webp" width="200" alt="Lucent 连接 AI 助手面板">
<p>通过 MCP 查询模型、提交任务、跟踪结果。</p>
<a href="GUIDE.md#连接-ai-助手" title="连接 AI 助手"><img src="media/details.svg" width="110" alt="详细信息 · 连接 AI 助手"></a>
</td>
</tr>
</table>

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
