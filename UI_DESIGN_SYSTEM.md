# UI/UX 设计系统文档 - 去打卡 (Go Checkpoint)

## 设计概述

### 设计理念

"去打卡"的设计哲学是**温暖、自然、有成就感**。用户去真实场所（景点、公园、图书馆、展馆）完成打卡，设计需要传达：

- **自然感** - 使用大地色系、有机形态
- **轻量感** - 界面简洁、操作流畅
- **成就感** - 打卡成功时的视觉奖励、城市点亮的满足感
- **私密性** - 记录属于用户自己，非社交平台

### 设计原则

1. **移动优先** - 针对 iOS/Android 手机优化
2. **无障碍** - WCAG 2.1 AA 标准
3. **一致性** - 统一的设计语言和组件
4. **响应式** - 适配各种屏幕尺寸
5. **性能** - 快速加载、流畅动画

---

## 设计系统

### 颜色系统

#### 品牌色

| 名称 | Hex | RGB | 使用场景 |
|------|-----|-----|----------|
| Brand Primary | `#166534` | 22, 101, 52 | 主按钮、激活状态、品牌元素 |
| Brand Strong | `#0f4d29` | 15, 77, 41 | 强调文字、深色背景 |
| Brand Soft | `#dff2dd` | 223, 242, 221 | 背景装饰、软性元素 |
| Brand Light | `#eff8ee` | 239, 248, 238 | 浅色背景 |

#### 中性色

| 名称 | Hex | 使用场景 |
|------|-----|----------|
| Ink | `#172033` | 主标题、重要文字 |
| Muted | `#64748b` | 次要文字、说明 |
| Line | `#e7dcc8` | 边框、分隔线 |
| BG | `#f3efe7` | 页面背景 |
| Paper | `#fffdf8` | 卡片背景 |

#### 功能色

| 名称 | Hex | 使用场景 |
|------|-----|----------|
| Success | `#15803d` | 成功状态、完成 |
| Warning | `#d97706` | 警告、提醒 |
| Danger | `#dc2626` | 错误、删除 |
| Accent | `#d97706` | 强调、高亮 |

#### 渐变色

```css
/* 品牌渐变 - 主按钮 */
background: linear-gradient(135deg, #166534 0%, #2f855a 100%);

/* 背景装饰渐变 */
background: radial-gradient(circle at top left, rgba(217, 119, 6, 0.16), transparent 28%),
            radial-gradient(circle at bottom right, rgba(22, 101, 52, 0.18), transparent 32%);

/* 打卡按钮渐变 */
background: linear-gradient(145deg, #22c55e 0%, #15803d 50%, #0f4d29 100%);
```

---

### 排版系统

#### 字体栈

```css
font-family: "SF Pro Display", "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", sans-serif;
```

#### 字号 scale

| 名称 | 字号 | 字重 | 行高 | 使用场景 |
|------|------|------|------|----------|
| H1 | 30px | 700 | 1.15 | 页面大标题 |
| H2 | 24px | 700 | 1.2 | 卡片标题 |
| H3 | 20px | 600 | 1.3 | 区块标题 |
| H4 | 18px | 600 | 1.4 | 小组标题 |
| Body Large | 16px | 400 | 1.5 | 正文 |
| Body | 15px | 400 | 1.5 | 常规文字 |
| Body Small | 14px | 400 | 1.6 | 辅助说明 |
| Caption | 13px | 400 | 1.5 | 标注 |
| Micro | 12px | 700 | 1.4 | 标签、徽章 |
| Tiny | 11px | 800 | 1.3 | 极小标注 |

#### 字重

- **400 (Regular)** - 正文
- **600 (Semi-bold)** - 次级标题
- **700 (Bold)** - 主标题、按钮
- **800 (Extra-bold)** - 标签、徽章

---

### 间距系统

基于 4px 网格：

```
4, 8, 12, 16, 20, 24, 28, 32, 40, 48, 56, 64px
```

