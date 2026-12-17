# 业务时序图（Stage 2）

> **上游依据**：`docs/01_requirements.md`（不重复抄写需求背景，只定义交互时序与异常分支）
> **状态**：`DRAFT` / `LOCKED`

## 1. 参与方与系统边界
| 泳道名称 | 类型（用户角色 / 本系统 / 外部系统） | 职责边界 |
| :--- | :--- | :--- |
| | | |

## 2. 核心主干时序图
```mermaid
sequenceDiagram
    autonumber
    actor User as 角色A
    participant Sys as 本系统
    participant Ext as 外部系统/线下

    User->>Sys: 1. 发起动作
    Sys-->>User: 2. 状态变更为 [状态X]
```

## 3. 关键异常与回滚分支
| 异常场景 | 触发条件 | 系统处理动作 | 目标状态 | 是否需人工介入 |
| :--- | :--- | :--- | :--- | :--- |
| 例：审核驳回 | 管理员点击拒绝并填原因 | 释放锁定并记录原因 | `REJECTED` | 是/否 |
| 例：外部回调超时 | 超过 N 分钟未收到回执 | 保持中间态，允许手动重试 | `PENDING` | 是/否 |
