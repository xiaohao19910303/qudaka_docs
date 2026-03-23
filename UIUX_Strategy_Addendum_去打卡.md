# UIUX Design

## Design Goals

- Keep `去打卡` centered on one primary promise: verified presence becomes a personal asset.
- Strengthen the product loop as `找地点 -> 去打卡 -> 沉淀私有内容 -> 点亮地图/累计次数 -> 生成分享 -> 回流继续打卡`.
- Protect the private check-in space as a core memory layer, not a hidden archive.
- Let membership feel like better organization, replay, analysis, and planning, not permission to perform a basic check-in.
- Make every future feature answer one question first: does it deepen place memory and collection behavior without turning the product into a generic feed?

## Information Architecture

### Product Structure

- Home: nearby places, search, map exploration, lightweight filters.
- Check-in: place detail, check-in confirm, verification, success/failure states.
- My Space: private check-in timeline, entry detail, albums, notes, reusable share materials.
- My Map: city and district light-up progress, repeated-place patterns, collection milestones.
- Reports: long-image poster, H5 report, themed recap, external share landing.
- Planning: saved places, future route ideas, revisit list, trip/weekend plan.
- Membership: member value explanation, comparison, upgrade, feature-specific entry points.

### IA Principle

- Public-facing value is the result, not the raw record stream.
- Private-facing value is the source of truth: check-in entries, photos, captions, maps, revisit intent.
- Sharing sits after accumulation, not before it.
- Planning should become the next loop on top of history: "where I have been" informs "where I want to go next."

### Closed-Loop UX Model

1. Discovery loop: user finds a place worth going to.
2. Presence loop: user completes a trusted, low-friction check-in.
3. Memory loop: user stores photos, notes, and context in a private space.
4. Collection loop: user sees map coverage, revisit frequency, and thematic accumulation.
5. Expression loop: user exports a polished result through long-image or H5.
6. Return loop: share, memory review, or planning surfaces another place to check in.

The product should optimize all six loops, not only the moment of check-in success.

## Core User Flows

### 1. Core Closed Loop

- Enter from map/search and choose a place.
- Complete check-in with optional photo and text.
- Land on a success page that shows three outcomes at once: this visit is saved, the map progressed, and a share/report is now richer.
- Push the next action in this order: `查看我的记录` -> `查看地图进度` -> `生成报告`.
- On the next session, return users should see what changed since the last check-in, not a neutral homepage.

### 2. Private Memory Flow

- Each check-in creates a private memory card with place, time, photos, note, visit count, and map contribution.
- Users can edit metadata later: title, mood, tags, whether it is eligible for report cover use.
- My Space should support quick regrouping by time, city, place type, and trip cluster.
- This area must feel calm and personal. No public metrics, no feed language, no pressure to publish.

### 3. Membership Upgrade Flow

- Trigger only when a user reaches a natural value ceiling, such as wanting advanced map replay, richer report history, multi-stop planning, or higher-capacity memory organization.
- Upgrade prompts should be attached to concrete actions: `生成年度报告`, `查看足迹热力`, `创建周末路线`, `导出高级长图`.
- The default message is "make your records more useful," not "unlock basic access."

### 4. Share Return Flow

- Long-image is for quick save-and-send.
- H5 is for immersive replay and conversion.
- Every shared surface should route viewers to one of two outcomes:
  - External visitor: understand the place-based collection concept and start their own check-in.
  - Existing user: jump back into the app at the related map, place, or collection theme.

## Key Screens

### Home Map

- Default to nearby actionable places, not content recommendations.
- Add lightweight "why this place" reasons such as nearby, easy first light-up, fits your library streak, or completes a district.
- Future roadmap impact: this page should gradually become smarter through collection-aware recommendations, not socially popular noise.

### Check-in Confirm and Success

- Confirmation page should reassure users that private content stays private by default.
- Success page should become the product's strongest pivot screen:
  - `Record saved`
  - `Map advanced`
  - `Report updated`
  - `Plan next stop`

This screen is where the closed loop is either completed or lost.

### My Space

- Position as `我的地点记忆`, not a passive record list.
- Add tabs or filters for `全部`, `有照片`, `有文字`, `可做封面`, `待整理`.
- Future member layer can add albums, trip grouping, advanced search, and monthly review without changing the base mental model.