| Token | 值 | 使用场景 |
|-------|-----|----------|
| xs | 4px | 极小间距 |
| sm | 8px | 小组件间距 |
| md | 12px | 常规间距 |
| lg | 16px | 大间距 |
| xl | 20px | 更大间距 |
| 2xl | 24px | 区块间距 |
| 3xl | 28px | 卡片内边距 |

---

### 圆角系统

| Token | 值 | 使用场景 |
|-------|-----|----------|
| sm | 8px | 小按钮、标签 |
| md | 12-14px | 输入框、卡片 |
| lg | 16-18px | 大卡片、模态框 |
| xl | 22-28px | 大圆角卡片 |
| full | 999px | 圆形按钮、徽章 |

---

### 阴影系统

```css
/* 轻阴影 */
box-shadow: 0 8px 24px rgba(23, 32, 51, 0.08);

/* 中阴影 */
box-shadow: 0 18px 40px rgba(23, 32, 51, 0.12);

/* 重阴影 */
box-shadow: 0 24px 60px rgba(23, 32, 51, 0.16);

/* 卡片阴影 */
box-shadow: 0 14px 28px rgba(22, 101, 52, 0.18);

/* 打卡按钮阴影 */
box-shadow: 0 8px 24px rgba(22, 101, 52, 0.45),
            0 0 0 4px rgba(255, 255, 255, 0.9),
            inset 0 2px 4px rgba(255, 255, 255, 0.3);
```

---

## 组件库

### 按钮

#### Primary Button

```css
.button-primary {
  height: 52px;
  border-radius: 18px;
  background: linear-gradient(135deg, #166534 0%, #2f855a 100%);
  color: white;
  font-size: 16px;
  font-weight: 700;
  box-shadow: 0 14px 28px rgba(22, 101, 52, 0.26);
  transition: all 0.2s ease;
}

.button-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 18px 32px rgba(22, 101, 52, 0.32);
}

.button-primary:active {
  transform: translateY(0);
}
```

#### Outline Button

```css
.button-outline {
  height: 52px;
  border-radius: 18px;
  background: white;
  color: #0f4d29;
  border: 1px solid #cfe3ce;
  font-size: 16px;
  font-weight: 700;
  transition: all 0.2s ease;
}

.button-outline:hover {
  background: #dff2dd;
  border-color: #166534;
}
```

#### Ghost Button

```css
.button-ghost {
  height: 44px;
  border-radius: 999px;
  background: transparent;
  color: #64748b;
  border: 1px dashed #d8ccb6;
  font-weight: 700;
}
```

### 输入框

```css
.input {
  height: 54px;
  border-radius: 18px;
  background: white;
  border: 1px solid #eadfcd;
  padding: 0 16px;
  font-size: 15px;
  color: #172033;
}

.input:focus {
  border-color: #166534;
  box-shadow: 0 0 0 3px rgba(22, 101, 52, 0.1);
}
```

### 卡片

#### Hero Card

```css
.hero-card {
  background: rgba(255, 253, 248, 0.92);
  border: 1px solid #e7dcc8;
  border-radius: 28px;
  padding: 22px;
  box-shadow: 0 18px 40px rgba(23, 32, 51, 0.08);
}
```

#### Tile Card

```css
.tile {
  background: rgba(255, 253, 248, 0.92);
  border: 1px solid #e7dcc8;
  border-radius: 16px;
  padding: 16px;
  transition: all 0.2s ease;
  cursor: pointer;
}

.tile:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08);
}
```

### 标签/徽章

#### Tag

```css
.tag {
  padding: 7px 10px;
  border-radius: 999px;
  font-size: 12px;
  font-weight: 700;
}

.tag-default {
  background: #f2eadf;
  color: #705f4c;
}

.tag-success {
  background: #e7f7e8;
  color: #15803d;
}

.tag-warning {
  background: #fff0d9;
  color: #b45309;
}

.tag-danger {
  background: #fee2e2;
  color: #dc2626;
}
```

