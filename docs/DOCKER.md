# Docker 使用说明

## 安装

镜像由 GitHub Actions 自动构建并发布到 GitHub Container Registry（GHCR）：
`ghcr.io/yanxudd/ducksync-stream:1.5.03`（固定版本）或 `:latest`（最新版）。

只需要一个 `docker-compose.yml`，**所有参数都在这个文件里，不需要 `.env`**：

```yaml
services:
  ducksync-stream:
    image: ghcr.io/yanxudd/ducksync-stream:1.5.03
    container_name: ducksync-stream
    restart: unless-stopped
    security_opt:
      - no-new-privileges:true
    ports:
      - "8080:8080"        # 宿主机端口:容器端口（容器内固定 8080，只改左边）
    extra_hosts:
      - "host.docker.internal:host-gateway"
    environment:
      TZ: Asia/Shanghai    # 时区
      UMASK: "000"         # 新建文件权限掩码：000=777 / 002=775 / 022=755
      # ---- 以下可选参数，按需取消注释 ----
      # APP_UID: "10001"   # 容器内运行身份（Unraid 常用 99）
      # APP_GID: "10001"   # 容器内运行身份（Unraid 常用 100）
      # TRUSTED_PROXIES: "192.168.1.10,172.17.0.0/16"   # 反向代理地址（逗号分隔）
      # LICENSE_SERVER: ""            # 授权服务器已内置，一般不用填
      # LICENSE_BACKUP_SERVER: ""
      # LICENSE_PUBLIC_KEY: ""
      # LICENSE_KEY: ""
    volumes:
      - ./data:/app/data               # 数据目录（数据库、日志、缓存）
      - ./sync_folder:/app/sync_folder # 同步目录（要上传的文件放这里）
      - ./strm:/app/strm               # STRM 目录（.strm 写在这里）
```

```sh
docker compose up -d
```

打开 `http://<宿主机IP>:8080`，首次登录 `admin` / `adminadmin`（请立即改密）。

| 位置（都在 compose 里） | 默认 | 容器内 |
|---|---|---|
| `ports` 左边 | `8080` | `8080` |
| `TZ` | `Asia/Shanghai` | — |
| `UMASK` | `000` | — |
| `volumes` 第 1 项左边 | `./data` | `/app/data` |
| `volumes` 第 2 项左边 | `./sync_folder` | `/app/sync_folder` |
| `volumes` 第 3 项左边 | `./strm` | `/app/strm` |

Unraid / 群晖等面板手动建容器时填同样的字段即可（镜像 `ghcr.io/yanxudd/ducksync-stream:1.5.03`，也可直接用 `unraid/ducksync-stream.xml`）。

### 离线安装（可选）

不想通过 GHCR 拉取时，到 Releases 下载离线镜像包，导入后把 `docker-compose.yml` 的 `image` 改成 `ducksync-stream:1.5.03`：

```sh
docker load -i ducksync-stream-1.5.03-image.tar.gz
docker compose up -d
```

## 目录挂载

- `/app/data`：数据库、日志、缓存（持久化，不要手工删）
- `/app/sync_folder`：需要上传的文件放这里
- `/app/strm`：`.strm` 写在这里，Emby/Jellyfin 读同一目录

挂额外目录：在 compose 的 `volumes:` 加一行，例如：

```yaml
      - /path/to/movies:/app/sync_folder/movies:ro
```

改完 `docker compose up -d` 生效。

## 权限

容器启动时会自动对齐三个挂载目录的归属，并以非 root 运行，宿主机目录不需要手工 chown。
如需指定运行身份，在 `docker-compose.yml` 的 `environment` 里取消注释 `APP_UID` / `APP_GID`（例如 Unraid 用 `99` / `100`）。

## 端口与反向代理

- 宿主机端口由 compose 的 `ports` 左边决定（容器内固定 8080）。
- 走反向代理时把代理地址加进 `TRUSTED_PROXIES`（逗号分隔 IP 或 CIDR），反代需支持 WebSocket。
- 建议只在反向代理或内网暴露端口，不要把 8080 直接开到公网。

## 备份与恢复

- 应用内：「设置 → 安全与备份 → 导出备份」，导出 `.dsbk` 单文件（含数据库与配置）。
- 整目录：打包或复制 `volumes` 第 1 项指向的宿主机目录（默认 `./data`）。

## 升级与回滚

```sh
# 先把 docker-compose.yml 的 image 改成新版本号（或 :latest）
docker compose pull
docker compose up -d
```

数据在 `./data`（或你改的目录）里，升级只换镜像不会丢数据。
回滚：把 `image` 改回旧版本号，再 `docker compose pull && docker compose up -d`。

### 从旧版（`guangya-sync` / 1.2.x）升级到 1.5.03

- 镜像、compose 服务名、容器名改为 `ducksync-stream`。用默认宿主机目录 `./data` 的无需改动；用命名卷 `guangya-data` 的请把 compose 的 `volumes` 第 1 项改成 `./data:/app/data` 并把卷内数据拷到 `./data`。
- 数据库文件首次启动自动从 `guangya-sync.db` 改名为 `ducksync-stream.db`（含 `-wal`/`-shm`），无需手工操作。
- 备份扩展名改为 `.dsbk`；旧版 `.gybk` 备份仍可在应用内还原（按内容识别，格式兼容）。

## 健康检查与日志

```sh
docker compose ps
docker compose logs -f --tail=100
curl -s http://127.0.0.1:8080/healthz
curl -s http://127.0.0.1:8080/api/version
```

## 排错

| 现象 | 处理 |
|---|---|
| 端口被占 | 改 compose 的 `ports` 左边端口 |
| 目录不可写 | 换支持权限的本地目录，或设 `APP_UID`/`APP_GID` |
| 登录后停在授权卡片 | 「设置 → 版本与授权 → 在线授权」输入授权码 |
| Emby 里不能播 | 检查 STRM 目录与 Emby 路径映射、直链是否过期 |
| 刮削失败 | 检查出网与 TMDB 配置 |
| 反向代理后来源 IP 都是代理 | 配置 `TRUSTED_PROXIES` |
| 忘记密码 | 默认 `admin` / `adminadmin`，或恢复备份 |

## 卸载

```sh
docker compose down                # 停容器，数据保留
docker rmi ghcr.io/yanxudd/ducksync-stream:1.5.03   # 删镜像
# 彻底清理再手工删除 ./data 目录
```
