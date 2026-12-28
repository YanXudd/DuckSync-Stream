<p align="center">
  <img src="docs/images/icon.png" alt="DuckSync Stream 图标" width="112">
</p>

<h1 align="center">DuckSync Stream（光鸭同步影音助手）</h1>

DuckSync Stream（光鸭同步影音助手）把本地文件夹自动、增量、可靠地同步到 [光鸭云盘](https://www.guangyapan.com) 的 Docker 应用。
自带 Web 控制台：实时进度、任务历史、日志、策略配置、在线授权。

![DuckSync Stream 界面截图](docs/images/screenshot.png)

**当前版本：`1.5.06`**

## 功能说明

### 四个核心功能

1. **光鸭网盘**：在「我的云盘」里直接管理光鸭网盘——浏览目录，上传 / 下载、移动 / 复制 / 重命名 / 删除，以及新建文件夹、导入分享链接、云添加（离线下载）、搜索索引、重复检查。不用再开光鸭 App。
2. **本地 ↔ 云盘同步**：在「同步传输」里新建同步任务，把本地目录同步到光鸭网盘。三种常用模式：
   - 只上传备份（本地有、云端没有才上传，推荐先选这个）
   - 镜像本地到云盘（两边保持一致，本地删了云端也删）
   - 上传完成后删除本地（上传成功后删本地，节省本地空间）
3. **STRM + Emby 影视库**：把光鸭网盘里的影视文件在本地生成 `.strm` 文件并自动刮削元数据；Emby 把这些 STRM 所在目录加入媒体库，即可生成影视库（需要配合 Emby 使用）。
4. **直接播放网盘音乐**：在「网盘音乐」页直接播放光鸭网盘里的音乐（FLAC / MP3 等），不用先下载到本地；可以创建自定义播放列表。

### 进阶：全自动影视入库链路

- **MPv3 订阅 → 上传 → STRM → 刮削**：配合 MPv3 订阅电视剧 / 电影并下载到本地 → 通过DuckSync Stream的「直连」自动同步上传到云盘（走「云添加」通道时，需要先在「设置 → 传输与扫描 → 云添加」里配置好DuckSync Stream的公网域名，且必须要有公网；这样可以绕过光鸭每月 1TB 的上传额度限制）→ 在本地生成 STRM 文件 → 自动刮削。
  > 注意：Emby 媒体库不要勾选「元数据下载器」，否则会和 DuckSync Stream 刮削冲突。
- **入库通知**：在「设置 → 通知与刮削 → 通知」里配置 Telegram（或其他通知通道），入库后即可收到入库通知。
- **新装自动试用**：新装默认自动获得 30 天会员试用（界面显示「试用」与剩余天数 / 到期日期），到期后自动停用同步 / STRM / 刮削等非会员功能，输入授权码即可继续；是否开启自动试用由授权服务器后台控制。
- **备用账号：叠加直连上传额度**：备用账号可以使用未开会员的小号——到「设置 → 账号与角色 → 备用盘（分担上传）」添加并登录后，在「设置 → 传输与扫描 → 传输策略」把主账号设为「云添加优先」、备用账号设为「直传优先」或「仅直传」。直连上传消耗的是该账号自己的当月上传流量额度，相当于在主账号之外多叠加一份直连上传额度；主账号走云添加不占上传流量（每天 1000 次）。主 / 备账号各自的剩余上传额度与今日云添加剩余在「状态」页可见。

> 界面内「使用说明」（右上角「使用说明」按钮）的「功能说明」章节与本节一致，并可按关键词搜索。

## 快速开始（Docker Compose）

镜像由 GitHub Actions 自动构建并发布到 GitHub Container Registry（GHCR）：
[`ghcr.io/yanxudd/ducksync-stream`](https://github.com/YanXudd/DuckSync-Stream/pkgs/container/ducksync-stream)
（`1.5.06` 固定版本 / `latest` 最新版）。

只需要一个 `docker-compose.yml` 文件，**所有参数都写在里面，不需要 `.env`**。
新建 `docker-compose.yml`（或直接把仓库里的 [docker-compose.yml](docker-compose.yml) 下载下来），按需改参数后启动：

```yaml
services:
  ducksync-stream:
    image: ghcr.io/yanxudd/ducksync-stream:1.5.06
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

### 参数说明（全部在 `docker-compose.yml` 里改）

| 位置 | 默认 | 说明 |
|---|---|---|
| `ports` 左边 | `8080` | 宿主机 Web 端口（容器内固定 8080） |
| `TZ` | `Asia/Shanghai` | 时区 |
| `UMASK` | `000` | 新建文件权限掩码：`000`=777 / `002`=775 / `022`=755 |
| `volumes` 第 1 项左边 | `./data` | 数据目录（宿主机）→ `/app/data`（数据库、日志、缓存） |
| `volumes` 第 2 项左边 | `./sync_folder` | 同步目录（宿主机）→ `/app/sync_folder`（要上传的文件放这里） |
| `volumes` 第 3 项左边 | `./strm` | STRM 目录（宿主机）→ `/app/strm`（`.strm` 写在这里） |
| `APP_UID` / `APP_GID`（可选） | `10001` | 容器运行身份（例如 Unraid 用 `99` / `100`） |
| `TRUSTED_PROXIES`（可选） | 空 | 反向代理地址（逗号分隔 IP/CIDR） |
| `LICENSE_*`（可选） | 内置 | 授权服务器已内置，一般不用填 |

登录账号 `admin`、密码 `adminadmin` 是内置默认，装好后请立即在界面里改掉。
其余配置（授权、会话、限速、并发等）都已内置默认值，不用设置。

### Unraid 等面板

| 面板字段 | 值 | 容器内 |
|---|---|---|
| 镜像 | `ghcr.io/yanxudd/ducksync-stream:1.5.06` | 也可用 `:latest` |
| Web 端口 | 容器端口 `8080`，宿主机填想用的端口 | 容器内固定 8080 |
| 数据目录 | 宿主机目录（例 `./data`） | `/app/data` |
| 同步目录 | 宿主机目录（例 `./sync_folder`） | `/app/sync_folder` |
| STRM | 宿主机目录（例 `./strm`） | `/app/strm` |
| 时区 | `TZ=Asia/Shanghai` | — |
| UMASK | `UMASK=000` | — |

也可以直接用仓库里的 Unraid 模板：[`unraid/ducksync-stream.xml`](unraid/ducksync-stream.xml)。
宿主机目录不需要手工 chown，容器会自动对齐归属后以非 root 运行。

## 首次使用

1. 登录光鸭账号：「设置 → 账号与角色 → 主盘」，填手机号收验证码登录
2. 新建自动同步：「同步传输 → ＋ 新建同步」，选本地来源（如 `/app/sync_folder/movies`）
   → 选云盘目的地 → 选同步方式（默认「只上传备份」）
3. 激活授权：「设置 → 版本与授权 → 在线授权」，输入授权码

STRM 任务里的「放置目录」填 `/app/strm`（或其子目录），对应宿主机的 `./strm`（或你在 compose 里改的目录）。

## 在线授权

- 授权服务器已内置，不需要配置
- 首次使用：登录后进入「设置 → 版本与授权 → 在线授权」，输入授权码激活
- 授权校验由客户端自动完成，无需配置
- 授权失效时受限功能会立即停用（同步 / STRM / 刮削；「我的云盘」仍可用），
  续期或重新激活后自动恢复

## 升级与回滚

改 `docker-compose.yml` 里 `image:` 的版本号，再重新拉取启动：

```sh
# 先把 image 改成 ghcr.io/yanxudd/ducksync-stream:<新版本>（或 :latest）
docker compose pull
docker compose up -d
```

数据在 `volumes` 第 1 项指向的宿主机目录（默认 `./data`），升级只换镜像，不会丢数据。
**回滚**：把 `image:` 改回旧版本号，再 `docker compose pull && docker compose up -d`。

### 离线安装（可选）

不想通过 GHCR 拉取时，也可以到 [Releases](https://github.com/YanXudd/DuckSync-Stream/releases) 下载离线镜像包：

```sh
docker load -i ducksync-stream-1.5.06-image.tar.gz
# 把 docker-compose.yml 的 image 改成 ducksync-stream:1.5.06
docker compose up -d
```

### 从旧版（`guangya-sync` / 1.2.x）升级到 1.5.06

- 镜像、compose 服务名、容器名改为 `ducksync-stream`。旧版若用默认的宿主机目录 `./data`，无需改动；若旧版用命名卷 `guangya-data`，请把 `docker-compose.yml` 的 `volumes` 第 1 项改成 `./data:/app/data` 并把卷内数据拷到 `./data`。
- 数据库文件首次启动会自动从 `guangya-sync.db` 改名为 `ducksync-stream.db`（含 `-wal`/`-shm`），无需手工操作，数据不丢。
- 备份文件扩展名改为 `.dsbk`；旧版导出的 `.gybk` 备份仍可在「还原」里直接选择还原（按文件内容识别，格式兼容）。
- 首次升级请先 `docker compose down`，把 `docker-compose.yml` 的 `image` 改为 `ghcr.io/yanxudd/ducksync-stream:1.5.06`，再 `docker compose pull && docker compose up -d`。

## 备份与迁移

- **应用内备份**：「设置 → 安全与备份 → 导出备份」，导出 `.dsbk` 单文件（含数据库与配置）
- **整目录备份**：打包或复制 `volumes` 第 1 项指向的宿主机目录（默认 `./data`）

## 常见问题

**Q：8080 被占用？**
改 `docker-compose.yml` 里 `ports` 左边的端口，再 `docker compose up -d`。

**Q：容器起不来，日志说目录不可写？**
宿主机目录所在文件系统需要支持权限修改（不要用 NTFS 或某些 SMB 挂载）。

**Q：升级后任务或设置没了？**
数据在 `./data`（或你改的目录）里，升级只换镜像；确认目录没变、没被清空。

**Q：授权显示「授权服务器不可达」？**
短时间不可达不影响使用；检查宿主网络或代理，之后会自动重试。

**Q：怎么改密码 / 账号？**
默认账号 `admin`、密码 `adminadmin`，在「设置 → 账号与角色」里改，立即生效。

## 文档

| 文档 | 内容 |
|---|---|
| [docs/DOCKER.md](docs/DOCKER.md) | Docker 使用说明：挂载、权限、反向代理、备份、排错、卸载 |
| [docs/CONFIG.md](docs/CONFIG.md) | 配置说明（`docker-compose.yml` 里的参数） |
| [CHANGELOG.md](CHANGELOG.md) | 版本历史 |

## 免责声明

- 本项目仅供学习与个人使用，请遵守光鸭云盘的服务条款与当地法律法规。
- 使用本工具产生的任何数据丢失、账号风险或法律问题，由使用者自行承担。
- 本项目与光鸭云盘官方无关，未获官方背书。
