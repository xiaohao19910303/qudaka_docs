# 去打卡 Phase 1 - P0 技术任务清单

**创建日期**: 2026-03-20
**优先级**: P0 (MVP 必须完成)
**预计工期**: 2-3 周

---

## 任务总览

| ID | 任务 | 负责人 | 状态 | 工期 |
|----|------|--------|------|------|
| P0-1 | 数据库连接与迁移系统 | - | ⏳ Pending | 2 天 |
| P0-2 | Repository 层实现 | - | ⏳ Pending | 5 天 |
| P0-3 | Service 层业务逻辑 | - | ⏳ Pending | 4 天 |
| P0-4 | 认证系统 (JWT) | - | ⏳ Pending | 3 天 |
| P0-5 | 位置验证算法 | - | ⏳ Pending | 2 天 |
| P0-6 | 足迹会话管理 | - | ⏳ Pending | 3 天 |
| P0-7 | 城市点亮统计 | - | ⏳ Pending | 2 天 |

---

## P0-1: 数据库连接与迁移系统

**工期**: 2 天
**依赖**: 无
**优先级**: P0-最高 (其他任务的前提)

### 任务描述

建立 PostgreSQL 数据库连接，实现数据库迁移系统，为 Repository 层提供基础。

### 子任务

#### P0-1.1: 数据库配置
- [ ] 添加数据库配置项 (host, port, user, password, dbname)
- [ ] 支持环境变量配置
- [ ] 实现配置验证

文件: `internal/config/database.go`

#### P0-1.2: PostgreSQL 连接
- [ ] 实现数据库连接池
- [ ] 实现健康检查
- [ ] 实现优雅关闭

文件: `internal/infra/db/postgres.go`

#### P0-1.3: 数据库迁移工具
- [ ] 集成 golang-migrate
- [ ] 创建 migrations 目录结构
- [ ] 编写 Makefile 迁移命令

文件: `migrations/*.sql`

#### P0-1.4: 创建数据库
- [ ] 创建开发数据库
- [ ] 创建测试数据库
- [ ] 编写初始化脚本

### 验收标准

- [ ] 应用可成功连接数据库
- [ ] `make migrate-up` 可执行迁移
- [ ] `make migrate-down` 可回滚
- [ ] 健康检查端点 `/health` 返回数据库状态

### 技术说明

```go
// 示例配置
type DatabaseConfig struct {
    Host            string `env:"DB_HOST" envDefault:"localhost"`
    Port            int    `env:"DB_PORT" envDefault:"5432"`
    User            string `env:"DB_USER" envDefault:"qudaka"`
    Password        string `env:"DB_PASSWORD"`
    DBName          string `env:"DB_NAME" envDefault:"qudaka_dev"`
    SSLMode         string `env:"DB_SSLMODE" envDefault:"disable"`
    MaxOpenConns    int    `env:"DB_MAX_OPEN_CONNS" envDefault:"25"`
    MaxIdleConns    int    `env:"DB_MAX_IDLE_CONNS" envDefault:"5"`
    ConnMaxLifetime time.Duration `env:"DB_CONN_MAX_LIFETIME" envDefault:"5m"`
}
```

---

## P0-2: Repository 层实现

**工期**: 5 天
**依赖**: P0-1 完成
**优先级**: P0-最高

### 任务描述

实现数据访问层，连接数据库，替换所有 Mock 数据。

### 子任务

#### P0-2.1: Repository 接口定义
- [ ] 定义 Repository 接口
- [ ] 定义错误类型

文件: `internal/repository/interface.go`

```go
type PlaceRepository interface {
    FindByID(ctx context.Context, id uint64) (*Place, error)
    FindNearby(ctx context.Context, lat, lng float64, radiusM int, limit int) ([]*Place, error)
    Search(ctx context.Context, keyword string, limit int) ([]*Place, error)
}

type CheckInRepository interface {
    Create(ctx context.Context, record *CheckInRecord) error
    FindByID(ctx context.Context, id uint64) (*CheckInRecord, error)
    FindByUserID(ctx context.Context, userID uint64, limit, offset int) ([]*CheckInRecord, error)
    FindTodayByUserID(ctx context.Context, userID, placeID uint64) (*CheckInRecord, error)
    CountByPlaceID(ctx context.Context, placeID uint64) (int64, error)
}

type FootprintRepository interface {
    CreateSession(ctx context.Context, session *FootprintSession) error
    UpdateSession(ctx context.Context, session *FootprintSession) error
    FindSessionByID(ctx context.Context, id uint64) (*FootprintSession, error)
    FindByUserID(ctx context.Context, userID uint64, limit, offset int) ([]*FootprintSession, error)
    CreatePoint(ctx context.Context, point *FootprintPoint) error
    FindPointsBySessionID(ctx context.Context, sessionID uint64) ([]*FootprintPoint, error)
}

type UserRepository interface {
    Create(ctx context.Context, user *User) error
    FindByID(ctx context.Context, id uint64) (*User, error)
    FindByPhone(ctx context.Context, phone string) (*User, error)
    Update(ctx context.Context, user *User) error
}

type CityLightRepository interface {
    LightCity(ctx context.Context, userID, cityID uint64) error
    GetUserCityLights(ctx context.Context, userID uint64) ([]*CityLight, error)
    GetCityLightCount(ctx context.Context, userID uint64) (int64, error)
}
```

