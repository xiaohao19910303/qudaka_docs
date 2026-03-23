# STAGING ENV CHECKLIST (去打卡)

更新时间: 2026-03-20

本文是 `qudaka` 的 Staging 环境清单与最小 Runbook，用于把“需要准备什么”和“如何发布/回滚”一次说清楚，减少口口相传。

## 1. Staging 最小目标

- 可重复部署 `qudaka-backend` 容器
- Admin 可访问 (静态优先)
- DB/Redis 稳定 (托管优先)
- 可查询日志与错误，具备最小告警

## 2. 资源清单 (建议)

网络:
- 1 个 VPC (或等价隔离网络)
- 2 个子网: public (LB/NAT), private (workloads/DB/Redis)
- 安全组/防火墙: DB/Redis 仅允许来自 backend 的私网访问

计算:
- 容器运行时二选一:
  - Kubernetes (TKE/EKS/GKE 等)
  - Cloud Run 类无服务器容器

数据:
- 托管 PostgreSQL (建议开启自动备份)
- 托管 Redis

发布与入口:
- 镜像仓库 (用于 backend)
- 负载均衡 (TLS 终止)
- WAF (至少对 API)
- DNS 记录:
  - `api.staging.<domain>`
  - `admin.staging.<domain>`

静态资源 (Admin):
- 对象存储 Bucket
- CDN 分发 (支持版本化目录与回滚)

可观测性:
- 日志平台 (集中采集)
- 指标平台 (Prometheus/Grafana 或托管同类)
- 错误聚合 (Sentry 或同类)

## 3. 域名与路由约定

API:
- `https://api.staging.<domain>/healthz`
- `https://api.staging.<domain>/api/v1/health`
- `https://api.staging.<domain>/api/v1/*`

Admin:
- `https://admin.staging.<domain>/` (静态站点)

## 4. Backend 环境变量清单 (当前代码实际读取)

来源: `qudaka/qudaka-backend/internal/config/config.go` 与 `qudaka/qudaka-backend/.env.example`

App:
- `APP_NAME` (default: `qudaka-backend`)
- `APP_ENV` (default: `development`, staging 建议 `staging`)
- `APP_PORT` (default: `8080`)

DB:
- `DB_HOST`
- `DB_PORT`
- `DB_USER`
- `DB_PASSWORD`
- `DB_NAME`
- `DB_SSLMODE` (staging 通常 `require`，本地可 `disable`)

Redis:
- `REDIS_HOST`
- `REDIS_PORT`
- `REDIS_PASSWORD` (default empty)
- `REDIS_DB` (default `0`)

Auth:
- `AUTH_ACCESS_TOKEN_TTL_SECONDS` (default `86400`)

约束:
- staging 的 DB/Redis 密码必须通过 Secret 注入，不进仓库与 CI 日志。

## 5. Admin 配置约定

当前 admin 默认 API base:
- `import.meta.env.VITE_ADMIN_API_BASE_URL ?? 'http://localhost:8080/admin/v1'`

staging 建议:
- `VITE_ADMIN_API_BASE_URL=https://api.staging.<domain>/admin/v1`

注意:
- Vite 的 `import.meta.env.*` 是构建期替换，静态部署后无法通过运行时环境变量直接修改。

## 6. CI/CD 建议 (最小可用流水线)

Backend (main/release):
1. `go test ./...`
2. 构建镜像并推送到镜像仓库 (tag: `git_sha`)
3. 部署到 staging:
   - 执行 migrations (Job/脚本)
   - 滚动发布新镜像
4. 冒烟测试:
   - `GET /healthz`
   - `GET /api/v1/health`

Admin (main/release):
1. `npm ci`
2. `npm run build`
3. 上传 `dist/` 到对象存储的版本化目录:
   - `/admin/releases/<git_sha>/...`
4. 切换 `current` 指针 (或更新 CDN 源站路径) 实现原子发布

## 7. 发布/回滚 Runbook (Staging)

发布:
1. 确认变更是否包含 DB schema 变更
2. 先跑 migrations (必须可重复执行，避免破坏性)
3. 发布 backend 新版本
4. 验证健康检查与核心接口
5. 发布 admin (若有)

回滚:
- Backend: 回滚到上一个镜像 tag
- Admin: `current` 指针切回上一版本
- 若 schema 变更不可逆: 需要 expand/contract 方式避免回滚失败 (发布前约束)

## 8. 最小告警建议

- API 5xx 错误率 (5m)
- p95 延迟 (5m)
- backend 容器重启次数异常
- DB 连接耗尽/慢查询
- Redis 连接错误
- TLS 证书到期
