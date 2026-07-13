<div align="center">

# Dev Helper

**为 Windows 开发者提供统一、清晰的本地开发环境管理体验。**

[下载最新版](https://github.com/bingodfok/dev-helper-releases/releases/latest) · [查看版本记录](https://github.com/bingodfok/dev-helper-releases/releases) · [反馈问题](https://github.com/bingodfok/dev-helper-releases/issues)

</div>

![Dev Helper Node.js 版本管理界面](assets/dev-helper-node-management.png)

## 一处管理常用开发环境

Dev Helper 帮助你安装、切换和卸载本机的开发运行环境，不再需要手动整理多个版本目录、反复修改环境变量，或猜测当前终端究竟使用了哪个版本。

当前重点支持：

| 环境 | 支持能力 |
| --- | --- |
| JDK | 按主版本和发行商选择、安装、切换与卸载 |
| Node.js | 浏览稳定版本、安装、切换，并显示对应 npm 版本 |
| Python | 安装、切换、卸载，并检测 Python 与 pip |
| Golang | 浏览官方稳定版本、安装、切换与卸载 |

## 核心体验

- 从官方发行源获取真实可安装版本。
- 使用一致的安装、切换和卸载流程管理不同环境。
- 通过稳定的 `current` 路径保持项目配置不变。
- 展示下载、校验、安装和启用阶段，并支持取消下载。
- 支持推荐目录和用户自定义安装位置。
- 集中查看已安装版本、当前版本、路径和操作结果。

## 快速开始

1. 从 [最新 Release](https://github.com/bingodfok/dev-helper-releases/releases/latest) 下载 Windows 安装程序。
2. 完成安装并启动 Dev Helper。
3. 选择需要管理的开发环境。
4. 点击“安装版本”，选择版本和安装目录。
5. 使用“安装并使用”完成安装和版本切换。

## 系统要求

- Windows 10 或 Windows 11，x64。
- 获取版本列表和下载安装包时需要网络连接。
- 修改稳定链接或系统级环境配置时，Windows 可能请求管理员授权。

## 数据与隐私

环境记录、设置和操作历史保存在本机。Dev Helper 不要求登录账号，当前版本不包含遥测上报。

## 安装提示

当前公开版本尚未配置 Windows 代码签名证书，安装时可能出现“未知发布者”或 SmartScreen 提示。请只从本仓库的 Releases 下载，并使用 `SHA256SUMS.txt` 核对安装包。

## 反馈

请通过 [Issues](https://github.com/bingodfok/dev-helper-releases/issues) 提交问题和建议。报告问题时请附上环境类型、目标版本、操作阶段和完整错误信息，避免包含访问令牌、密码或其他敏感数据。

## 源码说明

本仓库仅用于公开发布安装程序和版本说明，不包含 Dev Helper 的私有源码。GitHub 自动生成的 Source code 压缩包仅包含本公开发布仓库中的说明文件和公开资源。
