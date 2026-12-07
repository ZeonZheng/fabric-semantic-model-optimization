# Semantic Model Optimization Analytics

基于 Microsoft Fabric 的语义模型只读分析方案，帮助平台团队和模型负责人发现模型质量、性能及存储问题，并通过 Power BI Report 与 AI Agent 查看证据和改进建议。

## 当前进度

当前迭代为 **Track C — Operationalization & Governance**。M7.1 核心方向已由项目负责人确认，M7.2.A 的运行验证等待可用环境。2026-11-30 的 TEST 测试路径已停止。2026-12-07 已确认 V1 优先 Workspace-level 临时授权、Model-level 扫描，复用 SPN 认证，Key Vault 非必需；先验证 grant → scan → revoke，再整合 Pipeline。完整状态、阻塞与下一步统一维护在 [项目状态](docs/status.md)。

代码基线为 Solution **0.6.22** / Scanner **2.6.6**。历史验收记录覆盖扫描质量、三页报表和 Agent 消费层。云端当前部署版本需要在执行前重新核验。

## 从这里开始

| 目的 | 入口 |
| --- | --- |
| AI agent 接手 | [AGENTS.md](AGENTS.md) |
| 了解阶段、阻塞及下一步 | [项目状态](docs/status.md) · [路线图](docs/roadmap.md) |
| 本地开发与生成产物 | [开发指南](docs/development.md) |
| 部署、运行与排障 | [操作指南](docs/runbooks/operations.md) |
| 理解架构及数据 | [架构](docs/architecture.md) · [数据契约](docs/data-contract.md) |
| Track C 需求与验收 | [Track C 规格](docs/track-c.md) |
| Agent 配置与历史证据 | [文档索引](docs/README.md) |

## 方案组成

| 组件 | 作用 |
| --- | --- |
| Deploy_SMO_Analytics | 部署及升级入口，创建或更新 Fabric items |
| SMO_Scanner_Environment | 提供扫描所需扩展库 |
| Load_SMO_Data | 日常扫描 Pipeline，接收 workspace_ids 和 model_ids_optional |
| SMO_Optimization_Scanner | 元数据、BPA、VertiPaq、刷新及 Direct Lake 检查 |
| SMO_Analytics_Lakehouse | 技术历史与 11 张业务消费表 |
| SMO_Analytics_SM | Direct Lake on SQL 消费模型 |
| SMO_Analytics_Report | Start here、Review issues、Storage 三页报表 |
| Fabric Data Agent / Copilot Studio / Teams | 已有配置和历史验收记录的 AI 消费层 |

扫描器读取目标模型，将分析结果写入方案 Lakehouse。Track C 计划加入临时 workspace 授权、撤权和运行审计（尚未实现及实测），详见规格中的实现及验证状态。

## Track C V1 执行架构（待实施）

![Track C V1 — Workspace-level authorization, model-level scanning](docs/assets/track-c-v1-execution-architecture.svg)

V1 采用 workspace 级临时授权、指定模型扫描及撤权核验。此图为目标设计，尚未完成运行验收。详细实施与安全约束见 [Track C 规格](docs/track-c.md)。

## 仓库地图

| 路径 | 内容 |
| --- | --- |
| config/ | 部署来源、版本、item 顺序和目录配置 |
| scripts/ | 部署引擎、规则源代码、Notebook 更新器和分析产物生成器 |
| src/ | 可部署 Notebook、Pipeline、Environment、TMDL 与 PBIR |
| tests/ | 静态验证、规则回归与验收样例 |
| docs/ | 当前状态、架构、开发操作说明、决策和阶段证据 |

## 本地快速检查

需要 Python 3.10+ 和 PyYAML。推荐独立虚拟环境，安装 PyYAML 后在仓库根目录运行。

```bash
python tests/validate_repo.py
```

本地验证覆盖定义与规则契约。云端部署、身份权限、实际扫描及撤权需按操作指南单独验收。

## 部署来源

本分支用于 Track C 开发及测试部署。自 2026-12-07 起，bootstrap、manifest 与验证脚本统一指向 `codex/track-c-operationalization-governance`；`codex/m6-4` 保留为历史 M6 基线。请使用当前分支的最新版部署 Notebook，旧的云端 Notebook 不会自动更新。部署前核对实际 ref/commit，按 [开发指南](docs/development.md) 执行验证。配置切换不代表已完成云端部署。

## 项目边界

- 目标模型执行只读分析。
- 代码库保存实现和脱敏证据，凭据使用运行时安全配置。
- 收益估算需通过独立的前后对比验证。
- 日常扫描从 Pipeline 进入，部署 Notebook 用于初始化与升级。
