# Verible Windows binaries

本目录的 11 个 `.exe` 来自 CHIPS Alliance 官方发布包，保持原始二进制内容。

- 版本：`v0.0-4306-g230db676`
- 平台：Windows x86-64
- 官方发布时间：2026-11-30
- 本地更新日期：2026-12-03
- [官方发布记录](https://github.com/chipsalliance/verible/releases/tag/v0.0-4306-g230db676)
- [官方 Windows 压缩包](https://github.com/chipsalliance/verible/releases/download/v0.0-4306-g230db676/verible-v0.0-4306-g230db676-win64.zip)
- 压缩包 SHA-256：`b91f7c4a5f8826c7b4165ab34e98dcf79418dc90d19dd5ef408aa8b380f1a47c`

下载后已按 GitHub 发布资产的 SHA-256 校验压缩包；各程序与解压出的官方文件
逐字节校验一致。[RELEASE.json](RELEASE.json) 记录来源及每个程序的 SHA-256。

从 `code` 根目录检查当前版本：

```powershell
.\misc\verible\verible-verilog-format.exe --version
.\misc\verible\verible-verilog-syntax.exe --version
```

从 `v0.0-4296-g0f262651` 升级。全部 11 个程序均通过 `--version` 检查，并通过 SystemVerilog 格式化、语法检查和 lint 冒烟测试。
