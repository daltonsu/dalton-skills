# 分支与交付记录

准备或恢复分支操作时读取。记录存于仓库外，不提交凭据、公司需求或任务运行记录。路径使用绝对路径，时间使用带时区 ISO 8601；未知字段用 null，不编造用户确认、SHA 或验证结果。

## 复用与独立使用

- 由需求开发调用时，直接更新它提供的 task.json，保留 schema、需求快照、requirements、checks 与其他已有内容。需求开发维护需求范围及条目状态，本 Skill 维护下述 Git 字段；不要另建一份需求或交付记录。
- 独立使用时，先找当前会话或已知任务的记录；没有才在 `${CODEX_HOME:-~/.codex}/branch-management/tasks/<时间-随机后缀>/task.json`（先解析为绝对路径）保存本次范围、用户授权依据、路线和必要 Git 字段，不扫描全部历史任务来猜测归属。
- 同一任务继续时沿用原记录；新一轮任务可新建记录，但不据此另建分支。旧 requirement-dev/feishu-dev 路径原位恢复，不迁移或改写历史。

## 字段

沿用 requirement-dev schema_version=6 的字段名；独立记录同样使用下列字段。未发生的阶段留 null、空列表或 not_started，不创建空的需求结构。

| 字段 | 记录内容 |
| --- | --- |
| `repo`、`remote`、`route` | 仓库、已核实远端及本次路线（feature / upstream / contribution）；独立记录同时保存 id、scope、authorization |
| `base_branch`、`base_sha`、`task_branch` | 开发或操作基线与实际工作分支，个人开发默认 dev；贡献使用已核实的 contrib 分支 |
| `worktree`、`current_branch` | 当前实际工作目录与核实后的分支；detached HEAD 按真实状态记录 |
| `target_branch`、`integration_branch` | 分别为获准的远端推送目标和本次本地合入目标。个人功能的 integration_branch 必须来自用户当次指定或同一批次已有明确指令，未指定为 null；target_branch 不能反推本地合入目标，dev 及遗留 codex/ 不作为远端目标 |
| `branch_confirmation` | 已确认的分支计划、用户指定目标的原话或已有明确指令、授权依据与时间；默认开发分支及创建基线不能作为目标授权，不伪造本轮原话 |
| `commits`、`commit_sha` | 本次提交的 SHA、分支、消息、时间、需求 ID（如有）与检查摘要；commit_sha 只表示最近一次，不能代替完整列表 |
| `integration_status`、`integration_method` | not_started / merged / failed 等真实阶段；记录实际采用的 squash / merge 等方式，仅在实际发生时填写，不按目标名字推断 |
| `integration_base_sha`、`integration_sources` | 整合前目标 SHA；来源逐项保存 branch、tip_sha、commit_shas，建立来源与结果的对应关系 |
| `integrated_sha`、`pushed_sha` | 分别为已验证的 integration_branch 整合结果与实际核实的远端推送结果；本地整合不填写 pushed_sha，安全同步不覆盖原 integrated_sha |
| `integration_history` | 可选的已完成整合阶段列表；用户后续另指定目标时先保留上一阶段的目标、来源 tip、基点、方式、结果 SHA、授权、检查及清理状态，再记录新阶段，不把多段整合混成一次 |
| `branch_cleanup` | action=delete、时间、总体结果；逐分支保存源分支/tip、integrated_sha、内容覆盖依据、原目录/最终状态、删除结果或保留原因 |
| `branch_rename` | 仅实际迁移时记录原名、新名、授权、改名前后 SHA、时间与结果；更新当前 task_branch/current_branch，历史 commits 和已完成整合的分支名保留真实原值 |
| `push_confirmation` | 用户看过整合结果后确认可推送的原话、时间、展示的 main SHA 与批次范围；最初推送请求不填作结果确认 |
| `push_status`、`deployment_status` | 推送与部署分别记录；awaiting_confirmation 表示结果已展示、等待确认且未推送 |
| `checks`、`blocker`、`updated_at` | 实际检查命令、退出码及摘要，阻塞及更新时间 |

上游同步另保存原 main tip、上游目标 SHA 和镜像更新结果；仅更新镜像时不填写成 main 已升级。贡献路线另保存贡献源 tip、原仓库/目标分支、自己的 Fork、实际推送 SHA 和 PR URL；不将贡献 PR 填成 main squash 或触发个人开发分支删除。

## 阶段与恢复

需求开发阶段由调用方维护。目标未指定时 integration_branch=null、integration_status=not_started，可完成已授权开发与本地提交；实际合并前再询问。个人功能获准后进入 integrating，完成指定目标的本地整合与验证；只有适用清理条件时才清理。仅本地交付保持 locally_completed；获准推送 main 时再进入 awaiting_push / push_status=awaiting_confirmation → 获得结果确认后 delivering → 推送核实后 completed。合入其他本地目标不会自动进入 main 推送阶段。独立的同步或贡献任务按本次已授权范围记录完成，不用 requirement-dev 的“需求全部已提交”定义判断。推送完成不代表部署完成。

完整整合并验证后才记录清理结果；源 tip、来源提交、指定目标、整合基点、结果 SHA 和覆盖核验依据必须能支持后续恢复。Squash 不建立源提交与目标的祖先关系，不因原分支已删除而重建、重复提交或再次 squash；也不依赖可能被回收的原始对象作为唯一恢复依据。以已验证整合提交、整合差异及记录核对当前状态。

恢复时先核对真实 Git、所有相关 worktree、已生成的整合提交与远端状态。保留已完成阶段，推送失败单独记录并从 main 继续；同一已展示且已确认的结果不重复询问。任务内容实质变化时重验、展示并重新取得结果确认。关键阶段用临时文件替换更新记录，保留其他字段，不写入敏感环境信息。

旧 schema 的缺失字段按真实状态补记，不将旧普通 merge 当作 squash。旧记录中默认填写的 integration_branch=main 不是用户指定目标的证据：尚未整合且无明确指令时清为 null，保留调整依据；已完成的历史整合按真实目标保留，不改写历史，也不自动沿用到下一批。保留历史 archive_branch 和清理记录，不据此删除旧归档。旧 push_confirmation 只有能证明已查看并确认整合结果时才沿用；已完成推送不重新要求确认。
