# ChatGPT Windows 安装助手完整使用说明

本文适合第一次使用电脑安装工具的用户。

## 下载安装包

只使用仓库 README 明确列出的两个入口：

- GitHub Releases：版本和 SHA-256 的基准来源；
- 百度网盘：由项目维护者提供的同文件备用镜像。

当前 x64 文件名：

```text
XialangGPT-ChatGPT-Windows-Installer-v0.2.0-preview.9-win-x64.zip
```

不要从聊天群、陌生网盘、搜索广告或第三方下载站获取同名 EXE。

## 确认电脑是否适合

推荐使用 Windows 11 x64。Windows 10 需要 64 位系统和 Build 19041 或更高版本。

查看系统信息：

1. 按 `Win + R`；
2. 输入 `winver`；
3. 查看 Windows 版本和 OS Build；
4. 在“设置 → 系统 → 系统信息”查看系统类型。

绝大多数 Intel 或 AMD 电脑属于 x64。

用户不需要提前安装：

- .NET；
- `winget`；
- PowerShell 7；
- Codex CLI。

Windows 自带的系统组件由助手自动检查。

## 解压 ZIP

1. 右键下载的 ZIP；
2. 选择“全部解压”；
3. 打开解压后的文件夹；
4. 不要直接在压缩软件预览窗口中运行 EXE。

ZIP 中应包含：

```text
安装助手 EXE
EXE 的 .sha256 校验文件
build-info.json
README-使用说明.txt
```

## 核对 SHA-256

普通用户可以先使用 Windows Defender 扫描；希望进一步确认文件一致性时，在解压文件夹
打开 PowerShell：

```powershell
Get-FileHash `
  ".\XialangGPT-ChatGPT-Windows-Installer-v0.2.0-preview.9-win-x64.exe" `
  -Algorithm SHA256
```

当前 preview.9 x64 EXE 应显示：

```text
b089088b4cfe55b0d634a7e3bc83515925ff448581871026f9cee9f0d5173bf2
```

结果与 `.sha256` 文件不一致时，不要继续运行。

## SmartScreen 提示

当前预览版未完成公开代码签名，Windows 可能显示：

```text
Windows 已保护你的电脑
Microsoft Defender SmartScreen 阻止了无法识别的应用启动
```

请先确认：

1. 下载入口来自仓库 README；
2. 版本和文件名一致；
3. SHA-256 一致；
4. Windows Defender 没有明确判定为恶意程序。

确认后，可以点击“更多信息”查看应用名称，再自行决定是否选择“仍要运行”。

不要为了安装而关闭 Windows Defender。哈希一致不代表绝对安全，只能证明文件与项目
公布的版本相同。

## 使用安装助手

### 第一步：等待环境检测

启动后，助手会检查：

- ChatGPT 是否已经安装；
- Windows 版本；
- x64 或 ARM64；
- 微软安装器数字签名验证能力。

正常情况下，“安装环境”会显示绿色结果。

### 第二步：点击开始安装

未安装 ChatGPT 时，点击“开始安装”。助手会：

1. 获取微软官方 Web Installer；
2. 下载小型微软安装引导程序；
3. 验证微软数字签名；
4. 打开微软官方安装窗口。

### 第三步：完成微软窗口

ChatGPT 应用本体由微软窗口下载。真实下载进度和微软返回的错误都显示在这个窗口中。

请按窗口提示完成安装，不要在微软窗口仍在工作时关闭助手。

### 第四步：重新检测

微软窗口完成后，助手会重新检查 ChatGPT。成功时会显示：

```text
ChatGPT 已就绪
```

点击“打开 ChatGPT”即可。

## 电脑已经安装 ChatGPT

助手不会重复安装。检测成功后会显示当前版本和“打开 ChatGPT”按钮。

如果自动打开失败：

1. 点击“重新检测”；
2. 从 Windows“开始”菜单搜索 `ChatGPT`；
3. 确认安装的是当前官方 ChatGPT 应用；
4. 仍有问题时记录错误提示并反馈。

## Windows Server

Windows Server 没有 `winget` 并不是唯一问题。OpenAI 当前公布的 Windows 应用要求没有
把 Windows Server 列为支持环境，本助手也不支持 Windows Server：

- Desktop Experience：助手改为打开 `https://chatgpt.com/` 官方网页版；
- Server Core：不支持此图形助手；
- 打开网页版不等于安装桌面应用。

需要接近桌面体验时，可以在 Microsoft Edge 中打开 ChatGPT，再使用 Edge 的“应用”
功能把网页固定为应用。

## 下载或安装很慢

先判断慢在哪一步：

### 侠狼助手一直显示正在获取安装器

- 检查电脑是否能访问微软下载服务；
- 如果使用代理，优先使用系统代理或 TUN 模式；
- 点击取消后重新尝试；
- 记录错误编号。

### 微软窗口已经打开，但下载很慢

这时 ChatGPT 本体由微软服务下载，侠狼助手无法替微软窗口加速。可以检查：

- 系统时间是否正确；
- Windows Update 和微软服务是否被策略禁用；
- 网络或代理是否允许微软应用分发服务；
- 稍后重新打开微软窗口。

## 文件传输平台提示风险

安装工具、未签名 EXE 和下载量较少的新程序容易触发自动风控。推荐：

1. 发送完整 ZIP，不单独发送 EXE；
2. 同时发送本公开仓库地址；
3. 标明版本、文件大小和 SHA-256；
4. 不使用带密码的压缩包；
5. 不修改 ZIP 后继续使用旧哈希。

## 隐私说明

安装助手不会要求或收集：

- ChatGPT 密码；
- 邮箱或短信验证码；
- Cookie；
- API Key；
- 登录令牌；
- 聊天记录。

登录只发生在官方 ChatGPT 应用或 OpenAI 官方网页中。

## 卸载

安装助手是单文件工具，没有后台服务。关闭后可以删除 EXE 或整个解压文件夹。

卸载 ChatGPT：

```text
Windows 设置 → 应用 → 已安装的应用 → ChatGPT → 卸载
```

删除侠狼安装助手不会自动卸载 ChatGPT。

## 反馈问题

建议提供：

- Windows 版本和 Build；
- x64 或 ARM64；
- 安装助手版本；
- 错误编号；
- 不包含账号信息的截图；
- EXE SHA-256。

不要发送密码、验证码、Cookie、API Key、聊天记录或其他登录凭据。

- 侠狼 GPT：<https://plusdingyue.com>
- OpenAI 官方下载页：<https://chatgpt.com/download/>
- OpenAI 的 ChatGPT Windows 使用说明：
  <https://help.openai.com/en/articles/9982051-using-the-chatgpt-windows-app>
