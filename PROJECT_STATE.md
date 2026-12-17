# 项目状态中枢（PROJECT_STATE.md）

> **跨会话/跨 AI 唯一进度真相**。每次进入新阶段、完成定稿（`LOCKED`）或切换当前 Story/Bug 时，AI 必须同步更新本文件。

---

## 1. 项目基础配置（Stage 0 初始化）

| 配置项 | 当前值 | 说明 |
| :--- | :--- | :--- |
| **项目名称** | `待填写` | 一句话项目名称 |
| **项目分级** | `待定级 (L1 / L2 / L3)` | L1 微型原型 / L2 无UI系统 / L3 全栈业务系统 |
| **当前所处阶段** | `Stage 0` | 如 `Stage 1`、`Stage 8 (M1)` |
| **项目管理工具 (Tracker)** | `待选择 (tapd / github / none)` | TAPD 走 MCP；GitHub 走 `gh` CLI 或 MCP |
| **Tracker 项目标识** | `待填写` | TAPD 填 `workspace_id`；GitHub 填 `owner/repo` |
| **UI 设计工具** | `待选择 (stitch / none)` | L3 默认 `stitch`；L1/L2 填 `none` |
| **Stitch Project ID** | `待填写 / N/A` | 关联的 Stitch 项目 ID |

---

## 2. 阶段门禁状态表

状态枚举：`PENDING`（未开始）｜`IN_PROGRESS`（编写中）｜`IN_REVIEW`（待用户定稿）｜`LOCKED`（用户已定稿冻结）｜`SKIPPED`（按分级裁剪跳过）

| 阶段 | 阶段名称 | 状态 | 定稿产物路径 | 定稿日期 |
| :--- | :--- | :--- | :--- | :--- |
| Stage 0 | 项目启动与定级 | `PENDING` | `PROJECT_STATE.md` | - |
| Stage 1 | 需求访谈 | `PENDING` | `docs/01_requirements.md` *(L1 为 `docs/SPEC.md`)* | - |
| Stage 2 | 业务时序图 | `PENDING` | `docs/02_sequence.md` | - |
| Stage 3 | PRD 规格说明书 | `PENDING` | `docs/03_prd.md` | - |
| Stage 4 | UI 规划说明书 | `PENDING` | `docs/04_ui_spec.md` | - |
| Stage 5 | UI 视觉设计 | `PENDING` | `.stitch/` & `docs/DESIGN.md` | - |
| Stage 6 | 技术方案与数据模型 | `PENDING` | `docs/06_tech_spec.md` | - |
| Stage 7 | 敏捷规划 | `PENDING` | TAPD / GitHub Milestones & Stories | - |
| Stage 8 | 敏捷开发与 Bug 闭环 | `PENDING` | 代码仓库 + Tracker 状态 | - |
| Stage 9 | 上线核对（Release Gate） | `PENDING` | `docs/09_release_gate.md` | - |

---

## 3. 开发期实时进度（Stage 8 使用）

- **当前 Milestone**：`待开始`
- **当前 Story / Issue**：`无`
- **阻塞项（Blockers）**：`无`

---

## 4. Spec 变更日志（开发期回流记录）

| 日期 | 涉及权威文档 | 变更摘要 | 是否经用户确认 |
| :--- | :--- | :--- | :--- |
| - | - | - | - |
