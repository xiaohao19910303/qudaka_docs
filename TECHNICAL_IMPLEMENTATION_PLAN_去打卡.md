# TECHNICAL IMPLEMENTATION PLAN (去打卡)

更新时间: 2026-03-20

本文是 `qudaka` 的工程化落地计划，面向 Phase 1 的快速交付与可持续演进。目标是把工程约束提前说清楚，避免代码演进到后期才补 DevOps/部署/可观测性导致返工。

## 1. 目标与非目标

目标:
- 本地可一键启动依赖 (PostgreSQL + Redis)，支持多人并行开发。
- Staging 环境可重复部署 (容器化 + 配置注入 + 可回滚)。
- Backend 在 Phase 1 即具备基础可观测性 (日志/指标/错误聚合的最小闭环)。
- 版本发布流程清晰: API、Admin、App 互不阻塞但保持兼容。

非目标 (本阶段不做或不优先):
- 生产级多区域容灾与复杂流量治理。
- 全量 IaC (Terraform/Pulumi) 自动化到位。
- 全面 E2E 自动化测试体系。

## 2. 服务与依赖边界

Phase 1 核心服务:
- `qudaka-backend` (Go/Gin/Gorm): 用户鉴权、探索地点/城市、打卡候选、打卡、统计、分享报告。
- `qudaka-admin` (React/Vite): 城市/地点维护、打卡记录查询、运营配置。
- `qudaka-app` (Flutter): 找点/打卡主链路 + 报告分享。

基础依赖:
- PostgreSQL: 业务主库
- Redis: 缓存、会话、限流计数等

文件与静态资源 (Phase 1 建议):
- 先不引入对象存储依赖，若需要上传，优先定义抽象接口并在 Staging 使用云对象存储。

## 3. 配置与环境约定

### 3.1 环境分层

- Local: 开发机，依赖由 Docker Compose 提供
- Staging: 最小线上形态，容器化部署，接入托管 DB/Redis，支持灰度/回滚
- Production: 未来扩展，不阻塞 Phase 1

### 3.2 配置注入原则

- 12-Factor: 配置来自环境变量，不把真实配置文件打进镜像/仓库。
- Staging/Prod 的密钥通过 Secret Manager 或运行时注入，不进 CI 日志、不进构建产物。

Backend `.env` 字段建议以 `qudaka-backend/.env.example` 为真相源，并在 infra 文档中映射。

## 4. 数据库迁移策略

原则:
- 所有 schema 变更必须可回放 (migration files)。
- 默认按“可回滚”设计: expand/contract，避免停机迁移。

建议落地:
- Phase 1 继续使用 `migrations/*.sql`，并在 Staging 部署前由 Job/脚本执行。
- 明确 migration 运行者: CI/CD 发布流程中的一个步骤 (而不是应用启动时隐式执行)。

## 5. 本地开发基线 (Dev Experience)

目标: 新同学 10 分钟内跑起来依赖 + 后端健康检查。

已提供:
- `qudaka/infra/docker-compose.yml` (默认仅 Postgres/Redis)
- `qudaka/infra/README.md`

约定:
- 服务端口尽量使用默认: Postgres `5432`，Redis `6379`，Backend `8080`，Admin `3000`
- 若端口冲突，通过 `qudaka/infra/.env` 覆盖

## 6. Staging 工程化基线

最小可用能力:
- 后端容器镜像构建与推送 (Registry)
- 运行时配置注入 (环境变量 + Secret)
- 健康检查与滚动发布
- 应用日志集中化 (至少可查询、可按 request_id 过滤)
- 错误聚合 (Sentry 或同类) 的最小闭环

建议优先级:
1. 后端镜像化 + staging 可部署
2. Admin 静态化部署 (CDN/对象存储优先) 或容器 Nginx
3. 观测与告警最小闭环
4. 再考虑灰度/金丝雀/更复杂的发布策略

