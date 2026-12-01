# Arche

[Arche](https://arche.vino.build) 是一个团队协作工具，目前有频道消息、多团队与成员管理。本仓库只放它桌面客户端的安装包。

当前是测试版：客户端连接的是测试环境，仅供内部测试。

## 下载

| | |
| --- | --- |
| macOS（Apple Silicon 与 Intel 通用） | [arche-macos.dmg](https://github.com/vinoMamba/arche-releases/releases/latest/download/arche-macos.dmg) |
| Windows（64 位） | [arche-windows.exe](https://github.com/vinoMamba/arche-releases/releases/latest/download/arche-windows.exe) |

安装包未做代码签名，首次打开被 Gatekeeper / SmartScreen 拦截时的放行方法见 [Release 说明](https://github.com/vinoMamba/arche-releases/releases/latest)。每个 Release 附 SHA256SUMS 校验文件。

## 关于本仓库

本仓库只放发布产物，不含源码；安装包由私有源码仓库按版本 tag 自动构建并发布到这里。应用内的自动更新也从这里的 Release 读取。

二进制按"保留所有权利"发布，不随附源码。
