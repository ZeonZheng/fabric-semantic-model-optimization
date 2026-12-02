# 开发指南

## 本地准备

使用 Python 3.10+ 与独立虚拟环境。静态检查依赖 PyYAML，可通过 python -m pip install PyYAML 安装。从仓库根目录运行 python tests/validate_repo.py。Fabric Spark、SemPy 和实际云端访问需要独立运行环境。

## 源文件与生成关系

| 修改目标 | 编辑入口 | 产物及检查 |
| --- | --- | --- |
| 模型质量规则 | scripts/model_quality_rules.py | upgrade_notebook_v2.py 嵌入 Scanner |
| 归并、优先级与行动建议 | scripts/quality_rules.py | upgrade_notebook_v2.py 嵌入 Scanner |
| 业务表整理逻辑 | scripts/upgrade_notebook_v2.py 的 CURATION_CELL | Scanner 对应 cell |
| Notebook 其他运行逻辑 | src/SMO_Optimization_Scanner.Notebook/notebook-content.ipynb | 同时核查更新器会修改的 cell |
| 模型和报表 | scripts/build_v2_analytics.py | src 下 TMDL 与 PBIR |
| 部署行为 | scripts/deploy_core.py | 部署 Notebook 调用 |
| 部署来源 | config/deployment_config.yaml 与 scripts/Deploy_SMO_Analytics.ipynb | tests/validate_repo.py 同步校验 |
| Pipeline | src/Load_SMO_Data.DataPipeline/pipeline-content.json | 参数及 Notebook 引用 |

按修改范围运行相应生成器，然后检查 git diff 和静态验证。生成器会写入文件，建议在干净工作树或独立 worktree 执行。

```bash
python scripts/upgrade_notebook_v2.py
python scripts/build_v2_analytics.py
python tests/validate_repo.py
git diff --check
```

Notebook 更新器以现有 Notebook 为输入，嵌入规则并替换特定 cell。它包含历史升级替换逻辑，修改前应阅读 main()。模型/报表生成器执行 write_model() 和 write_report()，手工修改生成结果需要同步其生成源。

## 分支及版本

当前开发分支为 codex/track-c-operationalization-governance。部署来源仍固定 codex/m6-4，是继承的 M6 基线配置。直接运行现有 bootstrap 将下载该来源。

准备部署 Track C 时，同步调整 bootstrap 的 branch、manifest 的 source.branch 和 validate_manifest 中的分支约束。先在指定 ref 验证，再执行云端部署。记录实际 ref/commit 与运行版本，避免用开发分支名称推断云端版本。

Solution 与 Scanner 版本分别维护。功能发布时同步相应配置、Notebook metadata/常量、更新器及验证断言。纯文档整理无需升级运行版本。

## 验证层次

本地检查涵盖 JSON、Notebook、manifest、TMDL/PBIR 契约、规则回归与样例。云端检查涵盖部署、身份访问、真实扫描、业务表一致性及权限清理。验收证据应附版本、环境、运行标识与实际输出摘要。
