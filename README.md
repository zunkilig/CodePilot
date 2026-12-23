# CodePilot

**自进化多智能体代码审查与修复系统** · 项目整理与维护：小zun

## 源码下载

[下载完整整理版源码](CodePilot-source.zip)，解压后按照本文运行。

## 项目背景

团队协作开发中，高频 Pull Request 容易产生重复审查工作，人工复核也可能遗漏跨文件依赖和高风险改动。CodePilot 面向 PR 合并前的风险发现、证据复核和修复建议，提供可追踪、可恢复的智能审查工作流，并利用历史反馈改进审查策略。

## 核心功能

- **多 Agent 协作**：Lead 分配风险任务，Security 与 Correctness/Reliability Worker 执行取证，Critic 复核，Finding Gate 校验结构、证据与发布条件。
- **运行保障**：ReviewHarness 编排业务阶段，AgentRuntime 管理执行预算、重试与取消。外层及会话 Checkpoint 支持恢复已完成的工作；分批审查可追加预算。
- **上下文与记忆**：按风险选择代码块，压缩 Observation，按租户及仓库隔离记忆，控制模型输入与工具结果。
- **策略迭代**：将失败与反馈用于 Prompt/Skill 候选生成，再回放验证、审批发布、灰度和回滚。
- **集成与运维**：Web 控制台、GitHub Webhook、结构化报告，支持 SQLite 或 PostgreSQL 与 Redis，提供执行轨迹及 Prometheus 指标。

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

## 快速开始

需要 Python 3.11。首次运行选择 SQLite 和进程内队列，无需数据库服务。

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env
```

编辑本地 .env，设置 EVOAGENT_LLM_PROVIDER、对应的 API Key 或兼容接口配置。保持 GitHub 自动回写关闭，避免向真实仓库写入。

```powershell
.\.venv\Scripts\python.exe -m evoagent
```

访问 http://127.0.0.1:8080/。未配置模型仍可启动服务，但 agentic 审查需要可用模型。对外部署须启用认证、配置随机签名密钥及数据库连接，禁止使用示例密码。

## 源码导航

| 目录或文件 | 职责 |
|---|---|
| evoagent/api.py、service.py | API、任务入口与编排 |
| evoagent/harness.py、runtime.py | 工作流、预算与状态恢复 |
| evoagent/agentic_core.py、reviewer.py | 角色协作、工具循环 |
| evoagent/context_manager.py、memory.py | 上下文与记忆 |
| evoagent/evolution*.py、skill_evolution.py | 双轨候选与版本 |
| evoagent/evaluation*.py、gates.py | 回放评测与门禁 |
| tests/、evaluation_data/、scripts/ | 测试、受控数据和实验入口 |
| skills/、web/ | Skill 和控制台 |

## 验证与边界

运行 python -m unittest discover -s tests -v。受控实验入口为 python scripts/run_controlled_experiments.py，真实模型评测需要单独配置模型和数据。详见 [验证说明](VALIDATION.md)。

报告和修复建议必须经过人工确认。受控数据与模拟模型结果不可直接外推真实项目。运行截图待环境依赖满足后补充。

## 来源与使用

项目基于取得公开发布许可的 EvoAgent 源码进行整理，保留原有实现和署名信息。维护者小zun。当前未附通用开源许可证，请遵守原代码及第三方依赖的授权边界。