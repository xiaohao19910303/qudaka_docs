# 去打卡 会员实现清单

> 版本：1.0  
> 日期：2026-03-20  
> 来源：[`MEMBERSHIP_STRATEGY_去打卡.md`](/Users/hao/.openclaw/workspace/zaichang/qudaka/docs/MEMBERSHIP_STRATEGY_%E5%8E%BB%E6%89%93%E5%8D%A1.md)

---

## 1. 目标

这份文档用于把 `去打卡 Plus` 会员策略拆成可交付的研发实现清单。

首版会员不做复杂层级，只做一个主会员层：

- `去打卡 Plus`

核心原则：

- 不阻断基础打卡
- 不影响真实性
- 不改推荐公平性
- 只增强私有空间、报告、表达、规划

---

## 2. 首发会员范围

首发建议仅覆盖以下能力：

- 更高照片容量
- 原图保存
- 历史搜索
- 按城市 / 类别 / 时间 / 回访次数筛选
- 年度足迹报告
- 更多长图 / H5 模板
- 智能下一站建议

不进入首发的能力：

- 多会员层
- 场馆合作权益
- 路线包付费购买
- 打印实物
- 复杂家庭 / 组队协作

---

## 3. App 端实现清单

## 3.1 会员入口

- [ ] 个人中心会员卡
- [ ] 我的打卡空间会员能力入口
- [ ] 长图分享页会员模板入口
- [ ] H5 分享页会员模板入口
- [ ] 年度报告入口

### 验收

- [ ] 用户能明确区分免费能力与会员增强能力
- [ ] 升级入口不出现在首次打开首页的强打断位置

## 3.2 会员状态与权益识别

- [ ] App 启动后拉取当前会员状态
- [ ] 识别：
  - `free`
  - `plus_active`
  - `plus_expired`
- [ ] 页面根据会员状态展示不同能力

### 数据字段

- `membership_type`
- `membership_status`
- `expired_at`
- `feature_flags`

## 3.3 私有空间增强

- [ ] 免费用户显示基础列表和基础筛选
- [ ] 会员用户显示高级筛选：
  - 城市
  - 类别
  - 时间
  - 回访次数
- [ ] 会员用户支持历史搜索
- [ ] 会员用户支持原图查看与原图保留提示

### 验收

- [ ] 免费用户能正常使用基础记录
- [ ] 会员能力显示为增强而不是替代

## 3.4 报告增强

- [ ] 免费用户可生成基础长图 / H5
- [ ] 会员用户可使用：
  - 高级长图模板
  - 高级 H5 模板
  - 年度足迹报告入口
- [ ] 会员能力在模板页有清晰标识

## 3.5 智能规划增强

- [ ] 会员用户可看到智能下一站建议
- [ ] 会员用户可看到补地图建议
- [ ] 会员用户可看到类别补齐建议

### 验收

- [ ] 非会员不被空白页阻断
- [ ] 非会员看到的是能力说明，不是死入口

## 3.6 购买与恢复

- [ ] 购买会员页
- [ ] 会员协议与自动续费说明
- [ ] 恢复购买
- [ ] 订阅状态刷新

---

## 4. Backend 实现清单

## 4.1 会员基础模型

- [ ] `memberships` 表
- [ ] `membership_orders` 表
- [ ] `membership_feature_flags` 或固定权益映射

### 建议字段

#### `memberships`

- `id`
- `user_id`
- `membership_type`
- `status`
- `started_at`
- `expired_at`
- `auto_renew`

#### `membership_orders`

- `id`
- `user_id`
- `membership_type`
- `channel`
- `amount`
- `status`
- `created_at`

## 4.2 会员状态接口

- [ ] `GET /api/v1/users/me/membership`
- [ ] 返回：
  - 当前会员类型
  - 状态
  - 到期时间
  - 当前权益

## 4.3 会员能力开关

- [ ] 服务端统一判定用户是否具备某项会员能力
- [ ] 不把“是否会员”逻辑散落在多个接口里
- [ ] 对以下功能增加权限判断：
  - 高级筛选
  - 历史搜索
  - 年度报告
  - 高级模板
  - 智能下一站建议
  - 原图保留

## 4.4 报告能力

- [ ] 基础报告接口可供免费用户使用
- [ ] 年度报告接口只对会员开放
- [ ] 高级模板数据接口只对会员开放
- [ ] 高级 H5 结构数据接口只对会员开放

