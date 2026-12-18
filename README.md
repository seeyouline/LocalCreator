<h1 align="center">LocalCreator · 本地创作</h1>

<p align="center">写下想画的场景，或导入一张参考图，在自己的 Windows 电脑上生成插画。</p>

<p align="center">
  <a href="https://github.com/seeyouline/LocalCreator/releases/download/v0.1.0-beta.1/LocalCreator-v0.1.0-beta.1-win-x64.zip"><img height="42" src="https://img.shields.io/badge/Windows_x64-%E4%B8%8B%E8%BD%BD%20LocalCreator%20%C2%B7%205.55%20MB-325343?style=for-the-badge" alt="下载 LocalCreator Windows x64 版，5.55 MB"></a>
</p>

<p align="center">
  <a href="https://github.com/seeyouline/LocalCreator/releases/tag/v0.1.0-beta.1">Beta 1 发布说明</a> ·
  <a href="#第一次出图">第一次出图</a> ·
  <a href="https://github.com/seeyouline/LocalCreator/issues/new">反馈问题</a>
</p>

> [!IMPORTANT]
> **请自行准备 ComfyUI 和指定模型。** 下载包只含客户端和说明。当前内置方案要求 ComfyUI **0.47.0 或 0.47.3**，以及 `waiIllustriousSDXL_v170.safetensors`。其他模型改名后也无法通过校验。

![LocalCreator 新手模式实机截图，左侧填写画面描述，右侧预览生成的窗边瓷杯插画](./localcreator.png)

*RC02 在 RTX 5070 上的实际创作界面。图中为 512 × 512 单张生成结果。*

## 可以做什么

| 想做的事 | 在软件里这样做 |
| --- | --- |
| 从一句话开始 | 在新手模式写下中文描述，预览并修改提示词建议，再选择画幅和张数。 |
| 以原图为基础改画 | 导入本地图片，或在作品上点「以此图继续」，调整原图保留程度。 |
| 对比几个版本 | 点「换种子再生成」试试不同构图，通过「作品对比」挑选，再到「作品与记录」找回图片。 |
| 细调画面 | 进入进阶模式，调整采样步数和提示词引导强度，查看参数解释。 |

## 第一次出图

1. **准备电脑。** 使用 Windows 10 / 11 64 位、WebView2 和 NVIDIA 独立显卡。8GB 游戏本目前仅完成模拟验证，实际可用尺寸取决于剩余显存。
2. **准备本机引擎。** ComfyUI 负责在电脑上生成图片。请自行从 [ComfyUI 官方项目](https://github.com/Comfy-Org/ComfyUI) 获取兼容版本，确认它能单独启动。已有可用环境的用户请先核对版本。
3. **放好模型。** 自行获取有权使用的上述模型，放入 ComfyUI 能识别的 `models/checkpoints` 目录，刷新模型列表，确认能看到该文件。
4. **打开客户端。** [下载 Windows ZIP](https://github.com/seeyouline/LocalCreator/releases/download/v0.1.0-beta.1/LocalCreator-v0.1.0-beta.1-win-x64.zip)，完整解压后运行 `LocalCreator.exe`。本测试版尚未签名。发布页的两个 **Source code** 压缩包只包含公开仓库文件，运行软件无需下载它们。
5. **检查连接。** 保持 ComfyUI 运行，等待「本机引擎已连接」和「图片方案检查通过」。若未识别，在连接设置中点「选择 ComfyUI 安装目录」，或填入引擎实际显示的本机地址和端口，点「验证并记住地址」。
6. **试画一张。** 在「开始创作」选「新手模式」，选择 **512 × 512、1 张**。试试下面的描述，检查提示词后点「开始创作」。图片会出现在右侧预览区，点「另存为」即可保存副本。

> 一只白色陶瓷杯放在窗边的浅色木桌上，清晨的阳光从左侧照进来，杯子居中，背景干净，水彩插画。

## 遇到问题

**模型已放好，为什么还提示校验失败？**  
确认 ComfyUI 加载的是正确目录下的文件。指定版本大小为 6,938,040,682 字节，可展开下方核对文件指纹。

<details>
<summary>查看模型与客户端压缩包的 SHA-256</summary>

- 模型文件 `waiIllustriousSDXL_v170.safetensors`  
  `f116b0c78ff441467b0cdc8f1936e1ed18ea31e9997c7b132b1b8db533f0bd04`
- 客户端 `LocalCreator-v0.1.0-beta.1-win-x64.zip`  
  `5da7aea25513fa4c88b4556c3b540cdcc7fa43f3dd5025db770be09e6bc051ca`

</details>

**显存不足怎么办？**  
先关闭其他占用显卡的应用。确认没有正在运行或排队的任务后，点「释放空闲显存」，再用「省显存」切换到小尺寸单张，手动重新生成。

**需要帮助？**  
[提交问题](https://github.com/seeyouline/LocalCreator/issues/new) 时请附上显卡型号、显存、驱动版本、ComfyUI 版本和错误提示。请遮住截图中的用户名、文件路径和密钥。
