# 相对 Tencent/WeKnora 的定制说明

## 品牌
- 产品名：未修改（保持官方品牌）
- Logo / Favicon 路径：未修改
- 默认语言 / 文案策略：未修改

## 部署与环境
- 部署方式：Docker Compose，官方 `docker-compose.yml` 不作修改，差异全部写在 `docker-compose.override.yml`
- 基线版本：官方发布 tag `v0.9.1`（commit 71c32af9）
- 分支结构：`upstream` = 官方只读；`main` = 跟随官方，不含自有提交；`custom/main` = 本部署的全部差异
- 宿主：VM1 `192.168.111.121`，Ubuntu 24.04.4 LTS，8 vCPU / 32 GiB，`/data` 为 500 GiB XFS 数据盘
- Docker 数据根：`/data/docker`；containerd 根：`/data/containerd`
- 改过的 `.env` 项（仅列变量名，不记值）：WEKNORA_VERSION、GIN_MODE、LOG_LEVEL、TZ、DB_USER、DB_PASSWORD、DB_NAME、REDIS_PASSWORD、JWT_SECRET、SYSTEM_AES_KEY、SYSTEM_SIGNING_KEY、FRONTEND_PORT、DISABLE_REGISTRATION、WEKNORA_AUTH_COMPLEX_PASSWORD_ENABLED、OLLAMA_OPTIONAL
- 启用的可选 Profile：无（未启用 neo4j / minio / langfuse / searxng / qdrant / milvus / weaviate / doris）

## 我改过的文件
| 文件/目录 | 改了什么 | 日期 |
|-----------|----------|------|
| `docker-compose.override.yml` | 新增。frontend 仅绑定 `127.0.0.1:18080`；app 去掉宿主机端口；docreader / postgres / redis 移入 `weknora_internal`（internal 网络）；为 docreader / postgres / redis 设置内存上限 | 2026-12-12 |
| `CUSTOM.md` | 新增本文件 | 2026-12-12 |
| `docker-compose.ai.yml` | 新增。Ollama 容器（`ollama/ollama:0.40.22`），不发布宿主端口；模型落 `/data/ollama`；`OLLAMA_NO_CLOUD=1`；内存上限 12 GiB | 2026-12-13 |
| `/data/weknora/builtin_models.yaml` | 新增。声明本地模型 `qwen3:8b`(KnowledgeQA) 与 `bge-m3`(Embedding,1024 维)，均 `source: local` | 2026-12-13 |
| `.env` 追加 `COMPOSE_FILE` | 让日常命令同时加载官方 + 两个覆盖文件 | 2026-12-13 |
| `docker-compose.web.yml` | 新增。`weknora-web`（nginx:1.27-alpine）仅绑定 `192.168.111.121:80/443`，反代到 frontend；前端仍只绑回环 | 2026-12-13 |
| `/data/weknora/nginx-weknora.conf` | 新增。HTTP→HTTPS 跳转、TLS1.2/1.3、`client_max_body_size 100m`、SSE 不缓冲、长超时 | 2026-12-13 |
| `/data/weknora/tls/` | 新增。自签证书（SAN=IP:192.168.111.121，825 天） | 2026-12-13 |

## 我故意删除或关闭的能力
| 路径 / 功能 | 原因 |
|-------------|------|
| app 的宿主机 8080 端口映射 | 只有 frontend 需要对外；后端不直连 |
| docreader 的宿主机可达性 | gRPC 无鉴权，只能被 app 访问 |
| postgres / redis 的宿主机可达性 | 数据面不出内部网络 |

## 合并官方记录
| 日期 | 官方版本 | 有没有冲突 | 备注 |
|------|----------|------------|------|
| 2026-12-12 | v0.9.1 | 无 | 首次建立基线，未合并，仅检出 tag |

## 本地模型（离线）
- 运行时：Ollama `0.40.22`，容器名 `ai-ollama`，加入 `WeKnora-network`，**无宿主机端口**
- 模型目录：`/data/ollama`（bind mount 到容器 `/models`）
- 关闭 Ollama 云端能力：`OLLAMA_NO_CLOUD=1`
- WeKnora 侧：`OLLAMA_BASE_URL=http://ollama:11434`，`BUILTIN_MODELS_CONFIG=/etc/weknora/builtin_models.yaml`
- 对话模型：`qwen3:8b`（Q4_K_M，约 5.2 GB）
- 向量模型：`bge-m3`（1024 维，约 1.2 GB）
- 重排模型：未启用（按需再加，换向量模型需重建索引）

