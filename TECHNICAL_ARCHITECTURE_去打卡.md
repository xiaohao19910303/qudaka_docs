# 去打卡 技术架构设计

> 版本：1.0
> 日期：2026-03-20
> 角色：TechLead / Flutter / Backend / Admin / DevOps / QA
> 状态：架构基线

---

## 1. 架构目标

`去打卡` 的技术架构需要服务一条清晰主链路：

`找地点 -> 到场打卡 -> 沉淀内容 -> 点亮地图 -> 生成分享 -> 回流下一次打卡`

`开启足迹 -> 记录路线 -> 保存同步 -> 生成视频/分享 -> 回流下一次出行`

Phase 1 的技术目标不是一次性做大，而是先保证：

- 用户端主链路完整可用
- 后端数据口径统一
- Admin 可以维护地点与模板
- 基础设施支持本地开发和 staging 验证
- 后续会员、报告、推荐能力可以增量扩展

新增约束：

- `首页地图` 与 `打卡 Tab` 是两条不同能力链路，不能混成一个入口
- 首页地图负责“发现值得去的打卡地点”
- 打卡 Tab 负责“基于当前位置 500m 内自由选点并立即发起打卡”

---

## 2. 系统概览

## 2.1 客户端

- `qudaka-app`
- Flutter
- 平台：iOS / Android / Web
- 职责：
  - 用户登录和基础资料
  - 地图找点、搜索和详情
  - 基于当前位置的 500m 打卡候选选择
  - 打卡流程与结果反馈
  - 私有打卡空间、打卡地图、分享报告
  - 足迹记录、历史足迹、路线视频
  - 会员入口与权益展示

## 2.2 服务端

- `qudaka-backend`
- Go + Gin + Gorm + PostgreSQL + Redis
- 职责：
  - 鉴权与会话
  - 地点、分类、城市、打卡记录
  - 发现型地点池与运营标签
  - 基于当前位置的附近 POI 候选聚合
  - 城市 / 城区点亮口径
  - 最近 30 天热门排序
  - 个人报告和分享数据聚合
  - 足迹会话、轨迹点、历史和分享数据聚合
  - 足迹视频生成任务编排
  - 会员状态、权益判定、订单生效
  - Admin 管理接口

## 2.3 管理后台

- `qudaka-admin`
- React + Vite + Ant Design
- 职责：
  - 城市、地点、类别维护
  - 报告模板和会员模板配置
  - 会员产品与权益配置
  - 打卡记录和业务看板

## 2.4 基础设施

- `infra`
- Docker Compose 本地环境
- PostgreSQL
- Redis
- 对象存储
- CI/CD
- 日志、指标、告警

---

## 3. 技术栈基线

## 3.1 App

- Flutter 3.x
- Riverpod
- Dio
- GoRouter
- 高德地图 Flutter SDK
- 后台定位能力

## 3.2 Backend

- Go 1.22+
- Gin
- Gorm
- PostgreSQL 16
- Redis 7

## 3.3 Admin

- React 18
- TypeScript
- Vite
- Ant Design 5
- React Router

## 3.4 Infra

- Docker Compose
- Nginx
- 对象存储
- Sentry 或同类错误平台
- 云上 LB / WAF / 容器平台

---

## 4. 模块边界

## 4.1 App 模块

- `app/`
  - 入口、路由、主题、壳
- `core/`
  - 配置、错误、网络、基础组件
- `features/auth`
- `features/home_map`
- `features/place`
- `features/check_in`
- `features/my_space`
- `features/progress`
- `features/reports`
- `features/footprints`
- `features/membership`
- `features/profile`
- `features/settings`

## 4.2 Backend 模块

- `internal/config`
- `internal/app`
- `internal/handler`
- `internal/service`
- `internal/repository`
- `internal/model`
- `pkg/response`

建议按业务域继续拆：

- `auth`
- `discovery_places`
- `check_in_candidates`
- `check_ins`
- `users`
- `membership`
- `admin`

## 4.3 Admin 模块

- `src/app`
- `src/pages`
- `src/components`
- `src/services`
- `src/types`

---

## 5. 核心业务对象

- `users`
- `user_sessions`
- `memberships`
- `membership_orders`
- `cities`
- `districts`
- `place_categories`
- `places`
- `poi_candidates_cache`
- `check_in_records`
- `check_in_media`
- `city_lights`
- `share_reports`
- `footprint_sessions`
- `footprint_points`
- `footprint_videos`
- `report_templates`
- `membership_products`

---

## 6. 数据口径基线

必须统一以下口径，且只能以后端输出为准：

- 有效打卡：距离、地点状态、鉴权、幂等校验都通过
- 本城热门：当前城市最近 30 天用户有效打卡量
- 首页地图候选：只返回适合打卡的目的地类型，优先景点、公园、图书馆、博物馆等
- 打卡 Tab 候选：基于当前定位 500m 半径返回可选 POI，可包含商户、咖啡馆等泛地址
- 地点回访次数：用户对同一地点的累计有效打卡数
- 城市 / 城区点亮：首次有效打卡触发
- 分享报告：统计字段和代表性内容由后端聚合输出
- 足迹里程、时长、速度/配速和同步状态由后端统一输出
- 会员权益：由后端统一判定

