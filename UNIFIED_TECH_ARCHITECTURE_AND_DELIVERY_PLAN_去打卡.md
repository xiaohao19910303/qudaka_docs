# 去打卡 统一技术架构与项目交付方案

> 版本：1.0
> 日期：2026-03-20
> 状态：已确认，进入执行
> 适用范围：TechLead / Product / Flutter / H5 / Backend / Admin / DevOps / QA

---

## 1. 文档目标

这份文档统一当前 `产品文档 + 原型 + UX 交互方案`，形成一份可以直接用来排期、分工、执行的技术与交付总方案。

确认后按这份方案推进 4 条工程线：

- `qudaka-app`
- `qudaka-h5`
- `qudaka-backend`
- `qudaka-admin`

同时明确一条长期能力：

- `国际化 i18n 基线`

---

## 2. 当前产品边界

`去打卡` 当前有 4 条主能力：

1. 首页地图探索
2. 打卡 Tab 即时打卡
3. 足迹记录与路线沉淀
4. 长图 / H5 / 视频分享

### 2.1 首页地图

首页地图只做“探索型发现”：

- 根据当前位置查看周围值得去打卡的地方
- 类型优先：
  - 公园
  - 景点
  - 图书馆
  - 博物馆
  - 其他运营认可的目的地类 POI
- 支持距离排序和本城热度排序

### 2.2 打卡 Tab

打卡 Tab 只做“当前位置 500m 内即时选点打卡”：

- 打开 Tab 后不跳新页面
- 在当前 Tab 页内完成：
  - 当前位置校验
  - 500m 候选地点展示
  - 用户选点
  - 可选照片 / 文字补充
  - 确认打卡
- 候选可包含：
  - 商户
  - 咖啡馆
  - 地址型 POI

### 2.3 足迹

- 以高德地图为背景
- 用户主动开启
- 前后台持续记录
- 结束后生成路线结果
- 可生成高德动画视频
- 可同步云端并跨端查看

### 2.4 分享

三种分享产物：

- 打卡长图
- H5 报告
- 足迹视频

---

## 3. 目标工程结构

建议 `qudaka` 最终形成 4 个业务工程 + 1 个 infra 目录：

```text
qudaka/
  docs/
  infra/
  qudaka-app/
  qudaka-h5/
  qudaka-backend/
  qudaka-admin/
```

### 3.1 qudaka-app

- Flutter
- 平台：
  - iOS
  - Android
  - Web
- 负责：
  - 首页地图
  - 打卡 Tab
  - 足迹
  - 个人空间
  - 打卡地图
  - 分享入口
  - 会员入口

### 3.2 qudaka-h5

- React + Vite
- 负责：
  - 打卡分享 H5
  - 足迹分享 H5
  - 活动外链承接
  - 分享回流 App

说明：

- H5 不建议继续混在 `admin` 或 `backend templates` 里
- 它是独立的外部传播前台，应该独立工程化

### 3.3 qudaka-backend

- Go + Gin + Gorm + PostgreSQL + Redis
- 负责：
  - 鉴权
  - 首页探索地点
  - 打卡候选
  - 打卡
  - 记录
  - 地图统计
  - 分享聚合
  - 足迹
  - 视频任务
  - 会员
  - Admin 接口

### 3.4 qudaka-admin

- React + Vite + Ant Design
- 负责：
  - 城市 / 地点 / 分类管理
  - 运营标签管理
  - 打卡记录查看
  - 足迹历史查看
  - 模板管理
  - 会员配置
  - 国际化内容配置

### 3.5 infra

- Docker Compose
- 本地开发依赖
- Staging/Prod 部署基线

---

## 4. 统一技术架构

## 4.1 客户端架构

### App

- Flutter
- Riverpod
- Dio
- GoRouter
- AMap SDK
- Flutter l10n

建议目录：

```text
lib/
  app/
  core/
  features/
    auth/
    home_map/
    check_in/
    place/
    my_space/
    progress/
    reports/
    footprints/
    membership/
    profile/
    settings/
```

### H5

- React 18
- Vite
- TypeScript
- React Router
- i18next

建议目录：

```text
src/
  app/
  pages/
  components/
  services/
  locales/
  styles/
```

## 4.2 服务端架构

- Controller / Service / Repository
- 统一响应结构
- 统一错误码
- 所有统计和权益以后端为准

建议业务域拆分：