## 访问入口
- 唯一对外入口：`https://192.168.111.121`（nginx 反代），HTTP 自动 301 到 HTTPS
- 前端仍只绑 `127.0.0.1:18080`，不直接对外
- 证书为自签（SAN=IP:192.168.111.121），浏览器首次访问需手动信任
- 其余端口（8080/5432/6379/50051/11434）在宿主机上均未发布

## 主机与账号基线（2026-12-13）
- 主机时区：`Etc/UTC` → `Asia/Shanghai`
- Docker 日志：`json-file` 增加 `max-size=50m`、`max-file=3`（此前无上限）
- 平台管理员：通过 `WEKNORA_BOOTSTRAP_SYSTEM_ADMIN_EMAIL` 将首个账号提升为 system admin
- 模型并发：`WEKNORA_MODEL_MAX_CONCURRENCY=2`，与 `OLLAMA_NUM_PARALLEL=1` 匹配

## Ollama 对外（供其他 VM 使用）
- 网关：`ai-ollama-gw`（nginx:1.27-alpine），仅发布 `192.168.111.121:11434`
- Ollama 本体仍不发布端口，只在内网 `WeKnora-network` 上供 app / 网关访问
- 访问控制：源地址白名单 `.121/.122/.123/.124/.125/127.0.0.1`，其余 `deny all`（实测未授权地址返回 403）
- 提供两套接口：原生 `http://192.168.111.121:11434`，OpenAI 兼容 `http://192.168.111.121:11434/v1`
- 新增白名单地址需编辑 `/data/weknora/nginx-ollama.conf` 后 **重建容器**（单文件 bind mount 不会跟随 `sed -i` 的 inode 替换）

## LiteLLM 网关与监控（2026-12-13）
- `ai-litellm`（`ghcr.io/berriai/litellm:main-stable`）+ 独立 `ai-litellm-db`（postgres:16-alpine，数据在 `/data/litellm/pgdata`）
- 模型清单以 `/data/litellm/config.yaml` 为准（`STORE_MODEL_IN_DB` 未启用，避免空库导致无模型）
- WeKnora 默认模型改为经网关：`http://litellm:4000/v1`，使用虚拟 Key `weknora`（仅授权 qwen3-8b / bge-m3）
- 直连 Ollama 的模型保留为**非默认**回退项
- 监控：`mon-prometheus`(15d/4GB 保留)、`mon-grafana`(192.168.111.121:3001，自动配置 Prometheus 数据源)、`mon-node-exporter`、`mon-cadvisor`
- 数据目录：`/data/monitoring/{prometheus,grafana}`；挂载目录属主需为 65534（Prometheus）与 472（Grafana）
- 备份：`/usr/local/sbin/weknora-backup` 每日 02:30（`/etc/cron.d/weknora-backup`），保留 14 天，含 pg_dump、文件卷、编排与配置

## 对外模型入口调整（2026-12-13）
- **Ollama 不再对外**：`ai-ollama-gw` 已从编排移除，宿主机 11434 已收回
- **LiteLLM 是唯一对外模型入口**：`http://192.168.111.121:4000`，无 Key 返回 401
- 虚拟 Key 按 VM 发放（`vm-movo` / `vm-nb-studio` / `vm-nb-runner` / `vm-nb-staging`），仅授权 `qwen3-8b`、`bge-m3`
- Key 清单：`/data/litellm/vm-keys.txt`（600，含在迁移包内）
- WeKnora 默认模型仍走网关；直连 Ollama 的条目保留为非默认回退

## 备份与迁移（2026-12-13）
- 每日常规：`/usr/local/sbin/weknora-backup`（02:30），含 WeKnora + LiteLLM 两个 pg_dump、文件卷、编排与配置，保留 14 天
- 每周整包：`/usr/local/sbin/weknora-export`（周日 03:10），生成 `/data/backup/bundle/weknora-migration-<时间>.tar.gz`，保留 28 天
- 整包内容：两个 pg_dump、知识库文件卷、`.env`、全部 compose 覆盖、nginx/LiteLLM/Prometheus 配置、TLS 证书、Grafana 数据库、git 全历史 bundle、manifest
- 恢复：`/usr/local/sbin/weknora-restore <bundle.tar.gz>`（6 步：铺配置 → 恢复 git → 起两个库 → 分别 pg_restore → 恢复文件 → 起全栈）
- **不含 Ollama 模型权重**（约 6.4 GB）：新机需重新 `ollama pull` 或单独拷贝 `/data/ollama`

