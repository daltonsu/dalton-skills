# 任务记录

仅在建立或恢复开发任务时读取。使用 `${CODEX_HOME:-~/.codex}/requirement-dev/tasks/<task-id>/`（先解析为绝对路径），不写进公司仓库。task-id 使用时间加随机后缀；同一会话继续任务复用原 ID。

旧任务若仍位于 `${CODEX_HOME:-~/.codex}/feishu-dev/tasks/`，按原路径恢复，不迁移或覆盖历史。新一轮修复创建新 ID，通过 parent_task_id / acceptance_report 关联上轮任务或报告；同一任务的补充继续复用原 ID。

保存以下文件：
- `requirement.md`：标注各来源与选中条目的需求快照；多文件可另存 sources/ 中独立快照并记录路径。MD 读取原工作区当前内容，不限 Git 已提交版本。直接描述保存用户原话与补充。不含访问令牌或无关敏感信息。
- `plan.md`：已确认范围、需求/问题单元、验收条件、基础分支、本地提交分支、推送目标（如有）、用户确认原话与时间。
- `task.json`：结构化执行记录。

最小记录格式如下；未知值使用 null，不编造。除任务内快照引用外所有路径存绝对路径，时间使用带时区的 ISO 8601。

```json
{
  "schema_version": 6,
  "id": "20261103-xxxxxxxx",
  "sources": [
    {"type": "local_markdown", "path": "/absolute/project/docs/issues.md", "url": null, "selection": ["ISSUE-01"], "read_at": null, "version": null, "sha256": null, "snapshot": "requirement.md"}
  ],
  "parent_task_id": null,
  "acceptance_report": null,
  "repo": "",
  "remote": null,
  "target_branch": null,
  "integration_branch": "main",
  "integration_status": "not_started",
  "integration_method": null,
  "integration_base_sha": null,
  "integration_sources": [],
  "integrated_sha": null,
  "pushed_sha": null,
  "branch_cleanup": null,
  "base_branch": null,
  "base_sha": null,
  "worktree": null,
  "current_branch": null,
  "task_branch": null,
  "status": "reading",
  "scope_confirmation": null,
  "branch_confirmation": null,
  "push_confirmation": null,
  "checks": [],
  "requirements": [],
  "commits": [],
  "commit_sha": null,
  "push_status": "not_started",
  "deployment_status": "unknown",
  "blocker": null,
  "updated_at": ""
}
```

来源 type 为 feishu_doc、local_markdown 或 user_message；不适用的 path/url/version 置 null。多个来源分别保存哈希，selection 记录问题 ID 或章节。旧 schema_version=1 的 source 视为单元素 sources 读取，保留原始记录。快照路径相对于任务目录，仓库和原始文件路径使用绝对路径。

`task_branch` 是本次获准使用的本地开发分支，默认 codex/dev；`target_branch` 是计划推送的远端分支（默认 main；尚未计划推送时为 null），`integration_branch` 默认 main。`codex/` 及其归档不得作为远端目标。`branch_confirmation` 记录分支计划、授权依据及时间；沿用已确认的默认约定时说明依据，不伪造用户本轮确认原话。

`requirements` 每项记录需求 ID、标题、验收条件、状态、checks 和 commit_shas。`commits` 每项记录需求 ID（整合提交可为 null）、SHA、分支、消息、时间和检查摘要；`commit_sha` 为最近一次任务提交，兼容旧读取方式，不能代替完整提交列表。恢复时先核对真实 Git 历史与条目映射，已完成提交不重复提交。

状态：reading → awaiting_scope → implementing → validating → committing；每个需求验证并提交后回到下一项 implementing，全部完成后为 locally_completed。获准整合后为 integrating，完成 squash、验证、切换 main 和分支清理后，需要推送的任务进入 awaiting_push；收到用户对该结果的确认后才进入 delivering → completed。另有 blocked、cancelled。不推送的任务可以停在 locally_completed 并交付，以 integration_status 和 branch_cleanup 区分是否已整合。检查项记录命令、退出码、结果摘要；确认项记录原话与时间。旧 schema_version=2 无提交列表时可根据真实 commit_sha 恢复，不编造多条提交。

`worktree` 保存本任务当前实际操作目录，`current_branch` 保存核实后的当前分支；整合完成后应为 main。若切换到已有 main worktree，在 branch_cleanup 的逐分支记录中保留原目录及其最终状态。`push_status=awaiting_confirmation` 表示本地整合与清理已完成、等待用户确认结果，尚未推送；`push_confirmation` 记录用户查看结果后确认无误、可推送的原话、时间、已展示的 main SHA 和批次范围。最初的推送请求只记作流程发起依据，不填为整合后的结果确认。恢复任务时核对已确认结果与实际待推送内容，同一结果不重复确认。

`integration_status` 分别记录尚未合并、已合并或失败。`integration_method` 在实际完成时记录为 squash；`integration_base_sha` 是本次 squash 前已同步的 main SHA；`integration_sources` 每项保存 `{ "branch": "codex/dev", "tip_sha": "实际tip", "commit_shas": ["原始开发提交SHA"] }`，按真实来源记录，建立原始提交与汇总提交的对应关系。`integrated_sha` 保存 **main 汇总提交 SHA**，后续同步 main 不覆盖它；`pushed_sha` 保存已核实推送的 main tip，可因后续安全同步而与汇总 SHA 不同。main 已合入但推送失败时保留两个阶段的真实状态。

`branch_cleanup` 保存 `action=delete`、清理时间、总体结果及逐分支记录：原分支名、tip SHA、integrated_sha、内容覆盖依据、结果/保留原因。完整合入本地 main 并验证后，先切换 main 再删除，之后等待结果确认，不以推送成功为前提；推送状态单独记录。记录源提交与汇总 SHA 映射，不再创建 `archive_branch`。删除后以 main 汇总提交、验证结果和任务记录恢复，不依赖已删除分支或可能被回收的原始提交对象；不因原分支名不存在而重复创建、提交或 squash。下一轮已有 codex/dev 和可用工作目录时核对并复用，只有不存在才从最新 main 创建；复用不将旧任务提交自动计入新任务。

兼容旧 schema_version=3/4：缺少整合方式、来源或清理字段时置 null/空列表，按真实 Git 与旧记录核实，不把旧普通合并认作 squash。旧 `branch_cleanup` 中的删除或归档结果及 `archive_branch` 字段保留原样，不虚构删除结果、不改写历史，也不因此清理旧归档。

兼容旧 schema_version=5：缺少 current_branch 时按实际 Git 状态补记；旧 push_confirmation 只有在原话和时间能证明用户已查看并确认本次整合结果时才沿用，不能把整合前的推送请求升级为结果确认。保留历史记录，已完成推送的任务不重新进入确认流程。

仅在获取真实结果后更新状态。locally_completed 代表需求均已验证且本地提交（无改动条目注明原因），不代表已推送；completed 代表已授权推送交付动作完成，不代表部署成功；单独保存部署结果。关键阶段更新记录，使用临时文件替换避免半写入。不得保存凭据、环境变量全集或无关个人数据。
