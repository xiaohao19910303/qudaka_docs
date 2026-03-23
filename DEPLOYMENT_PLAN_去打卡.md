# DEPLOYMENT PLAN (去打卡)

更新时间: 2026-03-20

本文聚焦 `qudaka` 的 Staging 优先部署方案: 可重复、可回滚、可观察。生产化能力按增量推进，不在 Phase 1 阶段一次性做完。

## 1. 部署目标 (Staging)

- 后端 API 可通过容器方式部署，支持滚动发布和回滚。
- 数据库与 Redis 使用托管服务或最小可用的稳定形态 (避免自管带来额外运维负担)。
- Admin 可稳定访问 (静态站点优先)，并可快速回滚版本。
- 日志可查询，错误可聚合，关键告警可触达。

## 2. 推荐拓扑 (Staging 最小形态)

优先级建议:
1. **托管 DB/Redis + 容器运行时 + 统一入口 (LB/WAF)** (推荐)
2. 单机 VM + Docker Compose (仅用于极早期临时 staging，不建议长期使用)

推荐拓扑 (云厂商中立表达):
- DNS
- CDN (admin 静态资源) + WAF (API)
- 负载均衡 (TLS 终止)
- 容器平台 (Kubernetes 或 Cloud Run 类)
  - `qudaka-backend` (多副本)
- 托管 PostgreSQL (私网)
- 托管 Redis (私网)
- 对象存储 (可选; 用于上传/报告图片等)
- 日志/监控/告警平台

## 3. 运行时约定

### 3.1 域名与路由

建议:
- `api.staging.qudaka.example.com` -> backend
- `admin.staging.qudaka.example.com` -> admin 静态站点

API 路径:
- `/healthz` 健康检查 (进程存活)
- `/api/v1/health` 健康检查 (API 入口可用)
- `/api/v1/*` 业务 API

### 3.2 健康检查

后端必须提供:
- liveness: 进程存活
- readiness: 依赖可用性 (DB/Redis 连接可用或降级策略明确)

### 3.3 配置注入

后端配置全部来自环境变量，字段参考:
- `qudaka/qudaka-backend/.env.example`

约束:
- 密钥不进入镜像、不写入 repo、不打印到日志。

## 4. 构建与发布流程 (建议)

### 4.1 Backend

构建:
- `go test ./...`
- 构建镜像并推送到镜像仓库
- tag: `git_sha` + (可选) `semver`

发布到 Staging:
- 先跑 migrations (Job/脚本)
- 再滚动发布 backend deployment
- 验证健康检查 + 冒烟测试 (health + 核心接口)

回滚:
- 回滚到上一个已知稳定镜像 tag
- 若 migration 不可逆，必须提前采用 expand/contract 避免回滚失败

### 4.2 Admin

建议优先选择静态部署:
- `npm ci && npm run build`
- 上传 `dist/` 到对象存储
- CDN 使用“版本化目录 + current 指针”实现原子切换:
  - `/admin/releases/<git_sha>/...`
  - `/admin/current` 指向最新版本

回滚:
- 把 `current` 指针切回上一版本即可

### 4.3 Flutter App

Staging 交付:
- 使用测试包分发 (TestFlight / Play Console Internal)
- 通过“环境开关”连接 staging API

兼容性:
- App 发布周期长于后端，后端 API 需要保持向后兼容
- 对重大变更使用版本化 API 或 feature flags

## 5. 数据与备份

Staging:
- PostgreSQL 开启自动备份 (至少每日)
- Redis: 如果承载会话，可选择持久化或明确无状态策略

必要的演练:
- 每月至少一次 staging 恢复演练 (验证备份可用)

## 6. 可观测性与告警 (最小集合)

日志:
- 后端 stdout 结构化日志集中收集
- 必须包含: timestamp, level, request_id, method, path, status, latency_ms

错误聚合:
- 后端/前端接入 Sentry 或同类

监控告警:
- API 5xx 错误率
- p95 延迟
- DB 连接耗尽/慢查询
- Redis 连接错误
- 容器重启次数异常
- TLS 证书到期提醒

## 7. 安全与权限

- Staging 和 Production 使用不同的密钥、不同的数据库账号
- 访问控制:
  - Admin 域名建议加登录与 IP allowlist (早期可用)
- 最小权限 IAM:
  - CI 仅能推镜像/上传静态资源，不应拥有 DB 权限

## 8. Wave 1: 本仓库已提供的落地支撑

本次新增:
- `qudaka/infra/docker-compose.yml`: 本地 Postgres/Redis (默认) + 可选 backend/admin 占位
- `qudaka/infra/README.md`: 本地使用说明
- `qudaka/infra/.env.example`: 本地默认配置

下一波建议补齐:
- staging 的 CI/CD (GitHub Actions / CODING CI) 最小流水线与发布约束 (migrations, smoke tests, rollback)
- secrets 管理与环境变量清单固化
- admin 的静态部署脚本 (对象存储 + CDN 的“版本化目录 + current 指针”)
- 观测最小闭环落地 (日志/指标/错误聚合) 与告警阈值