#### P0-2.2: Place Repository
- [ ] 实现 PlaceRepository 接口
- [ ] 实现附近地点查询 (使用 PostGIS 或 Haversine)
- [ ] 实现搜索功能

文件: `internal/repository/postgres_place.go`

#### P0-2.3: CheckIn Repository
- [ ] 实现 CheckInRepository 接口
- [ ] 实现今日打卡查询
- [ ] 实现打卡次数统计

文件: `internal/repository/postgres_checkin.go`

#### P0-2.4: Footprint Repository
- [ ] 实现 FootprintRepository 接口
- [ ] 实现轨迹点存储
- [ ] 实现会话状态管理

文件: `internal/repository/postgres_footprint.go`

#### P0-2.5: User Repository
- [ ] 实现 UserRepository 接口
- [ ] 实现手机号查找
- [ ] 实现用户创建/更新

文件: `internal/repository/postgres_user.go`

#### P0-2.6: CityLight Repository
- [ ] 实现 CityLightRepository 接口
- [ ] 实现城市点亮逻辑
- [ ] 实现点亮统计

文件: `internal/repository/postgres_city_light.go`

### 验收标准

- [ ] 所有 Repository 方法可正常读写数据库
- [ ] 单元测试覆盖率 > 80%
- [ ] 查询性能满足要求 (附近地点 < 100ms)

---

## P0-3: Service 层业务逻辑

**工期**: 4 天
**依赖**: P0-2 完成
**优先级**: P0-高

### 任务描述

实现业务逻辑层，封装核心业务规则。

### 子任务

#### P0-3.1: Service 接口定义
- [ ] 定义 Service 接口
- [ ] 定义业务错误类型

文件: `internal/service/interface.go`

#### P0-3.2: CheckIn Service
- [ ] 实现打卡验证逻辑
- [ ] 实现今日重复打卡检查
- [ ] 实现城市点亮触发
- [ ] 实现打卡次数更新

文件: `internal/service/checkin.go`

```go
type CheckInService interface {
    // 创建打卡，返回验证结果
    CreateCheckIn(ctx context.Context, req *CreateCheckInRequest) (*CheckInResult, error)
    // 获取打卡详情
    GetCheckIn(ctx context.Context, id uint64) (*CheckInRecord, error)
    // 获取用户打卡列表
    GetUserCheckIns(ctx context.Context, userID uint64, limit, offset int) ([]*CheckInRecord, error)
    // 获取今日打卡状态
    GetTodayStatus(ctx context.Context, userID, placeID uint64) (*TodayCheckInStatus, error)
}

type CreateCheckInRequest struct {
    UserID     uint64
    PlaceID    uint64
    Lat        float64
    Lng        float64
    Photos     []string
    Note       string
}

type CheckInResult struct {
    CheckInID       uint64
    Status          string // success|duplicate|too_far
    PlaceName       string
    PlaceTotalTimes int
    NewCityLit      bool
    NewDistrictLit  bool
    ShareToken      string
}
```

#### P0-3.3: Place Service
- [ ] 实现附近地点查询
- [ ] 实现地点搜索
- [ ] 实现地点详情
- [ ] 实现热度计算

文件: `internal/service/place.go`

#### P0-3.4: Footprint Service
- [ ] 实现足迹会话创建
- [ ] 实现轨迹点记录
- [ ] 实现会话暂停/继续/结束
- [ ] 实现里程/时长计算

文件: `internal/service/footprint.go`

#### P0-3.5: Report Service
- [ ] 实现打卡报告生成
- [ ] 实现数据统计
- [ ] 实现分享 Token 生成

文件: `internal/service/report.go`

### 验收标准

- [ ] 所有 Service 方法可正常执行
- [ ] 业务逻辑正确 (特别是重复打卡检查)
- [ ] 单元测试覆盖率 > 85%

---

## P0-4: 认证系统 (JWT)

