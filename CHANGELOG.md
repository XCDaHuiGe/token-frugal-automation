# Changelog

本项目遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [2.0.0] - 2026-12-11

**定位升级**：从「省 token 的自动化标准包」（面向定时取数/推送类）升级为「通用 Agent Skills 优化、标准化与质量保障工具」。

### 新增

- **三档定级模型** LITE / STANDARD / ADVANCED：按档位设定期望与体积上限（4/6/8 KB），分类不强制改造实现。
- **平台能力探测**（`classify`）：动态加载 / 并行 / 后台能力未知时保守取 `False`，避免设计出无法执行的方案。
- **九步迁移引擎**（`migrate`）：inventory → analyze → constraints → classify → plan → execute → check → regress → report；强制备份、拒绝覆盖、状态机（`planned / draft_pending_wiring / ready`），未完成接线不算完成。
- **基准验收**（`verify` / `bench`）：正常 / 缺失输入 / 边界 / 异常 / 工具不可用 / 重复执行 / 关键产物 / 文件产物 / 外部操作九类用例 + `MANUAL_ACCEPT` 人工清单；未通过不得发布。
- **真实积分统计**（`metrics`）：CSV 导入，Task 数 / 首次成功 / 重试 / 积分等真实字段与 token 估算分离呈现。
- **口径无丢失校验**（`diff`）：数字 + contract 叶子 + 口径原文行三维比对。
- **离线自检**（`selftest`）：14 项检查，不联网、不修改已安装技能。
- **单入口 CLI**：`main.py` 统一调度全部子命令，替代 V1 各自独立 CLI 的 scripts/。

### 变更

- 审计类别重构为 **A 结构 / B 指令 / C 执行 / D 质量** 四类共 18 条规则，**每条结论强制附证据**（`require_evidence=true`）。
- **移除自审豁免**：删除 V1 的 `score = max(score, 92)`，本包按同一权重计分。
- token 估算公式调整（计入流程 overhead 与副作用/中断风险），**跨版本绝对值不可比**，仅同版本内看趋势。
- 输出协议 `STATE / CHECK / PUSH` 保留为可选约定（不再强制）。
- `chars_per_token=2.6` 与 V1 一致，便于历史对照。

### 实测（本机 22 个真实技能包）

| 口径 | V1.0 | V2.0 |
|---|---|---|
| 纳入包数 | 22 | 22 |
| 估算 token/轮 | 126,099 | 157,273 |
| 可省 | 114,181 (90.5%) | 122,798 (78.1%) |
| P0=0 包数 | —（无 P0 概念） | 20/22 |

V2 估算更高是因为把流程开销与风险维度纳入估算（刻意更保守），不是能力退化。

## [1.0.0] - 2026-12-11

- 首版：极致省 token 的自动化任务标准范式与审计工具（单入口脚本 + 三行摘要协议）。
- 包含 `audit.py` / `migrate.py` / `diff_contract.py` 三个独立 CLI 与评分审计。
- 22 个技能包基线审计：合计约 128,320 tok/轮，可省 116,189（90.5%）。

[2.0.0]: https://github.com/<your-name>/token-frugal-automation/compare/v1.0.0...v2.0.0
[1.0.0]: https://github.com/<your-name>/token-frugal-automation/releases/tag/v1.0.0
