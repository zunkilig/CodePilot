# CodePilot

**自进化多智能体代码审查与修复系统** · 项目整理与维护：小zun

## 项目背景

团队协作开发中，高频 Pull Request 容易产生重复的审查工作，人工复核也可能遗漏跨文件依赖和高风险改动。CodePilot 面向 PR 合并前的风险发现、证据复核和修复建议，提供可追踪、可恢复的智能审查工作流，并利用历史反馈改进审查策略。

## 核心功能

- 多 Agent 协作：Lead 分派风险任务，Security 与 Correctness/Reliability Worker 执行取证，Critic 复核，Finding Gate 校验证据与发布条件。
- 运行保障：ReviewHarness 编排业务阶段，AgentRuntime 管理执行预算、重试、取消和两级 Checkpoint 恢复。
- 上下文与记忆：按风险选择代码块，压缩 Observation，按租户及仓库隔离记忆。
- 策略迭代：将失败与反馈用于 Prompt/Skill 候选生成，再回放验证、审批发布、灰度和回滚。
- 工程集成：Web 控制台、GitHub Webhook、结构化报告、SQLite 或 PostgreSQL 与 Redis、执行轨迹与 Prometheus 指标。

## 系统架构

```mermaid
flowchart TD
  A["Web / GitHub PR"] --> B["HTTP API 与任务服务"]
  B --> C["ReviewHarness / Runtime"]
  C --> D["Lead 任务分派"]
  D --> E["Security Worker"]
  D --> F["Correctness Worker"]
  E --> G["Critic 与 Lead 汇总"]
  F --> G
  G --> H["Finding Gate"]
  H --> I["报告 / 修复建议"]
  C --> J["Checkpoint / Ledger"]
  E --> K["工具注册 / 上下文"]
  F --> K
  I --> L["反馈 / Prompt 与 Skill 候选"]
  L --> M["回放评测 / 审批 / 版本管理"]
```

## 技术栈

Python、Harness Engineering、ReAct、SQLite、PostgreSQL、Redis、Docker、Prometheus。

## 验证与运行

已通过 Diff 行号解析、多 Agent 委派以及已完成会话恢复等离线用例。完整套件因环境依赖未满足而待重新运行。受控模拟评测与真实模型评测分别记录，未经复现的简历指标不作为本次实测结果。源码和运行截图待上传。

## 来源与使用

项目基于取得公开发布许可的 EvoAgent 源码进行整理，保留原有实现和来源信息。维护者小zun。当前未附通用开源许可证，请遵守原代码及第三方依赖授权边界。
