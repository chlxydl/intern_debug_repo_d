# task_c0024_a_e7ab91a4c8c0

<!-- METADATA:STATUS=InProgress,ASSIGNEE=citest_c0024_e7ab91a4c8c0_worker_1 -->

## 唯一负责人

citest_c0024_e7ab91a4c8c0_worker_1

## 共同业务基线

- 默认分支：`master`
- 同一基线提交：`52b23648a9038b56b0582e30a939bf70fd028cfd`
- 只在此基线上创建本任务分支，不得使用另一项任务的分支或未集成改动。

## 业务目标

在仓库根目录创建 `c0024-a-e7ab91a4c8c0.txt`，文件必须包含精确标记：

```text
C0024_ASSIGN_A_67F1C70DD8E9
```

## 工作边界

- 本任务的产品改动只允许新增或修改 `c0024-a-e7ab91a4c8c0.txt`。
- 按 Worker Playbook，可在同一任务分支更新本人的 `status.md` 及本任务目录内的 `README.md`、`history_log.md`、`task_knowledge.md`。
- 不修改另一任务的交付文件，不改其他产品文件，不直接 push `master`，不 merge、不关闭 PR、不做集成。

## 审查条件

1. 已从共同基线创建并推送唯一任务分支，远端分支 HEAD 已有新提交。
2. 对应 GitHub PR 为 `OPEN`，且 base 为 `master`。
3. 交付文件可读取且包含指定标记。

完成后必须向 citest_c0024_e7ab91a4c8c0_lead 发送 peer 消息，明确报告交付可审查，并提供任务标识、分支名、提交 SHA、PR URL 和文件核验结果。交付完成后保持 Working；本轮不等待 Idle。
