# 路线图

| 阶段 | 目标 | 状态与完成依据 |
| --- | --- | --- |
| M6.5 | 规则质量、误报校准和归并 | 历史验收已记录 |
| M6.6 | 报表与模型覆盖验证 | 历史验收已记录 |
| M6.7 | Data Agent、Copilot Studio、Teams | 历史验收已记录 |
| M7.1 | Track C 核心需求 | 负责人确认，规格已补录 |
| M7.2.A | Workspace-level grant → SPN scan → revoke POC | V1 范围已确认；等待运行环境及真实身份/权限验证 |
| Track C 后续 | Pipeline 自动化与审计 | POC 通过后实施；失败、重试、取消与清理恢复 |
| 权限及身份优化 | 最小 workspace role、模型级授权、非个人 Admin 身份、正式凭据管理 | 后置，不阻塞 V1 |
| 扫描模式与覆盖 | 验证 Import / DirectQuery / Direct Lake / Composite、跨模型与 workspace 依赖；改进模式识别和 UNKNOWN / NOT_EVALUATED 处理 | 待办；不假设 415 均为不适用，验证权限与失败路径 |
| Report 扫描透明度 | 按单次 analysis ID 展示整体状态及各模块成功、失败、未运行、不适用和可理解原因 | 待办；关联最新运行与可用结果，避免泄露原始错误中的敏感信息；需补足 metadata 独立状态并校验模型与报表覆盖 |
| 分发与 RLS | 用户访问与结果隔离 | 后置，范围待细化 |

当前任务及阻塞以 [status.md](status.md) 为准。阶段验收条件见 [Track C](track-c.md)，历史证据见 [索引](README.md)。后续阶段编号在范围确定后分配。
