# 项目状态中枢（PROJECT_STATE.md）

> **跨会话/跨 AI 唯一进度真相**。每次进入新阶段、完成定稿（`LOCKED`）或切换当前 Story/Bug 时，AI 必须同步更新本文件。

---

## 1. 项目基础配置

| 配置项 | 当前值 | 说明 |
| :--- | :--- | :--- |
| **项目名称** | `私募基金销售端管理系统（scscapital_client）` | 微信客户版（Mobile）+ Web 员工后台（Desktop） |
| **项目分级** | `L3（全栈业务系统）` | 完整走 Stage 0 ~ Stage 9 闭环 |
| **当前所处阶段** | `Stage 6（技术方案与数据模型）` | 上游产品/UI/TAPD 已定稿，补齐 Stage 6 定稿后即进入 Stage 8 编码 |
| **项目管理工具 (Tracker)** | `tapd` | 使用 `mcp-server-tapd` |
| **Tracker 项目标识** | `69803808` | TAPD 项目名：`私募基金销售端管理系统` |
| **UI 设计工具** | `stitch` | 使用 `stitch-mcp` |
| **Stitch Project ID** | `11078076240472378679` | V2.1 完整设计稿（含 13 投资者移动端 + 11 员工后台页面） |

---

## 2. 阶段门禁状态表

状态枚举：`PENDING`（未开始）｜`IN_PROGRESS`（编写中）｜`IN_REVIEW`（待用户定稿）｜`LOCKED`（用户已定稿冻结）｜`SKIPPED`（按分级裁剪跳过）

| 阶段 | 阶段名称 | 状态 | 定稿产物路径 | 定稿日期 |
| :--- | :--- | :--- | :--- | :--- |
| Stage 0 | 项目启动与定级 | `LOCKED` | `PROJECT_STATE.md` | 2026-12-17 |
| Stage 1 | 需求访谈 | `LOCKED` | 已收敛固化至 `docs/03_prd.md` | 已迁移定稿 |
| Stage 2 | 业务时序图 | `LOCKED` | `docs/02_sequence.md` & `docs/02_sequence.png` | 已迁移定稿 |
| Stage 3 | PRD 规格说明书 | `LOCKED` | `docs/03_prd.md`（原 PRD V1.0） | 已迁移定稿 |
| Stage 4 | UI 规划说明书 | `LOCKED` | `docs/04_ui_spec.md`（原 UI 规划说明书 V2.0） | 已迁移定稿 |
| Stage 5 | UI 视觉设计 | `LOCKED` | `.stitch/` & `docs/DESIGN.md`（24 套页面） | 已迁移定稿 |
| **Stage 6** | **技术方案与数据模型** | **`PENDING`** | **`docs/06_tech_spec.md`（下一步待编写定稿）** | - |
| Stage 7 | 敏捷规划 | `LOCKED` | TAPD `workspace_id: 69803808`（M1 → M4） | 已迁移定稿 |
| Stage 8 | 敏捷开发与 Bug 闭环 | `PENDING` | 代码仓库 + TAPD 状态留痕 | - |
| Stage 9 | 上线核对（Release Gate） | `PENDING` | `docs/09_release_gate.md` | - |

---

## 3. 开发期实时进度（Stage 8 使用）

- **当前 Milestone**：`待 Stage 6 定稿后启动（M0 / M1）`
- **当前 Story / Issue**：`无`
- **阻塞项（Blockers）**：`无（注：开发期需关注 DocuSign 账号/模板及外部提醒渠道等第三方依赖）`

---

## 4. Spec 变更日志（开发期回流记录）

| 日期 | 涉及权威文档 | 变更摘要 | 是否经用户确认 |
| :--- | :--- | :--- | :--- |
| 2026-12-17 | 全量迁移 | 按 `ai-agile-kit` V2.2 规范将历史成果迁移至 `C:\Develop\scscapital_client\`（舍弃过时 UI V1.0，保留 V2.0 与 Stitch V2.1 为唯一真相） | 是 |
