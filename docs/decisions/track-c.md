# Track C 决策记录

整理日期 2026-12-07，依据当前项目会话。

| 决定 | 状态 | 原因与后果 |
| --- | --- | --- |
| 管理员托管，长期优先 SPN | 已确认方向 | 降低个人账号依赖，需验证实际身份 |
| POC 授权/撤权可用管理员用户 | 已确认 | 先验证自动化流程，后续优化身份 |
| 扫描优先 SPN，允许用户模式验证流程 | 已确认 | 验收记录分别注明身份与覆盖范围 |
| Key Vault 后置 | 已确认 | TEST 无 Azure 订阅，后续环境另定凭据机制 |
| 停止 2026-11-30 TEST 测试路径 | 已确认 | 用户报告无 Fabric capacity，新的环境待选 |
| Report + RLS 分发 | 倾向且后置 | 具体授权与隔离方案待设计 |

| Workspace-level 临时授权优先 | 2026-12-07 负责人已确认 | 先跑通闭环；模型级授权研究后置 |
| Workspace 授权、Model 扫描 | 已确认 V1 方向 | 复用现有 model scope，不声称具备模型级安全隔离 |
| Admin API Grant/Revoke | V1 技术方案，待实测 | Power BI Admin API 支持 App 主体；实际 token scope/ID/传播需验证 |
| Scanner App 无额外 Power BI/Graph API permissions、无 Admin role | V1 配置基线，待运行验证 | 用 tenant setting、资源权限与独立管理员授权；不扩大 Scanner 权限 |
| V1 直接 SPN 凭据，Key Vault 非必需 | V1 配置基线，待安全注入验证 | 不依赖 Azure subscription；不得明文持久化凭据 |
| 首轮 Member、单一受控 workspace/model、串行 | 实施建议，待环境及权限范围批准 | Member 不是最小权限且可修改内容；后续 Contributor/Viewer + Build 研究；不自动提升 Admin |
| 失败清理、基线保护和撤权验证 | V1 验收边界 | 撤权不确定不得标记成功，正式自动化需独立恢复机制 |

最小权限、并发授权所有权、凭据机制与新环境仍是待决事项。当前 [状态](../status.md) 与 [规格](../track-c.md) 提供后续工作入口。
