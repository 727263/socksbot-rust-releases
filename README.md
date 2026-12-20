# socksbot-rust Releases

本仓库**仅发布 Linux 二进制**，用于管理后台「版本管理」检查更新与下载。

- 源码不公开
- 下载：Releases 中的 `socksbot-linux-amd64`
- 版本号见根目录 `VERSION`

后台升级源读取实例 `config.yaml` 的 `bot_releases.repo` / `bot_releases.ref`，默认应对准本仓库。

## v0.4.54 宝塔项目升级

从 v0.4.53 或更早版本首次升级时，如果后台提示已替换程序，请在宝塔「Go 项目管理 → socksbot → 服务状态」重启一次，再按 Ctrl + F5，确认当前版本为 v0.4.54。无需更改运行用户、启动命令或端口。

从 v0.4.54 开始，后台升级会校验 SHA256、备份原程序、等待任务收尾并重新加载程序。新版就绪后版本页会自动刷新。仅需升级销售机器人。

## v0.4.53 精简版本管理

移除版本页的 MTP 通知核对表，停止在通知队列中写入核对结果和发送程序版本。开通、续费和服务器切换通知仍显示以 `ee` 开头的十六进制密钥。仅需升级销售机器人。

## v0.4.52 修改节点 ID

修复「节点管理 → 改ID」遇到账号、迁移历史或开通任务时的外键报错。现有账号的地址、端口和密钥不变。只需升级销售机器人。如果按节点 ID 单独设置了端口段，改号时请核对 `xui.node_port_ranges`。

## v0.4.51 的 MTP 密钥显示

- 在销售机器人后台打开「版本管理」，点击「刷新检测」和「一键升级（Linux）」。共用节点的销售机器人需要各自升级，本次无需升级节点。
- 服务器切换、开通、续费通知中的 Secret 单独占一行，显示以 `ee` 开头的十六进制密钥。余额支付回执、签到私信、「我的代理」、Mini App 和后台账号页也统一显示该格式。导入按钮使用相同密钥的 Base64URL 编码。
- 兼容旧账号的 Base64、Base64URL 和大小写不同的十六进制表示。无法识别的密钥不会原样发给用户，也不会生成无效的导入按钮。本次升级不会重置账号密钥。

## MTP 赞助商和密钥显示

- 普通版与广告版的开通、续费、签到、切换通知、「我的代理」及 Mini App 统一显示以 `ee` 开头的十六进制 Secret。一键导入链接仍使用 Base64URL，不更换已有密钥。
- 请先升级广告节点到 v0.2.1，再升级销售机器人到 v0.4.50 或更高版本。普通版 MTP 节点无需升级。此版本没有新增数据库迁移。
- 升级后，在每个销售机器人的「节点管理」中编辑对应的 MTP Agent AD 节点，核对令牌与赞助商标识，再保存一次。需要赞助商时请使用 @MTProxybot 提供的 32 位十六进制标识，留空保存会关闭本机器人在此节点全部账号的赞助商。
- 同步只修改该令牌对应的机器人。原有账号的单独标识保留在节点数据中，但不再生效。节点面板会标注「机器人统一管理」。变更生效时受影响的账号可能短暂重连。
- 节点未确认时后台会显示错误。遇到超时请核对节点面板，恢复网络后再次保存。若提示部分账号启动失败，检查节点日志并解决端口占用等问题后重新保存。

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
3. 发布标签 `vX.Y.Z`，上传 `socksbot-linux-amd64` 和 `socksbot-linux-amd64.sha256`，确认下载和校验通过后再推送主分支的 `VERSION`。
