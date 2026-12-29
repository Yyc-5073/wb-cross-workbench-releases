# WB跨境运营工作台 · 公开下载与更新分发仓

**官方下载页**：https://yyc-5073.github.io/wb-cross-workbench-releases/

本仓仅存放下载页静态页面与公开更新包（Release 资产），不含源码、私钥与店铺数据。源码在私有仓维护。

## 怎么下载与更新

- **首次安装 / 低于 2.20.3 的同事**：打开上方 [官方下载页](https://yyc-5073.github.io/wb-cross-workbench-releases/) 点击「下载 Windows 安装包」，双击按向导点「下一步」即可完成安装（无需解压、无需管理员权限；老版本选原目录覆盖并完整保留 `data` 与密钥）。
- **已升到 2.20.3 及以上的同事**：打开工作台即自动检查本仓最新 Release，后台下载并经 Ed25519 验签后更新，顶栏提示重启生效。
- **SmartScreen 提示**：暂未购买代码签名证书；首次双击若 Windows 弹出「已保护你的电脑」，请点「更多信息 → 仍要运行」，并可核对 `checksums-sha256.txt`。

## Release 资产说明（过渡期七件套）

| 文件 | 用途 |
|---|---|
| `wb-cross-workbench-<版本>-setup-<日期>.exe` | Windows 一键安装包（推荐，新装/覆盖升级用，纯 ASCII 命名） |
| `wb-cross-workbench-<版本>-full-<日期>.zip` | Windows 免安装绿色包（过渡期保留 2–3 个版本备用，纯 ASCII 命名） |
| `wb-private-patch.zip` | 热更新补丁包（自动更新拉取） |
| `wb-private-patch.zip.sig` | 补丁包 Ed25519 签名（验签用） |
| `version.json` | 版本信息（自动更新检查用） |
| `perm_bundle.json` | 加密模块权限包（零重签自动迁移用，不含明文设备号或密钥串） |
| `checksums-sha256.txt` | 全部资产 SHA-256 校验清单（含安装包与完整包） |

## 说明

- 授权走本机离线密钥校验，更新包公开下载不等于可免费使用；无密钥或未开通对应模块时功能不可用。
- 自动更新只下载验签，不上传设备或店铺信息。
- 回滚：历史 Release 保留，需要时可在 [Releases](https://github.com/Yyc-5073/wb-cross-workbench-releases/releases) 手动下载旧安装包或旧完整包覆盖。
