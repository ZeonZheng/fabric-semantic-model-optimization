# Agent 接手指南

## 阅读与工作顺序

1. 阅读 README.md 和 docs/status.md，确认当前任务及停止的环境路径。
2. 阅读 docs/architecture.md、docs/development.md、docs/track-c.md（V1 实施顺序与验收）和 docs/decisions/track-c.md（已确认决定与待验证建议）。
3. 根据任务按需阅读 docs/data-contract.md 和 docs/README.md 中的验收证据。
4. 检查 git status、当前分支与最新提交，保留已有未提交修改。

## 修改入口

规则源在 scripts/model_quality_rules.py 和 scripts/quality_rules.py。scripts/upgrade_notebook_v2.py 将规则及业务整理逻辑写入扫描 Notebook。scripts/build_v2_analytics.py 生成 Semantic Model 和 Report。先阅读开发指南中的源文件映射，再编辑及生成相关产物。

## 验证与交接

运行 python tests/validate_repo.py 并记录结果。涉及生成器时检查生成 diff。云端验收需要记录环境、代码 ref、执行身份类型、run ID、实际结果及清理结果。本地检查通过仅证明其覆盖的契约。

完成实质修改后更新 docs/status.md。阶段证据保留原路径，在 docs/README.md 索引。交接应包含修改摘要、检查结果、阻塞、下一步及相关 commit。已有会话授权按其范围继续适用。

## 当前执行边界

2026-11-30 的 TEST 路径已由项目负责人停止。M7.2.A 等待确定运行环境。进入云端操作前核对租户、workspace、目标模型及实际部署 ref。代码中的 SPN 模式存在，运行验收仍待完成。当前 bootstrap、manifest 和 validate_manifest 的部署来源已统一为 `codex/track-c-operationalization-governance`；不得误用旧的 `codex/m6-4` 部署 Notebook。云端实际版本及 ref 仍需核验。

凭据、token、客户数据与未脱敏输出应使用仓库外的安全位置。临时授权设计须保留原有权限，并记录本轮新增权限的清理结果。

## 当前任务：M7.2.A

- 执行基线：2026-12-07 负责人确认 Workspace-level Access First / Model-level Access Later。不要因模型级授权研究阻塞 POC。
- 下一步首先确认可用环境和批准的目标范围；随后复用现有 Scanner 的 SPN 入口，验证 Admin API grant → SPN scan → revoke → 权限恢复。先单一受控 workspace/model、串行，Member 为建议候选而非既定最小权限。
- Scanner App 不添加无关 Entra API permissions 或 Fabric Admin role；Key Vault 不属于 V1 必需项，须先确认安全凭据注入。不得静默回退到用户身份。
- 保留原有权限；失败、超时和不确定 grant 结果也要核对及清理。未核验撤权不得报告成功。先 POC，再 Pipeline 集成；后续再优化权限粒度、凭据管理及 RLS。
- 本轮仅规划文档变更，不代表代码或云端已实施。遇到环境、身份、授权范围或安全注入不明时报告具体阻塞。交接以 status.md 为准。