#### Chip

```css
.chip {
  padding: 8px 12px;
  border-radius: 999px;
  background: #dff2dd;
  color: #0f4d29;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 0.02em;
}
```

### 底部导航栏

```css
.tabs {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 0;
  height: 88px;
  display: flex;
  align-items: flex-start;
  justify-content: space-around;
  padding: 12px 18px 22px;
  background: rgba(255, 253, 248, 0.96);
  border-top: 1px solid rgba(231, 220, 200, 0.9);
  backdrop-filter: blur(18px);
  z-index: 15;
}

.tab {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  color: #857966;
  font-size: 11px;
  font-weight: 700;
  cursor: pointer;
  min-width: 68px;
  transition: all 0.2s ease;
}

.tab-icon {
  width: 28px;
  height: 28px;
  border-radius: 10px;
  background: #f1e7d8;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 14px;
  transition: all 0.2s ease;
}

.tab.active {
  color: #0f4d29;
}

.tab.active .tab-icon {
  background: #dff2dd;
}

.tab:hover {
  background: #dff2dd;
  border-radius: 16px;
}
```

#### 打卡突出按钮

```css
.tabs.with-center {
  display: flex;
  align-items: flex-end;
  justify-content: space-around;
  padding: 8px 8px 12px;
}

.tab-center {
  flex: 0 0 64px;
  transform: translateY(-24px);
}

.tab-center .tab-icon {
  width: 64px;
  height: 64px;
  border-radius: 50%;
  background: linear-gradient(145deg, #22c55e 0%, #15803d 50%, #0f4d29 100%);
  color: white;
  font-size: 28px;
  box-shadow: 0 8px 24px rgba(22, 101, 52, 0.45),
              0 0 0 4px rgba(255, 255, 255, 0.9),
              inset 0 2px 4px rgba(255, 255, 255, 0.3);
  transition: all 0.25s cubic-bezier(0.34, 1.56, 0.64, 1);
}

.tab-center:hover .tab-icon {
  transform: scale(1.08);
  box-shadow: 0 12px 32px rgba(22, 101, 52, 0.55),
              0 0 0 4px rgba(255, 255, 255, 0.95),
              inset 0 2px 4px rgba(255, 255, 255, 0.3);
}

.tab-center:active .tab-icon {
  transform: scale(0.95);
}
```

### 状态栏

```css
.statusbar {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  z-index: 20;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 14px 20px 8px;
  font-size: 12px;
  font-weight: 700;
  color: #172033;
  pointer-events: none;
}

.dynamic-island {
  width: 118px;
  height: 28px;
  border-radius: 999px;
  background: #0f172a;
  margin: 0 auto;
}
```

### 地图组件

```css
.map {
  height: 260px;
  border-radius: 28px;
  background:
    radial-gradient(circle at 28% 32%, rgba(22, 101, 52, 0.2) 0 10%, transparent 10%),
    radial-gradient(circle at 68% 46%, rgba(217, 119, 6, 0.2) 0 10%, transparent 10%),
    linear-gradient(135deg, #d7ead7 0%, #f7f2e8 45%, #e9decf 100%);
  position: relative;
  overflow: hidden;
  border: 1px solid #d9e7d8;
}

.map::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0.5;
  background-image:
    linear-gradient(90deg, rgba(255,255,255,0.45) 1px, transparent 1px),
    linear-gradient(rgba(255,255,255,0.45) 1px, transparent 1px);
  background-size: 54px 54px;
}

.pin {
  position: absolute;
  width: 22px;
  height: 22px;
  border-radius: 50% 50% 50% 0;
  transform: rotate(-45deg);
  background: #166534;
  box-shadow: 0 10px 18px rgba(22, 101, 52, 0.25);
  cursor: pointer;
}

.pin::after {
  content: "";
  position: absolute;
  width: 9px;
  height: 9px;
  background: white;
  border-radius: 50%;
  top: 6px;
  left: 6px;
}

.pin.active {
  background: #d97706;
}
```