- `auth`
- `discovery_places`
- `check_in_candidates`
- `check_ins`
- `reports`
- `footprints`
- `membership`
- `admin`
- `i18n`

## 4.3 后台架构

- App Shell
- Page Modules
- Typed Service Layer
- i18n Config-ready data model

---

## 5. 核心接口分层

## 5.1 首页探索接口

- `GET /api/v1/discovery/places/nearby`
- `GET /api/v1/places/search`
- `GET /api/v1/places/:id`
- `GET /api/v1/places/:id/check-in-status`

## 5.2 打卡 Tab 接口

- `GET /api/v1/check-in/candidates`
- `POST /api/v1/check-ins`
- `GET /api/v1/check-ins/:id`
- `GET /api/v1/users/me/check-ins`

## 5.3 地图与报告接口

- `GET /api/v1/users/me/check-in-map`
- `GET /api/v1/users/me/check-in-report`
- `GET /api/v1/users/me/place-stats`

## 5.4 足迹接口

- `POST /api/v1/footprints/sessions`
- `PATCH /api/v1/footprints/sessions/:id`
- `POST /api/v1/footprints/sessions/:id/points`
- `GET /api/v1/users/me/footprints`
- `GET /api/v1/footprints/:id`
- `POST /api/v1/footprints/:id/video`
- `POST /api/v1/footprints/:id/share`

## 5.5 会员接口

- `GET /api/v1/users/me/membership`
- `GET /api/v1/users/me/reports/yearly`
- 订单 / 生效 / 到期 / 恢复购买

## 5.6 H5 接口

- `GET /api/v1/share/reports/:share_token`
- `GET /api/v1/share/footprints/:share_token`

说明：

- H5 不直接复用 App 私有接口
- H5 应走专门的分享读取接口

---

## 6. 数据模型补充

## 6.1 打卡

- `places`
- `check_in_records`
- `check_in_media`
- `city_lights`
- `share_reports`

## 6.2 打卡来源快照

为了兼容“打卡 Tab 500m 泛 POI 候选”，建议在打卡记录里保留：

- `place_source_type`
  - `managed_place`
  - `nearby_poi`
- `source_provider`
  - `amap`
- `source_poi_id`
- `place_snapshot_name`
- `place_snapshot_address`
- `place_snapshot_lat`
- `place_snapshot_lng`

## 6.3 足迹

- `footprint_sessions`
- `footprint_points`
- `footprint_videos`

## 6.4 国际化

建议后端从一开始就支持“可翻译内容”的数据结构，避免后期重构：

- `place_categories`
  - `name_zh_cn`
  - `name_en`
- `report_templates`
  - `title_i18n_json`
  - `subtitle_i18n_json`
- `legal_documents`
  - `locale`
- `membership_products`
  - `name_i18n_json`
  - `description_i18n_json`

如果后续多语言内容变多，再升级到：

- `translations`
- `translation_keys`

---

## 7. 国际化方案

## 7.1 目标

当前先以 `zh-CN` 为首发，但架构必须支持后续扩展：

- `en`
- 重点国家语言

当前建议至少预留：

- `zh-CN`
- `en`

## 7.2 App 国际化

### 方案

- 使用 Flutter `gen_l10n`
- `arb` 文件管理文案
- 根据系统语言 + 用户设置决定 locale

### 目录建议

```text
lib/l10n/
  app_zh.arb
  app_en.arb
```

### 原则

- UI 文案不得写死在页面组件里
- 类别、标签、错误文案都走 i18n key
- API 返回的运营文案需支持 locale 参数

## 7.3 H5 国际化

- 使用 `i18next`
- URL 或 query 支持 locale
- 分享页根据分享内容语言优先级渲染

## 7.4 Backend 国际化

- 支持 `Accept-Language`
- 支持显式 `locale` 参数
- 返回运营文案时优先按 locale 输出

## 7.5 Admin 国际化

- Phase 1 后台 UI 可先中文
- 但后台配置的数据模型必须预留多语言字段

## 7.6 国际化范围优先级

Phase 1 必须 i18n-ready：

- App UI
- H5 UI
- 分享文案
- 法务文案
- 会员文案

Phase 1 可暂缓：

- Admin 后台界面多语言

---

## 8. H5 技术策略

H5 在 `去打卡` 里不是附属页面，而是正式产物。

建议拆成两类：

### 8.1 分享 H5

