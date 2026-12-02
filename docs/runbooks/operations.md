# 部署、运行与排障

## 执行前

阅读 [当前状态](../status.md)，确认本次环境和目标范围。核对可用 Fabric capacity、运行身份、目标模型访问、所需 XMLA 路径和部署 ref。2026-11-30 TEST 路径已停止。

## 部署与升级

1. 检查 bootstrap 和 manifest 指向预期来源，详见 [开发指南](../development.md)。
2. 在执行 workspace 导入 scripts/Deploy_SMO_Analytics.ipynb，配置部署参数并运行。
3. 验证 Environment 发布、Lakehouse 业务表初始化、SQL endpoint 同步、Semantic Model refresh 以及 Report 绑定。
4. 记录 ref、Solution/Scanner 版本、环境、部署输出及失败项。

部署按 item 名称创建或更新，重新运行前核对目标 workspace 和现有 item。

## 日常扫描

运行 Load_SMO_Data，设置 workspace_ids。model_ids_optional 留空会扫描指定 workspace 内符合条件的模型，单模型验收应明确填写模型 ID。

检查 Pipeline 和 Notebook 结果、run ID、各 collector 状态及业务质量 gate。成功模型应在 analysis_control.semantic_model_analysis_runs、semantic_model_metadata.semantic_models、semantic_model_optimization.semantic_model_optimization_overview 中有对应记录。其他证据表允许按 collector 解释为空。

最新执行失败时，业务表可能保留之前可用分析。对照执行历史和当前业务状态解读结果。

## Track C 验收

按 [规格](../track-c.md) 验证授权前基线、临时授权、实际扫描身份、结果及撤权。当前自动化闭环仍待实现与实测。

## 排障与证据

| 现象 | 检查方向 |
| --- | --- |
| Notebook 无法打开 | item 是否存在、当前租户、workspace 访问及 capacity 状态 |
| XMLA/模型访问失败 | 实际扫描身份、模型和依赖数据源权限、网络及容量配置 |
| 部分采集失败 | collector 错误与 PARTIAL 状态、可选 enrichment warnings |
| 报表数据与运行状态不一致 | 最新执行记录和最新可用业务状态、模型 refresh 与筛选上下文 |
| 撤权失败 | 保存本轮新增权限清单、错误和重试结果，持续追踪清理 |

记录脱敏错误、时间、环境、版本、run ID、预期及实际结果。凭据保存在运行时安全配置中。