**工期**: 3 天
**依赖**: P0-2 (User Repository)
**优先级**: P0-最高

### 任务描述

实现用户认证系统，包括 JWT Token 管理和 SMS 验证码。

### 子任务

#### P0-4.1: JWT 工具
- [ ] 实现 JWT Token 生成
- [ ] 实现 JWT Token 验证
- [ ] 实现 Refresh Token 机制

文件: `internal/auth/jwt.go`

```go
type JWTConfig struct {
    AccessSecret  string        `env:"JWT_ACCESS_SECRET"`
    RefreshSecret string        `env:"JWT_REFRESH_SECRET"`
    AccessExpiry  time.Duration `env:"JWT_ACCESS_EXPIRY" envDefault:"15m"`
    RefreshExpiry time.Duration `env:"JWT_REFRESH_EXPIRY" envDefault:"7d"`
}

type JWTToken struct {
    AccessToken  string
    RefreshToken string
    ExpiresAt    time.Time
}
```

#### P0-4.2: Auth Middleware
- [ ] 实现 JWT 认证中间件
- [ ] 实现 Token 刷新中间件
- [ ] 实现用户上下文注入

文件: `internal/middleware/auth.go`

#### P0-4.3: SMS Service (可先用 Mock)
- [ ] 实现短信发送接口
- [ ] 实现验证码生成与验证
- [ ] 实现防刷限制

文件: `internal/service/sms.go`

#### P0-4.4: Auth Handler
- [ ] 实现发送验证码 API
- [ ] 实现登录 API
- [ ] 实现刷新 Token API
- [ ] 实现登出 API

文件: `internal/handler/auth.go`

```go
// POST /api/v1/auth/sms
func (h *AuthHandler) SendSMS(c *gin.Context)

// POST /api/v1/auth/login
func (h *AuthHandler) Login(c *gin.Context)

// POST /api/v1/auth/refresh
func (h *AuthHandler) Refresh(c *gin.Context)

// POST /api/v1/auth/logout
func (h *AuthHandler) Logout(c *gin.Context)
```

#### P0-4.5: 数据库迁移
- [ ] 创建 users 表
- [ ] 创建 sms_codes 表
- [ ] 创建 user_sessions 表

文件: `migrations/001_users.sql`

### 验收标准

- [ ] 登录流程完整
- [ ] Token 可正确验证
- [ ] 受保护 API 需要认证
- [ ] Refresh Token 可刷新

### API 响应示例

```json
// POST /api/v1/auth/login 响应
{
  "code": 0,
  "message": "success",
  "data": {
    "user_id": "123",
    "phone": "138****8000",
    "access_token": "eyJhbGc...",
    "refresh_token": "eyJhbGc...",
    "expires_in": 900
  }
}
```

---

## P0-5: 位置验证算法

**工期**: 2 天
**依赖**: P0-2 (Place Repository)
**优先级**: P0-高

### 任务描述

实现打卡位置验证算法，判断用户是否在有效范围内。

### 子任务

#### P0-5.1: Haversine 距离计算
- [ ] 实现经纬度距离计算
- [ ] 实现误差范围处理

文件: `internal/utils/location.go`

```go
// 计算两点间距离 (米)
func HaversineDistance(lat1, lng1, lat2, lng2 float64) float64

// 判断是否在有效范围内
func IsWithinRange(userLat, userLng, placeLat, placeLng float64, rangeMeters float64) bool
```

#### P0-5.2: 验证策略
- [ ] 定义不同地点类型的验证半径
  - 景点/公园：100m
  - 图书馆/展馆：50m
  - 咖啡馆/商店：30m
- [ ] 实现验证策略配置

文件: `internal/config/checkin.go`

#### P0-5.3: 验证 Service
- [ ] 实现验证逻辑
- [ ] 实现误差处理 (GPS 漂移)
- [ ] 实现多次验证 (可选)

文件: `internal/service/checkin_verify.go`

#### P0-5.4: 集成测试
- [ ] 编写验证逻辑测试
- [ ] 测试边界情况

### 验收标准

- [ ] 距离计算准确 (误差 < 5m)
- [ ] 可有效判断是否在范围内
- [ ] 可处理 GPS 漂移情况

### 技术说明

```go
// 验证半径配置
type CheckInConfig struct {
    // 默认验证半径 (米)
    DefaultRadiusMeters float64 `env:"CHECKIN_DEFAULT_RADIUS" envDefault:"100"`

    // 不同类别的验证半径
    CategoryRadius map[string]float64
    // 公园：100m, 图书馆：50m, 咖啡店：30m

    // 允许的最大误差
    MaxErrorMarginMeters float64 `env:"CHECKIN_MAX_ERROR" envDefault:"20"`
}
```

