# socksbot-rust Releases

本仓库**仅发布 Linux 二进制**，用于管理后台「版本管理」检查更新与下载。

- 源码不公开
- 下载：Releases 中的 `socksbot-linux-amd64`
- 版本号见根目录 `VERSION`

后台升级源读取实例 `config.yaml` 的 `bot_releases.repo` / `bot_releases.ref`，默认应对准本仓库。

## 下载最新版

```bash
curl -fsSL -o socksbot-linux-amd64 \
  https://github.com/727263/socksbot-rust-releases/releases/latest/download/socksbot-linux-amd64
chmod +x socksbot-linux-amd64
```

版本号：

```bash
curl -fsSL https://raw.githubusercontent.com/727263/socksbot-rust-releases/main/VERSION
```

## 发布流程（维护者）

1. 在源码仓交叉编译：`.\tools\build-linux-amd64.ps1`，得到 `dist/socksbot-linux-amd64`
2. 更新本仓库 `VERSION` 为 `x.y.z`
3. GitHub Release 打 tag `vX.Y.Z`，上传附件 `socksbot-linux-amd64`
