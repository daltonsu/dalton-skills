# 任务记录

仅在建立或恢复开发任务时读取。使用 `${CODEX_HOME:-~/.codex}/requirement-dev/tasks/<task-id>/`（先解析为绝对路径），不写进公司仓库。task-id 使用时间加随机后缀；同一会话继续任务复用原 ID。

旧任务若仍位于 `${CODEX_HOME:-~/.codex}/feishu-dev/tasks/`，按原路径恢复，不迁移或覆盖历史。新一轮修复创建新 ID，通过 parent_task_id / acceptance_report 关联上轮任务或报告；同一任务的补充继续复用原 ID。

保存以下文件：
- `requirement.md`：标注各来源与选中条目的需求快照；多文件可另存 sources/ 中独立快照并记录路径。MD 读取原工作区当前内容，不限 Git 已提交版本。直接描述保存用户原话与补充。不含访问令牌或无关敏感信息。
- `plan.md`：已确认范围、需求/问题单元、验收条件、基础分支、本地提交分支、用户指定的本地合入目标（未指定则留空）、推送目标（如有）、用户确认原话与时间。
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
  "integration_branch": null,
  "integration_status": "not_started",
  "integration_method": null,
  "integration_base_sha": null,
  "integration_sources": [],
  "integration_history": [],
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

分支、整合、清理、确认与推送字段的含义及更新规则统一见 [分支与交付记录](../../branch-management/references/task-record.md)。保留上面的 schema_version=6 和已有字段，以兼容历史任务及需求验收；调用分支处理时传入当前任务记录的绝对路径，在同一 task.json 中更新，不另建第二份交付记录。

`requirements` 每项记录需求 ID、标题、验收条件、状态、checks 和 commit_shas。`commits` 每项记录需求 ID（整合提交可为 null）、SHA、分支、消息、时间和检查摘要；`commit_sha` 为最近一次任务提交，兼容旧读取方式，不能代替完整提交列表。恢复时先核对真实 Git 历史与条目映射，已完成提交不重复提交。

状态：reading → awaiting_scope → implementing → validating → committing；每个需求验证并提交后回到下一项 implementing，全部完成后为 locally_completed。获准整合后由分支处理记录 integrating、awaiting_push、delivering → completed 等交付阶段，按实际路线更新，不将上游 merge 伪记为功能 squash。另有 blocked、cancelled。不推送的需求任务可以停在 locally_completed 并交付，以分支处理字段区分是否已整合。检查项记录命令、退出码、结果摘要；确认项记录原话与时间。旧 schema_version=2 无提交列表时可根据真实 commit_sha 恢复，不编造多条提交。

旧 Git 整合/清理字段及确认记录的兼容处理见分支与交付记录；保留历史，不改写已完成任务。

仅在获取真实结果后更新状态。locally_completed 代表需求均已验证且本地提交（无改动条目注明原因），不代表已推送；completed 代表已授权推送交付动作完成，不代表部署成功；单独保存部署结果。关键阶段更新记录，使用临时文件替换避免半写入。不得保存凭据、环境变量全集或无关个人数据。