### 建议接口

- [ ] `GET /api/v1/users/me/reports/yearly`
- [ ] `GET /api/v1/users/me/reports/templates`

## 4.5 私有空间增强能力

- [ ] 高级筛选接口
- [ ] 历史搜索接口
- [ ] 原图访问权限校验

### 建议接口

- [ ] `GET /api/v1/users/me/check-ins/search`
- [ ] `GET /api/v1/users/me/check-ins/filter`

## 4.6 智能建议能力

- [ ] 基于历史打卡生成下一站建议
- [ ] 基于地图空白区生成补齐建议
- [ ] 基于类别偏好生成探索建议

### 建议接口

- [ ] `GET /api/v1/users/me/recommendations/next-places`

## 4.7 购买与续费

- [ ] 订单创建接口
- [ ] 支付回调接口
- [ ] 会员生效逻辑
- [ ] 到期失效逻辑
- [ ] 恢复购买逻辑

---

## 5. Admin 端实现清单

## 5.1 会员产品配置

- [ ] 会员产品列表
- [ ] 月费 / 年费配置
- [ ] 是否上架
- [ ] 权益文案配置

## 5.2 会员模板配置

- [ ] 长图模板配置
- [ ] H5 模板配置
- [ ] 年度报告模板配置
- [ ] 免费 / 会员模板区分

## 5.3 会员能力配置

- [ ] 权益说明页配置
- [ ] 智能建议模块开关
- [ ] 高级筛选能力开关
- [ ] 原图保留能力配置

## 5.4 会员数据看板

- [ ] 会员人数
- [ ] 会员转化率
- [ ] 试用转正率
- [ ] 月费 / 年费占比
- [ ] 年度报告使用率
- [ ] 高级模板使用率

## 5.5 订单与售后

- [ ] 订单列表
- [ ] 用户会员状态查看
- [ ] 退款标记
- [ ] 会员状态修正

---

## 6. 关键接口清单

| 模块 | 方法 | 路径 | 说明 |
|------|------|------|------|
| 会员 | GET | `/api/v1/users/me/membership` | 获取当前会员状态 |
| 会员 | POST | `/api/v1/membership/orders` | 创建会员订单 |
| 会员 | POST | `/api/v1/membership/payment/callback` | 支付回调 |
| 报告 | GET | `/api/v1/users/me/reports/yearly` | 年度报告 |
| 报告 | GET | `/api/v1/users/me/reports/templates` | 报告模板列表 |
| 记录 | GET | `/api/v1/users/me/check-ins/search` | 高级搜索 |
| 记录 | GET | `/api/v1/users/me/check-ins/filter` | 高级筛选 |
| 推荐 | GET | `/api/v1/users/me/recommendations/next-places` | 智能下一站建议 |

---

## 7. 风险提示

- 会员不能影响基础打卡闭环，否则会破坏增长基础。
- 高级模板和报告能力如果先做太重，会拖慢首发节奏，应优先保证会员状态、基础权益判断和年度报告闭环。
- 原图保留和长期备份会带来明显存储成本，需要和价格带一起评估。
- 智能下一站建议如果质量太差，会伤害会员感知，不如先做简单规则版。

---

## 8. 推荐开发顺序

### 第一阶段

- [ ] 会员状态接口
- [ ] App 会员入口
- [ ] 购买与恢复购买

### 第二阶段

- [ ] 高级筛选
- [ ] 历史搜索
- [ ] 原图保留

### 第三阶段

- [ ] 年度足迹报告
- [ ] 高级长图 / H5 模板

### 第四阶段

- [ ] 智能下一站建议
- [ ] Admin 会员数据看板

---

## 9. 关联文档

- [MEMBERSHIP_STRATEGY_去打卡.md](/Users/hao/.openclaw/workspace/zaichang/qudaka/docs/MEMBERSHIP_STRATEGY_%E5%8E%BB%E6%89%93%E5%8D%A1.md)
- [PRODUCT_STRATEGY_去打卡.md](/Users/hao/.openclaw/workspace/zaichang/qudaka/docs/PRODUCT_STRATEGY_%E5%8E%BB%E6%89%93%E5%8D%A1.md)
- [PRD_Phase1_去打卡.md](/Users/hao/.openclaw/workspace/zaichang/qudaka/docs/PRD_Phase1_%E5%8E%BB%E6%89%93%E5%8D%A1.md)