## Octop（2026-12-13）
- `ai-octop`：`ghcr.io/tencentcloud/octop:latest`（v1.0.3b12），单进程 + SQLite，数据在 `/data/octop`
- 不发布宿主端口，经 `weknora-web` 的 **8443** TLS server block 反代（含 WebSocket upgrade）
- 入口：`https://192.168.111.121:8443`；管理员 `admin`，密码在 `.env` 的 `OCTOP_DEFAULT_PASSWORD` 与 `/data/octop/credential.txt`
- 已关闭 Langfuse 追踪；`OCTOP_SSRF_ALLOWLIST` 放行 `litellm` / `WeKnora-app` / `192.168.111.121`
- 模型供应商：`litellm`（openai 兼容，`http://litellm:4000/v1`），已发现 `qwen3-8b`、`bge-m3`
- 待办：WeKnora 连接器需要在 WeKnora 侧建 API Key 后，在 Octop 控制台填入

## Octop 备份
- 每日：用 sqlite3 backup API 导出 `octop.db` 到 `/data/backup/config/octop-<时间>.db`（不锁库）
- 每周整包：短暂停止 `ai-octop` 后打包 `/data/octop`（保证 WAL 一致），恢复脚本 `[1b/6]` 负责回填

## 排障记录：/api 全部 502
- 现象：`/platform/settings` 打开报 nginx 错误页，`weknora-web` 日志里 `/api/v1/*` 全是 502
- 原因：frontend 容器的 nginx 在**启动时**把 `app` 解析成固定 IP；后续只重建 `app`（如切换模型）会让 IP 变化，frontend 仍连旧 IP
- 修复：`docker compose -p weknora up -d app frontend`（或 `/usr/local/sbin/weknora-reload-app`）
- 约定：**任何重建 app 的操作都要连带 frontend**，不要再单独 `up -d app`

## Octop → WeKnora 连接器地址
- Octop 的 SSRF 策略把裸主机名当作公网地址，只接受 HTTPS；私网 IP 与 `.internal` / `.local` 等才允许 HTTP
- 因此给 app 增加了网络别名 `weknora-app.internal`（`docker-compose.override.yml`）
- 连接器填：`http://weknora-app.internal:8080`（自动补 `/api/v1`）
- 不要填 `https://192.168.111.121/api/v1`：自签证书无法通过 Octop 的 TLS 校验
- 补充：`up -d app frontend` **不会**重启未变更的 frontend，重建 app 后必须 `restart frontend`；`weknora-reload-app` 已按此修正

## 反代改为动态解析（根治 502）
- `nginx-weknora.conf` 增加 `resolver 127.0.0.11 valid=10s ipv6=off;`
- 443→frontend、8443→octop 均改为 `set $var` + `proxy_pass $var`，按请求重新解析，容器重建不再导致 502
- 443 新增 `location /api/` 直接转发到 `http://app:8080`，绕开 frontend 镜像内 nginx 的静态 upstream
- 实测：重建 `app` 或 `octop` 后，443 页面/API 与 8443 均保持 200/401，无需重启 frontend
- 残留：`/files/`、`/mcp/` 等仍经 frontend 镜像内 nginx 转发；若重建 app 后访问这些路径 502，执行 `docker compose -p weknora restart frontend`

## SSRF 白名单（模型端点）
- WeKnora 的出站校验会解析主机名并拒绝私网 IP：`hostname litellm resolves to restricted IP 172.18.0.6: private IP address`
- 修复：`.env` 设置 `SSRF_WHITELIST=litellm,ollama`，重启 app 后日志确认 `SSRF whitelist applied (2 primary entries, extra=true)`
- 规则：命中白名单的主机跳过 DNS 与私网校验（`IsSSRFWhitelisted`），因此容器内用服务名直连模型是受支持的
- 以后若把模型网关改名或换域名，需同步更新该变量，否则 embedding/对话会再次被拦

## 监控覆盖（2026-12-13）
| 层 | 采集器 | 指标示例 |
|---|---|---|
| 主机 | node-exporter（含 textfile） | CPU/内存/磁盘/网络/负载、备份成功时间戳 |
| 容器 | cadvisor | 39+ 容器的 CPU/内存/重启 |
| 模型网关 | LiteLLM `/metrics/`（Bearer） | 请求速率、P95 延迟、token 用量、按 key 统计 |
| 数据库 | postgres-exporter ×2（WeKnora / LiteLLM） | 连接数、事务、缓存命中 |
| 缓存 | redis-exporter | 内存、命中率、key 数 |
| 可用性 | blackbox-exporter | 443/8443/3001 HTTP、4000 TCP、证书到期 |
| 告警 | Alertmanager + `alerts.yml` 9 条规则 | 目标掉线、端点不可用、证书到期、负载/内存/磁盘、容器重启、备份超时、PG 连接数 |