## 7. CI/CD 规划 (建议)

Backend:
- PR: `go test ./...` + 基础 lint + 构建校验
- Merge main: 构建镜像并推送，tag 使用 `git_sha`
- Release tag: 部署到 staging，必要时人工批准再进 production

Admin:
- PR: `npm ci` + `npm run build`
- Merge main: 构建静态产物并上传到对象存储 (或构建镜像)

App:
- Phase 1 可先手动发布测试包
- 后续再接入自动化签名与分发 (TestFlight / Play Console internal track)

## 8. 可观测性 (Phase 1 最小要求)

Backend:
- 结构化日志 (JSON) 输出到 stdout
- request_id / trace_id: 从入口生成并贯穿日志
- 基础指标: QPS、p95 延迟、错误率、DB 连接池、Redis 连接/命中率

Admin/App:
- 前端错误上报 (Sentry) + release 版本号注入

## 9. 安全与合规 (Phase 1 约束)

- JWT/会话密钥必须可轮换，Staging/Prod 不共用
- 数据库账号分环境隔离，最小权限
- 不在仓库内存放任何真实密钥
- 对外 API 入口建议在 Staging 即开启 WAF/基础限流

## 10. Wave 1 交付物清单 (本次)

- `qudaka/infra/docker-compose.yml`
- `qudaka/infra/README.md`
- `qudaka/infra/.env.example`
- `qudaka/docs/DEPLOYMENT_PLAN_去打卡.md`

## 11. 当前功能边界修订

### 11.1 首页地图

首页地图只做“探索型发现”：

- 根据当前位置查看周围值得去打卡的地方
- 类型优先：
  - 公园
  - 景点
  - 图书馆
  - 博物馆
  - 其他运营认可的目的地类 POI
- 不混入咖啡馆、便利店、普通商户这类泛 POI

对工程的含义：

- 首页接口应返回运营筛选过的目的地集合
- 支持距离排序、热度排序、轻筛选
- 后端需要保留可运营标签与分类

### 11.2 打卡 Tab

打卡 Tab 只做“基于当前定位的即时打卡入口”：

- 用户打开打卡 Tab
- App 先校验当前位置
- 再查询当前位置 500m 内可选地点
- 这批候选可以是：
  - 商户
  - 咖啡馆
  - 地址型 POI
  - 其他用户当前确实身处其间的地点
- 用户从中手动选择一个地点发起打卡

对工程的含义：

- 打卡 Tab 不能直接复用首页探索列表
- 需要单独的附近候选接口
- 候选结果需要带 `poi_source`、`poi_id`、`distance_m`、`display_name`、`address`
- 创建打卡时要保存一次 POI 快照，避免第三方 POI 变化影响历史记录

### 11.3 推荐接口拆分

建议立即拆成两组接口，而不是一个接口兼容两种心智：

- `GET /api/v1/discovery/places/nearby`
  - 首页地图使用
  - 返回目的地型打卡地点
- `GET /api/v1/check-in/candidates`
  - 打卡 Tab 使用
  - 返回当前定位 500m 内泛 POI 候选

### 11.4 数据模型补充

建议在打卡记录里补这些字段：

- `place_source_type`
  - `managed_place`
  - `nearby_poi`
- `source_poi_id`
- `source_provider`
  - 当前建议 `amap`
- `place_snapshot_name`
- `place_snapshot_address`
- `place_snapshot_lat`
- `place_snapshot_lng`

### 11.5 App 交互约束

- 首页地图强调“去哪里”
- 打卡 Tab 强调“我现在在哪，周围哪里能打卡”
- 两者不能共享同一个首屏和同一组 CTA

### 11.6 后端关键路径修订

Wave 1 的关键路径现在变成：

1. 登录与定位
2. 首页探索地点接口
3. 打卡 Tab 的 500m 候选接口
4. 创建打卡与位置校验
5. 打卡结果与记录沉淀
