# ghas-catalog

GitHub App Store 的公共应用目录。

- `apps.json`：用户手动上架的应用条目，客户端启动时静默拉取并合并进本地目录。
- 读取公开、免 Token；写入需要发布令牌（GitHub PAT，repo 权限）。