### 时间轴

```css
.timeline {
  display: grid;
  gap: 12px;
  position: relative;
  padding-left: 20px;
}

.timeline::before {
  content: "";
  position: absolute;
  left: 7px;
  top: 4px;
  bottom: 4px;
  width: 2px;
  background: #dfd3c1;
}

.timeline-item {
  position: relative;
  background: white;
  border: 1px solid #e7dcc8;
  border-radius: 18px;
  padding: 14px;
}

.timeline-item::before {
  content: "";
  position: absolute;
  left: -18px;
  top: 18px;
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: #166534;
  box-shadow: 0 0 0 4px #eff8ee;
}
```

### 排名项

```css
.ranking-item {
  display: flex;
  align-items: center;
  padding: 16px;
  background: #fffaf2;
  border-radius: 16px;
  margin-bottom: 12px;
  border: 1px solid #e7dcc8;
  transition: all 0.2s ease;
}

.ranking-item:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08);
}

.rank {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  font-size: 14px;
  margin-right: 12px;
}

.rank-1 { background: #fbbf24; color: white; }
.rank-2 { background: #9ca3af; color: white; }
.rank-3 { background: #b45309; color: white; }
.rank-other { background: #e7dcc8; color: #64748b; }
```

### 统计卡片

```css
.stat-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
  margin-top: 16px;
}

.stat {
  background: white;
  border: 1px solid #e7dcc8;
  border-radius: 18px;
  padding: 14px 12px;
  text-align: center;
}

.stat strong {
  display: block;
  font-size: 22px;
  margin-bottom: 4px;
  color: #172033;
}

.stat span {
  font-size: 12px;
  color: #64748b;
}
```

### 搜索结果框

```css
.search {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 14px 16px;
  border-radius: 20px;
  background: rgba(255, 255, 255, 0.88);
  border: 1px solid #e7dcc8;
  color: #64748b;
  font-size: 14px;
  cursor: pointer;
}

.search:focus-within {
  border-color: #166534;
  background: white;
}
```

### 分段控制器

```css
.segmented {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 6px;
  background: #efe5d5;
  border-radius: 16px;
  padding: 5px;
  margin-bottom: 16px;
}

.segmented button {
  border: 0;
  height: 40px;
  border-radius: 12px;
  font-weight: 700;
  background: transparent;
  cursor: pointer;
  color: #7c6f5c;
  transition: all 0.2s ease;
}

.segmented button.active {
  background: white;
  color: #172033;
  box-shadow: 0 8px 16px rgba(23, 32, 51, 0.08);
}
```

---

## 响应式断点

| 断点 | 宽度范围 | 目标设备 |
|------|----------|----------|
| Mobile S | 320px - 374px | iPhone SE |
| Mobile M | 375px - 413px | iPhone 标准 |
| Mobile L | 414px - 429px | iPhone Plus/Pro Max |
| Tablet | 768px - 1023px | iPad |
| Desktop | 1024px+ | 桌面浏览器 |

---

## 无障碍设计

### 色彩对比度

所有文字和背景组合必须满足：
- 正常文字：至少 4.5:1
- 大文字 (18px+ 或 14px+bold)：至少 3:1
- UI 组件：至少 3:1

### 焦点状态

```css
.button:focus,
.input:focus,
.tab:focus {
  outline: 2px solid #166534;
  outline-offset: 2px;
}
```

### 触摸目标

所有可交互元素最小尺寸：**44x44px**

---

## 动画规范

### 时长

| 类型 | 时长 | 使用场景 |
|------|------|----------|
| Micro | 100-150ms | 小状态变化 |
| Fast | 200-250ms | 按钮、卡片 |
| Normal | 300-350ms | 页面切换 |
| Slow | 400-500ms | 复杂动画 |

### 缓动函数

