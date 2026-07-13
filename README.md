# Dev Helper

Dev Helper 是一款面向 Windows 开发人员的本地开发环境管理工具，用于安装、切换和卸载 JDK、Node.js、Python 与 Golang 等开发运行环境。

## 下载

请从本仓库的 [Releases](../../releases) 页面下载安装程序。

每个版本同时提供 `SHA256SUMS.txt`，可以使用 PowerShell 校验安装包：

```powershell
Get-FileHash -Algorithm SHA256 ".\Dev Helper Setup x.y.z.exe"
```

## 安全提示

- 安装包只应从本仓库的 GitHub Releases 下载。
- 下载后请核对 SHA-256 校验值。
- Windows 代码签名配置完成前，SmartScreen 可能显示未知发布者提示。

## 源码

本仓库仅用于公开发布安装包和版本说明，不包含 Dev Helper 的私有源码。
