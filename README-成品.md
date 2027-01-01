# DuckSync Stream 1.5.08（光鸭同步影音助手）

## 文件清单

| 文件 | 说明 |
|---|---|
| `docker-compose.yml` | 单个编排文件（所有参数都在里面，镜像来自 GHCR，不需要 `.env`） |
| `README.md` | 项目说明（GitHub 首页，含图标与应用截图） |
| `docs/DOCKER.md` | Docker 使用说明 |
| `docs/CONFIG.md` | 配置说明（`docker-compose.yml` 里的参数） |
| `docs/images/icon.png` | 应用图标 |
| `docs/images/screenshot.png` | 应用界面截图 |
| `CHANGELOG.md` | 版本历史 |
| `unraid/ducksync-stream.xml` | Unraid 容器模板（含图标 `unraid/ducksync-stream.png`） |

## 安装

镜像由 GitHub Actions 自动构建发布到 GHCR：`ghcr.io/yanxudd/ducksync-stream:1.5.08`（或 `:latest`）。

把 `docker-compose.yml` 放到任意空目录（或直接用下面的内容新建），按需改参数后启动：

```sh
docker compose up -d
```

打开 `http://<宿主机IP>:8080`，首次登录 `admin` / `adminadmin`（请立即改密）。

`docker-compose.yml` 里的参数：

| 位置 | 默认 | 容器内 |
|---|---|---|
| `ports` 左边 | `8080` | 容器端口固定 `8080` |
| `TZ` | `Asia/Shanghai` | 时区 |
| `UMASK` | `000` | 新建文件权限掩码 |
| `volumes` 第 1 项左边 | `./data` | `/app/data`（数据库、日志、缓存） |
| `volumes` 第 2 项左边 | `./sync_folder` | `/app/sync_folder`（要上传的文件放这里） |
| `volumes` 第 3 项左边 | `./strm` | `/app/strm`（`.strm` 写在这里） |

### 离线安装（可选）

也可以到 Releases 下载 `ducksync-stream-1.5.08-release.tar.gz` 解压后导入离线镜像，再把
`docker-compose.yml` 的 `image` 改成 `ducksync-stream:1.5.08` 后 `docker compose up -d`：

```sh
docker load -i ducksync-stream-1.5.08-image.tar.gz
```

### Unraid 等面板

| 面板字段 | 值 | 容器内 |
|---|---|---|
| 镜像 | `ghcr.io/yanxudd/ducksync-stream:1.5.08` | 也可用 `:latest` |
| Web 端口 | 容器端口 `8080`（宿主机填想用的端口） | 容器内固定 8080 |
| 数据目录 | 宿主机目录（例 `./data`） | `/app/data` |
| 同步目录 | 宿主机目录（例 `./sync_folder`） | `/app/sync_folder` |
| STRM | 宿主机目录（例 `./strm`） | `/app/strm` |
| 时区 | `TZ=Asia/Shanghai` | — |
| UMASK | `UMASK=000` | — |

也可直接用仓库里的 `unraid/ducksync-stream.xml`。
宿主机目录不需要手工 chown，容器会自动对齐归属后以非 root 运行。

## 在线授权

- 授权服务器已内置，不需要配置
- 登录后进入「设置 → 版本与授权 → 在线授权」，输入授权码激活
- 授权校验由客户端自动完成，无需配置

## 升级

```sh
# 把 docker-compose.yml 里的 image 改成新版本号（或 :latest）
docker compose pull
docker compose up -d
```

数据在 `./data`（或你改的目录）里，升级只换镜像不会丢数据。

## 更多文档

- `docs/DOCKER.md` — Docker 使用说明
- `docs/CONFIG.md` — 配置说明
- `README.md` — 项目说明（含功能、常见问题、从旧版升级）
- `CHANGELOG.md` — 版本历史
