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