- 打卡报告 H5
- 足迹分享 H5
- 目标：
  - 完整展示结果
  - 便于外部传播
  - 引导下载/打开 App

### 8.2 活动承接 H5

后续可扩展：

- 专题页
- 城市路线页
- 会员说明页

---

## 9. 交付阶段计划

## 9.1 Phase A: 契约冻结

输出：

- API Contract v1
- Schema v1
- Error Code v1
- i18n Key Strategy v1
- Share Token Strategy v1

## 9.2 Phase B: Wave 1 主链路

交付：

- 登录
- 首页探索
- 打卡 Tab 页内态
- 地点详情
- 创建打卡
- 成功/失败结果

## 9.3 Phase C: 沉淀与分享

交付：

- 私有空间
- 打卡地图
- 长图
- H5 分享

## 9.4 Phase D: 足迹

交付：

- 足迹记录
- 历史足迹
- 视频生成
- 足迹分享

## 9.5 Phase E: 会员与生产化

交付：

- 会员状态与权益
- 年报
- staging 完整链路
- 监控告警
- 发布流程

---

## 10. 各工程线交付物

## 10.1 qudaka-app

必须完成：

- 首页探索
- 打卡 Tab 页内态
- 打卡结果
- 地点详情
- 私有空间
- 打卡地图
- 足迹
- 分享入口
- i18n 基础

## 10.2 qudaka-h5

必须完成：

- 打卡报告 H5
- 足迹分享 H5
- locale 路由
- App 回流入口

## 10.3 qudaka-backend

必须完成：

- discovery places
- check-in candidates
- check-ins
- reports
- footprints
- share token APIs
- i18n-ready content fields

## 10.4 qudaka-admin

必须完成：

- 城市/地点/分类
- 热度/标签配置
- 模板管理
- 足迹历史查看
- 会员配置
- i18n 内容配置预留

---

## 11. 建议里程碑

### M1 契约确认

- 技术架构确认
- 项目结构确认
- API Contract 确认
- i18n 策略确认

### M2 核心链路可跑

- App 首页 + 打卡 Tab 可跑
- Backend 占位接口齐
- Admin 能维护地点

### M3 结果页成立

- 打卡地图
- 打卡长图
- 打卡 H5

### M4 足迹成立

- 足迹记录
- 历史足迹
- 视频保存
- 足迹分享

### M5 生产基线

- staging 可部署
- 日志 / 错误 / 告警
- 版本发布流程

---

## 12. 子 Agent 分工建议

确认后建议这样分配：

### TechLead

- 冻结 API Contract
- 审核模块边界
- 统筹交付节奏

### ProductManager

- 继续收敛 PRD
- 输出 H5 页面说明
- 输出多语言优先级

### UIUXDesigner

- 完善 App / H5 / Admin 关键流
- 补足页内态与错误态
- 统一导航、CTA、空态

### FlutterDeveloper

- 负责 `qudaka-app`
- 重点：首页探索、打卡 Tab 页内态、足迹、i18n

### BackendDeveloper

- 负责 `qudaka-backend`
- 重点：discovery places、check-in candidates、footprints、share APIs、i18n-ready schema

### AdminDeveloper

- 负责 `qudaka-admin`
- 重点：地点管理、模板、足迹历史、运营标签、会员

### H5 Frontend

当前没有独立 H5 agent，建议：

- 先由 `AdminDeveloper` 承接 `qudaka-h5` 初始化
- 或确认后新增一个专门的 Web/H5 agent

### DevOps

- 负责 `infra`
- 本地环境
- staging
- CI/CD

### QAEngineer

- 负责：
  - App 主链路
  - H5 分享链路
  - 足迹权限与后台记录
  - 多语言回归

---

## 13. 已确认范围

1. 新增独立工程 `qudaka-h5`，用于用户 H5 分享查看。
2. App 国际化首发支持：
   - `zh-CN`
   - `en`
3. Admin Phase 1 先只做中文界面，但保留多语言内容配置。
4. H5 首期只做：
   - 打卡报告 H5
   - 足迹分享 H5

---

## 14. 确认后执行顺序

1. 冻结这份总方案
2. 我更新各子工程 README 和任务单
3. 我恢复 / 调度子 agent
4. 先启动：
   - FlutterDeveloper
   - BackendDeveloper
   - AdminDeveloper
   - DevOps
5. 初始化 `qudaka-h5` 工程骨架并分配实现
