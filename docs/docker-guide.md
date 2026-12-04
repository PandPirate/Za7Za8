# Docker 入门与部署实践

> 面向：需要在本机 / 路由器 / VPS 上用 Docker 跑服务的同学
> 内容： docker 的原理、Compose 部署方式、常用命令、真实排错案例、本项目的启停方法

---

## 1. 一句话理解 Docker

| 概念 | 一句话 |
| --- | --- |
| 镜像 image | 只读的“安装盘”，由一层层文件系统叠加而成 |
| 容器 container | 镜像 + 一层可写层 + 一组隔离（namespace/cgroup） |
| 卷 volume | 容器之外的数据，容器删了数据还在 |
| 网络 network | 容器之间、容器与宿主的通信方式 |
| 仓库 registry | 存镜像的地方（docker.io、ghcr.io、私有 registry） |

---

## 2. 原理

### 2.1 镜像分层

Dockerfile 里每条指令（`RUN`、`COPY`…）产生一层，层是**只读**的，可以被多个镜像/容器共享和缓存。

```
ubuntu:22.04        ← 基础层
  + apt install ... ← 一层
  + COPY app /app   ← 一层
  + ENTRYPOINT ...  ← 一层
```

- 容器启动时在最上面加一层**可写层**，容器里的修改都落在这层
- 删容器 = 删可写层，镜像本身不变
- 所以“容器里改了文件，重启就没了”是正常的；要持久化必须用卷

查看：

```bash
docker history <镜像>
docker image inspect <镜像> --format '{{.RootFS.Layers}}'
```

### 2.2 隔离：namespace + cgroups

容器不是虚拟机，它和宿主**共享同一个内核**，靠两样东西隔离：

- **namespace**：决定容器“看得见什么”
  - PID：容器里 PID 1 是应用自己
  - NET：独立的网卡、IP、端口
  - MNT：独立的挂载点
  - UTS / IPC / USER…
- **cgroups**：决定容器“最多用多少”
  - CPU、内存、IO、进程数（`--pids-limit`）

由此带来两个常见坑：

1. **容器里的 uid 和宿主 uid 是同一套**（除非开 userns-remap）。
   `postgres` 镜像里 uid 999，写宿主目录时就需要宿主目录对 999 可写。
2. **容器里没有 systemd**，一个容器通常只跑一个前台进程；进程退出容器就结束。

### 2.3 存储：volume 与 bind mount

| 方式 | 写法 | 数据在哪 | 适合 |
| --- | --- | --- | --- |
| named volume | `-v pgdata:/var/lib/postgresql` | Docker 管理（`/var/lib/docker/volumes`） | 数据库、不想关心宿主路径 |
| bind mount | `-v /srv/pg:/var/lib/postgresql` | 宿主指定目录 | 要备份、要看文件、要迁移 |

本项目（Codex Proxy RS）用的是 **bind mount**：把 `../.runtime/postgres`、`.runtime/redis`、`.runtime/data`、`.runtime/logs` 挂进容器，删容器不丢数据。

### 2.4 网络

- 默认 `bridge` 网络：同一 Compose 项目里的容器可以用**服务名**互访（如 `postgres:5432`）
- `ports: "127.0.0.1:5432:5432"` 表示只绑宿主的**回环地址**，外网访问不到
- `ports: "8080:8080"` 等价于 `0.0.0.0:8080:8080`，局域网可访问

最容易犯的错：**容器里的 `127.0.0.1` 是容器自己**，不是宿主。要让容器访问宿主上的代理/服务，得写宿主 IP（Docker 默认网关 `172.17.0.1`，或加 `host.docker.internal`）。

### 2.5 registry 与镜像名

```
ghcr.io/zyycn/codex-proxy-rs:3.61.0
└─registry┘ └──── repo ─────┘ └tag┘
```

- **tag** 可变（`:latest` 会被覆盖）
- **digest** 不可变（`@sha256:...`），生产环境固定 digest 更稳
- 国内直连 `docker.io` / `ghcr.io` 常常很慢：可配置 `registry-mirrors`，或用加速站、或干脆改用 release 二进制

### 2.6 Compose

Compose 用一个 YAML 描述“一组容器 + 网络 + 卷”：

```yaml
services:
  app:
    image: xxx:1.0
    ports: ["127.0.0.1:8080:8080"]
    volumes: ["./data:/app/data"]
    depends_on:
      db: { condition: service_healthy }
    healthcheck:
      test: [CMD, curl, -fsS, http://127.0.0.1:8080/healthz]
```