```css
/* 标准缓动 */
transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);

/* 强调缓动 (打卡按钮) */
transition-timing-function: cubic-bezier(0.34, 1.56, 0.64, 1);

/* 进入缓动 */
transition-timing-function: cubic-bezier(0, 0, 0.2, 1);

/* 离开缓动 */
transition-timing-function: cubic-bezier(0.4, 0, 1, 1);
```

### 动画原则

1. **有意义** - 动画应增强理解，不只是装饰
2. **快速** - 不拖延用户操作
3. **流畅** - 60fps，避免卡顿
4. **适度** - 不过度使用

---

## 页面模板

### 首页模板

```
┌─────────────────────────────┐
│      Status Bar             │
├─────────────────────────────┤
│  Topbar (标题 + 操作)         │
├─────────────────────────────┤
│  Search                     │
├─────────────────────────────┤
│  Map / Content              │
│                             │
│  [Bottom Sheet - Optional]  │
│                             │
├─────────────────────────────┤
│         Tab Bar             │
│    [中心突出打卡按钮]          │
└─────────────────────────────┘
```

### 详情页模板

```
┌─────────────────────────────┐
│      Status Bar             │
├─────────────────────────────┤
│  Back    标题     Actions   │
├─────────────────────────────┤
│  Hero Image / Map           │
├─────────────────────────────┤
│  Content                    │
│  - Info                     │
│  - Stats                    │
│  - Actions                  │
│                             │
├─────────────────────────────┤
│         Tab Bar             │
└─────────────────────────────┘
```

### 列表页模板

```
┌─────────────────────────────┐
│      Status Bar             │
├─────────────────────────────┤
│  Back    标题               │
├─────────────────────────────┤
│  [Filters / Segmented]      │
├─────────────────────────────┤
│  List Items                 │
│  - Item 1                   │
│  - Item 2                   │
│  - Item 3                   │
│                             │
├─────────────────────────────┤
│         Tab Bar             │
└─────────────────────────────┘
```

### 空状态模板

```
┌─────────────────────────────┐
│      Status Bar             │
├─────────────────────────────┤
│  Back    标题               │
├─────────────────────────────┤
│                             │
│        [Illustration]       │
│                             │
│     Title (无内容)           │
│     Description             │
│                             │
│     [Primary Action]        │
│                             │
├─────────────────────────────┤
│         Tab Bar             │
└─────────────────────────────┘
```

---

## 设计资产

### 图标系统

使用 Emoji 作为原型图标，生产环境替换为：
- SVG 图标 (24x24, 28x28, 32x32)
- SF Symbols (iOS)
- Material Icons (Android)

### 图片规范

| 类型 | 尺寸 | 格式 | 质量 |
|------|------|------|------|
| 头像 | 100x100 | WebP/JPG | 80% |
| 打卡照片 | 1080x1080 | WebP/JPG | 85% |
| 封面图 | 1200x600 | WebP/JPG | 85% |
| 缩略图 | 300x300 | WebP | 75% |

---

## 交付物清单

### 设计文件

- [ ] Figma 设计源文件
- [ ] 组件库文档
- [ ] 交互原型
- [ ] 设计标注

### 开发资源

- [ ] SVG 图标集
- [ ] 切图资源 (@1x, @2x, @3x)
- [ ] 字体文件
- [ ] CSS/Tailwind配置

### 文档

- [ ] 设计规范文档
- [ ] 组件使用指南
- [ ] 无障碍指南
- [ ] 品牌指南

---

## 下一步行动

### 高优先级

1. [ ] 创建 Figma 设计系统文件
2. [ ] 完成所有页面的高保真设计
3. [ ] 输出开发资源包
4. [ ] 编写组件文档

### 中优先级

1. [ ] 创建交互动画原型
2. [ ] 进行可用性测试
3. [ ] 优化无障碍体验
4. [ ] 准备多尺寸切图

### 低优先级

1. [ ] 深色模式设计
2. [ ] 平板适配设计
3. [ ] 多语言支持
4. [ ] 品牌延展设计