---

## P0-6: 足迹会话管理

**工期**: 3 天
**依赖**: P0-2 (Footprint Repository)
**优先级**: P0-高

### 任务描述

实现足迹会话的完整生命周期管理。

### 子任务

#### P0-6.1: 数据模型补充
- [ ] 创建 FootprintSession 模型
- [ ] 创建 FootprintPoint 模型
- [ ] 创建数据库迁移

文件: `internal/model/footprint.go`

```go
type FootprintSession struct {
    BaseModel
    UserID        uint64    `gorm:"not null;index"`
    Title         string    `gorm:"type:text"`
    Mode          string    `gorm:"type:text;not null;default:'walk'"` // walk|run
    Status        string    `gorm:"type:text;not null;default:'recording'"` // recording|paused|completed
    StartedAt     time.Time `gorm:"type:timestamptz"`
    PausedAt      *time.Time
    EndedAt       *time.Time
    DistanceMeters int      `gorm:"not null;default:0"`
    DurationSeconds int     `gorm:"not null;default:0"`
    RouteSummary    string  `gorm:"type:text"`
    CoverTitle      string  `gorm:"type:text"`
    SyncStatus      string  `gorm:"type:text;not null;default:'pending'"` // pending|synced|failed
    VideoStatus     string  `gorm:"type:text;not null;default:'pending'"` // pending|generating|ready|failed
    VideoURL        string  `gorm:"type:text"`
}

type FootprintPoint struct {
    BaseModel
    SessionID   uint64    `gorm:"not null;index"`
    Lat         float64   `gorm:"type:double precision;not null"`
    Lng         float64   `gorm:"type:double precision;not null"`
    Altitude    float64   `gorm:"type:double precision"`
    Speed       float64   `gorm:"type:double precision"`
    RecordedAt  time.Time `gorm:"type:timestamptz;not null;index"`
}
```

#### P0-6.2: 会话管理 API
- [ ] 创建会话 API
- [ ] 暂停/继续 API
- [ ] 结束会话 API
- [ ] 上传轨迹点 API

文件: `internal/handler/footprint.go`

```go
// POST /api/v1/footprints/sessions
func (h *FootprintHandler) CreateSession(c *gin.Context)

// PATCH /api/v1/footprints/sessions/:id/pause
func (h *FootprintHandler) PauseSession(c *gin.Context)

// PATCH /api/v1/footprints/sessions/:id/resume
func (h *FootprintHandler) ResumeSession(c *gin.Context)

// PATCH /api/v1/footprints/sessions/:id/end
func (h *FootprintHandler) EndSession(c *gin.Context)

// POST /api/v1/footprints/sessions/:id/points
func (h *FootprintHandler) UploadPoints(c *gin.Context)
```

#### P0-6.3: 轨迹处理 Service
- [ ] 实现轨迹点去重
- [ ] 实现里程累计计算
- [ ] 实现轨迹简化 (减少存储)
- [ ] 实现路线摘要生成

文件: `internal/service/footprint_track.go`

#### P0-6.4: 后台记录支持
- [ ] 设计后台记录机制
- [ ] 实现批量上传接口
- [ ] 实现离线缓存策略

### 验收标准

- [ ] 可创建/暂停/继续/结束会话
- [ ] 轨迹点可正确存储
- [ ] 里程/时长计算准确
- [ ] 支持批量上传轨迹点

### API 响应示例

```json
// POST /api/v1/footprints/sessions/:id/points
{
  "code": 0,
  "message": "success",
  "data": {
    "session_id": "123",
    "uploaded_count": 50,
    "total_distance_m": 1250,
    "duration_seconds": 900
  }
}
```

---

## P0-7: 城市点亮统计

**工期**: 2 天
**依赖**: P0-2 (CityLight Repository), P0-3 (CheckIn Service)
**优先级**: P0-高

### 任务描述

实现城市/城区点亮逻辑和统计 API。

### 子任务

#### P0-7.1: 数据模型补充
- [ ] 完善 CityLight 模型
- [ ] 创建 District 模型
- [ ] 创建数据库迁移

文件: `internal/model/city_light.go`

```go
type UserCityLight struct {
    BaseModel
    UserID      uint64    `gorm:"not null;index"`
    CityID      uint64    `gorm:"not null;index"`
    DistrictID  uint64    `gorm:"not null;index"`
    CheckInCount int      `gorm:"not null;default:1"`
    FirstCheckInAt time.Time
    LastCheckInAt  time.Time
}

// 统计视图
type UserCityStats struct {
    UserID          uint64
    TotalCities     int64
    TotalDistricts  int64
    TotalPlaces     int64
    TotalCheckIns   int64
    TopPlaces       []PlaceStats
}
```

