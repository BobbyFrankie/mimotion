# mimotion 从零部署指南（GitHub Actions 自动刷步数）

> 本文档基于仓库根目录 `README.md`、项目实际运行状态核查以及 GitHub 官方文档整理，
> 覆盖：从 0 开始 Fork 部署 → 配置 → 验证 → 自动运行原理 → fine-grained token 过期后的更新与重启。
>
> 适用仓库：本项目的 Fork（示例为 `BobbyFrankie/mimotion`，下文以 `<你的用户名>/mimotion` 代替）。

---

## 目录

1. [项目原理与前提条件](#1-项目原理与前提条件)
2. [第一步：Fork 仓库](#2-第一步fork-仓库)
3. [第二步：创建 fine-grained token（PAT）](#3-第二步创建-fine-grained-tokenghp_pat)
4. [第三步：配置 Secrets 与 Variables](#4-第三步配置-secrets-与-variables)
5. [第四步：启用工作流](#5-第四步启用工作流)
6. [第五步：手动触发并验证](#6-第五步手动触发并验证)
7. [第六步：确认自动运行](#7-第六步确认自动运行)
8. [自动运行机制详解](#8-自动运行机制详解)
9. [fine-grained token 过期：判断、更新与重启](#9-fine-grained-token-过期判断更新与重启)
10. [常见问题与注意事项](#10-常见问题与注意事项)
11. [文件清单与重要性说明](#11-文件清单与重要性说明)

---

## 1. 项目原理与前提条件

### 1.1 原理

本项目**不需要任何服务器**。整个流程跑在 GitHub Actions（GitHub 免费提供的定时任务 runner）上：

```
GitHub 定时触发 (cron)
    → Actions 检出你的 Fork（用 PAT 鉴权）
    → 运行 main.py（读取 Secrets 里的账号配置，登录 Zepp Life 接口改步数）
    → 把加密保存的登录态 / 随机 cron 提交回仓库（用 PAT 鉴权）
    → Random Cron 工作流随机化下一次执行的分钟数，再次提交
```

**关键认知：所有敏感配置（PAT、账号密码、AES 密钥）都保存在 GitHub 仓库的 Secrets 里，不存在于任何代码文件中。**因此"换 token"只需更新 Secret，永远不需要改文件。

### 1.2 前提条件

| 项 | 说明 |
|----|------|
| GitHub 账号 | 一个即可 |
| 小米运动账号 | 即 **Zepp Life** App 的账号（手机号或邮箱+密码），**不是小米账号**。注册后建议先在 https://steps.hubp.de/ 测试能否正常刷步数 |
| 网络环境 | 能正常访问 github.com |

---

## 2. 第一步：Fork 仓库

1. 打开上游仓库：https://github.com/TonyJiangWJ/mimotion
2. 点击右上角 **Fork** 按钮 → **Create fork**
   - Repository name 保持 `mimotion` 即可（也可以改，但下文链接中的名字要对应替换）
   - 建议勾选 **Copy the `master` branch only**
3. 等待片刻，进入你自己的仓库 `https://github.com/<你的用户名>/mimotion`

> ⚠️ **重要**：Fork 完成后，**定时工作流默认处于禁用状态**（GitHub 对公共 Fork 的默认策略 `disabled_fork`）。这一步不做，后面配置再对也不会自动运行——第 5 步会处理。

---

## 3. 第二步：创建 fine-grained token（PAT）

### 3.1 创建

1. 打开：https://github.com/settings/tokens?type=beta
2. 点击 **Generate new token** → **Generate new token (classic)** 页面出现后，注意选择 **Fine-grained tokens**（若入口有分叉，选择 Fine-grained）
3. 逐项填写：

| 字段 | 填写值 | 说明 |
|------|--------|------|
| Token name | `mimotion-deploy`（自定义，便于辨认） | 仅自己可见的名称 |
| Description | 可留空 | |
| **Expiration** | **推荐选 `No expiration`（永不过期）** | 个人仓库支持此选项（GitHub 2024-10 起开放）。若选其他时长，到期前需按第 9 节续期 |
| **Repository access** | 选 **Only select repositories** → 下拉搜索并勾选 `mimotion` | ⚠️ **只授权这一个仓库**，泄露影响面最小 |

4. 展开 **Repository permissions**，只勾选以下 4 项（其余全部不要动）：

| 权限 | Access 级别 | 用途（对应本项目） |
|------|------------|--------------------|
| **Actions** | `Read and write` | 触发/管理工作流运行 |
| **Contents** | `Read and write` | 检出代码 + 回写 `encrypted_tokens.data`、`cron_change_time` 等提交 |
| **Metadata** | `Read-only` | 自动附带，必选 |
| **Workflows** | `Read and write` | Random Cron 会**修改 `.github/workflows/run.yml` 的 cron 并推送**，没有此项推送会被拒 |

> 💡 少勾 `Contents` 或 `Workflows` 是最常见的翻车原因：症状为 `persist tokens` 或 `random cron` 步骤 403 / `Resource not accessible by integration`。

5. 点击底部 **Generate token**
6. ⚠️ **立即复制 token**（`github_pat_` 开头的一长串）——关闭页面后无法再次查看。妥善保存，**不要写进任何代码或文件**。

### 3.2 两种 token 对比（README 原文建议）

| | Fine-grained（推荐） | Classic（不推荐） |
|---|---|---|
| 入口 | `settings/tokens?type=beta` | `settings/tokens/new` |
| 权限范围 | 可精确到单仓库 + 单权限 | 勾 `repo` + `workflow` = 全部仓库读写 |
| 有效期 | 7/30/60/90 天、自定义（≤1 年）、**永不过期** | 可永不过期 |
| 泄露风险 | 小（仅限所选仓库） | 大（访问你所有仓库） |

---

## 4. 第三步：配置 Secrets 与 Variables

### 4.1 进入配置页

- 地址：`https://github.com/<你的用户名>/mimotion/settings/secrets/actions`
- 路径：仓库页 → **Settings** → 左侧 **Secrets and variables** → **Actions**
- 添加 Secret 点右侧 **New repository secret**；添加 Variable 用上方 **Variables** 标签页的 **New repository variable**（注意：Secret 提交后**不可查看**只能删除重填，建议自己本地留底）

### 4.2 必配 Secrets（3 个）

#### ① `PAT` —— 重要性：最高（缺失/过期 = 项目瘫痪）

- 值：第 3 步复制的 fine-grained token
- 作用：Actions 检出代码、回写提交、Random Cron 改 cron 的唯一凭证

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

字段说明（摘自 README）：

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
- 首次配置后第一次运行若提示 "密钥不正确或者加密内容损坏 放弃token" 属正常（旧文件是别人的密钥加密的），跑完一次后会用你的密钥重新生成

### 4.3 推荐配置 Variable（1 个）

#### `CRON_HOURS` —— 重要性：中（不配则使用 run.yml 内置的 cron）

- 位置：**Variables** 标签页（不是 Secrets）
- 值：**UTC 时间**的小时列表，逗号分隔，例如 `2,6,10,14,18,22`
  - 换算：UTC + 8 = 北京时间。`2,6,10,14,18,22` → 北京时间 `10,14,18,22,2(次日),6(次日)`
- README 建议：避开 UTC 0 点（北京 8 点）执行高峰，**从 2 开始**
- ⚠️ 配置此变量后，`run.yml` 里 cron 的"小时"部分会在下次 `Random Cron` 运行时被它覆盖；**两种方式二选一，推荐用本变量**

### 4.4 可选 Secrets（忘记配置时用）

| Secret | 用途 |
|--------|------|
| `INSPECT_WECHAT_HOOK_KEY` | 把现有配置推送到企业微信机器人 |
| `INSPECT_TELEGRAM_BOT_TOKEN` + `INSPECT_TELEGRAM_CHAT_ID` | 推送到 Telegram |
| `INSPECT_AES_KEY`（16 位） | 都不配时，把配置以 base64 打进日志，自行解密（AES-CBC / PKCS7 / 密钥与 iv 均为该值） |

用法：Actions → **提取配置信息** → 手动 Run workflow。

---

## 5. 第四步：启用工作流

> 对应 README 第五节。**新 Fork 必做**，否则定时任务永远不触发。

1. 打开 `https://github.com/<你的用户名>/mimotion/actions`
2. 若页面提示 "I understand my workflows, go ahead and enable them" → 点击确认
3. 左侧列表逐个点开 **`刷步数`** 和 **`Random Cron`**（`提取配置信息`、`star watcher` 用到时再开）
4. 若显示灰色/Disable 状态 → 点击 **Enable workflow** 启用
5. 确认两个工作流都显示 **active**

> `Random Cron` 依赖 `刷步数` 成功后自动触发（`workflow_run`），两者都要处于启用状态。

---

## 6. 第五步：手动触发并验证

1. 左侧选择 **`刷步数`**（快捷地址：`https://github.com/<你的用户名>/mimotion/actions/workflows/run.yml`）
2. 右侧 **Run workflow** → 选 `master` 分支 → 点绿色 **Run workflow**
3. 刷新页面，点击刚出现的运行记录
4. 点开 **build** job，重点看两个步骤：
   - **`开始`**：展开日志，应看到每个账号的脱敏用户名、随机步数范围与 `修改步数（xxxxx）[...]`；失败则按日志排查（账号密码错误、接口 429 等）
   - **`persist tokens`**：应成功并产生一条 `persist tokens trigger by workflow_dispatch` 的提交——**成功即证明 `PAT` 权限正确**
5. `刷步数` 成功后，**`Random Cron` 应自动触发**并产生 `random cron trigger by workflow_run` 提交——**成功即证明 Workflows 写权限正确**
6. 查看仓库根目录 `cron_change_time` 文件最新内容，确认 "next exec time" 正常

✅ 手动跑通一次 = 部署成功。

---

## 7. 第六步：确认自动运行

部署完成后**无需任何日常操作**，自动链路如下：

```
定时 (run.yml 的 schedule)
  → 刷步数 运行成功
      → Random Cron 自动触发 → 随机化分钟 → 提交回仓库
  → 下一次定时 …（循环）
```

验证方法（每周扫一眼即可）：

- Actions 页最近几次 `刷步数` 均为 ✅ success
- 仓库 Commits 里持续出现 `persist tokens trigger by schedule` / `random cron trigger ...` 提交
- `cron_change_time` 的 "next exec time" 是未来的时间

---

## 8. 自动运行机制详解

### 8.1 三个时间概念

| 概念 | 位置 | 说明 |
|------|------|------|
| 基础 cron | `.github/workflows/run.yml` 的 `on.schedule.cron` | 当前为 `'12 4,8,12 * * *'`（UTC），即每天 UTC 4/8/12 点（北京 12/16/20 点）第 12 分 |
| `CRON_HOURS` 变量 | Settings → Secrets and variables → **Variables** | 配置后，Random Cron 每次运行会用它覆盖 cron 的小时部分（并自动剔除"当前小时"避免重复执行） |
| 随机分钟 | `Random Cron` 工作流 + `cron_convert.sh` | 每次 `刷步数` 成功后，把分钟改成 0–59 的随机值并提交，避免固定分钟的请求特征 |

### 8.2 换算与注意

- GitHub cron 一律是 **UTC**，北京时间 = UTC + 8
- cron 格式：`分 时 日 月 周`
- **只有默认分支（`master`）上的 workflow 文件生效**
- 计划任务是**尽力而为**：整点高峰会排队延迟（常见 1–2 小时），极端时个别运行可能被丢弃
- 最短间隔 5 分钟；本项目每天 3–6 次，远高于下限
- 修改 cron 的两种方式二选一：改 `CRON_HOURS`（推荐）或直接编辑 `run.yml`；若两者都配，`run.yml` 的小时会被 `CRON_HOURS` 覆盖

### 8.3 为什么项目"自带活动"

每次成功运行都会向仓库提交（`persist tokens`、`random cron`），这既是保存加密登录态和随机 cron 的需要，也顺带让仓库保持"活跃"——正好规避了下文的 60 天停用规则。

---

## 9. fine-grained token 过期：判断、更新与重启

### 9.1 什么时候需要处理

| 触发情形 | 说明 |
|----------|------|
| 创建时选了 1 年/自定义期限 | 到期前 1 周内处理；到期后 token 立即失效 |
| token 被手动吊销 / 泄露后撤销 | 立即失效 |
| 选了 `No expiration` | **不会自然过期**，本节仅作备用知识 |

### 9.2 失效症状（如何判断是 token 的问题）

- `刷步数` 在 **`Checkout codes`** 步骤就失败（401/404/`Authentication failed`）
- 或跑到 **`persist tokens`** 推送时失败（403 / `remote: Permission to ... denied`）
- `Random Cron` 的 **`random cron`** 步骤推送失败
- 仓库 Commits **停止更新**（不再出现 `persist tokens` / `random cron` 提交）
- 若停摆超过 60 天：Actions 页还会额外出现"工作流因 60 天无活动被禁用"的提示（此时**没有红色失败记录**，只是安静地不跑了）

> 排查顺序建议：先看 `刷步数` 第一步 Checkout 是否失败 → 是则为 PAT 问题；若 Checkout 正常但"开始"步骤失败，则是账号/密码/接口问题，与 PAT 无关。

### 9.3 更新与重启（3 步，不改任何文件）

**第 1 步：重新生成 token**

1. 打开 https://github.com/settings/tokens?type=beta
2. **Generate new token** → Fine-grained
3. 与原 token 完全相同的配置：
   - Expiration：`No expiration`（推荐，一劳永逸）
   - Repository access：`Only select repositories` → 勾选 `mimotion`
   - Permissions：`Actions` Read and write、`Contents` Read and write、`Metadata` Read-only、`Workflows` Read and write
4. Generate → 复制新 token

**第 2 步：更新 Secret**

1. 打开 `https://github.com/<你的用户名>/mimotion/settings/secrets/actions`
2. 点击 `PAT` → **Update**
3. 粘贴新 token → **Update secret**

> Secret 是原地更新值，**不产生任何文件改动、不需要 commit、不需要 PR、不需要建分支**。

**第 3 步：验证重启**

1. 检查工作流是否仍启用：Actions 页确认 `刷步数`、`Random Cron` 为 active
   - 若因长期停摆被自动禁用 → 点 **Enable workflow**（这是换 token 之外唯一可能需要的额外动作）
2. Actions → `刷步数` → **Run workflow** 手动跑一次
3. 确认 `开始` 与 `persist tokens` 均 ✅，且 `Random Cron` 随之 ✅
4. 之后恢复全自动，无需再操作

### 9.4 安全提醒

- PAT 等于"你本人对所选仓库的写权限"，泄露可被他人改代码、读 Secrets（通过改 workflow 输出）——**最小权限 + 只选单仓库**就是为了把损失控制在单仓库内
- 永不过期的 token 没有强制轮换，若曾有泄露风险，直接吊销重建（流程同上）
- **永远不要**把 token 粘进 README、代码、截图或聊天记录

---

## 10. 常见问题与注意事项

| 现象 | 原因与处理 |
|------|-----------|
| Actions 页完全没有定时运行 | ① 工作流未启用（第 5 步）② Fork 默认禁用 ③ 60 天无活动被自动禁用 ④ `CRON_HOURS` 填错导致下次时间异常——看 `cron_change_time` |
| `persist tokens` / `random cron` 报 403 | PAT 缺 `Contents` 或 `Workflows` 写权限，或 Repository access 没勾本仓库 → 按第 3.1 节重建 |
| `未配置CONFIG变量，无法执行` | Secrets 里没有 `CONFIG` 或名字拼错（区分大小写） |
| `CONFIG格式不正确` | JSON 引号/逗号错误，严格按第 4.2 节模板 |
| 首次运行提示 `密钥不正确或者加密内容损坏 放弃token` | 正常，跑完一次自动重建（前提：`AES_KEY` 是你自己的 16 位新密钥） |
| `账号数长度和密码数长度不匹配，跳过执行` | 多账号时 `USER`/`PWD` 的 `#` 数量不一致 |
| 执行成功但支付宝/微信运动不更新 | 小米运动只更新自己 App；同步第三方需在 Zepp Life 内重新绑定；仍不行按 README 注销账号清数据重登；先用 https://steps.hubp.de/ 测号 |
| 429 Too Many Requests | 同 IP 短时间登录太多账号，减少账号数或加大 `SLEEP_GAP` |
| 忘记了 Secrets 内容 | Actions → `提取配置信息` 手动运行，推送到企业微信/Telegram 或从日志 base64 解密（第 4.4 节） |
| 想同步上游新代码 | 仓库页 **Sync fork** → Update branch；⚠️ **先备份 `encrypted_tokens.data`**，同步会覆盖它，恢复后再提交回去并重跑 workflow；**不要发 PR** |
| 定时不准/延迟 | GitHub 计划任务高峰排队所致，属平台特性；避开 UTC 0 点可缓解 |

---

## 11. 文件清单与重要性说明

**部署/换 token 时需要"动"的位置（注意：都不是仓库文件）：**

| 位置 | 路径/名称 | 重要性 | 部署时是否要改 |
|------|-----------|--------|----------------|
| GitHub Secret | `PAT` | **最高**——断了整个流程 | ✅ 必配；过期时更新 |
| GitHub Secret | `CONFIG` | **最高**——断了不执行 | ✅ 必配 |
| GitHub Secret | `AES_KEY` | 高——影响登录态复用 | ✅ 建议配 |
| GitHub Variable | `CRON_HOURS` | 中——决定执行时间 | ⬜ 可选 |

**仓库内文件（部署时一律无需修改，仅作理解用）：**

| 文件路径 | 作用 | 重要性 |
|----------|------|--------|
| `.github/workflows/run.yml` | 主定时工作流（cron 定义、PAT 检出、执行、回写） | 高——改执行时间才动它 |
| `.github/workflows/cron.yml` | Random Cron：随机化分钟并回写 | 高——依赖 PAT 的 Workflows 权限 |
| `.github/workflows/inspect_configs.yml` | 提取配置信息 | 中——忘记 Secrets 时用 |
| `main.py` | 主程序：登录、随机步数、加密保存登录态 | 高——业务核心 |
| `util/zepp_helper.py` | Zepp Life 接口封装（登录/上报） | 高 |
| `util/aes_help.py` | AES 加解密（配合 `AES_KEY`） | 高 |
| `util/push_util.py` | 推送通知（pushplus/企微/Telegram） | 低 |
| `cron_convert.sh` | Random Cron 的 cron 改写逻辑 | 中 |
| `cron_change_time` | 最近一次调度状态记录（含下次执行时间） | 低——排查调度用 |
| `encrypted_tokens.data` | 加密的登录态缓存（**换机器/同步前必备份**） | 高——丢失只会导致重新登录，可再生 |
| `inspect_configs.py` | 配置提取脚本 | 低 |
| `README.md` | 官方说明文档 | 参考 |

---

## 附录：一键检查清单（部署完成 / 重启完成后逐项打勾）

- [ ] Fork 已完成，仓库为 `<你的用户名>/mimotion`
- [ ] fine-grained token 已生成：`No expiration`、只选本仓库、4 项权限齐全（Actions/Contents/Metadata/Workflows）
- [ ] Secret `PAT` 已填入新 token
- [ ] Secret `CONFIG` JSON 格式正确、账号密码正确
- [ ] Secret `AES_KEY` 恰好 16 位
- [ ] Variable `CRON_HOURS`（可选）为 UTC 小时、逗号分隔
- [ ] Actions 中 `刷步数`、`Random Cron` 均为 **active**
- [ ] 手动 Run workflow 一次：`开始` ✅、`persist tokens` ✅、`Random Cron` ✅
- [ ] `cron_change_time` 中 next exec time 正常
- [ ] （重启场景）Commits 恢复更新、无 Checkout 失败