### My Map

- Show progress at three levels:
  - breadth: cities and districts lit up
  - depth: repeat visits and favorite places
  - patterns: place type mix and seasonal movement
- Roadmap direction: evolve from a static light-up view into a replay and planning surface.

### Reports

- Separate `海报长图` and `沉浸式 H5` clearly because their jobs differ.
- Add report themes over time: weekly, monthly, seasonal, city-specific, place-type-specific, trip-specific.
- Member experience can expand report richness and history, but free users should always be able to generate a basic result worth sharing.

### Planning

- This should enter later as a derived utility from prior behavior, not a standalone travel planner.
- Planning screens should use saved and visited places to create small next actions: `补齐这个城区`, `再去一次`, `本周末图书馆路线`.

## Design System

### Product Tone

- Quiet confidence over social excitement.
- Real-world texture over internet-feed gloss.
- Achievement should feel collected and earned, not gamified into noise.

### Core UX Tokens

- Primary emphasis: progress, verification, and place memory.
- Visual hierarchy should consistently distinguish:
  - factual check-in data
  - personal memory content
  - share-ready presentation
  - premium enhancement

### Free vs Member Product Logic

- Free should include:
  - unlimited basic check-in
  - private record storage for normal use
  - basic map light-up
  - basic place visit counts
  - basic long-image and H5 sharing
  - recent record review
- Member should include:
  - advanced collections and albums
  - richer map modes such as heatmap, timeline replay, and thematic layers
  - deeper reports such as monthly, seasonal, annual, and trip summaries
  - planning tools such as route drafts, revisit reminders, and completion suggestions
  - higher-quality sharing templates and multi-entry story reports
  - advanced filters and search across personal memory

This keeps the paywall away from the act of showing up and checking in.

### Membership Feature Shape

Membership should be framed as five enhancement pillars:

- Collection: albums, pins, curated sets, cover selection.
- Memory: richer captions, reflection prompts, monthly recap, anniversary resurfacing.
- Maps: replay, heat layers, completion views, route overlays.
- Reports: themed exports, longer history windows, premium templates.
- Planning: revisit queues, district completion plans, trip preparation lists.

## Interaction Guidelines

- Never block check-in behind membership.
- Never make private content public by default.
- Keep post-check-in actions to 3 to 4 choices maximum; too many options weakens the loop.
- Footprint recording should expose one mutually exclusive primary CTA:
  - before start: `开始足迹`
  - during recording: `结束并查看路线`
  - pause/resume should remain secondary actions, not competing primary buttons
- Use progress language, not social language. Prefer `点亮`, `累计`, `收纳`, `生成报告`, `规划下一站`.
- Upgrade prompts should appear after value demonstration, not on empty states.
- Long-image should optimize for immediate save, crop safety, and platform-native reposting.
- H5 should optimize for narrative depth, lightweight loading, and app return conversion.
- Admin dashboard should manage report themes, share copy, collection tags, and member benefit configuration with the same taxonomy used in Flutter.

### Long-Image Evolution

- Phase 1: single poster with key stats and hero image.
- Next: template variants by theme such as city, season, place type, and streak.
- Later: member-level modular posters with selectable sections, better cover control, and side-by-side comparisons.

### H5 Evolution

- Phase 1: one report page with summary, photos, frequent places, and map.
- Next: chapter-based H5 with scroll storytelling, trip clusters, and stronger app re-entry.
- Later: member H5 with replay mode, timeline map animation, and route/planning hooks.

The strategic split is simple: long-image is a fast badge; H5 is a living memory artifact.

## UX Risks

- If map progress is weak or statistically confusing, the loop collapses into a one-off check-in tool.
- If My Space is buried, users lose the sense that they are building a private asset.
- If membership touches basic check-in, users will read it as punishing core behavior.
- If long-image and H5 say the same thing, one of them becomes redundant and expensive to maintain.
- If roadmap features add social feed patterns, the product identity will blur and retention will depend on content supply instead of personal accumulation.
- If planning expands too early into full travel discovery, the product will sprawl before the check-in memory loop is solid.