#### P0-7.2: 点亮逻辑 Service
- [ ] 实现打卡时触发点亮
- [ ] 实现点亮状态查询
- [ ] 实现点亮统计

文件: `internal/service/city_light.go`

```go
type CityLightService interface {
    // 打卡成功后触发点亮
    OnCheckInSuccess(ctx context.Context, userID, placeID uint64) error
    // 获取用户点亮城市数
    GetCityCount(ctx context.Context, userID uint64) (int64, error)
    // 获取用户点亮城区数
    GetDistrictCount(ctx context.Context, userID uint64) (int64, error)
    // 获取点亮详情
    GetLightDetails(ctx context.Context, userID uint64) (*LightDetails, error)
}
```

#### P0-7.3: 统计 API
- [ ] 实现打卡地图 API
- [ ] 实现个人统计 API
- [ ] 实现高频地点 API

文件: `internal/handler/stats.go`

```go
// GET /api/v1/users/me/check-in-map
func (h *StatsHandler) GetCheckInMap(c *gin.Context)

// GET /api/v1/users/me/stats
func (h *StatsHandler) GetUserStats(c *gin.Context)

// GET /api/v1/users/me/place-stats
func (h *StatsHandler) GetPlaceStats(c *gin.Context)
```

#### P0-7.4: 报告生成
- [ ] 实现分享报告数据生成
- [ ] 实现报告缓存

文件: `internal/service/report.go`

### 验收标准

- [ ] 打卡后城市/城区正确点亮
- [ ] 统计数据准确
- [ ] API 响应时间 < 200ms

### API 响应示例

```json
// GET /api/v1/users/me/check-in-map
{
  "code": 0,
  "message": "success",
  "data": {
    "total_cities": 3,
    "total_districts": 7,
    "total_places": 18,
    "total_check_ins": 28,
    "cities": [
      {
        "city_id": 1,
        "city_name": "上海",
        "districts": [
          {"district_id": 1, "district_name": "浦东新区", "check_in_count": 8},
          {"district_id": 2, "district_name": "黄浦区", "check_in_count": 5}
        ]
      }
    ],
    "top_places": [
      {"place_id": 1, "place_name": "上海图书馆", "count": 4},
      {"place_id": 2, "place_name": "世纪公园", "count": 3}
    ]
  }
}
```

---

## 任务依赖关系

```
P0-1 (数据库)
    └── P0-2 (Repository)
            ├── P0-3 (Service)
            │       ├── P0-5 (位置验证)
            │       ├── P0-6 (足迹管理)
            │       └── P0-7 (城市点亮)
            ├── P0-4 (认证系统)
            └── P0-6 (足迹 Repository)
```

---

## 开发顺序建议

### 第 1 周
1. **P0-1**: 数据库连接与迁移 (2 天)
2. **P0-2**: Repository 层开始 (3 天)

### 第 2 周
1. **P0-2**: Repository 层完成 (2 天)
2. **P0-3**: Service 层开始 (3 天)

### 第 3 周
1. **P0-4**: 认证系统 (2 天)
2. **P0-5**: 位置验证 (1 天)
3. **P0-6**: 足迹管理 (2 天)
4. **P0-7**: 城市点亮 (1 天)
5. **集成测试与修复** (1 天)

---

## 验收标准汇总

### 代码质量
- [ ] 所有 P0 任务完成
- [ ] 单元测试覆盖率 > 80%
- [ ] 无严重 Bug

### 功能完整
- [ ] 用户可登录注册
- [ ] 用户可完成真实打卡
- [ ] 位置验证准确
- [ ] 城市点亮正确
- [ ] 足迹可记录

### 性能要求
- [ ] API 响应时间 P95 < 500ms
- [ ] 数据库查询 < 100ms
- [ ] 并发支持 > 100 QPS

---

## 风险与缓解

| 风险 | 影响 | 概率 | 缓解措施 |
|------|------|------|----------|
| 数据库设计变更 | 高 | 中 | 保留迁移回滚能力 |
| 位置验证不准确 | 高 | 中 | 预留误差范围，可配置 |
| 轨迹存储过大 | 中 | 中 | 实现轨迹简化算法 |
| JWT 安全问题 | 高 | 低 | 使用成熟库，定期更新 |

---

**下一步**:

1. 分配开发人员到各任务
2. 创建 Git 分支策略
3. 设置 CI/CD 流程
4. 开始 P0-1 实施
