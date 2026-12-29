# Lucent

Windows 上的本地图像创作工作台。生成、编辑、扩图与超分，共用一个画布。

**[下载 Windows x64 精简版](https://github.com/WuYuMist/Lucent-Releases/releases/latest/download/Lucent-win-x64.zip)**　·　[已有旧版，只下载更新器](https://github.com/WuYuMist/Lucent-Releases/releases/latest/download/Lucent.Update.exe)　·　[版本记录](https://github.com/WuYuMist/Lucent-Releases/releases/latest)

## 第一次使用

1. 将 ZIP 完整解压到本地可写目录，双击 `Lucent.exe`。
2. 确认安装运行环境。无需 GitHub 账户或系统 Python。首次配置需要网络连接，建议预留至少 7 GiB 磁盘空间。
3. 在「程序设置 → 模型库」导入所需模型。模型和 LoRA 单独获取，使用前请查看对应许可。

需要 Windows x64 和 .NET Framework 4.8。使用 GPU 推理时请另外安装兼容的显卡驱动。

## 已有 Lucent

打开「程序设置 → 检查更新」。如果旧版没有这个入口或仍然提示登录，将上面的 `Lucent.Update.exe` 下载到 `Lucent.exe` 所在目录，替换旧更新器后运行。保存工作，退出主程序和同目录 Agent，再确认更新。

程序按需下载发生变化的文件或组件。个人设置、作品、模型和 LoRA 不在更新清单内。安装意外中断时，请在原目录重新运行更新器。更新器的「修复」可以重新检查组件。

## 下载与校验

- 只需选择页首对应的一个下载链接。以 `app-`、`rt-` 开头的分包和清单由程序读取。GitHub 自动生成的仓库归档不含应用。
- 更新器内置[发布公钥](release-key.xml)，验证清单的 RSA-3072 / SHA-256 签名及文件摘要。签名覆盖原始压缩清单 `lucent.json.gz`。其 `bundle` 项记录完整 ZIP 的 SHA-256，`files` 项记录独立更新器的 SHA-256。
- 首次安装会从此发行库、PyPI、PyTorch 和 ComfyUI 上游下载固定版本组件。第三方软件和字体的许可随应用及对应组件提供。请参阅应用目录的「来源与许可」。
- 更新器无需密码、令牌或浏览器登录。遇到索取凭据的同名下载，请停止并核对来源。
