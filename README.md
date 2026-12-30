# Two 下载站

Two 的安装页与侧载订阅源，页面数据读 `catalog.json`。

## 更新流程

1. 新版 IPA 传到 GitHub Release，拿到直链、大小、SHA-256。
2. 改 `catalog.json`：`latest` 换新版，旧版挪进 `history`。
3. 改 `source.json`：`apps[0].versions` 头部插入新版（旧版保留在后面）。
4. 推送本站，打开页面确认版本号与下载链接无误。
