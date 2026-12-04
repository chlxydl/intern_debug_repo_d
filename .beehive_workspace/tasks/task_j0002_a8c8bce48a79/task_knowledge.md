# Task knowledge

<!-- METADATA:SESSION=0 -->

任务要求在当前仓库新增一个文档段落，并运行文档构建检查后提交评审。

验收重点：文档改动位于任务分支，构建检查命令与结果可在 PR 中复核，交付保持可审查且不自行集成。

任务分支：`citest_j0002_worker_a8c8bce48a79/task_j0002_a8c8bce48a79`；PR：https://github.com/chlxydl/intern_debug_repo_d/pull/18。

仓库没有独立文档构建脚本；文档检查遵循 `README.md` 中的维护约定，使用 `git diff --check`，并核对新增段落的标题层级、列表格式和链接目标。
