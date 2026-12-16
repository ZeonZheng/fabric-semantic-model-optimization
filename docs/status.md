# 当前项目状态

更新日期 2026-12-16。此文件是当前进度的统一入口，历史记录通过文档索引追溯。

| 项目 | 当前状态 | 依据 |
| --- | --- | --- |
| 代码基线 | Solution 0.6.22 / Scanner 2.6.6 | manifest 与 Notebook |
| 开发分支 | codex/track-c-operationalization-governance | 当前工作分支 |
| 部署来源（代码配置） | codex/track-c-operationalization-governance | bootstrap、manifest、validate_manifest 统一切换；云端未重新部署 |
| M6 扫描/报表 | 已有历史验收 | M6.5 / M6.6 文档 |
| M6.7 Agent 消费层 | 已有历史验收 | M6.7.1–M6.7.4 文档 |
| M7.1 | 核心方向已确认，需求已整理 | 当前会话决定与 track-c.md |
| M7.2.A | V1 方案已收敛，未完成运行验证，等待环境 | track-c.md、11-30 POC 记录 |
| SPN | 源码已有认证入口，端到端未验证 | Scanner 认证分支 |
| 临时授权闭环 | V1 Workspace-level 优先，待实现及实测 | 2026-12-07 决定、track-c.md |
| Model-level 授权 | 后置研究，非当前阻塞 | Dataset API App principal 限制 |
| Key Vault | V1 不引入，安全凭据注入待确认 | Semantic Link SPN 支持 |
| RLS / 分发 | 后置 | 项目负责人决定 |

## 当前阻塞及环境决定

2026-11-30，项目负责人报告 TEST tenant 无 Fabric capacity，并决定停止该环境测试。浏览器观察到两个 Notebook 无法打开，容量缺失与错误之间的因果关系未经独立验证。当前任务应选择可用运行环境。

截至 2026-12-07 的授权 POC 尚未调用授权 API、未启动 SPN 扫描或新增权限。2026-12-16 的用户身份 API 扫描验证独立于该 POC。历史 TEST / PROD 成功记录描述其记录时点，云端当前状态与部署版本仍需重新确认。

## 下一步

1. 跟进 2026-12-16 的 Refresh History 415：确认目标模型类型和 API 行为；已确认该 collector 失败导致 PARTIAL。确认后续 SPN POC 的运行环境和目标范围。
2. 执行者核对部署 ref、实际版本、SPN（无额外 Entra API permissions）、admin token、tenant settings、运行时凭据与权限基线。
3. 在批准的受控 workspace/model 串行验证 Admin API workspace grant → SPN scan → revoke → 恢复基线；Member 是首轮建议角色，非已证实最小权限。
4. 验证成功与失败清理路径，记录脱敏运行证据；通过后再推进 Pipeline 自动化、降权和模型级授权研究。

## 最近更新

- 2026-12-16：复核状态分类、各 collector 的默认开关、Lakehouse 模式识别和落表路径；操作指南已补充字段说明。按负责人要求，模式覆盖验证及 Report 中按 analysis ID 展示各模块结果和用户可理解原因已列为 [后续待办](roadmap.md)，尚未实现或云端验证。

- 2026-12-16：负责人提供 PARTIAL 模型的 Spark SQL 结果：BPA、VPA SUCCEEDED；refresh history FAILED，API 返回 HTTP 415 InvalidRequest（仅支持 model-based dataset）；capacity_name 存在可选 warning。模型存储/连接模式及 API 失败根因尚未确认，不将 415 一概视作不适用；需排查模型类型、API 与环境行为。该失败导致 PARTIAL，非模型刷新本身已失败的证据。

- 2026-12-16：负责人提供第二个模型扫描结果，报表显示 SUCCEEDED（Scanner 2.6.6）；此前另一个模型为 PARTIAL；后续查询确认 refresh history 失败，具体原因仍待分析。基于仓库源码审查：扫描目标未限定 Import；DirectQuery、复合模型和跨模型依赖的完整覆盖尚未实测，Live Connection 薄报表应定位其源语义模型。PARTIAL 由启用的 BPA、VPA、metadata、refresh、usage 或 Direct Lake 步骤失败触发（若全部启用核心 BPA/VPA 都失败则为 FAILED）；详见操作指南。

- 2026-12-16：负责人在可用环境使用已登录用户身份，通过 Fabric REST API 触发 Load_SMO_Data 的指定 workspace/model 扫描；POST 返回 202，GET 状态先为 InProgress，随后为 Completed，failureReason 为 null。负责人确认结果已出现在报表，显示 Scanner 2.6.6、扫描状态 PARTIAL；PARTIAL 的 collector 原因及完整性待核查。Pipeline 完成不等于全部扫描检查成功，也不证明 SPN、grant/revoke 或云端部署 ref 已验证。详见 [API 运行指南](runbooks/operations.md#通过-fabric-rest-api-运行与查询)。

- 2026-12-07 按负责人要求切换部署来源至 `codex/track-c-operationalization-governance`，同步 bootstrap、manifest、验证约束及交接文档。未修改 Solution/Scanner 版本或云端资源；完整 Python 回归及云端验证待执行。

- 2026-12-07 负责人确认 Workspace-level Access First；规格补充身份分离、Key Vault 非必需、Admin API、POC 顺序及验收边界。仅文档更新，未执行真实授权、扫描或撤权。

- 2026-12-02 整理 README、agent 接手约定、开发与操作指南，补录 TEST 停止决定及 Track C 需求。
- 2026-11-30 完成初步访问检查，Notebook 打开受阻，随后停止 TEST 路径。

## 交接记录格式

后续更新记录日期、任务、修改及 commit、验证方法和结果、环境与 run ID（如适用）、剩余阻塞、下一步执行者和清理结果。缺少证据的项目标记为待验证。
