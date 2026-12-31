# 配置说明

所有可调参数都在 `docker-compose.yml` 里（**不需要 `.env`**），按需修改后执行 `docker compose up -d` 生效；
其余全部内置默认。

| 位置（都在 compose 里） | 默认 | 说明 |
|---|---|---|
| `ports` 左边 | `8080` | 宿主机 Web 端口（容器内固定 8080） |
| `TZ` | `Asia/Shanghai` | 时区 |
| `UMASK` | `000` | 新建文件权限掩码：`000`=777 / `002`=775 / `022`=755 |
| `volumes` 第 1 项左边 | `./data` | 数据目录（宿主机）→ `/app/data` |
| `volumes` 第 2 项左边 | `./sync_folder` | 同步目录（宿主机）→ `/app/sync_folder` |
| `volumes` 第 3 项左边 | `./strm` | STRM 目录（宿主机）→ `/app/strm` |
| `image` | `ghcr.io/yanxudd/ducksync-stream:1.5.07` | 镜像版本（`:latest` 跟随最新） |

- 登录账号 `admin` / 密码 `adminadmin` 已内置，登录后请在界面里改掉。
- 授权、会话、限速、并发等都已内置默认值，不用设置。
- 模板就是仓库根目录的 [`docker-compose.yml`](../docker-compose.yml)。改完执行 `docker compose up -d` 生效。

## 其他可选参数

在 compose 的 `environment` 里按需取消注释即可：

| 变量 | 说明 |
|---|---|
| `APP_UID` / `APP_GID` | 容器运行身份（默认 `10001:10001`；Unraid 可设 `99` / `100`） |
| `TRUSTED_PROXIES` | 反向代理地址（逗号分隔 IP/CIDR） |
| `LOG_LEVEL` | 日志级别（默认 `INFO`） |
| `LICENSE_SERVER` / `LICENSE_BACKUP_SERVER` / `LICENSE_PUBLIC_KEY` / `LICENSE_KEY` | 授权服务器已内置，一般不用填 |

同步策略、STRM、刮削、通知、AI、123 盘、音乐等运行期设置在 Web 界面里修改，即时生效。

## 配置怎么生效

| 改动 | 命令 |
|---|---|
| `docker-compose.yml` | `docker compose up -d` |
| Web 界面里的设置 | 即时生效 |
| 升级镜像 | 改 `image` 版本号 → `docker compose pull` → `docker compose up -d` |