- Grafana 预置 3 个仪表盘（`vm1-host` / `vm1-containers` / `vm1-services`），使用 `${datasource}` 变量而非硬编码 uid
- 注意：数据库 exporter 必须同时接入 `weknora_internal` / `litellm-internal`，否则 `pg_up=0`
- 注意：LiteLLM 指标路径是 `/metrics/`（带斜杠），否则 307
- 通知渠道尚未配置：`/data/alertmanager/alertmanager.yml` 的 receiver 为空

### 探测证书校验
- blackbox 默认校验证书，自签会导致 `probe_success=0`
- 处理：把 `/data/weknora/tls/tls.crt` 挂为 `/etc/blackbox/ca.crt`，不关闭校验
- 结果：443/8443/3001/4000 全部 `probe_success=1`，证书剩余 825 天

## VM2 / MOVO 监控（2026-12-13）
- VM2 上新增 `/opt/mon-agent`：node-exporter(9100)、cadvisor(8080)、redis-exporter(9121)、mongodb-exporter(9216)、weaviate 指标代理(8088)
- 全部端口只绑 `192.168.111.122`；Mongo/Redis/Weaviate 本身不发布端口
- Weaviate 1.25.7 默认不暴露指标：在 MOVO 覆盖文件里加 `PROMETHEUS_MONITORING_ENABLED=true`、端口 2112
- 新增抓取目标：`redis-movo`、`mongodb-movo`、`weaviate-movo`（instance=vm2）
- 新增 6 条告警（VM2 根分区、Mongo/Redis/Weaviate 不可达、Redis 内存、Mongo 连接数）
- Grafana 默认语言改为 `zh-Hans`，admin 偏好已切中文
- 仪表盘：`基础设施 · 主机`、`基础设施 · 容器`（含 VM2，按 instance 区分）、`VM2 · MOVO`

## 监控拆分（2026-12-13）
- Grafana / Prometheus / Alertmanager / blackbox **迁到独立 VM `192.168.111.126`**，以非 root 用户 `grafana`(1000) 运行
- 部署形态：**不使用 Docker**（该机无 docker 权限、无 subuid 无法 rootless），改用官方二进制 + `systemd --user`
- 路径：`/home/grafana/monitoring/{prometheus,grafana,alertmanager,blackbox}`，数据在 `.../data`，配置在 `.../conf`
- 自启动：`loginctl enable-linger grafana` 已开启，重启后用户服务自动拉起
- Grafana：`http://192.168.111.126:3001`，沿用原 admin 密码与 4 个仪表盘（迁移的是 grafana.db）
- Prometheus/Alertmanager/blackbox 仅监听 `127.0.0.1`，不对局域网暴露
- VM1 侧：`docker-compose.mon.yml` 已收敛为**仅采集端**（node-exporter、cadvisor、pg-exporter×2、redis-exporter），监控端容器已移除
- 修复：此前重写 mon.yml 时丢失了采集端的 host 端口映射，导致外部无法抓取；已补回 `192.168.111.121:{9100,8080,9187,9188,9121}`

## 监控在 .126 的最终形态（2026-12-13）
- 运行用户：`grafana`(1000)，**非 root**；无 Docker（该机无 docker 权限、无 subuid）
- 形态：官方二进制 + `systemd --user`；`loginctl enable-linger grafana` 已开启
- 组件：prometheus / grafana / alertmanager / blackbox / node-exporter（监控机自身）
- 监听：Grafana `192.168.111.126:3001`；其余仅 `127.0.0.1`
- 仪表盘：4 个，36 条查询全部有数据

### 容器指标改由 textfile 采集
- cAdvisor 0.52 在 Docker 29（containerd snapshotter）下只输出 cgroup 路径、拿不到容器名，`container_*{name!=""}` 恒为空
- 改为：各机 `/usr/local/sbin/docker-stats-metrics`（每分钟，/etc/cron.d）写入 `/data/monitoring/textfile/containers.prom`
- 指标：`node_container_memory_bytes{name}`、`node_container_cpu_percent{name}`；经 node-exporter 的 textfile collector 暴露
- 注意：textfile 目录必须 `755`（目录缺执行位会导致 collector `permission denied`，且只在日志里可见）

### node-exporter 改为 host 网络
- 原 `bridge` 模式下只看到容器自己的 `eth0`，宿主机网卡 `enp6s18` 不可见
- 已改 `network_mode: host` + `pid: host`，VM1/VM2 均生效

### Weaviate 指标已放弃
- Weaviate 1.25.7 默认不开 Prometheus；在 MOVO 覆盖文件里开启后，会被 MOVO 自身的部署调谐反复还原
- 处理：移除 `weaviate-movo` 抓取任务与对应告警，改用容器级指标（`node_container_*{name="movo-weaviate-1"}`）与应用探活