---

## 7. API 分层

## 7.1 用户端 API

第一批：

- `POST /api/v1/auth/login`
- `POST /api/v1/auth/register`
- `GET /api/v1/discovery/places/nearby`
- `GET /api/v1/places/search`
- `GET /api/v1/places/:id`
- `GET /api/v1/places/:id/check-in-status`
- `GET /api/v1/check-in/candidates`
- `POST /api/v1/check-ins`
- `GET /api/v1/check-ins/:id`
- `GET /api/v1/users/me/check-ins`

第二批：

- `GET /api/v1/users/me/check-in-map`
- `GET /api/v1/users/me/check-in-report`
- `GET /api/v1/users/me/recommendations/next-places`
- `POST /api/v1/footprints/sessions`
- `PATCH /api/v1/footprints/sessions/:id`
- `POST /api/v1/footprints/sessions/:id/points`
- `GET /api/v1/users/me/footprints`
- `GET /api/v1/footprints/:id`
- `POST /api/v1/footprints/:id/video`

第三批：

- `GET /api/v1/users/me/membership`
- `GET /api/v1/users/me/reports/yearly`
- 订单创建 / 支付回调 / 恢复购买

## 7.2 后台 API

- `POST /admin/v1/auth/login`
- `GET /admin/v1/dashboard/overview`
- `GET /admin/v1/cities`
- `GET /admin/v1/places`
- `GET /admin/v1/place-categories`
- `GET /admin/v1/discovery-tags`
- `GET /admin/v1/check-ins`
- `GET /admin/v1/membership-products`
- `GET /admin/v1/templates`
- `GET /admin/v1/legal-documents`

---

## 8. 认证与安全

- 用户端使用 access token + refresh token
- 后台使用独立 admin 鉴权
- 图片上传采用后端签名或中转
- 足迹后台定位必须显式授权并可随时关闭
- 打卡 Tab 打开后必须先完成一次当前定位校验，才请求 500m 候选
- 敏感配置走环境变量
- 上传限制大小、类型、数量
- 后端错误结构统一，不回传内部堆栈

---

## 9. 运行环境

## 9.1 本地开发

- Docker Compose 启 PostgreSQL / Redis
- Backend 本地运行
- App 使用 development 环境变量
- Admin 使用 Vite dev server

地图与位置服务约束：

- 首页地图与足迹统一使用高德地图 SDK
- 打卡 Tab 的 500m 候选建议优先接高德周边检索 / 逆地理能力
- 后端需要保留 POI 快照字段，避免第三方 POI 名称变化导致历史记录失真

## 9.2 Staging

- Backend 容器化部署
- Admin 静态部署
- 托管 DB / Redis
- 统一域名入口
- 日志和错误聚合

## 9.3 Production

- 与 staging 同构
- 增加备份、回滚、告警、变更审批

---

## 10. 迭代规划

- Wave 0：冻结 schema v1、API contract v1、错误码、上传策略
- Wave 1：登录、首页探索找点、打卡 Tab 500m 选点、地点详情、真实打卡
- Wave 2：私有空间、打卡地图、长图 / H5、足迹记录
- Wave 3：会员体系、年度报告
- Wave 4：性能、安全、测试、监控、发布完善

---

## 11. 测试策略

- App：路由冒烟、主链路渲染和交互
- Backend：handler、service、repository、migration
- Admin：布局冒烟、CRUD 页面和模板配置
- E2E：登录 -> 找地点 -> 打卡 -> 查看记录 -> 生成报告

---

## 12. 当前实现状态

已完成：

- 产品原型与 PRD
- 技术实施总纲
- 会员策略与任务拆分
- `qudaka-app` Flutter 工程骨架
- `qudaka-backend` Go 服务骨架
- `infra` 本地 Docker Compose

待完成：

- 后端 schema 与第一批接口
- Admin 实际前端工程
- App 页面与接口对接
- Dockerfile、CI、环境收口

当前新增设计约束：

- 首页地图只承载“值得去”的目的地探索
- 打卡 Tab 承载“我现在就在这里，周围哪里可以打卡”的自由选点

---

## 13. 当前技术风险

- 地图供应商当前对足迹已明确采用高德地图，但定位权限、视频生成配额和成本仍需细化
- 打卡 Tab 的 500m 附近候选若完全依赖第三方 POI，需要处理名称变化、POI 不稳定和历史打卡快照问题
- 商户 / 咖啡馆类自由选点会带来更高的重复命名与归一化成本，需要定义 `poi_source` 与 `place_snapshot`
- 登录方式尚未冻结
- 上传链路与对象存储方案还未写成正式契约
- 会员支付链路需结合渠道能力再定
- 推荐逻辑先以规则实现，避免过早引入复杂算法

---

## 14. 建议下一步

1. 冻结 API contract v1 和 schema v1
2. 先冻结 `discovery places + check-in candidates + check_ins` 三组接口
3. App / Admin 同步消费占位接口，先跑通首页探索和打卡 Tab 两条主链路
4. 再进入私有空间、分享和会员增强
