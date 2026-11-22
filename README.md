# Dalton Skills

个人维护的 Codex Skill 源文件。开发技能放在 `dev-skills/<skill-name>/`，投资技能放在 `invest-skills/<skill-name>/`，`~/.codex/skills/` 仅为这些自建 Skill 保留软链接；系统与插件技能不纳入管理。

## 投资 Skill

| Skill | 名称 | 用途 |
| --- | --- | --- |
| `next-day-trade-plan` | 次日波段交易计划 | 结合持仓和最新日 K 制定约两周波段的次日计划，支持预定时段执行或买卖条件单，规划利润垫首减及分三批退出；只生成计划，不执行交易。 |
| `stock-candidate-review` | B1/B2 选股复核 | 根据股票代码或截图，结合最新日 K、形态、成交量、位置和盈亏比，判断候选股当前是否有交易价值，也支持复核几天前入选的股票。 |

交易计划调用示例：

> 使用 $next-day-trade-plan，结合持仓和最新日 K，按约两周波段、利润垫首减后等待冲高的节奏，给出无需盯盘的次日计划，可采用预定时段执行或买卖条件单。

个性化持仓保存在技能目录的 `references/position.local.md`，带确认日期且由 Git 忽略。新环境没有此文件时使用对话提供的持仓；市场数据每次重新获取。该技能只生成分析计划，不执行交易。

选股复核调用示例：

> 使用 $stock-candidate-review，分析我几天前用 B1/B2 选出的股票：<代码>，判断现在是否值得交易，并计算盈亏比。

## 开发 Skill

| Skill | 名称 | 用途 |
| --- | --- | --- |
| `requirement-dev` | 需求开发 | 根据飞书、本地 Markdown 需求或问题清单、验收报告及直接描述，逐项开发、修复、验证并自动本地提交；分支准备与交付复用分支处理。 |
| `requirement-acceptance` | 需求验收 | 对照需求或问题清单，通过代码、测试及实际页面/API 操作逐项验收，生成有证据的报告；默认不修改业务代码。 |
| `branch-management` | 分支处理 | 管理普通项目和 Fork 的分支复用、worktree、提交规范、squash 交付、安全清理及确认后推送，并支持上游同步和独立贡献流程。 |

开发调用示例：

> 使用 $requirement-dev，读取项目 docs/issues.md，修复其中未完成的问题；按已确认范围逐项验证并自动本地 commit，分支准备及获准后的交付使用分支处理。

调用名仍为 `$requirement-dev`，需求来源不限于飞书。它负责需求实现和验证；`$branch-management` 负责 Git 操作，两个 Skill 共用同一任务记录。

验收调用示例：

> 使用 $requirement-acceptance，对照项目 docs/issues.md 验收问题 ISSUE-01 和 ISSUE-02，生成验收报告。

报告默认存入被验收项目的专用目录并由 Git 忽略，不上传仓库。

分支处理调用示例：

> 使用 $branch-management，检查当前仓库并准备本次开发分支，保护已有改动。

> 使用 $branch-management，将本次已确认改动合入本地 main，验证后切换 main 并安全删除已完整整合的开发分支，暂不推送。

普通项目及 Fork 个人功能的默认路线为 `main → codex/dev → main`：开发分支仅本地使用，复用已有 codex/dev；获准后 squash 到 main，验证、切 main、安全删除开发分支，展示结果并等待确认后才推送。

Fork 同步调用示例：

> 使用 $branch-management，同步这个 Fork 的上游更新，先核实 upstream 与 parent/main，再合入个人 main 并验证。

同步路线为 `upstream/main → parent/main → main`，使用普通 merge 保留上游祖先关系，不套用个人功能的 squash。普通项目不创建 Fork 专用分支与远端；dev 仅在项目确实采用时使用。

上游贡献路线为 `parent/main → contrib/<改动描述> → 自己的 fork → 原仓库 PR`。每个 PR 一条分支，先同步基线，只加入本次贡献。推送与 PR 必须在本次授权和适用约定允许的范围内执行；贡献流程不将 codex/dev 改名发布。

## 分支与云端推送约定

本节用于本技能仓库的交付。`branch-management` 统一承接这些操作规则；Fork 上游同步与贡献分别采用其专门路线，且遵守适用的用户和仓库约定。

`codex/` 分支只保留本地。获准本地合并或明确发起“推送云端”时，先将本次已确认任务 squash 到本地 main 并验证，再切换到 main、安全删除本地开发分支，展示结果并等待用户确认没有问题、可以推送后，仅推送远端 main。最初的推送指令不省略整合后的结果确认；同一结果已展示并获确认时不重复询问。删除不再归档，也不以推送成功为前提；未完整合入、存在新增未合并提交、工作区占用或无法安全删除时保留并说明，不跳过阻塞直接推送。

全局约定源文件在 `codex/AGENTS.md`，Codex 用户目录 `~/.codex/AGENTS.md` 只保留软链接。

合入 main 的汇总 commit 标题、正文及必要 footer 合计尽量不超过 100 字，一定不超过 150 字（含编号）。101～150 字可用于完整表达，不为压到 100 字生硬截断；超过 150 字重新提炼。多项改动使用简短标题，空一行后按 `1. `、`2. ` 逐行列出核心成果；单项可只写标题。保留必要的破坏性变更说明，详细清单与验证过程留在任务记录。

## 日常维护

1. 在本仓库的 `dev-skills/` 中新增或修改开发技能，在 `invest-skills/` 中新增或修改投资技能。
2. 校验技能格式，并通过真实任务验证行为。
3. 检查 Git 差异，再提交；配置远端后推送备份。

新增技能时建立链接，已存在同名目标时先检查，不覆盖：

```sh
ln -s /Users/dalton/repo/03_pers-proj/dalton-skills/dev-skills/<skill-name> /Users/dalton/.codex/skills/<skill-name>
```

投资技能从 `invest-skills/` 建立链接，例如：

```sh
ln -s /Users/dalton/repo/03_pers-proj/dalton-skills/invest-skills/next-day-trade-plan /Users/dalton/.codex/skills/next-day-trade-plan
```

本仓库不保存凭据、公司需求快照和任务执行记录。需求开发记录存于 Codex 用户目录的 requirement-dev/tasks；分支处理调用时复用它，独立使用时存于 branch-management/tasks，均不随技能提交。
