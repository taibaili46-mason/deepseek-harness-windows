# DeepSeek Harness Windows

[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 官方 Windows x64 桌面安装包的非官方存档仓库。原始安装包保存在 [GitHub Releases](https://github.com/taibaili46-mason/deepseek-harness-windows/releases) 中，方便下载与保留历史版本。

## 下载

| 项目 | 内容 |
| --- | --- |
| 当前存档版本 | **0.2.2-rc.2**（预发布版） |
| 平台 | Windows x64 |
| 安装包 | `deepseek-harness-0.2.2-rc.2-win-x64.exe` |
| 大小 | 299,659,528 字节，约 299.7 MB / 285.8 MiB |
| 本次核对日期 | 2026-11-13（北京时间） |

**[下载 Windows x64 安装包](https://github.com/taibaili46-mason/deepseek-harness-windows/releases/download/v0.2.2-rc.2/deepseek-harness-0.2.2-rc.2-win-x64.exe)** · [查看本次 Release](https://github.com/taibaili46-mason/deepseek-harness-windows/releases/tag/v0.2.2-rc.2)

该版本取自官方固定下载入口当时提供的安装包，文件大小和 MD5 已与官方响应中的大小及 ETag 核对一致。官方自动更新渠道的版本可能滞后于固定下载入口，本仓库按实际安装包记录版本。

## 校验

每次 Release 随附 `SHA256SUMS.txt` 和 `upstream-manifest.json`，分别记录文件校验值及官方来源。

在 PowerShell 中计算下载文件的 SHA-256，与 `SHA256SUMS.txt` 中的值比对：

```powershell
Get-FileHash .\deepseek-harness-0.2.2-rc.2-win-x64.exe -Algorithm SHA256
```

这些校验值用于核对下载内容，官方版本信息和更新说明见上游项目。

## 官方来源

- [DeepSeek Harness 源码仓库](https://github.com/deepseek-ai/deepseek-harness)
- [上游 0.2.2-rc.2 更新说明](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.2-rc.2)
- [官方 Windows x64 最新安装包](https://download.deepseek.com/desktop/dsh-latest-windows-x64.exe)
- [本次存档的官方版本下载地址](https://download.deepseek.com/dsh-desk/bin/win-x64/deepseek-harness-0.2.2-rc.2-win-x64.exe)
- [官方桌面发布说明](https://github.com/deepseek-ai/deepseek-harness/blob/master/apps/desktop/publishing/README.md)

## 许可与归属

DeepSeek Harness 由 DeepSeek 开发。上游 MIT 许可原文保留于 [LICENSE.upstream](LICENSE.upstream)，并随 Release 提供。安装包中的第三方组件保留各自的许可。

本仓库维护者仅提供下载存档；软件反馈与版本说明请查阅上游项目。
