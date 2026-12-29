# WB跨境运营工作台 · 公开下载与更新分发仓

**官方下载页**：https://yyc-5073.github.io/wb-cross-workbench-releases/

本仓仅存放下载页静态页面与公开更新包（Release 资产），不含源码、私钥与店铺数据。源码在私有仓维护。

## 怎么下载与更新

- **首次安装 / 低于 2.20.3 的同事**：打开上方 [官方下载页](https://yyc-5073.github.io/wb-cross-workbench-releases/) 点击「下载 Windows 版」获取最新完整包（老版本覆盖原目录并保留自己的 `data` 与密钥，重启后接入自动更新）。
- **已升到 2.20.3 及以上的同事**：打开工作台即自动检查本仓最新 Release，后台下载并经 Ed25519 验签后更新，顶栏提示重启生效。

## Release 资产说明

| 文件 | 用途 |
|---|---|
| `wb-cross-workbench-<版本>-full-<日期>.zip` | Windows 完整包（新装/老版本覆盖用，纯 ASCII 命名） |
| `wb-private-patch.zip` | 热更新补丁包（自动更新拉取） |
| `wb-private-patch.zip.sig` | 补丁包 Ed25519 签名（验签用） |
| `version.json` | 版本信息（自动更新检查用） |
| `perm_bundle.json` | 加密模块权限包（零重签自动迁移用，不含明文设备号或密钥串） |
| `checksums-sha256.txt` | 全部资产 SHA-256 校验清单 |

## 说明

- 授权走本机离线密钥校验，更新包公开下载不等于可免费使用；无密钥或未开通对应模块时功能不可用。
- 自动更新只下载验签，不上传设备或店铺信息。
- 回滚：历史 Release 保留，需要时可在 [Releases](https://github.com/Yyc-5073/wb-cross-workbench-releases/releases) 手动下载旧完整包覆盖。
