# Track C — Operationalization & Governance

更新日期：2026-12-07。M7.1 核心方向已确认；M7.2.A 为下一项运行验收任务。以下是目标规格，不代表已实现或已部署。

## 已确认目标与 V1 范围

- 管理员托管，扫描身份优先专用 SPN，授权/撤权身份与扫描身份分离。
- 2026-12-07 负责人确认：**Workspace-level Access First, Model-level Access Later**。V1 不再阻塞于模型级授权研究，先验证完整临时授权闭环。
- 临时权限覆盖目标 workspace；实际扫描仍严格遵循现有 `workspace_ids` 与 `model_ids_optional` 合同。不把扫描范围限制误认为安全权限隔离。
- POC 使用 Fabric Admin 用户执行授权和撤权；Scanner 使用 SPN。用户模式可用于诊断，但不能代替 SPN 验收。
- Key Vault 非认证必需项，V1 不引入；复用现有直接 SPN 凭据认证入口。结果分发、Report + RLS 后置。
- TEST tenant 的 2026-11-30 路径已经停止；新环境待负责人确定。

## 身份与凭据

| 身份 | V1 职责与约束 |
| --- | --- |
| Admin identity | Fabric administrator 的 delegated Power BI token，核验 Tenant.ReadWrite.All scope；调用授权/撤权 Admin API |
| Scanner SPN | 专用 App Registration，无 Fabric Admin role，不为此扫描方案添加 Power BI/Graph API permissions；仅允许所需 Fabric/Power BI tenant settings 与临时资源权限 |
| Notebook/Pipeline execution identity | 独立核验实际运行身份、SMO Host 写入权限、token 获取能力；不得假设等于 Scanner SPN |
| Consumer identity | 后续 Report + RLS 设计 |

SPN 认证使用 tenant ID、application/client ID 和运行时安全注入的 client secret（或后续证书）；Entra ID 签发 token，Semantic Link 负责认证。Key Vault 只是可选凭据存储。明确区分 client ID、App Registration object ID 与 Enterprise Application/service principal object ID；Admin API principal 标识按官方合同及实际返回验证。不得把 secret/token 写入 Git、持久化 Notebook、普通 Pipeline 参数、运行日志或保存的输出。若没有安全注入方式，停止云端执行并报告阻塞。

Preflight 检查 SPN 所在允许组、适用的 Fabric/Power BI public API tenant setting、目标 capacity/XMLA 可用性、各 collector 支持情况及 Host Lakehouse 写入身份。Scanner 使用 workspace_user profile；现有 governance_admin enrichment 不是临时授权模块，也不应给 Scanner 增加 Admin 权限。

## V1 目标执行架构

![Track C V1 — Workspace-level authorization, model-level scanning](assets/track-c-v1-execution-architecture.svg)

上图用于快速理解身份分离、workspace 级授权和 model 级扫描范围；以下流程及验收条款为详细实施依据。图形源文件为 SVG，设计变更时同步维护。

```mermaid
flowchart TD
    A[Validate request and identity] --> B[Snapshot existing workspace access]
    B --> C{Safe to grant?}
    C -->|No| X[Stop and record baseline]
    C -->|Yes| D[Admin API grant temporary workspace role]
    D --> E[Verify effective SPN access]
    E --> F[Existing SMO Scanner with explicit model scope]
    F --> G[Persist results and quality gate]
    G --> H[Revoke run-owned grant]
    D -. failure or uncertain outcome .-> H
    E -. failure .-> H
    F -. failure .-> H
    H --> I[Verify removal and finalize audit]
```

授权与扫描分离；复用现有 scanner、Environment、Lakehouse、业务数据契约及质量门。首轮使用一个受控目标 workspace、一个明确的 model、串行执行，不改变默认扫描合同。待最小 POC 成功后再整合到现有 Load_SMO_Data Pipeline；Pipeline 活动划分与实现方式待设计。

## API 及角色策略

以 Power BI Admin API 为 V1 候选接口（实际 token、标识符、响应与传播延迟仍需验证）：

| 操作 | 方法与路径（https://api.powerbi.com/v1.0/myorg） |
| --- | --- |
| Baseline / verify | GET /admin/groups/{groupId}/users |
| Grant | POST /admin/groups/{groupId}/users |
| Revoke | DELETE /admin/groups/{groupId}/users/{user} |

Grant payload 示例（占位值，不含凭据）：

```json
{
  "identifier": "<service-principal-object-id>",
  "principalType": "App",
  "groupUserAccessRight": "Member"
}
```

DELETE 的 user 使用 service principal 对应 object ID，POST identifier 在受控 POC 核对。Member 为首轮 POC 建议角色，依据微软 SPN/XMLA 指引；未证明是最小角色。Member 具有内容修改和共享能力，必须在明确批准的受控 workspace 使用，Scanner 仍只执行只读操作，禁止修改、刷新或部署目标模型。不得自动升级到 Admin。后续优先验证 Contributor，再研究 Viewer + Build、模型级及 group 间接授权。

