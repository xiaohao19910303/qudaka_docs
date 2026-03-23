# 去打卡 (Go Checkpoint) - 系统架构设计

**版本**: v1.0
**日期**: 2026-03-20
**状态**: 生产就绪

---

## 概述

去打卡是一个基于真实位置验证的打卡应用，让用户在景点、公园、图书馆、展馆等场所完成打卡，并将照片、文字和足迹沉淀在个人空间，生成可分享的长图和 H5 报告。

### 产品定位

- **核心价值**: 真实到场验证，"我真的来过这里"
- **目标用户**: 喜欢旅行、参观、探索的年轻人
- **差异化**: 不是泛社交平台，而是个人打卡记录工具

---

## 系统组件

### 客户端 (Client)

#### 技术栈
- **框架**: Flutter 3.x
- **平台**: iOS, Android, Web
- **状态管理**: Riverpod
- **架构**: Clean Architecture + Feature-first

#### 目录结构
```
qudaka-app/
├── lib/
│   ├── core/                    # 核心层
│   │   ├── constants/           # 常量定义
│   │   ├── errors/              # 错误处理
│   │   ├── network/             # 网络层
│   │   │   ├── api_client.dart  # HTTP 客户端
│   │   │   ├── endpoints.dart   # API 端点
│   │   │   └── interceptors.dart # 拦截器
│   │   ├── theme/               # 主题系统
│   │   │   ├── colors.dart      # 颜色系统
│   │   │   ├── typography.dart  # 排版系统
│   │   │   └── spacing.dart     # 间距系统
│   │   └── utils/               # 工具函数
│   ├── features/                # 功能模块
│   │   ├── auth/                # 认证模块
│   │   │   ├── data/
│   │   │   ├── domain/
│   │   │   └── presentation/
│   │   ├── checkin/             # 打卡模块
│   │   ├── footprint/           # 足迹模块
│   │   ├── location/            # 定位模块
│   │   ├── map/                 # 地图模块
│   │   ├── profile/             # 个人模块
│   │   ├── report/              # 报告模块
│   │   └── share/               # 分享模块
│   ├── injection.dart           # 依赖注入
│   └── main.dart                # 入口
├── test/                        # 测试目录
└── pubspec.yaml                 # 依赖配置
```

#### 核心功能
1. 登录/注册 (手机号 + 验证码)
2. 定位授权
3. 地图找点
4. 地点详情
5. 打卡验证
6. 照片上传
7. 个人空间
8. 城市地图
9. 分享长图/H5

---

### 后端 (Backend)

#### 技术栈
- **语言**: Go 1.21+
- **框架**: Gin 1.x
- **数据库**: PostgreSQL 15
- **ORM**: GORM
- **缓存**: Redis 7
- **配置**: Viper
- **验证**: Validator

#### 目录结构
```
qudaka-backend/
├── cmd/
│   └── server/
│       └── main.go              # 入口
├── internal/
│   ├── config/                  # 配置
│   ├── handler/                 # HTTP 处理器
│   ├── service/                 # 业务逻辑
│   ├── repository/              # 数据访问
│   ├── model/                   # 数据模型
│   ├── middleware/              # 中间件
│   ├── dto/                     # 数据传输对象
│   └── utils/                   # 工具函数
├── pkg/                         # 公共包
├── migrations/                  # 数据库迁移
├── go.mod
└── go.sum
```

#### API 设计

##### 认证模块
| 方法 | 端点 | 描述 | 认证 |
|------|------|------|------|
| POST | /api/v1/auth/sms | 发送验证码 | 无 |
| POST | /api/v1/auth/login | 登录 | 无 |
| POST | /api/v1/auth/refresh | 刷新 Token | 需要 |
| POST | /api/v1/auth/logout | 登出 | 需要 |

##### 用户模块
| 方法 | 端点 | 描述 | 认证 |
|------|------|------|------|
| GET | /api/v1/user/profile | 获取用户信息 | 需要 |
| PUT | /api/v1/user/profile | 更新用户信息 | 需要 |
| GET | /api/v1/user/stats | 获取用户统计 | 需要 |

##### 地点模块
| 方法 | 端点 | 描述 | 认证 |
|------|------|------|------|
| GET | /api/v1/places | 获取地点列表 | 需要 |
| GET | /api/v1/places/:id | 获取地点详情 | 需要 |
| GET | /api/v1/places/nearby | 获取附近地点 | 需要 |
| POST | /api/v1/places | 创建地点 (管理员) | 管理员 |

