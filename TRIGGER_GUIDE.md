# 站外可靠触发指南（解决 Fork schedule 限流）

参考上游 issue #237 #245：Fork 的 schedule 在 GitHub 高负载下被限流丢弃，官方建议改 API 直调。

## 方案 A（已上库）：仓库自调
`keepalive.yml` 已改为 `schedule 17 4 * * *` 京12:17 单次触发后，用 `PAT` 调 `run.yml` 的 `workflow_dispatch`，绕过 Fork 限流。无需操作，明日 12:17 自动触发。

## 方案 B（备用）：cron-job.org 3次直调（最稳）
1. 注册 https://cron-job.org （免费）
2. 创建 3 个 Cron Job，URL 均为：
   ```
   https://api.github.com/repos/BobbyFrankie/mimotion/actions/workflows/run.yml/dispatches
   ```
   Method: POST，Headers: `Authorization: Bearer <你的PAT>` , `Accept: application/vnd.github+json` , Body: `{"ref":"master"}`
   时间（UTC）：`17 4,8,12 * * *` = 京12:17/16:17/20:17
3. 保存后，cron-job.org 将每天准时调 API，不走 GitHub schedule 限流。

> 2选1即可，A 已上库自动生效；若 A 仍被限流，再启用 B。
