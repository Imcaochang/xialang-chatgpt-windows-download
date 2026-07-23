# 侠狼 GPT｜ChatGPT Windows 下载与安装助手

这是一个面向普通 Windows 用户的中文下载与安装说明页，主要帮助：

- Microsoft Store 无法打开或无法下载 ChatGPT；
- 不熟悉 PowerShell、`winget` 或命令行；
- 想用图形界面安装官方 ChatGPT Windows 应用；
- 已安装 ChatGPT，但不知道如何检测或打开。

安装说明和图形助手由侠狼 GPT 制作；ChatGPT 由 OpenAI 提供，Windows 安装通过微软
官方分发服务完成。助手不会重新打包 ChatGPT，也不会要求账号密码或验证码。

![侠狼 GPT · ChatGPT Windows 安装助手](assets/main-window.png)

## OpenAI 官方怎么提供 Windows 下载

OpenAI 官方下载页直接提供 **Windows** 下载按钮。点击后会获取微软官方 Web Installer，
普通用户不需要先手动打开 Microsoft Store，也不需要输入命令；底层仍使用微软分发服务：

- [OpenAI 官方 ChatGPT 下载页](https://chatgpt.com/download/)
- [OpenAI 的 ChatGPT Windows 使用说明](https://help.openai.com/en/articles/9982051-using-the-chatgpt-windows-app)

需要说明的是，OpenAI 官方仍将 Windows 应用描述为通过 Microsoft Store 分发。官方帮助
中心另外给出了面向 ChatGPT Enterprise IT 部门的 `winget` 安装方式，其中仍明确使用
`--source=msstore`。官方没有把这两种方式描述为绕过 Microsoft Store，也没有在上述页面
提供独立离线 EXE。

本助手采用官方 Windows 下载按钮所指向的微软 Web Installer，把环境检查、下载入口和
签名验证做成中文图形界面，适合不熟悉命令行的用户。

## 最新版本

| 项目 | 内容 |
|---|---|
| 当前版本 | `v0.2.0-preview.9` |
| 支持文件 | Windows x64 ZIP |
| 文件大小 | 约 44.1 MB |
| ZIP SHA-256 | `80054adbecf687b07a9d6293ad22779eaab43be3db622d27918409c2d3dd3a8b` |
| EXE SHA-256 | `b089088b4cfe55b0d634a7e3bc83515925ff448581871026f9cee9f0d5173bf2` |
| 代码签名 | 侠狼安装助手 EXE 当前未进行发布者代码签名 |
| 测试状态 | 已通过自动化测试和外部 Windows 电脑安装测试 |

当前先提供通过测试的 x64 版本。ARM64 版本完成独立实机验证后再发布。

## 下载地址

<!-- DOWNLOAD_LINKS_START -->

请只使用下面列出的下载入口，不要从聊天群、陌生网盘或第三方网站下载同名程序。

- GitHub Release：[下载 `v0.2.0-preview.9` Windows x64 ZIP](https://github.com/Imcaochang/xialang-chatgpt-windows-download/releases/download/v0.2.0-preview.9/XialangGPT-ChatGPT-Windows-Installer-v0.2.0-preview.9-win-x64.zip)
- 版本说明：[查看 GitHub Release 页面](https://github.com/Imcaochang/xialang-chatgpt-windows-download/releases/tag/v0.2.0-preview.9)
- 百度网盘：等待提供链接
- 提取码：等待提供

<!-- DOWNLOAD_LINKS_END -->

两个渠道会提供完全相同的侠狼安装助手 ZIP，并不是 ChatGPT 官方离线安装包。GitHub
Release 作为版本与校验信息的基准来源，百度网盘只作为国内网络备用镜像。

下载文件名：

```text
XialangGPT-ChatGPT-Windows-Installer-v0.2.0-preview.9-win-x64.zip
```

## 三步安装

1. 下载 ZIP，并完整解压到普通文件夹。
2. 双击其中的 EXE，查看“安装环境”结论。
3. 点击“开始安装”，再按微软官方窗口提示完成 ChatGPT 安装。

如果电脑已经安装 ChatGPT，助手会显示当前版本和“打开 ChatGPT”，不会重复安装。

第一次使用、SmartScreen 提示、SHA-256 校验和常见错误请看：

**[完整安装说明](docs/install-guide.md)**

## 系统要求

| Windows 环境 | 处理方式 |
|---|---|
| Windows 11 x64 | 推荐 |
| Windows 10 x64，Build 19041 或更高 | 助手当前支持范围，建议使用较新系统补丁 |
| Windows 11 ARM64 | 暂未公开安装包 |
| Windows Server Desktop Experience | 本助手不支持；建议使用 OpenAI 官方 ChatGPT 网页版 |
| Windows Server Core | 不支持 |
| 32 位 Windows | 不支持 |

用户不需要提前安装 .NET、`winget` 或 Codex CLI。安装 `winget` 也不能让官方 ChatGPT
桌面应用支持 Windows Server。

## SmartScreen 提示

当前预览版尚未完成公开代码签名，Windows 可能显示“未知发布者”或“Windows 已保护
你的电脑”。

请先确认：

1. 文件来自本页列出的 GitHub Release 或百度网盘；
2. ZIP 或 EXE 的 SHA-256 与上表完全一致；
3. Windows Defender 扫描没有发现明确威胁。

确认以上信息后，可以点击“更多信息”查看应用名称，再自行决定是否继续运行。

不要关闭 Windows Defender，也不要运行哈希不一致或来源不明的文件。SHA-256 只能
确认文件是否与这里公布的版本一致，不能单独证明软件绝对安全。

## 它会做什么

安装助手只负责：

1. 检查 Windows 版本和处理器架构；
2. 检查 ChatGPT 是否已经安装；
3. 从固定的微软官方入口获取 Web Installer；
4. 验证微软数字签名；
5. 打开微软官方安装窗口；
6. 安装完成后重新检测并打开 ChatGPT。

ChatGPT 应用本体的真实下载、进度和安装由微软窗口负责。

## 隐私与安全

- 不收集 ChatGPT 密码、验证码、Cookie、API Key 或聊天记录；
- 登录只发生在官方 ChatGPT 应用或 `chatgpt.com`；
- 不把 ChatGPT 安装包内置进侠狼助手；
- 不绕过微软分发服务、企业策略或系统限制；
- 不安装 Codex CLI；
- 推广和帮助链接不能改变安装源或远程执行命令。

## 常见问题

### 为什么会打开另一个微软窗口？

侠狼助手负责下载和验证微软官方引导程序；真正安装 ChatGPT 的是微软窗口，所以安装
进度也应以微软窗口为准。

### 为什么百度网盘或文件传输平台会提示风险？

未签名、下载量较少、具有安装功能的新 EXE 容易触发自动风控。使用 ZIP 可以减少部分
传输拦截，但不能替代代码签名、SHA-256 和安全软件扫描。

### ChatGPT 已经安装了怎么办？

重新打开助手并点击“重新检测”。检测成功后会出现“打开 ChatGPT”按钮。如果仍无法
自动打开，可以从 Windows“开始”菜单搜索 ChatGPT。

### Windows Server 没有 winget，安装后可以用吗？

不可以把 `winget` 当作兼容性开关。OpenAI 当前公布的 Windows 应用要求没有把 Windows
Server 列为支持环境，本助手也不支持 Windows Server。Desktop Experience 可以使用
`https://chatgpt.com/` 官方网页版；Server Core 不支持此图形助手。

### 这是开源仓库吗？

不是。本仓库只提供下载说明、版本记录、校验信息和问题反馈入口，不包含安装助手
源代码。

## 反馈问题

反馈时请提供：

- Windows 版本和 Build；
- x64 或 ARM64；
- 安装助手版本；
- 错误编号；
- 不包含账号信息的截图；
- 文件 SHA-256。

不要发送密码、验证码、Cookie、API Key、聊天记录或其他登录凭据。

- 侠狼 GPT：<https://plusdingyue.com>
- OpenAI 官方下载页：<https://chatgpt.com/download/>
- OpenAI 的 ChatGPT Windows 使用说明：
  <https://help.openai.com/en/articles/9982051-using-the-chatgpt-windows-app>

## 仓库用途

这个公开仓库只承担三件事：

1. 让遇到 Microsoft Store 下载问题的用户通过搜索找到解决说明；
2. 通过 GitHub Releases 提供版本清晰、可校验的 ZIP；
3. 提供百度网盘备用镜像和问题反馈入口。

安装助手的开发源码继续保存在私有开发仓库中。
