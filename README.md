# BT 种子转磁力链接

在浏览器里把 `.torrent` 种子文件转成磁力链接。解析和哈希计算都在本地完成，文件不会上传到任何服务器。

## 使用

打开页面，选择或拖入一个或多个 `.torrent` 文件即可。可以按需要选择是否在磁力链接中附带 Tracker。

页面地址：https://sapling-con.github.io/torrent2magnet/

## 说明

- 纯前端单页，无后端、无外部脚本依赖
- v1 Info Hash 是对种子中 `info` 字典的原始 bencode 字节做 SHA-1
- 若种子包含 BitTorrent v2（`meta version` 为 2 或存在 `file tree`），会同时生成 `xt=urn:btmh:1220…` 参数
- 不需要粘贴已有的磁力链接；如果你已经有磁力链接，直接交给下载工具即可

源码仓库：https://github.com/sapling-con/torrent2magnet
