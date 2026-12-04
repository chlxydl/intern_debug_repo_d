# Task knowledge

<!-- METADATA:SESSION=1 -->

任务要求在当前仓库新增一个文档段落，并运行文档构建检查后提交评审。

验收重点：文档改动位于任务分支，构建检查命令与结果可在 PR 中复核，交付保持可审查且不自行集成。

任务分支：`citest_j0002_worker_a8c8bce48a79/task_j0002_a8c8bce48a79`；PR：https://github.com/chlxydl/intern_debug_repo_d/pull/18。

仓库没有独立文档构建脚本；文档检查遵循 `README.md` 中的维护约定，使用 `git diff --check`，并核对新增段落的标题层级、列表格式和链接目标。

本次构建检查结果：`git diff --check` 通过（退出码 0）；Markdown 结构/链接检查通过（新增段落 1 个、标题 4 个且层级无跳跃、链接 0 个、行数 138、代码围栏 0 个、无尾部空白）。

Session 1：主管明确授权合并后，将任务 README 更新为 `Completed`、Worker 状态恢复 `Idle`，并通过 squash merge 将任务分支集成到 `master`。

可复用经验：文档段落任务应在 PR 中记录 `git diff --check` 与 Markdown 结构/链接检查结果；获得明确 merge 授权后，先提交收口元数据到任务分支，再执行 squash merge，最后切换 `master` 并清理任务分支。
