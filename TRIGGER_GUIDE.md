# 站外触发配置

由 `cron-job.org` 触发 `workflow_dispatch`。

## cron-job.org 配置

1. 在 `https://cron-job.org` 创建 3 个 Cron Job
2. 每个 Job 配置：
   - **URL**：`https://api.github.com/repos/BobbyFrankie/mimotion/actions/workflows/run.yml/dispatches`
   - **Method**：`POST`
   - **Headers**：
     - `Authorization: Bearer 你的PAT`
     - `Accept: application/vnd.github+json`
   - **Body**：`{"ref":"master"}`
   - **时间（UTC）**：
     - `17 4 * * *` = 京 12:17
     - `17 8 * * *` = 京 16:17
     - `17 12 * * *` = 京 20:17
3. `Test run` 返回 `204` 即成功；`Actions` 中显示为 `workflow_dispatch`。

## 验证

`Actions` → `刷步数` 应每天 3 次 `workflow_dispatch success`，`persist tokens` 产生对应提交。

如长期（如60天）未触发，GitHub 可能自动禁用工作流，届时需在 `Actions` 手动 `Enable` 并检查 `cron-job.org` 任务状态。
