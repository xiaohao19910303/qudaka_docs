# 冷启裂变活动 API 文档

## 概述

本文档描述了 QudaKa 冷启裂变活动功能的后端 API 设计。

## Base URL

```
https://api.qudaka.com/api/v1
```

## 通用响应格式

```json
{
  "code": 0,
  "message": "success",
  "data": { ... }
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| code | int | 0=成功，非0=失败 |
| message | string | 提示信息 |
| data | object | 响应数据 |

---

## 1. 邀请裂变系统

### 1.1 生成邀请码

生成当前用户的唯一邀请码。

**Endpoint:** `POST /invites/generate`

**Headers:**
```
Authorization: Bearer <token>
```

**Response:**
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "code": "a1b2c3d4",
    "url": "https://qudaka.com/download?invite_code=a1b2c3d4"
  }
}
```

---

### 1.2 绑定邀请关系

新用户注册时绑定邀请关系，双方获得奖励。

**Endpoint:** `POST /invites/bind`

**Headers:**
```
Authorization: Bearer <token>
```

**Request Body:**
```json
{
  "code": "邀请码",
  "phone": "被邀请人手机号（可选）"
}
```

**Response:**
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "inviter_id": 123,
    "invitee_id": 456,
    "bind_at": "2026-03-20T10:00:00+08:00",
    "reward_days": 3
  }
}
```

**错误码:**
- 1: 邀请码不存在
- 2: 邀请码已被使用
- 3: 不能绑定自己的邀请码

---

### 1.3 发放奖励

后台或定时任务调用，发放邀请奖励。

**Endpoint:** `POST /invites/reward`

**Request Body:**
```json
{
  "invite_id": 1,
  "user_id": 123,
  "days": 3,
  "reason": "inviter_bind"
}
```

**Response:**
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "invite_id": 1,
    "user_id": 123,
    "days": 3
  }
}
```

---

### 1.4 邀请记录查询

查询当前用户的邀请记录。

**Endpoint:** `GET /users/me/invites`

**Headers:**
```
Authorization: Bearer <token>
```

**Response:**
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "items": [
      {
        "code": "a1b2c3d4",
        "invitee_id": 456,
        "invitee_phone": "138****8888",
        "bind_at": "2026-03-20T10:00:00+08:00",
        "reward_days": 3,
        "is_rewarded": true,
        "created_at": "2026-03-20T09:00:00+08:00"
      }
    ]
  }
}
```

---

## 2. 城市成就系统

### 2.1 城市成就列表

获取所有城市成就定义。

**Endpoint:** `GET /achievements/cities`

**Response:**
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "items": [
      {
        "id": 1,
        "city_id": 1,
        "city_name": "北京",
        "required": 5,
        "title": "北京打卡达人",
        "description": "解锁北京5个地点",
        "badge_url": "https://example.com/badges/beijing.png",
        "reward_days": 3
      }
    ]
  }
}
```

---

### 2.2 我的成就

获取当前用户的成就解锁进度。

**Endpoint:** `GET /users/me/achievements`

**Headers:**
```
Authorization: Bearer <token>
```

**Response:**
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "total_unlocked": 3,
    "items": [
      {
        "id": 1,
        "achievement_id": 1,
        "city_id": 1,
        "city_name": "北京",
        "progress": 5,
        "required": 5,
        "is_unlocked": true,
        "unlocked_at": "2026-03-20T10:00:00+08:00",
        "reward_days": 3,
        "reward_claimed": false
      }
    ]
  }
}
```

---

### 2.3 生成成就海报

生成点亮城市成就海报。

**Endpoint:** `POST /users/me/achievements/posters`

**Headers:**
```
Authorization: Bearer <token>
```

**Request Body:**
```json
{
  "city_id": 1,
  "progress": 5
}
```

**Response:**
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "poster_url": "https://example.com/posters/user123_beijing.png"
  }
}
```

---

## 3. 打卡挑战赛

### 3.1 活动列表

获取所有进行中的活动。

**Endpoint:** `GET /campaigns`

**Response:**
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "items": [
      {
        "id": 1,
        "name": "春日打卡挑战赛 - 北京站",
        "slug": "spring-beijing-2026",
        "type": "check_in_challenge",
        "title": "春日打卡挑战赛 - 北京站",
        "description": "首都打卡地标，等你来挑战！",
        "start_time": "2026-03-21T00:00:00+08:00",
        "end_time": "2026-03-27T23:59:59+08:00",
        "city_id": 1,
        "city_name": "北京",
        "cover_url": "https://example.com/covers/beijing.png",
        "target_count": 5,
        "reward_desc": "完成挑战获得7天会员",
        "status": "active"
      }
    ]
  }
}
```

---

### 3.2 活动详情

获取单个活动的详细信息。

**Endpoint:** `GET /campaigns/:slug`

**Response:**
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "id": 1,
    "name": "春日打卡挑战赛 - 北京站",
    "slug": "spring-beijing-2026",
    "type": "check_in_challenge",
    "title": "春日打卡挑战赛 - 北京站",
    "description": "首都打卡地标，等你来挑战！",
    "rules": "{\"min_places\": 5, \"city_only\": true}",
    "start_time": "2026-03-21T00:00:00+08:00",
    "end_time": "2026-03-27T23:59:59+08:00",
    "city_id": 1,
    "city_name": "北京",
    "cover_url": "https://example.com/covers/beijing.png",
    "target_count": 5,
    "reward_desc": "完成挑战获得7天会员",
    "status": "active"
  }
}
```

---

### 3.3 用户活动进度

获取用户参与某活动的进度。

**Endpoint:** `GET /users/me/campaigns/:id`

**Headers:**
```
Authorization: Bearer <token>
```

**Response:**
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "campaign_id": 1,
    "progress": 3,
    "target": 5,
    "is_completed": false,
    "completed_at": null,
    "reward_claimed": false
  }
}
```

---

## 数据库表

### 核心表

| 表名 | 说明 |
|------|------|
| invite_codes | 邀请码表 |
| invite_rewards | 邀请奖励记录 |
| city_achievements | 城市成就定义 |
| user_achievements | 用户成就记录 |
| campaigns | 活动配置 |
| user_campaigns | 用户参与活动记录 |

---

## 错误码

| code | 说明 |
|------|------|
| 0 | 成功 |
| 1 | 通用错误 |
| 404 | 资源不存在 |
| 409 | 冲突（如邀请码已使用） |
| 500 | 服务器错误 |
