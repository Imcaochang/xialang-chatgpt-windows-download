# 下载安全说明

本仓库只提供安装说明、版本记录、文件校验信息和 Release 下载，不包含安装助手源码。

## 官方下载入口

GitHub Releases 是版本与 SHA-256 的基准来源。README 中列出的百度网盘只镜像同一份
ZIP。两个渠道的 ZIP SHA-256 必须完全一致。

不要运行：

- 聊天群或陌生网盘提供的同名 EXE；
- SHA-256 与 README 不一致的文件；
- 被安全软件明确判定为恶意的文件；
- 要求关闭 Defender、输入密码或提供 ChatGPT 登录凭据的所谓“安装助手”。

## 当前签名状态

`v0.2.0-preview.9` 当前未完成公开 Authenticode 代码签名，因此 SmartScreen 可能显示
未知发布者。仓库首页会直接披露签名状态，不会把 ZIP 或哈希描述成代码签名的替代品。

## 报告问题

发现下载文件被替换、哈希不一致、冒充下载页面或其他安全问题时，请通过
<https://plusdingyue.com/#contact> 联系维护者。

不要在公开 Issue 中发布密码、验证码、Cookie、API Key、Token 或可被直接利用的漏洞
细节。
