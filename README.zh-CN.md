<div align="center">

**[ C :: A ]**

# Codex Auto-Resume

[English](./README.md) | [**中文**](./README.zh-CN.md)

[![项目状态: 活跃](https://img.shields.io/badge/status-active-success.svg)](https://github.com/ayqy/codex-auto-resume)
[![Python 版本](https://img.shields.io/badge/python-3.x-blue.svg)](https://www.python.org/)
[![许可证: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![欢迎 PR](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](./CONTRIBUTING.md)

**不要让“用量超限”再次打断您的思路。本工具会自动为您恢复 Codex 会话。**

</div>

---

## 功能简介

您是否正在编程的“心流”状态中，与 Codex 深度协作，却突然看到……**“您已达到使用上限。”**

您的专注力瞬间被打破。您必须记着在一小时后回来，才能继续您的工作。

**Codex Auto-Resume** 正是为解决此问题而生。它会在后台运行，监控您的 Codex 使用情况，一旦检测到用量超限，便会在锁定时间结束后，自动为您打开一个新的终端会话，让您从中断的地方无缝继续。

## 主要特性

- **自动会话恢复**: 检测用量超限锁定，并在您可以恢复工作时，自动安排打开一个新的终端。
- **跨平台支持**: 支持 macOS (iTerm2, Terminal.app) 和 Linux (gnome-terminal 等)。
- **用量分析**: 提供命令来追踪您的 token 使用量、开销和活跃编码时间。
- **高容错性**: 即使部分日志文件不可用，它依然能正常工作，确保您不会错过任何一次恢复机会。

## 快速上手

### 环境要求

- Python 3.x
- 已安装 Codex。

### 安装步骤

1.  **克隆仓库**:
    ```bash
    git clone https://github.com/ayqy/codex-auto-resume.git
    cd codex-auto-resume
    ```

2.  **赋予脚本执行权限**:
    ```bash
    make chmod
    ```

3.  **配置终端代理和 workat 时间表**:
    ```bash
    make config
    ```
    该命令会以交互方式把终端代理、可选的 `workat` 时间表以及 resume 模式写入 `config.json`。代理包括 `HTTP_PROXY`、`HTTPS_PROXY` 和 `ALL_PROXY`。`workat` 支持一个或多个 `HH:MM` 时间点，例如 `10:30,14:00`。resume 模式支持 `interactive` 和 `silent`，默认值是 `silent`。

4.  **启动监控**:
    ```bash
    make run
    ```
    此命令会在您当前的终端中启动监控进程。请保持该终端运行，以便持续监控您的 Codex 会话。

## 使用说明

### 主要命令

| 命令 | 描述 |
|---|---|
| `make config` | 交互式配置 `config.json` 中的代理、`workat` 和 resume 模式，默认 resume 模式为 `silent`。 |
| `make config proxy` | 配置 `config.json` 中的 `HTTP_PROXY`、`HTTPS_PROXY` 和 `ALL_PROXY`。 |
| `make config workat` | 使用 `HH:MM` 格式配置 `config.json` 中一个或多个每日 `workat` 时间点。 |
| `make config resume` | 配置 auto resume 使用交互式终端还是静默后台模式，默认值为 `silent`。 |
| `make run` | **(最重要)** 启动后台监控进程，持续监测用量限制并自动为您恢复会话。控制台输出会刻意保持精简，详细诊断继续写入 `tmp/logs/watcher.log`。 |
| `make check` | 按需手动执行一次同样的静默可用性探针，用来检查额度是否已经恢复。 |
| `make today` | 显示您今天的 token 使用量、活跃时间及预估开销的详细报告。 |
| `make yesterday` | 显示昨天相同维度的详细报告。 |
| `make usage` | 显示指定某一天的同样内容的报告。(例如: `make usage D=2026-07-03`) |
| `make recent`| 显示过去 30 天的用量统计。(例如: `make recent N=7` 显示过去 7 天) |
| `make session ID=<会话UUID>` | 统计指定会话从开始至今的 token、模型、活跃时长和预估成本，不受日期限制。 |
| `make status`| 显示监控程序的当前状态，包括等待中和已触发的恢复任务。 |
| `make test` | 运行项目中的自动化测试。 |
| `make reset` | 重置权益的唯一入口：准备环境、双路查询、选卡、选择立即或定时执行、零写入演练、最终确认并启动。再次运行可查看已有任务。 |

### 使用示例

-   `make config`
    > 先配置代理，再按需配置一个或多个 `workat` 时间点。

-   `make config proxy`
    > 更新自动恢复终端使用的 HTTP/HTTPS/ALL 代理。

-   `make config workat`
    > 仅更新 `workat` 时间表，例如 `10:30,14:00`。

-   `make config resume`
    > 在 `interactive` 终端模式和 `silent` 非交互模式之间切换 auto resume，默认值为 `silent`。

-   `make today`
    > 获取您今天的用量摘要。

-   `make yesterday`
    > 获取您昨天的用量摘要。

-   `make usage D=2026-07-03`
    > 获取指定日期的用量报告。

-   `make recent N=7`
    > 查看您过去 7 天的用量统计。

-   `make session ID=aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa`
    > 按完整会话 UUID 查看该会话的全部记录；只统计这个 ID，不合并其他子会话。也可加 `F=/tmp/codex-session.txt` 指定明细文件。

-   `make check`
    > 手动执行一次同样的静默探针，测试额度是否已经恢复可用。

-   `make today F=/tmp/codex-today.txt`
    > 将今天的详细报告保存到指定文件。

-   `make yesterday F=/tmp/codex-yesterday.txt`
    > 将昨天的详细报告保存到指定文件。

### 价格来源

现有模型的预估开销基于 2026 年 7 月 25 日核对的 OpenAI 官方价格页面：
`https://developers.openai.com/api/docs/pricing`、
`https://developers.openai.com/api/docs/models/gpt-5.6-sol`、
`https://developers.openai.com/api/docs/models/gpt-5.6-terra`
和 `https://developers.openai.com/api/docs/models/gpt-5.6-luna`。
GPT-6 系列价格于 2026 年 9 月 24 日根据官方
[`价格表`](https://developers.openai.com/api/docs/pricing) 及
[`Astra`](https://developers.openai.com/api/docs/models/gpt-6-astra)、
[`Sol`](https://developers.openai.com/api/docs/models/gpt-6-sol)、
[`Luna`](https://developers.openai.com/api/docs/models/gpt-6-luna) 模型页核对。
GPT-6.1 系列价格于 **2026-10-14** 对照官方价格表及
[`GPT-6.1 Sol`](https://developers.openai.com/api/docs/models/gpt-6.1-sol) 模型页核对，
目前官方已定价的 6.1 型号为 Sol。Standard 模式每百万 token 价格如下：

| 模型 | 非缓存输入 | 缓存输入 | 缓存写入 | 输出 |
| --- | ---: | ---: | ---: | ---: |
| GPT-6.1 Sol | $2 | $0.10 | $2.50 | $10 |
| GPT-6 Astra | $10 | $1 | $12.50 | $50 |
| GPT-6 Sol | $2 | $0.20 | $2.50 | $10 |
| GPT-6 Luna | $0.10 | $0.01 | $0.125 | $0.50 |

对于 GPT-6 系列（含 GPT-6.1）和 `gpt-5.6` 系列，只要本地 rollout 日志里有对应字段，
用量报告会按事件级计费规则估算价格，包括：
`default` / `priority`（含 `fast`）/ `batch` / `flex` service tier、官方 `>272K input tokens` 长上下文倍率，以及可恢复时的 `cache write` 计费。Fast/Priority 价格为 Standard 的 2 倍，Batch/Flex 为其一半；长上下文请求的输入、缓存及缓存写入价格为 2 倍，输出为 1.5 倍。
GPT-6.1 Sol 还支持 `ultrafast` 计价，价格为 Standard 的 6 倍，并叠加相同的长上下文倍率。
如果某个 GPT-6 或 `gpt-5.6` 事件在本地日志里没有暴露 cache write token 字段，
报告仍会估算其余部分，但不会计入无法恢复的缓存写入费用。其他模型仍按当前脚本已支持的
`非缓存输入`、`缓存输入` 和 `输出` 三类聚合口径估算。这里使用 API token 价格估算，不代表 ChatGPT 订阅额度或积分扣减。

自动恢复现在会先从目标会话的 rollout 日志中恢复原会话使用的模型和推理强度，再执行 `codex resume`，以避免切换模型导致缓存连续性丢失。

如果某个已调度的会话后来收到了新的正常 AI 消息，watcher 会在下一次轮询时自动取消这个 pending schedule，而不是等到计划触发时间才跳过。

如果配置了 `workat`，`make run` 会为每个配置时间只保留一个最近即将到来的 `workat - 4 小时` 静默预热探针。该探针固定使用非交互 `codex exec`、模型 `gpt-5.4-mini`、`low` 推理强度以及提示词 `Just say Hi`，以最小 token 成本刷新滚动窗口，并且不会弹出终端打扰用户。

如果当前存在 pending resume，watcher 在每次轮询时还会复用同一套探针提前检测额度是否已经恢复。探针自己遇到的 limit error 会被忽略，不会反过来积累新的 auto resume 任务。

如果需要，您也可以随时通过 `make check` 手动执行这套探针。

当 `make run` 运行正常且本轮没有用户需要关注的变化时，控制台只会输出一行简短摘要。如果需要查看完整内部轨迹，请检查 `tmp/logs/watcher.log`；`tmp/state.json` 仍然是 pending / triggered 任务的最终状态来源。

### 到期前自动使用重置权益

只需运行一个命令：

```bash
make reset
```

命令会依次完成：

1. 检查 macOS、Codex CLI、登录状态、`launchctl`、系统自带的 `/usr/bin/caffeinate` 和内置兜底脚本。
2. 通过官方 `account/rateLimits/read` RPC 与只读 WHAM GET 交叉查询权益。
3. 用编号选择一张可用权益；默认选择最早到期的一张。
4. 选择到期前一小时定时执行（默认）或立即执行；若已进入到期前一小时窗口则自动立即执行。
5. 运行完整零写入演练并明确显示 `POST requests=0`。
6. 显示脱敏执行摘要，只有输入 `y` 确认后才固定权益、保存幂等键并启动 LaunchAgent。

定时模式启动后台守护后返回；立即模式会在前台跟踪结果，终端中断也不会停止后台
LaunchAgent。再次运行 `make reset` 会显示并复用已有任务，不会重新选卡或更换幂等键。
控制台和日志不记录 access token、refresh token、完整卡 ID 或幂等键。

如果主路径在十分钟内仍未由双路查询确认，程序进入官方 `/usage` TUI 兜底；再过两分钟
仍未确认时，进入已按同一版 OpenAI Codex 源码准备的底层官方契约兜底。官方源码确认的
底层消费路由是 `/wham/rate-limit-reset-credits/consume`，而不是
`/wham/rate-limit-reset`。所有兜底均继续使用锁定卡和原未决幂等键。

LaunchAgent 会在登录会话中自动启动，并通过 macOS `caffeinate` 阻止目标窗口前休眠。
`caffeinate` 是 macOS 默认系统组件，不是第三方依赖，因此准备阶段只检查，不执行包管理器安装。

本项目内置官方契约兜底脚本，不依赖 `~/Documents/source/codex` 或其他 clone。安装器会把
当前项目的最小运行快照和私有状态部署到
`~/Library/Application Support/codex-auto-resume/reset-credit/`，避免 macOS 隐私控制阻止
LaunchAgent 访问 `Documents`。这份快照是 macOS 部署所需，在任务启动或恢复时从当前项目刷新，
不是独立维护的源码；私有操作文件权限为 `0600`，停止或重启进程不会更换卡或幂等键。

<details>
<summary><b>高级用法与调试</b></summary>

对于更高级的使用场景，您可以使用 `make debug` 命令或直接调用 Python 脚本。

#### 调试命令

-   `make debug`: 打印完整的调试面板。
-   `make debug DEBUG_ARGS="--debug-limit-history --days 14"`: 显示近期的用量限制历史。
-   `make debug DEBUG_ARGS="--debug-session <session_id>"`: 打印指定会话的合并后元数据。
-   `make debug DEBUG_ARGS="--debug-schedule-once"`: 仅运行一次调度周期后退出。
-   `make debug DEBUG_ARGS="--debug-force-latest"`: 强制触发最新检测到的会话。

#### 直接执行脚本

您也可以直接运行用量脚本以获得更多控制，例如指定精确的时间范围或时区。

```bash
python3 scripts/codex_token_usage.py "2026-07-01 00:00:00" "2026-07-01 23:59:59" -z America/Los_Angeles
```

</details>

## 参与贡献

我们欢迎任何形式的贡献！更多详情请参阅 `CONTRIBUTING.md`。

## 许可证

本项目基于 MIT 许可证分发。详情请见 `LICENSE` 文件。
