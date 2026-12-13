# VM1 迁移手册（WeKnora + LiteLLM + Ollama + Octop + 监控）

## 一、包里有什么

| 内容 | 路径 | 说明 |
|---|---|---|
| WeKnora 数据库 | `weknora/pg.dump` | pg_dump -Fc，逻辑备份 |
| 知识库文件 | `weknora/files.tar.gz` | `/data/files` 卷内容 |
| Redis 状态 | `weknora/redis-data.tar.gz` | 队列/缓存快照 |
| LiteLLM 数据库 | `litellm/pg.dump` | 含虚拟 Key、用量 |
| Octop 数据 | `octop/octop-data.tar.gz` | SQLite + 工作区 |
| Grafana | `grafana/grafana/grafana.db` | 含仪表盘与用户 |
| 全部编排 | `config/docker-compose*.yml` | 官方 + 5 个覆盖文件 |
| 环境与密钥 | `config/env` | 即 `.env`，600 |
| nginx / 模型 / 告警配置 | `config/*.conf`、`config/*.yaml` | |
| TLS 证书 | `tls/` | 自签，绑定 IP |
| Git 历史 | `git/weknora.bundle` | 含 custom/main |
| Alertmanager | `alertmanager/` | 静默与通知日志 |

**不包含**：Ollama 模型权重（约 6.4 GB）、Prometheus 历史指标（只迁配置）、Docker 镜像。

## 二、迁移步骤

```bash
# 0. 目标机：装 Docker + Compose v2，准备 /data（容量 ≥ 现有），时区 Asia/Shanghai
# 1. 传入包
scp weknora-migration-*.tar.gz root@新机:/data/

# 2. 先验证包完整性（不动现有环境）
/usr/local/sbin/weknora-verify-bundle /data/weknora-migration-*.tar.gz
#    期望 PASS=18 FAIL=0

# 3. 执行恢复（目标机不能已有 /opt/weknora/.env）
/usr/local/sbin/weknora-restore /data/weknora-migration-*.tar.gz

# 4. 补齐模型权重（包里没有）
docker exec ai-ollama ollama pull qwen3:8b
docker exec ai-ollama ollama pull bge-m3

# 5. 校验
cd /opt/weknora && docker compose -p weknora ps
curl -k https://<新IP>/
```

## 三、换 IP 时必须改的地方

| 位置 | 原因 |
|---|---|
| `/data/weknora/tls/tls.crt` | SAN 绑定旧 IP，需重签 |
| `/data/weknora/nginx-ollama.conf` | `allow` 白名单写死 IP（若启用） |
| `/data/weknora/nginx-weknora.conf` | 同上 |
| `.env` 的 `FRONTEND_PORT` / `OCTOP_SSRF_ALLOWLIST` | 视新地址调整 |
| Grafana `GF_SERVER_ROOT_URL` | 指向新地址 |

## 四、恢复后检查清单

- `docker compose -p weknora ps` 全部 healthy
- `https://<IP>/` 返回 200，登录后能看到原知识库与文档
- `https://<IP>:8443` Octop 可登录，历史会话仍在
- `http://<IP>:3001` Grafana 仪表盘仍在，数据源正常
- `http://<IP>:4000/v1/models` 带 Key 返回 qwen3-8b 与 bge-m3
- `/data/litellm/vm-keys.txt` 中旧 Key 仍可用（数据库已迁移）

## 五、已知限制

- Ollama 权重不在包内：离线环境需先在有网机器 pull 后拷贝 `/data/ollama`
- Prometheus 历史曲线不迁移，迁移后从零开始累积
- 自签证书与新 IP 不匹配，浏览器需重新信任
