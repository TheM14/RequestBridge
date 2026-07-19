# RequestBridge

[English](README.md) | 简体中文

RequestBridge 是一个完全在浏览器本地运行的 HTTP 请求解析与命令转换工具。
它目前以浏览器的 **Copy as cURL** 为输入，未来计划扩展为常见下载客户端、
Shell 和操作系统之间的转换桥梁。

## 当前功能

当前版本可以：

- 解析多行 `Copy as cURL (bash)` 命令。
- 提取真实 URL、Cookie、Referer、User-Agent、请求方法和 Header。
- 生成支持断点续传的 Linux `nohup curl` 后台下载命令。
- 保留有用的额外 Header，并过滤容易冲突的传输层 Header。
- 生成日志查看、文件大小、进程状态、停止和清理命令。
- 对空格、中文、日文、括号和单引号进行安全的 POSIX shell 转义。
- 不依赖站点适配器，支持普通的 Cookie 鉴权下载请求。

所有处理都在当前浏览器中完成。页面没有外部依赖，不会上传粘贴的数据，
并使用 Content Security Policy 禁止页面脚本发起网络请求。

## 计划加入

- 解析更多 Shell 格式的浏览器 `Copy as cURL`。
- 将 cURL 转换为 `wget`、`aria2c` 和 PowerShell。
- 在 cURL、wget、aria2c 与 PowerShell 命令之间进行双向转换。
- 将 Windows cURL 转换为 Linux Bash。
- 根据 URL 和请求元数据自动识别文件名。
- 自动删除无用 Header，并解释保留或删除的原因。
- 单独显示 Cookie、Referer、User-Agent、Authorization 等敏感字段。
- 在复制包含 Cookie 或 Authorization 的命令前给出危险信息提示。
- 在单行命令和多行命令之间切换。
- 生成带日志重定向的 `nohup aria2c` 后台下载命令。
- 生成 `screen`、`tmux` 的启动、查看和停止命令。
- 从复杂的浏览器请求中提取真实下载 URL。

## 使用方法

使用现代浏览器打开 `index.html`，粘贴从浏览器开发者工具复制的真实文件请求，
填写保存目录和文件名，然后生成并复制所需命令。

请勿把真实 Cookie、账户 token、Bearer token 或私有下载链接提交到 Git 仓库或公开分享。

## 适用范围

RequestBridge 适合可以通过 URL、Cookie、Referer、User-Agent 和 Header 重现的
普通 HTTP(S) 下载请求。它不会绕过 DRM、验证码、JavaScript 挑战、短期签名或
IP 绑定的访问限制。

