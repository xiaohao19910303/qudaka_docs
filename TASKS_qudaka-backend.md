# qudaka-backend 任务单

> 面向角色：BackendDeveloper / Backend 负责人  
> 版本：1.0  
> 日期：2026-03-20

---

## 1. 目标

交付 `去打卡` 的 Phase 1 核心 API、会员能力判定和数据口径。

---

## 2. Phase 1 核心能力

- [ ] 用户鉴权
- [ ] discovery places nearby / search / detail
- [ ] check-in candidates within 500m
- [ ] 地点排序：
  - 默认距离
  - 本城最近 30 天热度
- [ ] 打卡创建
- [ ] 打卡内容上传
- [ ] 打卡列表 / 详情
- [ ] 私有空间查询
- [ ] 打卡地图统计
- [ ] 长图 / H5 报告数据
- [ ] 足迹 session / points / history / detail
- [ ] 足迹动画视频生成
- [ ] 推荐下一站建议

---

## 3. 会员能力

- [ ] 会员基础模型
- [ ] 会员状态接口
- [ ] 权益判定中台化
- [ ] 高级筛选和搜索权限
- [ ] 年度报告权限
- [ ] 高级模板权限
- [ ] 原图保留权限
- [ ] 订单 / 支付回调 / 生效 / 到期

---

## 4. 必须明确的数据口径

- [ ] 有效打卡定义
- [ ] 本城热度定义：最近 30 天用户打卡量
- [ ] 首页探索地点定义：目的地型 POI
- [ ] 打卡 Tab 候选定义：当前位置 500m 内泛 POI
- [ ] 城市 / 城区点亮规则
- [ ] 地点回访次数规则
- [ ] 年度报告统计口径
- [ ] 足迹里程 / 时长 / 配速口径
- [ ] 足迹同步与仅本地保存规则
- [ ] 智能下一站建议规则

---

## 5. 关键接口

- [ ] `POST /api/v1/auth/login`
- [ ] `GET /api/v1/discovery/places/nearby`
- [ ] `GET /api/v1/places/search`
- [ ] `GET /api/v1/places/:id`
- [ ] `GET /api/v1/check-in/candidates`
- [ ] `POST /api/v1/check-ins`
- [ ] `GET /api/v1/check-ins/:id`
- [ ] `GET /api/v1/users/me/check-ins`
- [ ] `GET /api/v1/users/me/check-in-map`
- [ ] `GET /api/v1/users/me/check-in-report`
- [ ] `GET /api/v1/users/me/reports/yearly`
- [ ] `GET /api/v1/users/me/membership`
- [ ] `GET /api/v1/users/me/recommendations/next-places`
- [ ] `POST /api/v1/footprints/sessions`
- [ ] `PATCH /api/v1/footprints/sessions/:id`
- [ ] `POST /api/v1/footprints/sessions/:id/points`
- [ ] `GET /api/v1/users/me/footprints`
- [ ] `GET /api/v1/footprints/:id`
- [ ] `POST /api/v1/footprints/:id/video`

---

## 6. 数据模型重点

- [ ] users
- [ ] places
- [ ] poi_candidates_cache
- [ ] place_categories
- [ ] check_in_records
- [ ] city_lights
- [ ] share_reports
- [ ] footprint_sessions
- [ ] footprint_points
- [ ] footprint_videos
- [ ] memberships
- [ ] membership_orders

---

## 7. 验收标准

- [ ] 首页探索链路和打卡 Tab 选点链路全部有稳定接口支撑
- [ ] 排序、点亮、次数、报告口径一致
- [ ] 足迹同步、历史与视频口径一致
- [ ] 会员能力不影响基础免费能力
- [ ] 推荐和报告逻辑可被 Admin 配置或理解

---

## 8. 开发顺序建议

1. 鉴权、discovery places、check-in candidates、打卡
2. 打卡地图和基础报告
3. 足迹会话、点位同步、历史查询
4. 足迹视频生成与分享聚合
5. 私有空间 search / filter
6. 会员状态与权益判定
7. 年度报告和智能建议