- `docker compose up -d` 创建/更新并后台启动
- `docker compose config --quiet` 只做语法与变量校验（不启动，适合 CI）
- `depends_on` + `condition: service_healthy` 控制启动顺序
- **健康检查**决定容器状态是 `starting → healthy / unhealthy`。

---

## 3. 本项目的两种部署

### 3.1 局域网版（跑在路由器上，已停用）

```
/path/to/codex-proxy-rs/
├── deploy/compose.yaml     # 3 个服务：app + postgres + redis
├── deploy/config.yaml      # 应用配置（含数据库/Redis 密码）
└── .runtime/               # 数据都在这里（bind mount）
    ├── postgres/  redis/   # 数据库数据（属主 uid 999）
    ├── data/  logs/        # 应用数据与日志（属主 uid 10001）
```

- app 发布在 `0.0.0.0:8080`，局域网可访问
- PG/Redis 只绑 `127.0.0.1`
- 用 `docker compose -f deploy/compose.yaml` 管理

### 3.2 VPS 版（当前主用）

VPS 上**只有 PG 和 Redis** 跑容器，应用本体用 systemd 跑二进制：

- 原因：从国内拉 `ghcr.io` 镜像基本拉不动，而 release 二进制几十 MB、十秒级
- PG 映射到 `127.0.0.1:15432`（宿主已有系统 PG 占了 5432）
- 数据同样在 bind mount 目录里

---

## 4. 部署流程（Compose 版）

以本项目为例：

```bash
# 1. 准备同版本的 compose.yaml 和 config.yaml
#    配置里不要用默认密码
# 2. 建运行目录并设置权限
mkdir -p .runtime/{data,logs,postgres,redis}
chmod 0770 .runtime/data .runtime/logs
chown -R 999:999 .runtime/postgres .runtime/redis   # 容器内 uid
# 3. 校验配置（不启动）
docker compose -f deploy/compose.yaml config --quiet
# 4. 拉镜像并后台启动，等健康检查通过
docker compose -f deploy/compose.yaml pull
docker compose -f deploy/compose.yaml up -d --wait --wait-timeout 600
# 5. 自检
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8080/readyz   # 期望 2xx/204
```

---

## 5. 常用命令

### 5.1 看状态

```bash
docker ps                       # 运行中的容器
docker ps -a                    # 包含已退出的
docker compose ps               # 当前项目的容器
docker stats --no-stream        # CPU/内存实时占用
docker system df                # 镜像/容器/卷占了多少磁盘
```

### 5.2 看日志

```bash
docker logs -f --tail 100 <容器>
docker compose logs -f app
docker inspect <容器> --format '{{.State.Health.Status}}'
docker inspect <容器> --format '{{json .State.Health.Log}}' | tail -c 2000
```

> 应用自己写文件日志时，`docker logs` 可能看不到业务错误，要去挂载的日志目录找。

### 5.3 进容器 / 执行命令

```bash
docker exec -it <容器> sh
docker exec -it <容器> env
docker compose exec -T postgres psql -U codex_proxy -d codex_proxy
```

### 5.4 启停与更新

```bash
docker compose up -d                     # 创建/更新并启动（会重建有变化的容器）
docker compose up -d --no-build --wait   # 不构建，等健康检查
docker compose restart <服务>            # 只重启，不重建（不改环境变量）
docker compose stop                      # 停容器，保留
docker compose down                      # 停并删除容器/网络（保留 bind 数据）
docker compose pull && docker compose up -d   # 更新镜像
```

> **`down -v` 会删除 named volume**，bind mount 目录不受影响 —— 但仍有风险，慎用。

### 5.5 清理（别乱敲）

```bash
docker image prune        # 删悬空镜像
docker container prune    # 删已退出的容器
docker system prune       # 清未使用资源（不含 volume）
docker system prune -a --volumes   # ⚠️ 连卷一起删，数据会没
```

### 5.6 排错常用

```bash
docker inspect <容器> --format '{{range .Mounts}}{{.Source}} -> {{.Destination}} rw={{.RW}}{{println}}{{end}}'
docker inspect <容器> --format '{{.Config.User}} {{.Config.Env}}'
docker events --filter container=<容器>      # 实时看容器事件
docker compose config                       # 展开后的最终配置（会显示密码，别外传）
```

---

## 6. 真实排错案例（本项目踩过的）

### 6.1 端口冲突：宿主已有 PostgreSQL