##### 打卡模块
| 方法 | 端点 | 描述 | 认证 |
|------|------|------|------|
| POST | /api/v1/checkins | 创建打卡 | 需要 |
| GET | /api/v1/checkins | 获取打卡列表 | 需要 |
| GET | /api/v1/checkins/:id | 获取打卡详情 | 需要 |
| PUT | /api/v1/checkins/:id | 更新打卡 | 需要 |
| DELETE | /api/v1/checkins/:id | 删除打卡 | 需要 |
| GET | /api/v1/checkins/user/:userId | 获取用户打卡 | 需要 |

##### 足迹模块
| 方法 | 端点 | 描述 | 认证 |
|------|------|------|------|
| POST | /api/v1/footprints | 开启足迹 | 需要 |
| GET | /api/v1/footprints/:id | 获取足迹详情 | 需要 |
| PUT | /api/v1/footprints/:id/stop | 停止足迹 | 需要 |
| GET | /api/v1/footprints/history | 历史足迹 | 需要 |

##### 城市模块
| 方法 | 端点 | 描述 | 认证 |
|------|------|------|------|
| GET | /api/v1/cities | 获取城市列表 | 需要 |
| GET | /api/v1/cities/:id/stats | 获取城市统计 | 需要 |
| GET | /api/v1/cities/unlocked | 已点亮城市 | 需要 |

##### 分享模块
| 方法 | 端点 | 描述 | 认证 |
|------|------|------|------|
| POST | /api/v1/share/report | 生成报告 | 需要 |
| GET | /api/v1/share/report/:id | 获取报告 | 需要 |
| POST | /api/v1/share/image | 生成长图 | 需要 |

---

### 管理后台 (Admin)

#### 技术栈
- **框架**: React 18 + TypeScript
- **UI 库**: Ant Design 5.x
- **状态管理**: Zustand
- **请求库**: Axios + React Query

#### 功能模块
1. **仪表盘**: 核心指标、用户增长、打卡统计
2. **用户管理**: 用户列表、用户详情、封禁管理
3. **地点管理**: 地点 CRUD、地点审核
4. **内容管理**: 打卡内容审核、举报处理
5. **数据统计**: 用户行为、功能使用、转化漏斗
6. **系统设置**: 配置管理、权限管理、操作日志

---

### H5 分享页

#### 技术栈
- **框架**: Next.js 14
- **样式**: Tailwind CSS
- **部署**: Vercel

#### 页面
1. 打卡报告 H5
2. 城市点亮 H5
3. 足迹回顾 H5

---

## 数据库设计

### ER 图

```
┌─────────────┐       ┌─────────────┐
│    users    │       │    cities   │
├─────────────┤       ├─────────────┤
│ id          │       │ id          │
│ phone       │       │ name        │
│ avatar      │       │ province    │
│ nickname    │       │ checkin_count│
│ created_at  │       │ created_at  │
└─────────────┘       └─────────────┘
       │                      │
       │                      │
       ▼                      ▼
┌─────────────┐       ┌─────────────┐
│   checkins  │       │user_cities  │
├─────────────┤       ├─────────────┤
│ id          │       │ user_id     │
│ user_id     │       │ city_id     │
│ place_id    │       │ unlocked_at │
│ place_type  │       └─────────────┘
│ photos      │
│ note        │
│ location    │
│ status      │
│ created_at  │
└─────────────┘
       │
       ▼
┌─────────────┐
│   places    │
├─────────────┤
│ id          │
│ name        │
│ type        │
│ city_id     │
│ address     │
│ latitude    │
│ longitude   │
│ photos      │
│ status      │
│ created_at  │
└─────────────┘

┌─────────────┐
│  footprints │
├─────────────┤
│ id          │
│ user_id     │
│ title       │
│ start_time  │
│ end_time    │
│ route_data  │
│ cover_image │
│ status      │
│ created_at  │
└─────────────┘
```

### 表结构

