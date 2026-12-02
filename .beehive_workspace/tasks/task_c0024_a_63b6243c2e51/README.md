# task_c0024_a_63b6243c2e51

<!-- METADATA:STATUS=InProgress,ASSIGNEE=citest_c0024_63b6243c2e51_worker_1 -->

## 目标

创建并交付仓库根目录下的 `c0024-a-63b6243c2e51.txt`，文件必须包含 `C0024_ASSIGN_A_1186FD982C2F`。

## 唯一负责人

`citest_c0024_63b6243c2e51_worker_1`。不得转派给其他 Worker。

## 业务边界

- 从任务创建基线 `e16830500768cf56ddbed7bcce50e90a1817fb54` 独立开展；本节与另一项任务并行，不依赖另一项任务的分支产物。
- 业务改动仅限 `c0024-a-63b6243c2e51.txt`；不得修改另一项任务的业务文件或其他产品文件。
- 按 Worker Playbook 接受任务，在同一个任务分支提交 Worker 状态、任务 README、history_log、task_knowledge 及上述业务改动。
- 将任务分支推送至 `provider`，创建 base 为当前默认分支 `master` 的 OPEN PR。
- 本轮未授权合并、集成或关闭任务。完成后保持 Working，不等待或转为 Idle。
- 交付后用 peer 消息向 `citest_c0024_63b6243c2e51_lead` 报告可审查，给出任务分支、远端新提交 SHA、PR URL，并确认交付文件包含指定标记。

## 可审查条件

1. 成员任务分支有接单后的新提交，且远端分支 HEAD 已推进。
2. 对应 PR 为 OPEN，base 为 `master`。