现象：`up` 失败 / 端口被占。
原因：宿主系统里已经跑了一个 PostgreSQL 监听 5432。
处理：compose 里把映射改成 `127.0.0.1:15432:5432`，容器之间仍用 `postgres:5432`，互不影响。

### 6.2 bind mount 权限：`mkdir: cannot create directory ... Permission denied`

现象：postgres 容器启动即退出，日志刷 `Permission denied`。
原因：PostgreSQL 镜像内部以 **uid 999** 运行，宿主目录属主是普通用户且 `0750`。
处理：

```bash
chown -R 999:999 .runtime/postgres .runtime/redis
chmod 0750 .runtime/postgres .runtime/redis
```

> 容器里 `id` 显示的 uid 与宿主是同一套，别按“root 应该能写”想当然。

### 6.3 健康检查把初始化中的数据库判死

现象：PG 反复 restart，日志里 initdb 做到一半就重启。
原因：`healthcheck` 每 5 秒一次、重试 10 次，而首次 initdb 要几十秒；失败次数到了容器被判定 unhealthy，加上 `restart: unless-stopped` 就循环了。
处理：给 healthcheck 加 `start_period: 180s`（宽限期内失败不计），并把 `retries` 调大。

### 6.4 镜像拉不动

现象：`docker pull` 卡住/超时，`manifest unknown` 或 `unexpected EOF`。
处理顺序：

1. 确认 tag 对不对（`v3.61.0` vs `3.61.0`）
2. 配 `registry-mirrors`（只对 docker.io 生效）
3. 换国内加速站
4. 还不行就改用 release 二进制（本项目 VPS 就是这么做的）

### 6.5 “容器里连不上宿主上的代理”

现象：容器里设 `HTTPS_PROXY=http://127.0.0.1:7890` 不生效。
原因：容器里的 `127.0.0.1` 是容器自己。
处理：写宿主在 Docker 网桥上的地址（通常 `172.17.0.1`），或用 `host.docker.internal`。

---

## 7. 局域网版部署的停止与恢复

> 已迁到远端 VPS，局域网这套可以完全停掉；**数据不会删**。
> 下面的路径是示例，按你的实际部署目录替换。

### 7.1 停止

```bash
ssh <user>@<lan-host>
cd /path/to/codex-proxy-rs
docker compose -f deploy/compose.yaml down
```

- 容器、网络被删除；`.runtime/` 原样保留（PG 数据、Redis、应用数据与日志）
- 端口 8080 立刻释放
- 如果只想临时停：`docker compose stop`（容器还在，`up -d` 秒起）

### 7.2 验证已停

```bash
docker ps                          # 不应再有 codex-proxy-rs-* 容器
ss -lnt | grep :8080               # 无输出
```

### 7.3 恢复

```bash
cd /path/to/codex-proxy-rs
docker compose -f deploy/compose.yaml up -d --wait --wait-timeout 600
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8080/readyz
```

- 数据还在，账号/Key/用量都保留
- 如果之前用的镜像被清理过，先 `docker compose pull`
- 客户端 `base_url` 要改回 `http://<lan-host>:8080/v1`

> ⚠️ 停这套服务**不要**顺手停 `mihomo`、`frpc`：VPS 的订阅刷新依赖家里 mihomo 的 frp 隧道。

### 7.4 彻底清理（可选，不可恢复）

```bash
docker compose -f deploy/compose.yaml down
rm -rf .runtime            # ⚠️ 删数据
docker rmi ghcr.io/zyycn/codex-proxy-rs:3.61.0 postgres:18-bookworm redis:8-alpine
```

---

## 8. 速查表

| 目的 | 命令 |
| --- | --- |
| 看运行中容器 | `docker ps` |
| 看项目状态 | `docker compose ps` |
| 看日志 | `docker compose logs -f --tail 100` |
| 进容器 | `docker exec -it <容器> sh` |
| 校验配置 | `docker compose config --quiet` |
| 启动/更新 | `docker compose up -d --wait` |
| 重启（不重建） | `docker compose restart` |
| 停止（保留） | `docker compose stop` |
| 停止并删容器（留数据） | `docker compose down` |
| 删一切（含卷） | `docker compose down -v` ⚠️ |
| 看健康状态 | `docker inspect <容器> --format '{{.State.Health.Status}}'` |
| 看挂载 | `docker inspect <容器> --format '{{json .Mounts}}'` |
| 磁盘占用 | `docker system df` |