#### users (用户表)
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    phone VARCHAR(20) UNIQUE NOT NULL,
    avatar VARCHAR(512),
    nickname VARCHAR(50),
    gender SMALLINT DEFAULT 0,
    birthday DATE,
    city_id UUID REFERENCES cities(id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### places (地点表)
```sql
CREATE TABLE places (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(200) NOT NULL,
    type VARCHAR(50) NOT NULL,
    city_id UUID REFERENCES cities(id),
    address VARCHAR(512),
    latitude DECIMAL(10, 8) NOT NULL,
    longitude DECIMAL(11, 8) NOT NULL,
    radius INTEGER DEFAULT 100,
    photos TEXT[],
    description TEXT,
    status SMALLINT DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### checkins (打卡表)
```sql
CREATE TABLE checkins (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    place_id UUID REFERENCES places(id),
    place_type VARCHAR(50),
    photos TEXT[],
    note TEXT,
    location_latitude DECIMAL(10, 8),
    location_longitude DECIMAL(11, 8),
    distance INTEGER,
    status SMALLINT DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(user_id, place_id, DATE(created_at))
);
```

#### footprints (足迹表)
```sql
CREATE TABLE footprints (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    title VARCHAR(100),
    route_data JSONB,
    cover_image VARCHAR(512),
    duration INTEGER,
    distance INTEGER,
    start_time TIMESTAMP,
    end_time TIMESTAMP,
    status SMALLINT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### cities (城市表)
```sql
CREATE TABLE cities (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) NOT NULL,
    province VARCHAR(100),
    center_latitude DECIMAL(10, 8),
    center_longitude DECIMAL(11, 8),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### user_cities (用户城市点亮表)
```sql
CREATE TABLE user_cities (
    user_id UUID REFERENCES users(id),
    city_id UUID REFERENCES cities(id),
    checkin_count INTEGER DEFAULT 0,
    unlocked_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (user_id, city_id)
);
```

---

## 基础设施

### 云服务架构 (AWS)

```
                          ┌─────────────┐
                          │  CloudFront │
                          │     CDN     │
                          └──────┬──────┘
                                 │
                    ┌────────────┴────────────┐
                    │                         │
              ┌─────▼─────┐            ┌─────▼─────┐
              │    ALB    │            │    S3     │
              │  (Load    │            │  (Static  │
              │ Balancer) │            │  Assets)  │
              └─────┬─────┘            └───────────┘
                    │
         ┌──────────┼──────────┐
         │          │          │
   ┌─────▼─────┐ ┌──▼──────┐ ┌─▼───────────┐
   │   ECS     │ │   ECS   │ │    ECS      │
   │  (API 1)  │ │(API 2)  │ │  (Worker)   │
   └─────┬─────┘ └───┬─────┘ └──────┬──────┘
         │           │              │
         └───────────┼──────────────┘
                     │
         ┌───────────┼──────────────┐
         │           │              │
   ┌─────▼─────┐ ┌──▼──────┐ ┌─────▼─────┐
   │   RDS     │ │ElastiCache│ │   MSK     │
   │(PostgreSQL│ │ (Redis) │ │  (Kafka)  │
   └───────────┘ └─────────┘ └───────────┘
```

### 服务清单

| 服务 | 用途 | 配置 |
|------|------|------|
| CloudFront | CDN 加速 | - |
| ALB | 负载均衡 | - |
| ECS/Fargate | API 服务 | 2 vCPU, 4GB |
| RDS | PostgreSQL | db.t3.medium |
| ElastiCache | Redis 缓存 | cache.t3.micro |
| S3 | 对象存储 | - |
| MSK | 消息队列 | - |

### CI/CD 流程

```yaml
# GitHub Actions
name: Deploy

on:
  push:
    branches: [main]

jobs:
  build-backend:
    runs-on: ubuntu-latest
    steps:
      - checkout
      - setup go
      - build
      - test
      - docker build
      - push to ECR

  build-flutter:
    runs-on: ubuntu-latest
    steps:
      - checkout
      - setup flutter
      - build ios
      - build android
      - upload artifacts

  deploy:
    needs: [build-backend, build-flutter]
    runs-on: ubuntu-latest
    steps:
      - deploy to ECS
      - run migrations
      - health check
```

---

## 监控与日志

### 监控指标

| 指标 | 工具 | 告警阈值 |
|------|------|----------|
| API 响应时间 | Prometheus | P99 > 500ms |
| 错误率 | Prometheus | > 1% |
| CPU 使用率 | CloudWatch | > 80% |
| 内存使用率 | CloudWatch | > 85% |
| 数据库连接 | RDS | > 80% |
| 磁盘使用率 | CloudWatch | > 75% |

### 日志收集

- **应用日志**: JSON 格式，输出到 stdout
- **访问日志**: Nginx/AWS ALB 日志
- **数据库日志**: Slow query log
- **集中日志**: ELK Stack / CloudWatch Logs

---

## 安全设计

### 认证授权

- **JWT Token**: Access Token (15 分钟) + Refresh Token (7 天)
- **权限控制**: RBAC 基于角色的访问控制
- **API 签名**: 请求参数签名验证

### 数据安全

- **传输加密**: HTTPS/TLS 1.3
- **存储加密**: AES-256
- **敏感数据**: 手机号加密存储

### 防护措施

| 防护 | 方案 |
|------|------|
| DDoS | AWS Shield |
| WAF | AWS WAF |
| SQL 注入 | 参数化查询 |
| XSS | 输入过滤 |
| CSRF | Token 验证 |
| 重放攻击 | 时间戳 + 签名 |

---

## 技术风险

| 风险 | 影响 | 概率 | 缓解措施 |
|------|------|------|----------|
| 定位精度不足 | 高 | 中 | GPS+WiFi+ 基站融合定位，增加误差提示 |
| 高并发打卡 | 高 | 低 | Redis 缓存、消息队列削峰 |
| 照片存储成本 | 中 | 中 | 图片压缩、CDN 优化、冷存储 |
| 刷分作弊 | 高 | 高 | 设备指纹、行为分析、人工审核 |
| 第三方依赖 | 中 | 低 | 多云策略、降级方案 |

---

## 任务分配

### ProductManager
- [ ] 完善 Phase 1 PRD 文档
- [ ] 定义核心功能的验收标准
- [ ] 创建用户故事地图
- [ ] 准备 Phase 2 需求规划

### UIUXDesigner
- [ ] 完成 Figma 设计稿
- [ ] 输出切图和开发资源
- [ ] 创建设计系统组件库
- [ ] 进行可用性测试

### FlutterDeveloper
- [ ] 搭建 Flutter 项目框架
- [ ] 实现认证模块
- [ ] 实现地图和定位模块
- [ ] 实现打卡功能
- [ ] 实现个人空间
- [ ] 编写单元测试

### BackendDeveloper
- [ ] 搭建 Go 项目框架
- [ ] 实现认证 API
- [ ] 实现用户 API
- [ ] 实现地点 API
- [ ] 实现打卡 API
- [ ] 实现足迹 API
- [ ] 数据库设计和迁移

### AdminDeveloper
- [ ] 搭建 React 管理后台
- [ ] 实现用户管理
- [ ] 实现地点管理
- [ ] 实现数据看板

### DevOps
- [ ] 配置 AWS 基础设施
- [ ] 搭建 CI/CD 流水线
- [ ] 配置监控系统
- [ ] 配置告警通知

### QAEngineer
- [ ] 编写测试计划
- [ ] 编写测试用例
- [ ] 搭建自动化测试框架
- [ ] 执行功能测试
- [ ] 执行性能测试

### SecurityEngineer
- [ ] 进行威胁建模
- [ ] 代码安全审计
- [ ] 渗透测试
- [ ] 安全加固

---

## 里程碑计划

### Phase 1 - MVP (6 周)
- 周 1-2: 项目搭建、认证模块
- 周 3-4: 核心打卡功能
- 周 5: 个人空间、分享
- 周 6: 测试、修复、上线

### Phase 2 - 增强 (4 周)
- 足迹功能
- 城市点亮
- 数据报告

### Phase 3 - 增长 (4 周)
- 邀请机制
- 打卡挑战
- 数据分析

---

## 决策记录

### 架构决策

1. **选择 Flutter 而非原生**
   - 原因：跨平台开发效率高，代码复用率>80%
   - 权衡：部分平台特性需要插件支持

2. **选择 Go 而非 Node.js**
   - 原因：性能更好，并发能力强
   - 权衡：开发效率略低，但代码质量更高

3. **选择 PostgreSQL 而非 MySQL**
   - 原因：地理空间查询 (PostGIS)、JSONB 支持
   - 权衡：学习曲线略高

### 技术选型

| 领域 | 选择 | 备选 |
|------|------|------|
| 移动框架 | Flutter | React Native |
| 后端语言 | Go | Node.js |
| 数据库 | PostgreSQL | MySQL |
| 缓存 | Redis | Memcached |
| 消息队列 | Kafka | RabbitMQ |
| 监控 | Prometheus | Datadog |

---

## 附录

### API 响应格式

```json
{
  "code": 0,
  "message": "success",
  "data": {},
  "meta": {
    "request_id": "uuid",
    "timestamp": 1234567890
  }
}
```

### 错误码定义

| 错误码 | 描述 |
|--------|------|
| 0 | 成功 |
| 1001 | 认证失败 |
| 1002 | Token 过期 |
| 2001 | 参数错误 |
| 3001 | 资源不存在 |
| 4001 | 权限不足 |
| 5001 | 服务器内部错误 |
