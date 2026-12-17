# Design System: 私募基金销售端管理系统（V2.1 · 微信客户版 + Web 员工版）

## 1. Overview & Brand Personality
- **Product**: 私募基金销售端管理系统（Private Fund Sales Management System）
- **Dual-Platform Architecture**:
  - **Investor Portal (客户版)**: 手机微信 / H5 移动端（WeUI 风格，375px 基准宽度）
  - **Staff Admin Console (员工版)**: 桌面端 PC Web 后台（1440px 机构工作台）
- **Aesthetic Direction**: 机构级私募金融（Institutional Private Wealth）× 极简合规体验。严格遵循奥卡姆剃刀原则（无银行系统交互、无站内消息/待办/工单/审批流、无份额自动计算引擎、无站内签署、无前端可用持仓自动扣减）。

## 2. Color Palette (Light Mode)
- Primary Brand: `#0F2537` (Deep Navy 深藏青 — 主按钮、核心卡片、选中态、后台深色侧栏)
- Secondary Accent: `#B08D57` (Muted Champagne Gold 沉稳香槟金 — 专业投资者 PI 标识与重点点缀)
- Page Background: `#F6F8FA` | Card Surface: `#FFFFFF` | Hairline Border: `#E2E8F0`
- Text: Primary `#111827` | Secondary `#4B5563` | Muted `#9CA3AF`
- Semantic Colors (Low-Saturation):
  - Success / Approved / Confirmed: `#1E7E53`
  - Warning / Pending / Awaiting Funds / Paused: `#B45309`
  - Pending Signature (DocuSign): `#4338CA`
  - Pending Fund Verify (水单待核对): `#0369A1`
  - Info / Submitted / Link: `#2B6CB0`
  - Danger / Rejected / Error: `#C53030`
  - Neutral / Draft / Closed / Superseded: `#64748B`

## 3. Typography & Precision
- Chinese/UI: `Noto Sans` / `PingFang SC` | Numeric/Labels: `Inter` (强制 `tabular-nums`)
- Currency amounts: **2 位小数** + 千分位 + 币种（如 `USD 1,000,000.00`）
- Shares & NAV: **4 位小数**（如 `10,250.0000 份`、`NAV 1.0842`）
- Timestamps: 统一香港时间 **HKT**（如 `2026-12-17 11:20 HKT`）

## 4. Dual-Platform Navigation Chrome
- **Investor WeChat Mobile**: 浅色原生顶栏（纯白底 + 居中标题 + 右上角微信胶囊占位）。一级页固定底部 4 Tab（`资料` / `交易` / `投资` / `文件`，零红点角标）；二级页与表单页隐藏 TabBar，采用返回箭头 + 吸底 CTA。文件与水单上传支持拍照 / 相册 / 微信聊天文件。
- **Staff PC Web Console**: 左侧 220px 固定导航栏，按 V2.1 业务前置顺序排列 6 大对象：**`基金` → `客户` → `申购` → `赎回` → `份额` → `NAV`**（无仪表盘、无待办角标）+ 顶部面包屑与角色权限栏（L1/L2/L3）+ 右侧流式工作区 + 居中高风险二次确认弹窗（含“原持仓 → 录入新持仓”对比与算术差值参考警示）。

## 5. V2.1 Strict Scope Guardrails (Occam's Razor)
- ZERO chat, ZERO notification bell, ZERO badges/red dots, ZERO ticket/task lists, ZERO internal approval workflows.
- ZERO in-app e-signature step (replaced by backend DocuSign API email dispatch + signed contract archive).
- ZERO automatic share calculation or frontend available-shares deduction; L3 staff manually enters confirmed shares and latest holdings with dual confirmation.
- ZERO profile completion percentage, ZERO estimated portfolio market value or return charts, ZERO PDF dynamic watermarks.
- Unapproved investors MUST NOT see specific fund details or PPM documents; remittance instructions MUST NOT be shown before `待资金结果` status.
