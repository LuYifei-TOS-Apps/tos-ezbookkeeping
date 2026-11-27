# ezBookkeeping for TOS

Install the package for your NAS architecture on TOS 7 with Docker Engine. Open ezBookkeeping from the desktop or visit `http://<NAS IP>:19258` on a trusted network. Register a local account, then add an account and record a transaction on the dashboard.

The TOS application data folder mounted at `/ezbookkeeping/data` holds the SQLite database, attachments and session signing key. Stop the service before backing up that folder. Include hidden files in the backup. Keep a copy before uninstalling with **Delete data**.

[Upstream documentation](https://ezbookkeeping.mayswind.net/) · [Privacy policy](PRIVACY.md)

## TOS 使用说明

请在已安装 Docker Engine 的 TOS 7 上选择对应 NAS 架构的安装包。从 TOS 桌面打开 ezBookkeeping，或在可信网络访问 `http://<NAS IP>:19258`。注册本地账号后即可添加账本账户并记录交易。

挂载到 `/ezbookkeeping/data` 的应用数据目录保存 SQLite 数据库、附件和会话签名密钥。请在停止服务后备份该目录，并将隐藏文件一并备份。选择删除数据卸载前，请先保留备份。

[上游使用文档](https://ezbookkeeping.mayswind.net/) · [隐私政策](PRIVACY.md)
