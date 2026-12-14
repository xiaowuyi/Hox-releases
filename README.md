# Hox Releases — 发布分发仓库

公开仓库，托管 Hox 桌面端的**更新 feed** 与**安装包 Release**。
代码仓库（xiaowuyi/Hox）保持私有/开发，本仓库对所有人可匿名访问。

## 为什么单独建仓
- `raw.githubusercontent.com` 对私有仓库 404，更新 feed 必须公开可达
- 用户下载安装包的 GitHub Release 资产也必须可匿名下载

## 发版流程
1. 主仓库 bump 版本 → 打包 exe
2. 更新本仓库 `update-feed.json`（version/date/changeLog/windowsX64.url）
3. 本仓库创建 Release（tag vX.Y.Z）并上传 exe
4. 用户端 2 小时内自动收到更新提示

协议与字段说明见主仓库 `brand/README.md`。
