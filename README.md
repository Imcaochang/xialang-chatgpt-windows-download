# ChatGPT Windows 下载与安装｜Microsoft Store 打不开解决方法

Microsoft Store 打不开、下载失败，或者不熟悉命令行？这里集中提供 **OpenAI 官方
Windows 下载入口、Microsoft WinGet 安装命令和侠狼 GPT 图形安装助手**。选择下面任意
一种方式即可。

> 制作与来源：图形安装助手由侠狼 GPT 制作；ChatGPT 由 OpenAI 提供，应用本体通过微软
> 分发服务安装。

## 选择安装方式

### 方式一：侠狼 GPT 图形安装助手（推荐新手）

不需要输入命令。助手会检查 Windows 环境、识别电脑是否已经安装 ChatGPT，并调用当前
OpenAI 下载页所指向的微软 Web Installer。

<!-- DOWNLOAD_LINKS_START -->

**[下载 v0.2.0-preview.9｜Windows x64 ZIP](https://github.com/Imcaochang/chatgpt-windows-download-guide/releases/download/v0.2.0-preview.9/XialangGPT-ChatGPT-Windows-Installer-v0.2.0-preview.9-win-x64.zip)**

[查看版本说明和 SHA-256](https://github.com/Imcaochang/chatgpt-windows-download-guide/releases/tag/v0.2.0-preview.9)

GitHub 下载较慢时，可使用 **[百度网盘备用下载](https://pan.baidu.com/s/1oRe41lHFK9cNMelCuf-jiA?pwd=612d)**，
提取码：`612d`。

从百度网盘下载后，请确认文件名和下方 SHA-256 与 GitHub Release 公布的信息一致。

<!-- DOWNLOAD_LINKS_END -->

1. 下载 ZIP，并完整解压。
2. 双击其中的 EXE。
3. 点击“开始安装”，再按微软窗口提示完成安装。

如果已经安装 ChatGPT，助手会显示当前版本和“打开 ChatGPT”，不会重复安装。

![侠狼 GPT · ChatGPT Windows 安装助手](assets/main-window.png)

### 方式二：OpenAI 官方 Windows 下载

- **[打开 OpenAI 官方下载页](https://chatgpt.com/download/)**，点击 **Windows**。
- **[直接打开微软 Web Installer](https://get.microsoft.com/installer/download/9PLM9XGG6VKS?cid=website_cta_psi)**。
- [查看 Microsoft Store 中的 ChatGPT](https://apps.microsoft.com/detail/9PLM9XGG6VKS?hl=zh-CN&gl=CN)。

OpenAI 当前下载页的主 Windows 按钮指向微软商品 `9PLM9XGG6VKS`。下载到的是微软联网
安装引导程序，不是完整离线安装包。

### 方式三：使用 WinGet 安装当前 ChatGPT

电脑已有 `winget` 时，在 PowerShell 或 Windows 终端复制运行：

```powershell
winget install --id 9PLM9XGG6VKS --source msstore --accept-package-agreements --accept-source-agreements
```

这条命令按 Microsoft WinGet 的商店商品 ID 语法安装当前 ChatGPT，来源仍是
`msstore`。可先运行 `winget --version` 检查电脑是否已有 WinGet。

> OpenAI Windows 帮助页目前仍列出 `9NT1R1C2HH7J`；OpenAI 当前下载页已将该商品标为
> **ChatGPT Classic**。本页首页使用当前主 Windows 商品 `9PLM9XGG6VKS`，避免把两者
> 混在一起。

## 应该选择哪一种

| 你的情况 | 建议 |
|---|---|
| 不会命令行，希望自动检查环境 | 使用侠狼 GPT 图形助手 |
| 只想使用 OpenAI 当前官方下载按钮 | 使用方式二 |
| 已有 WinGet，习惯终端 | 使用方式三 |
| Windows Server | 使用 [ChatGPT 网页版](https://chatgpt.com/) |

三种 Windows 安装方式最终都使用微软分发服务，不会绕过企业策略、地区限制或系统要求。

## 系统要求

| 环境 | 说明 |
|---|---|
| Windows 11 x64 | 图形助手推荐环境 |
| Windows 10 x64，Build 19041 或更高 | 图形助手当前支持范围 |
| Windows ARM64 | OpenAI 应用支持；侠狼助手 ARM64 包暂未发布 |
| Windows Server | 侠狼助手不支持，建议使用网页版 |
| 32 位 Windows | 侠狼助手不支持 |

OpenAI 帮助页当前公布的应用要求是 Windows 10 x64/ARM64、Build 17763 或更高；侠狼
助手目前采用更保守的 x64 Build 19041 检查线。

## SmartScreen 提示

当前侠狼助手预览版尚未进行发布者代码签名，Windows 可能显示“未知发布者”或
“Windows 已保护你的电脑”。

运行前请确认：

1. 文件来自本仓库的 GitHub Release；
2. SHA-256 与下面公布的值完全一致；
3. Windows Defender 扫描没有发现明确威胁。

不要为了安装而关闭 Windows Defender。SHA-256 只能确认文件与本页发布版本一致，不能
单独证明软件绝对安全。

## 当前版本与校验

| 项目 | 内容 |
|---|---|
| 版本 | `v0.2.0-preview.9` |
| 文件 | `XialangGPT-ChatGPT-Windows-Installer-v0.2.0-preview.9-win-x64.zip` |
| 大小 | 46,193,915 字节（约 44.1 MB） |
| ZIP SHA-256 | `80054adbecf687b07a9d6293ad22779eaab43be3db622d27918409c2d3dd3a8b` |
| EXE SHA-256 | `b089088b4cfe55b0d634a7e3bc83515925ff448581871026f9cee9f0d5173bf2` |
| 测试状态 | 已通过自动化测试和外部 Windows x64 电脑安装测试 |

## 常见问题

### 为什么还会打开微软窗口？

助手负责环境检测、获取微软 Web Installer 并验证微软数字签名；ChatGPT 本体的下载和
安装进度由微软窗口负责。

### 电脑已经安装 ChatGPT，为什么打不开？

在助手中点击“重新检测”。仍无法自动打开时，从 Windows“开始”菜单搜索 `ChatGPT`。

### 没有 winget 怎么办？

直接使用方式一或方式二，不需要先安装 WinGet。WinGet 也不是 Windows Server 的兼容性
开关。

### 这是 ChatGPT 官方离线安装包吗？

不是。侠狼助手不包含或重新打包 ChatGPT；OpenAI 当前提供的 Windows 按钮也是联网的
微软 Web Installer。

## 安全与反馈

- 助手不收集 ChatGPT 密码、验证码、Cookie、API Key 或聊天记录。
- 登录只发生在 ChatGPT 应用或 `chatgpt.com`。
- [完整安装说明](docs/install-guide.md)
- [反馈安装问题](https://github.com/Imcaochang/chatgpt-windows-download-guide/issues/new/choose)
- [OpenAI 的 ChatGPT Windows 使用说明](https://help.openai.com/en/articles/9982051-using-the-chatgpt-windows-app)
- [Microsoft WinGet install 文档](https://learn.microsoft.com/windows/package-manager/winget/install)
- [侠狼 GPT](https://plusdingyue.com)
