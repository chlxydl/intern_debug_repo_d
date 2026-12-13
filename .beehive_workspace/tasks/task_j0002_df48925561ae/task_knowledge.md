# Task knowledge

<!-- METADATA:SESSION=1 -->

N/A: initial task definition.

2026-12-13 Session 0: 文档构建检查在本仓库约定为 `git diff --check` 加上 Markdown 内容断言检查（参见已完成任务 task_j0002_document_build 的知识记录）。

2026-12-13 Session 0: 构建检查命令 `git diff --check` 返回 0 且无输出；Markdown 内容断言确认新增段落唯一、代码围栏数为偶数、内联反引号平衡、标题层级无跳级，结果 PASS。

2026-12-13 Session 1: 收尾 metadata 先提交并推送到任务分支，再对 PR #31 执行 `gh pr merge --squash`，确保收尾状态随同一 PR 进入 master；合并后切回 master 拉取并删除任务分支。
