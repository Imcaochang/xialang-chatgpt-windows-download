# ChatGPT Windows 下载｜Microsoft Store（微软商店）打不开的安装方法

Microsoft Store（微软应用商店）打不开、下载失败，或者不知道怎么使用命令行？直接
下载下面的侠狼 GPT 安装助手，解压后双击运行即可。

## 直接下载

<!-- DOWNLOAD_LINKS_START -->

### 百度网盘（国内网络推荐）

**[点击打开百度网盘下载](https://pan.baidu.com/s/1oRe41lHFK9cNMelCuf-jiA?pwd=612d)**

提取码：`612d`

### GitHub 备用下载

**[点击下载 Windows x64 ZIP](https://github.com/Imcaochang/chatgpt-windows-download-guide/releases/download/v0.2.0-preview.9/XialangGPT-ChatGPT-Windows-Installer-v0.2.0-preview.9-win-x64.zip)**

<!-- DOWNLOAD_LINKS_END -->

GitHub 下载较慢时，直接使用百度网盘即可。

## 安装方法

1. 下载 ZIP 压缩包。
2. 右键 ZIP，选择“全部解压”。
3. 打开解压后的文件夹，双击里面的安装助手 EXE。
4. 点击“开始安装”，再按微软窗口的提示完成安装。

不需要提前安装 .NET、WinGet、PowerShell 7 或其他工具。

如果电脑已经安装 ChatGPT，助手会自动识别并显示“打开 ChatGPT”，不会重复安装。

![侠狼 GPT · ChatGPT Windows 安装助手](assets/main-window.png)

## Windows 弹出安全提示怎么办

当前预览版还没有发布者代码签名，因此第一次打开时，Windows 可能显示“Windows 已保护
你的电脑”或“未知发布者”。

如果文件是从本页的百度网盘或 GitHub 下载，并且文件名以
`XialangGPT-ChatGPT-Windows-Installer` 开头，可以点击“更多信息”查看应用名称，再自行
选择“仍要运行”。不要关闭 Windows Defender。

## 支持哪些电脑

- 推荐：Windows 11，Intel 或 AMD 64 位电脑。
- 可以使用：Windows 10 64 位，Build 19041 或更高。
- 暂不支持：Windows ARM64、32 位 Windows。
- 不支持：Windows Server；请改用 [ChatGPT 网页版](https://chatgpt.com/)。

不知道自己的电脑类型时，可以先运行助手，它会自动检查。

## 常见问题

### 为什么安装时还会打开一个微软窗口？

这是正常的。侠狼助手负责检查电脑并打开微软安装程序，ChatGPT 的实际下载和安装由微软
窗口完成。

### 下载后看到好几个文件，应该打开哪个？

先解压整个 ZIP，再双击文件名以
`XialangGPT-ChatGPT-Windows-Installer` 开头、以 `.exe` 结尾的文件。

### 安装完成后没有自动打开怎么办？

在 Windows“开始”菜单搜索 `ChatGPT` 并打开；也可以重新打开助手，点击“重新检测”。

### 会要求输入 ChatGPT 密码或验证码吗？

不会。登录只会在 ChatGPT 应用或 `chatgpt.com` 中进行。不要把密码、验证码、Cookie
或 API Key 发给任何人。

<details>
<summary><strong>其他安装方式：OpenAI 官方下载和 WinGet 命令</strong></summary>

如果你熟悉 Windows，也可以不用侠狼助手：

- [OpenAI 官方 ChatGPT 下载页](https://chatgpt.com/download/)
- [微软 Web Installer](https://get.microsoft.com/installer/download/9PLM9XGG6VKS?cid=website_cta_psi)
- [Microsoft Store 商品页](https://apps.microsoft.com/detail/9PLM9XGG6VKS?hl=zh-CN&gl=CN)

电脑已有 WinGet 时，可以运行：

```powershell
winget install --id 9PLM9XGG6VKS --source msstore --accept-package-agreements --accept-source-agreements
```

当前主 Windows 商品 ID 是 `9PLM9XGG6VKS`。OpenAI 帮助页中仍可看到的
`9NT1R1C2HH7J` 对应 ChatGPT Classic，不要混用。

</details>

<details>
<summary><strong>版本与文件校验信息（普通用户可以忽略）</strong></summary>

| 项目 | 内容 |
|---|---|
| 版本 | `v0.2.0-preview.9` |
| 文件 | `XialangGPT-ChatGPT-Windows-Installer-v0.2.0-preview.9-win-x64.zip` |
| 文件大小 | 46,193,915 字节（约 44.1 MB） |
| ZIP SHA-256 | `80054adbecf687b07a9d6293ad22779eaab43be3db622d27918409c2d3dd3a8b` |
| EXE SHA-256 | `b089088b4cfe55b0d634a7e3bc83515925ff448581871026f9cee9f0d5173bf2` |

[查看 GitHub Release](https://github.com/Imcaochang/chatgpt-windows-download-guide/releases/tag/v0.2.0-preview.9)

</details>

## 说明与反馈

安装助手由侠狼 GPT 制作；ChatGPT 由 OpenAI 提供，应用本体通过微软分发服务安装。助手
不会把 ChatGPT 重新打包进 EXE，也不会收集 ChatGPT 密码、验证码或聊天记录。

- [完整使用说明](docs/install-guide.md)
- [反馈安装问题](https://github.com/Imcaochang/chatgpt-windows-download-guide/issues/new/choose)
- [侠狼 GPT](https://plusdingyue.com)
