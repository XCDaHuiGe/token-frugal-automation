# Token-Efficient Skills · token-frugal-automation

[![Version](https://img.shields.io/badge/version-2.0.0-blue)](CHANGELOG.md)
[![Python](https://img.shields.io/badge/python-%E2%89%A53.8-informational)](#%E5%AE%89%E8%A3%85)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)
[![Tests](https://img.shields.io/badge/tests-28%2F28%20passed-brightgreen)](#%E6%B5%8B%E8%AF%95)
[![Selftest](https://img.shields.io/badge/selftest-14%2F14%20OK-brightgreen)](#%E6%B5%8B%E8%AF%95)

一套面向 Agent Skill 的**优化、标准化与质量保障工具包**：把「多轮对话式执行」收敛为「单入口脚本 + 机器摘要协议」，让每次运行的 token 消耗**可度量、可对比、可验收**。

> 适用于任意 Agent Skill：数据分析、文件处理、浏览器自动化、API 集成、内容生成、业务自动化、复杂自主任务。纯 Python 标准库实现（Python ≥ 3.8），Windows / macOS / Linux 通用。

---

## 它解决什么问题

| 痛点 | 本工具的对策 |
|---|---|
| Skill 越写越大，每次全量加载烧 token | 三档定级（LITE/STANDARD/ADVANCED）+ SKILL.md 体积硬上限（4/6/8 KB） |
| 「读全文 → 讨论 → 再执行」多轮空转 | 单入口 `main.py` + 三行机器摘要协议（`STATE / CHECK / PUSH`） |
| 优化全靠感觉，没有基准 | 四类审计（A 结构 / B 指令 / C 执行 / D 质量），**每条结论强制附证据** |
| 改版后口径丢失、功能悄悄变了 | 迁移前后 `diff` 口径校验 + `verify` 基准验收（未通过不得发布） |
| 只报 token 估算，无法核对真实开销 | `metrics` 单独统计真实积分，与 token 估算严格分开展示 |

本机 22 个真实技能包的批量审计结果：**可省约 78% token/轮**（V2 保守口径；V1 口径约 90.5%），20/22 包 P0=0。详见 [测试结果与已知限制](skill/docs/KNOWN_LIMITS.md)。

---

## 快速开始

```bash
git clone https://github.com/<your-name>/token-frugal-automation.git
cd token-frugal-automation/skill

python main.py --version      # V2.0.0
python main.py selftest       # 离线自检（不联网、不改任何已安装技能）
```

### 安装到妙手 / CatPaw（作为技能使用）

把 `skill/` 整个目录复制到你的个人技能目录，重启会话生效：

```bash
# Windows（<user-id> 为你的妙手用户 ID）
xcopy /E /I skill "%USERPROFILE%\.meituan-catpaw\<user-id>\skills\token-frugal-automation"
```

之后在妙手对话中直接说「审计这个 skill」「优化一下我的取数技能」即可触发。

---

## CLI 参考

唯一入口 `skill/main.py`，八个子命令：

| 命令 | 用途 | 示例 |
|---|---|---|
| `classify` | 定级 + 结构清单 + 平台能力探测 | `python main.py classify ./my-skill` |
| `audit` | 四类审计（逐条带证据），可批量排名 | `python main.py audit ./my-skill --json out.json` |
| `audit --all` | 批量审计并排名 | `python main.py audit --all <skills_root>` |
| `migrate` | 九步迁移（自动备份、拒绝覆盖，`--dry-run` 先看方案） | `python main.py migrate ./old ./new --dry-run` |
| `diff` | 迁移前后口径/数字/规则无丢失校验 | `python main.py diff ./old ./new` |
| `verify` | 前后基准验收（含产物比对） | `python main.py verify ./new --baseline ./old` |
| `bench` | 重复执行稳定性 | `python main.py bench ./new --runs 5` |
| `metrics` | 真实积分统计（CSV 导入），与 token 估算分离 | `python main.py metrics report --csv real.csv` |

常用参数：`--json <out>` 输出明细 JSON｜`--skip-tests` 跳过目标自带测试｜`--tier` 指定档位｜`--baseline <dir>` 指定基线。

---

## 三档模型

| 档位 | SKILL.md 上限 | 必需文件 | 定位 |
|---|---|---|---|
| **LITE** | 4 KB | `SKILL.md` | 单文件优先，简单指令与轻量工具调用 |
| **STANDARD** | 6 KB | `SKILL.md` + `main.py` | 单入口、资料按需加载、流程清晰 |
| **ADVANCED** | 8 KB | `SKILL.md` + `main.py` + `contract.json` | 复杂业务、输入输出约束、异常处理与自动化验证 |

分类只影响审计期望，**不强制改造实现语言或目录结构**。模板见 `skill/templates/`。

---

## 审计与门槛

- 四个维度共 18 条规则：**A** 结构（元数据/布局/依赖/体积）、**B** 指令（重复/冲突/含糊/噪音）、**C** 执行（步骤冗余/重复调用/异常/中断风险/stdout 污染/契约缺口）、**D** 质量（测试/业务规则/一致性/副作用）。
- 权重：**P0 = 15 / P1 = 6 / P2 = 2**；每条 finding 必须附证据（文件:行 / 命令输出 / 测试结果）。
- **发布门槛：P0 = 0 且分数 ≥ 60**（推荐 ≥ 85）；等级 A ≥ 85 / B ≥ 70 / C ≥ 50 / D < 50。
- **禁止自审豁免**：本工具按同一套标准给自己打分（自审 100/100 [A]，P0=0）。

## 迁移九步

`inventory → analyze → constraints → classify → plan → execute → check → regress → report`

强制备份源目录、目标存在则拒绝覆盖；生成的是「草案 + 接线」，未完成接线状态为 `draft_pending_wiring`，工具拒绝宣称迁移完成。

## 机器摘要协议（可选约定）

成功路径固定三行，便于上层 Agent 只读结论：

```
STATE: OK
CHECK: rows=83726 tables=6 ok=true
PUSH: 6/6 ok
```

失败路径：`STATE: FAIL` + `CHECK: stage=<s> ...` + `PUSH: skipped` + `ERROR: <Type> <msg>`。协议是推荐约定，非所有 Skill 的强制要求。

---

## 目录结构

```
token-frugal-automation/
├── README.md               # 本文件
├── CHANGELOG.md            # 版本记录
├── LICENSE                 # MIT
├── requirements.txt        # 仅标准库，无第三方依赖
└── skill/                  # 技能本体（安装时整体复制到 skills 目录）
    ├── SKILL.md            # Agent 入口契约
    ├── skill.json          # 包元数据
    ├── contract.json       # 口径 v2（档位/权重/门槛/协议）
    ├── main.py             # 单入口 CLI 调度器
    ├── lib/                # 引擎：classify/auditor/migrator/verifier/metrics/diff…
    ├── references/         # 规范与规则（按需加载）
    │   ├── standards.md        # 档位标准与 SKILL.md 规范
    │   ├── audit-rules.md      # 审计规则详表
    │   ├── migration-guide.md  # 迁移九步与回归
    │   ├── token-budget.md     # Token 预算基线
    │   └── anti-patterns.md    # 反模式清单
    ├── templates/          # LITE / STANDARD / ADVANCED 三档模板
    ├── tests/              # unittest 离线测试（stdlib）
    └── docs/               # V1/V2 差异报告、已知限制、审计明细
```

---

## 测试

```bash
cd skill
python -m unittest discover -s tests -v   # 28 passed
python main.py selftest                    # SELFTEST OK 14/14
```

---

## 已知限制（摘要）

- B/C/D 类规则基于关键词与正则，只作线索，仍可能有启发式误报；每条结论均附证据。
- 产物比对只覆盖 skill 的 `output/` 目录；写到外部目录的产物需人工说明。
- `audit`/`verify` 默认会运行目标 skill 的入口与测试，请仅对可信来源使用（可用 `--skip-tests` 关闭）。
- 真实积分需人工从平台导出 CSV 导入，工具不接触计费系统。

完整说明见 [skill/docs/KNOWN_LIMITS.md](skill/docs/KNOWN_LIMITS.md)。

---

## License

[MIT](LICENSE) · Copyright (c) 2026 token-frugal-automation contributors