Power BI Dataset POST/PUT 权限接口明确不支持 App principal 直接授权；Fabric Core Workspace role API 需要已有相应 workspace 角色，故不能假定 Tenant Admin 能直接使用它。尚未确认满足本项目需求的通用模型级 Admin grant/revoke API；不将此结论表述为所有 item-level 权限均不可行。

## M7.2.A 实施顺序（下一位 Agent 执行入口）

1. 由负责人指定可运行租户、SMO Host workspace、受控目标 workspace/model、允许的身份与授权范围。核对实际部署版本/ref；当前 bootstrap/manifest/validate_manifest 已统一指向 codex/track-c-operationalization-governance；使用新版部署 Notebook 并完成本地验证，不假设云端已切换。
2. 检查现有 SPN auth 代码和 collector 调用路径；验证 admin token、SPN token、安全凭据注入及基线访问。区分 401/403 与网络、capacity、模型不可用等故障。不要重启已停止的 TEST 路径。
3. 在无预先有效访问的测试目标上，持久记录授权意图、初始直接角色及有效访问结果。若原有直接/间接权限存在或身份不清晰，停止本次隔离 POC，不覆盖或撤销已有权限。
4. Admin API 临时 grant，核验角色与 SPN 实际访问；采用有界轮询、处理 429/Retry-After。未生效不扫描。
5. 使用 SPN 运行现有 Scanner，记录 run ID、各 collector 的成功/失败/不适用及 quality gate；不允许静默 fallback 到用户身份。
6. 无论成功、失败、部分授权、超时或 API 响应不确定，执行权限状态核对及本次新增权限清理；仅在确认 run ownership 后撤销，不能误删原有或第三方授予的权限。
7. 查询角色并用新 SPN 连接确认恢复基线。撤权失败或结果不确定须标记 CLEANUP_PENDING/FAILED（建议状态名），记录脱敏证据、阻止同一 SPN/workspace 新扫描并执行受控重试/人工处置；不能报告完整成功。
8. 在受控环境验证至少正常路径与扫描失败路径。记录结果后再推进 Pipeline 自动化、审计和降权。

V1 同一 SPN/workspace 不允许重叠运行；串行是 POC 简化策略。正式自动化须有持久 grant ledger、互斥/权限所有权、幂等重试及取消/进程中断后独立清理或 reconciliation；仅依赖 finally 不足以覆盖进程终止。具体状态表、超时及重试参数待实现时确定。

## 验收条件

- 记录环境、代码 ref、真实执行身份、初始权限、请求/结果时间、run ID、grant/revoke 证据（不含 token/secret）。
- SPN 无目标访问 → Admin grant → SPN 有效访问 → 指定模型扫描及 quality gate → revoke → 恢复基线。
- 分别记录核心与可选 collector 成功、缺失及限制（例如 Refresh History Write 要求、Direct Lake 底层权限、XMLA/RLS/SSO 限制）；不把部分成功标成完整覆盖。
- 不修改目标模型或影响既有权限；失败路径可清理；撤权未核验不得标记验收通过。
- 用户身份成功不能替代 SPN 实际运行证据。
- 运行完成更新 status.md、证据索引与交接记录；本地静态检查不能替代云端验收。

## 后续范围

Pipeline 自动化与可靠清理 → 最小 workspace role 和模型级授权研究 → 非个人 Admin execution identity 与正式凭据管理 → Report + RLS。阶段编号按实际范围分配，不在 POC 前重构 Scanner 或报表。

## 官方依据

- [Admin AddUserAsAdmin](https://learn.microsoft.com/en-us/rest/api/power-bi/admin/groups-add-user-as-admin)
- [Admin DeleteUserAsAdmin](https://learn.microsoft.com/en-us/rest/api/power-bi/admin/groups-delete-user-as-admin)
- [Dataset POST permissions](https://learn.microsoft.com/en-us/rest/api/power-bi/datasets/post-dataset-user-in-group)
- [Dataset PUT permissions](https://learn.microsoft.com/en-us/rest/api/power-bi/datasets/put-dataset-user-in-group)
- [Fabric Workspace role assignment](https://learn.microsoft.com/en-us/rest/api/fabric/core/workspaces/add-workspace-role-assignment)
- [Semantic Link SPN support](https://learn.microsoft.com/en-us/fabric/data-science/semantic-link-service-principal-support)
- [Power BI SPN configuration](https://learn.microsoft.com/en-us/power-bi/developer/embedded/embed-service-principal)
- [SPN XMLA automation](https://learn.microsoft.com/en-us/power-bi/enterprise/service-premium-service-principal)

当前实现与阻塞见 [status.md](status.md)，已确认决定及建议区别见 [decisions/track-c.md](decisions/track-c.md)。
