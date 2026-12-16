# mimotion 从零部署指南（GitHub Actions 自动刷步数）

> 本文档基于仓库实际运行状态核查以及 GitHub 官方文档整理，
> 覆盖：从 0 开始 Fork 部署 → 配置 → 验证 → 自动运行原理 → fine-grained token 过期后的更新与重启。
>
> 适用仓库：`BobbyFrankie/mimotion`（下文以 `<你的用户名>/mimotion` 代替）。

---

## 目录

1. [项目原理与前提条件](#1-项目原理与前提条件)
2. [第一步：Fork 仓库](#2-第一步fork-仓库)
3. [第二步：创建 fine-grained token（PAT）](#3-第二步创建-fine-grained-tokenghp_pat)
4. [第三步：配置 Secrets](#4-第三步配置-secrets)
5. [第四步：启用工作流](#5-第四步启用工作流)
6. [第五步：配置站外触发（cron-job.org）](#6-第五步配置站外触发cron-joborg)
7. [第六步：手动触发并验证](#7-第六步手动触发并验证)
8. [第七步：确认自动运行](#8-第七步确认自动运行)
9. [自动运行机制详解](#9-自动运行机制详解)
10. [fine-grained token 过期：判断、更新与重启](#10-fine-grained-token-过期判断更新与重启)
11. [常见问题与注意事项](#11-常见问题与注意事项)
12. [文件清单与重要性说明](#12-文件清单与重要性说明)

---

## 1. 项目原理与前提条件

### 1.1 原理

本项目**不需要任何服务器**。整个流程跑在 GitHub Actions 上：

```
cron-job.org 定时 POST /dispatches (UTC 04:17/08:17/12:17 = 京12:17/16:17/20:17)
    → Actions 触发 刷步数 workflow_dispatch
    → 检出代码（用 PAT 鉴权）
    → 随机延迟 0-60秒 → 运行 main.py（登录 Zepp Life 接口改步数）
    → persist tokens 回写 encrypted_tokens.data 提交回仓库（用 PAT 鉴权）
```

仓库内**无 `schedule` 定时**，唯一触发入口为 `workflow_dispatch`，由站外 `cron-job.org` 直调，保证每天正好 3 次，不存在重复触发。

`keepalive.yml` 每日 `17 4 * * *` 京12:17 仅更新 `.keepalive` 文件，保持仓库活跃（防 60 天自动禁用），**不触发刷步**。

**关键认知：所有敏感配置（PAT、账号密码、AES 密钥）都保存在 GitHub 仓库的 Secrets 里，不存在于任何代码文件中。**因此换 token只需更新 Secret，永远不需要改文件。

### 1.2 前提条件

| 项 | 说明 |
|----|------|
| GitHub 账号 | 一个即可 |
| 小米运动账号 | 即 **Zepp Life** App 的账号（手机号或邮箱+密码），**不是小米账号**。注册后建议先在 https://steps.hubp.de/ 测试能否正常刷步数 |
| 网络环境 | 能正常访问 github.com |

---

## 2. 第一步：Fork 仓库

1. 打开本仓库 `https://github.com/BobbyFrankie/mimotion`（或你已 Fork 的地址）
2. 点击右上角 **Fork** 按钮 → **Create fork**
   - Repository name 保持 `mimotion` 即可
   - 建议勾选 **Copy the `master` branch only**
3. 等待片刻，进入你自己的仓库 `https://github.com/<你的用户名>/mimotion`

> ⚠️ **重要**：Fork 完成后，**工作流默认处于禁用状态**。这一步不做，后面配置再对也不会自动运行——第 5 步会处理。

---

## 3. 第二步：创建 fine-grained token（PAT）

### 3.1 创建

1. 打开：https://github.com/settings/tokens?type=beta
2. 点击 **Generate new token**
3. 逐项填写：

| 字段 | 填写值 | 说明 |
|------|--------|------|
| Token name | `mimotion-deploy`（自定义，便于辨认） | 仅自己可见的名称 |
| Description | 可留空 | |
| **Expiration** | **推荐选 `No expiration`（永不过期）** | 个人仓库支持此选项，到期前需按第 10 节续期 |
| **Repository access** | 选 **Only select repositories** → 下拉搜索并勾选 `mimotion` | ⚠️ **只授权这一个仓库**，泄露影响面最小 |

4. 展开 **Repository permissions**，只勾选以下 4 项（其余全部不要动）：

| 权限 | Access 级别 | 用途（对应本项目） |
|------|------------|--------------------|
| **Actions** | `Read and write` | 触发/管理工作流运行 |
| **Contents** | `Read and write` | 检出代码 + 回写 `encrypted_tokens.data` 等提交 |
| **Metadata** | `Read-only` | 自动附带，必选 |
| **Workflows** | `Read and write` | 触发 `workflow_dispatch` 所需，缺则 403 |

> 少勾 `Contents` 或 `Workflows` 是最常见的翻车原因：症状为 `persist tokens` 步骤 403 / `Resource not accessible by integration`。

5. 点击底部 **Generate token**
6. ⚠️ **立即复制 token**（`github_pat_` 开头的一长串）——关闭页面后无法再次查看。妥善保存，**不要写进任何代码或文件**。

### 3.2 两种 token 对比

| | Fine-grained（推荐） | Classic（不推荐） |
|---|---|---|
| 入口 | `settings/tokens?type=beta` | `settings/tokens/new` |
| 权限范围 | 可精确到单仓库 + 单权限 | 勾 `repo` + `workflow` = 全部仓库读写 |
| 有效期 | 7/30/60/90 天、自定义（≤1 年）、**永不过期** | 可永不过期 |
| 泄露风险 | 小（仅限所选仓库） | 大（访问你所有仓库） |

---

## 4. 第三步：配置 Secrets

### 4.1 进入配置页

- 地址：`https://github.com/<你的用户名>/mimotion/settings/secrets/actions`
- 路径：仓库页 → **Settings** → 左侧 **Secrets and variables** → **Actions**
- 添加 Secret 点右侧 **New repository secret**（注意：Secret 提交后**不可查看**只能删除重填，建议自己本地留底）

### 4.2 必配 Secrets（3 个）

#### ① `PAT` —— 重要性：最高（缺失/过期 = 项目瘫痪）

- 值：第 3 步复制的 fine-grained token
- 作用：Actions 检出代码、回写提交、触发 `workflow_dispatch` 的唯一凭证

#### ② `CONFIG` —— 重要性：最高（缺失 = 脚本直接退出，不执行）

值为一段 JSON（**严格用双引号、逗号不能多不能少**，否则脚本报 "CONFIG格式不正确" 并退出）：

```json
{
  "USER": "abcxxx@xx.com",
  "PWD": "password",
  "MIN_STEP": "18000",
  "MAX_STEP": "25000",
  "PUSH_PLUS_TOKEN": "",
  "PUSH_PLUS_HOUR": "",
  "PUSH_WECHAT_WEBHOOK_KEY": "",
  "PUSH_PLUS_MAX": "30",
  "TELEGRAM_BOT_TOKEN": "",
  "TELEGRAM_CHAT_ID": "",
  "SLEEP_GAP": "5",
  "USE_CONCURRENT": "False"
}
```

字段说明：

| 字段 | 说明 |
|------|------|
| `USER` | Zepp Life 登录账号（手机号或邮箱），**不是小米账号** |
| `PWD` | 对应密码 |
| `MIN_STEP` / `MAX_STEP` | 步数随机范围，随时间线性增长，北京时间 22 点达到最大值 |
| `PUSH_PLUS_TOKEN` 等推送字段 | 可选，不填则不推送 |
| `SLEEP_GAP` | 多账号执行间隔（秒） |
| `USE_CONCURRENT` | `"True"` 启用多线程（实验性） |

多账号：`USER` 和 `PWD` 都用 **#** 分隔，数量必须一致，例如：

```json
{
  "USER": "13800138000#13800138001",
  "PWD": "abc123qwe#abcqwe2",
  "MIN_STEP": "18000",
  "MAX_STEP": "25000"
}
```

#### ③ `AES_KEY` —— 重要性：高（不配也能跑，但每次都要重新登录，易触发接口频率限制）

- 值：**恰好 16 个字符**的字符串，纯英文/数字，**不能用中文**
- 作用：把登录成功的 token 加密存进仓库里的 `encrypted_tokens.data`，下次运行直接复用
- 首次配置后第一次运行若提示 "密钥不正确或者加密内容损坏 放弃token" 属正常，跑完一次后会用你的密钥重新生成

### 4.3 可选 Secrets（忘记配置时用）

| Secret | 用途 |
|--------|------|
| `INSPECT_WECHAT_HOOK_KEY` | 把现有配置推送到企业微信机器人 |
| `INSPECT_TELEGRAM_BOT_TOKEN` + `INSPECT_TELEGRAM_CHAT_ID` | 推送到 Telegram |
| `INSPECT_AES_KEY`（16 位） | 都不配时，把配置以 base64 打进日志，自行解密（AES-CBC / PKCS7 / 密钥与 iv 均为该值） |

用法：Actions → **提取配置信息** → 手动 Run workflow。

---

## 5. 第四步：启用工作流

1. 打开 `https://github.com/<你的用户名>/mimotion/actions`
2. 若页面提示 "I understand my workflows, go ahead and enable them" → 点击确认
3. 左侧列表逐个点开 **`刷步数`** 和 **`Keepalive (保活)`**（`提取配置信息`、`star watcher` 用到时再开）
4. 若显示灰色/Disable 状态 → 点击 **Enable workflow** 启用
5. 确认 `刷步数` 与 `Keepalive` 都显示 **active**

> `Keepalive` 每天京12:17 仅更新 `.keepalive` 保活，不触发刷步；刷步唯一入口为 `workflow_dispatch`。

---

## 6. 第五步：配置站外触发（cron-job.org）

> 当前唯一触发方式，不走 GitHub `schedule`，避免限流漏执行。

1. 注册 https://cron-job.org（免费，需邮箱验证）
2. `Create Cronjob` 创建 3 个 Job，配置相同，仅时间不同：
   - **URL**：`https://api.github.com/repos/<你的用户名>/mimotion/actions/workflows/run.yml/dispatches`
   - **Method**：`POST`
   - **Headers**：
     - `Authorization: Bearer 你的PAT`
     - `Accept: application/vnd.github+json`
   - **Body**：`{"ref":"master"}`
   - **Schedule（UTC）**：
     - Job1: `17 4 * * *` = 京 12:17
     - Job2: `17 8 * * *` = 京 16:17
     - Job3: `17 12 * * *` = 京 20:17
3. 保存后 `Test run` 应返回 `204`，`Actions` 中出现 `workflow_dispatch` 记录即成功。

详见根目录 `TRIGGER_GUIDE.md`。

---

## 7. 第六步：手动触发并验证

1. 左侧选择 **`刷步数`**（快捷地址：`https://github.com/<你的用户名>/mimotion/actions/workflows/run.yml`）
2. 右侧 **Run workflow** → 选 `master` 分支 → 点绿色 **Run workflow**
3. 刷新页面，点击刚出现的运行记录
4. 点开 **build** job，重点看两个步骤：
   - **`开始`**：展开日志，应看到每个账号的脱敏用户名、随机步数范围与 `修改步数（xxxxx）[...]`
   - **`persist tokens`**：应成功并产生一条 `persist tokens trigger by workflow_dispatch` 的提交——**成功即证明 `PAT` 权限正确**
5. `cron-job.org` 3 个 Job 均 `Test run 204` 且 `Actions` 出现对应 `workflow_dispatch` 记录即正常

✅ 手动跑通一次 = 部署成功。

---

## 8. 第七步：确认自动运行

部署完成后**无需任何日常操作**，自动链路如下：

```
cron-job.org 定时 POST /dispatches (京12:17/16:17/20:17)
  → 刷步数 workflow_dispatch 运行成功
      → persist tokens 回写 encrypted_tokens.data
  → 下一次 cron-job.org 定时 …（循环，keepalive 每日保活）
```

验证方法（每周扫一眼即可）：

- Actions 页最近几次 `刷步数` 均为 `workflow_dispatch` ✅ success（每天 3 次）
- 仓库 Commits 里持续出现 `persist tokens trigger by workflow_dispatch` 提交
- `keepalive` 每天 1 次 `schedule success`（仅保活）

---

## 9. 自动运行机制详解

### 9.1 触发概念

| 概念 | 位置 | 说明 |
|------|------|------|
| 唯一触发 | `cron-job.org` → `POST /run.yml/dispatches` | 每天京12:17/16:17/20:17 固定 3 次，不走 `schedule`，无重复触发 |
| 随机延迟 | `run.yml` 的 `随机延迟 0-60秒` | 每次运行时 `RANDOM % 60` 休眠防检测 |
| 保活 | `keepalive.yml` `17 4 * * *` | 每日京12:17 仅更新 `.keepalive`，防 60 天禁用，不触发刷步 |

### 9.2 换算与注意

- GitHub `workflow_dispatch` 由站外触发，不受 Fork `schedule` 限流影响
- cron-job.org 填写的为 **UTC**，北京时间 = UTC + 8
- **只有默认分支（`master`）上的 workflow 文件生效**
- `cron-job.org` 执行有秒级误差属正常，`Actions` 中时间以 GitHub 收到请求为准

### 9.3 为什么项目"自带活动"

每次成功运行都会向仓库提交 `persist tokens`，保持仓库活跃，正好规避 60 天停用规则。

---

## 10. fine-grained token 过期：判断、更新与重启

### 10.1 什么时候需要处理

| 触发情形 | 说明 |
|----------|------|
| 创建时选了 1 年/自定义期限 | 到期前 1 周内处理；到期后 token 立即失效 |
| token 被手动吊销 / 泄露后撤销 | 立即失效 |
| 选了 `No expiration` | **不会自然过期**，本节仅作备用知识 |

### 10.2 失效症状

- `刷步数` 在 **`Checkout codes`** 步骤就失败（401/404/`Authentication failed`）
- 或跑到 **`persist tokens`** 推送时失败（403 / `remote: Permission to ... denied`）
- `cron-job.org` 返回 `401/403`，`Actions` 无新 `workflow_dispatch`
- 仓库 Commits **停止更新**

### 10.3 更新与重启（3 步，不改任何文件）

**第 1 步：重新生成 token**

1. 打开 https://github.com/settings/tokens?type=beta
2. **Generate new token** → Fine-grained
3. 与原 token 完全相同的配置：
   - Expiration：`No expiration`（推荐）
   - Repository access：`Only select repositories` → 勾选 `mimotion`
   - Permissions：`Actions` Read and write、`Contents` Read and write、`Metadata` Read-only、`Workflows` Read and write
4. Generate → 复制新 token

**第 2 步：更新 Secret**

1. 打开 `https://github.com/<你的用户名>/mimotion/settings/secrets/actions`
2. 点击 `PAT` → **Update**
3. 粘贴新 token → **Update secret**

> Secret 是原地更新值，**不产生任何文件改动**。

**第 3 步：同步更新 cron-job.org**

1. 在 `cron-job.org` 3 个 Job 的 `Authorization` Header 中更新为新 PAT
2. 分别 `Test run` 返回 `204` 即生效

**第 4 步：验证重启**

1. 检查工作流仍启用：Actions 页确认 `刷步数`、`keepalive` 为 active
2. Actions → `刷步数` → **Run workflow** 手动跑一次
3. 确认 `开始` 与 `persist tokens` 均 ✅
4. 之后恢复全自动

### 10.4 安全提醒

- PAT 等于对所选仓库的写权限，泄露可被他人改代码——**最小权限 + 只选单仓库**
- 永不过期的 token 若有泄露风险，直接吊销重建
- **永远不要**把 token 粘进 README、代码、截图或聊天记录

---

## 11. 常见问题与注意事项

| 现象 | 原因与处理 |
|------|-----------|
| Actions 页完全没有运行 | ① 工作流未启用（第 5 步）② `cron-job.org` Header/Body/URL 填错（应 `204`）③ PAT 权限缺 `Workflows` → 按第 3.1 节重建 |
| `persist tokens` 报 403 | PAT 缺 `Contents` 或 `Workflows` 写权限，或 Repository access 没勾本仓库 |
| `未配置CONFIG变量，无法执行` | Secrets 里没有 `CONFIG` 或名字拼错 |
| `CONFIG格式不正确` | JSON 引号/逗号错误，严格按第 4.2 节模板 |
| 首次运行提示 `密钥不正确或者加密内容损坏 放弃token` | 正常，跑完一次自动重建 |
| `账号数长度和密码数长度不匹配，跳过执行` | 多账号时 `USER`/`PWD` 的 `#` 数量不一致 |
| 执行成功但支付宝/微信运动不更新 | 小米运动只更新自己 App；同步第三方需在 Zepp Life 内重新绑定；仍不行注销账号清数据重登；先用 https://steps.hubp.de/ 测号 |
| 429 Too Many Requests | 同 IP 短时间登录太多账号，减少账号数或加大 `SLEEP_GAP` |
| 忘记了 Secrets 内容 | Actions → `提取配置信息` 手动运行，推送到企业微信/Telegram 或日志解密 |
| 定时不准/延迟 | `cron-job.org` 秒级误差属正常；`Actions` 队列偶有分钟级延迟 |

---

## 12. 文件清单与重要性说明

**部署/换 token 时需要"动"的位置（注意：都不是仓库文件）：**

| 位置 | 路径/名称 | 重要性 | 部署时是否要改 |
|------|-----------|--------|----------------|
| GitHub Secret | `PAT` | **最高**——断了整个流程 | ✅ 必配；过期时更新并同步到 cron-job.org |
| GitHub Secret | `CONFIG` | **最高**——断了不执行 | ✅ 必配 |
| GitHub Secret | `AES_KEY` | 高——影响登录态复用 | ✅ 建议配 |
| 站外服务 | `cron-job.org` 3 个 Job | **最高**——唯一触发源 | ✅ 必配 |

**仓库内文件（部署时一律无需修改，仅作理解用）：**

| 文件路径 | 作用 | 重要性 |
|----------|------|--------|
| `.github/workflows/run.yml` | 刷步数主流程（仅 workflow_dispatch，无 schedule） | 高——唯一入口 |
| `.github/workflows/keepalive.yml` | 保活（每日更新 .keepalive，防 60 天禁用） | 高——保活 |
| `TRIGGER_GUIDE.md` | 站外触发配置说明 | 中——配置参考 |
| `.github/workflows/inspect_configs.yml` | 提取配置信息 | 中——忘记 Secrets 时用 |
| `main.py` | 主程序：登录、随机步数、加密保存登录态 | 高——业务核心 |
| `util/zepp_helper.py` | Zepp Life 接口封装 | 高 |
| `util/aes_help.py` | AES 加解密 | 高 |
| `util/push_util.py` | 推送通知 | 低 |
| `encrypted_tokens.data` | 加密的登录态缓存 | 高——丢失只会导致重新登录 |
| `inspect_configs.py` | 配置提取脚本 | 低 |
| `README.md` | 说明文档 | 参考 |

---

## 附录：一键检查清单

- [ ] Fork 已完成，仓库为 `<你的用户名>/mimotion`
- [ ] fine-grained token 已生成：`No expiration`、只选本仓库、4 项权限齐全
- [ ] Secret `PAT` / `CONFIG` / `AES_KEY` 已配置
- [ ] `cron-job.org` 3 个 Job 已创建：`17 4 * * *` / `17 8 * * *` / `17 12 * * *`，Test 均 204
- [ ] Actions 中 `刷步数`、`keepalive` 均为 **active**
- [ ] 手动 Run workflow 一次：`开始` ✅、`persist tokens` ✅
- [ ] Actions 中出现 `workflow_dispatch` 记录，Commits 恢复更新
