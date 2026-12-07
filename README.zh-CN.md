# AIMARK

**English** · [繁體中文](README.zh-TW.md) · **简体中文**

![Release](https://img.shields.io/github/v/release/ascetic168/AIMARK)

**AIGATE 的桌面搭档——自己动手，一键把手中的机密文档变为可追溯文档。**

## 为什么需要 AIMARK

机密文档只有在被标记之后，才算真正受到保护。过去，标记是中央团队的工作——又慢，而且只覆盖了重要文档中的一小部分。AIMARK 把标记能力放到每一位员工的桌面上：

- 🔏 **自己标记，工作不中断。** 对文件右键点击、一键完成，你的机密文档便带上由公司 AIGATE 网关签发的隐形、可归因签名——无论副本流落到哪里，都能识别文档本身与其指定接收人。支持类型：图像（PNG）、纯文本、CSV/TSV 数据文件、源代码与脚本、Office 文档（Word/Excel/PowerPoint），以及 PDF。
- 📁 **整个文件夹标记，持续保持已标记。** 指定机密文件夹——其中所有支持的文件自动标记，新出现的文件自动纳入，被编辑过的文件会重新检查，让标记随内容增长保持完整。你在磁盘任何位置手动标记过的文件，也会纳入同样的看守。
- 🗑️ **原始文件不留存。** AIMARK 用"已标记的机密版"直接替换你的文件，让未标记的机密副本不会留在磁盘上。
- 🛡️ **与关卡联手把关。** 被标记的内容正是 AIGATE 网关拦截的对象：把已标记文档复制粘贴，不可能通过网关送到外部云端——尝试会被拦下，并通知你的安全团队。
- 🔑 **你的机器上没有需要保护的机密。** AIMARK 不持有任何机密：标记由网关在服务器端执行，每一次标记都有记录——谁在何时签发了哪份文档的哪一份副本。

## 工作原理

```mermaid
graph LR
    U[员工] -->|1. 选择文件| A[AIMARK 桌面版]
    A -->|2. 上传明文副本| G[AIGATE 网关]
    G -->|3. 已标记文档| A
    A -->|4. 替换原始文件| D[磁盘上的机密文档]
    G -. 标记记录 .-> SEC[安全／审计轨迹]
```

AIMARK 是公司 AIGATE 网关（内部部署）的瘦客户端：它看不到标记密钥，也无法自行产生标记。网关连不上时，标记就会直接失败——设计如此：已标记的文档只会出自受审计的网关。

完整使用指南见 [docs/](docs/zh-CN/getting-started.md)：**[开始使用](docs/zh-CN/getting-started.md)** · **[标记文件](docs/zh-CN/marking-files.md)** · **[机密文件夹](docs/zh-CN/confidential-folders.md)** · **[疑难排解](docs/zh-CN/troubleshooting.md)**。

## 获取方式

预编译的 Windows 包——MSI 安装包（支持 GPO/Intune 静默部署）与便携版 zip——发布于 [Releases](https://github.com/ascetic168/AIMARK/releases) 页面，每个都附 `SHA256SUMS.txt`。

AIMARK v1 以 **Windows 10/11（x64）** 为目标，配合 GPO/Intune 大规模管理的电脑环境。其他平台（macOS、Linux）的支持正在评估纳入未来版本；底层水印编解码器本身与平台无关。

## 许可

AIMARK 为专有软件——保留一切权利，详见 [LICENSE](LICENSE)。本项目的源代码未公开；提供预编译安装包供评估与授权部署。许可洽谈请通过 GitHub 与维护者联系。
