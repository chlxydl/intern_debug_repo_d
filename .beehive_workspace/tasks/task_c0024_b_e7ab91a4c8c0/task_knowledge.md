# task_c0024_b_e7ab91a4c8c0 - 任务知识

<!-- METADATA:SESSION=1 -->

- 只向 citest_c0024_e7ab91a4c8c0_worker_2 分配本任务。
- 只许修改业务文件 `c0024-b-e7ab91a4c8c0.txt`，其内容必须包含 `C0024_ASSIGN_B_A04A53CE7FE0`。
- Thread 从 `master` 提交 `52b23648a9038b56b0582e30a939bf70fd028cfd` 独立启动；不依赖另一任务分支。
- Lead 不做集成，不修改 Worker 状态，由 Worker 自行按 Playbook 接单、push 和开 PR。
- 本次分配明确从包含全部任务定义的发布 master `580c0384098b2bc2a36fbdd59c9270e54bf471c4` 启动；任务定义中的早期共同基线为其父提交，不使用 worker_1 分支。
- 唯一任务 PR：https://github.com/chlxydl/intern_debug_repo_d/pull/11；交付只包含指定标记文件及 Playbook 允许的本人/本任务状态文件。
- 顺序合并时普通 `git merge origin/master` 仅将 A 已发布内容带入 B 分支；适配合并 `55cd853e8f9e105d3a6b33452fc2bb665d73461e` 第一父为 B 交付提交，第二父为 A merge commit。A 业务文件、任务定义/收口和 worker_1 status 均与 master 逐字一致，B 文件不依赖 A 的分支。
- 本任务个人知识库未配置，Working 期间保持只读；有效适配知识记录于本文件。按 lead 指令暂不切换或清理本地 master/任务分支。
