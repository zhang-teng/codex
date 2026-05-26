# Codex 文档关键信息中文汇总

本文汇总仓库内以下文档目录的核心信息：

- `docs/`
- `codex-rs/docs/`
- `sdk/python/docs/`

## Codex CLI 使用与配置

Codex CLI 的入门、交互模式、斜杠命令、非交互模式、鉴权、沙箱与审批、Skills、配置示例等基础说明主要迁移到 OpenAI 官方开发者文档。仓库内对应 Markdown 多为入口页，指向官方文档：

- 入门与交互模式：`docs/getting-started.md`
- 非交互模式：`docs/exec.md`
- 斜杠命令：`docs/slash_commands.md`
- 鉴权：`docs/authentication.md`
- 配置基础、高级配置、完整配置引用：`docs/config.md`
- 配置示例：`docs/example-config.md`
- 执行策略：`docs/execpolicy.md`
- 沙箱与审批：`docs/sandbox.md`
- Skills：`docs/skills.md`

配置文档中保留了一条仓库内关键说明：管理员可以在 `requirements.toml` 顶层设置 `allow_managed_hooks_only = true`，使 Codex 忽略用户、项目、会话级 hook 配置，只允许 requirements 与 managed config 层中的 managed hooks。该设置只支持放在 `requirements.toml`，放在 `config.toml` 不会启用该模式。

## AGENTS.md

`AGENTS.md` 的详细说明也指向官方文档。仓库内补充说明了分层 agents 指令行为：当在 `config.toml` 的 `[features]` 中启用 `child_agents_md` feature flag 后，Codex 会在用户指令消息中附加关于 `AGENTS.md` 作用域与优先级的额外指导；即使当前目录没有 `AGENTS.md`，也会发出这条指导消息。

## 安装、构建与日志

Codex 支持的基础环境：

- 操作系统：macOS 12+、Ubuntu 20.04+/Debian 10+、Windows 11 WSL2
- Git：推荐 2.23+，用于内置 PR helper
- 内存：最低 4 GB，推荐 8 GB

从源码构建的基本流程：

1. 克隆仓库并进入 `codex-rs`。
2. 安装 Rust toolchain、`rustfmt`、`clippy`。
3. 安装 `just` 与 `cargo-nextest`。
4. 使用 `cargo build` 构建。
5. 使用 `cargo run --bin codex -- "..."` 启动 TUI。

开发后常用命令：

- `just fmt`：格式化。
- `just fix -p <crate>`：修复指定 crate 的 lint 问题。
- `just test -p <crate>`：运行指定 crate 测试。
- `just test`：通过 nextest 运行测试套件。

常规本地测试不建议使用 `--all-features`，因为会扩大构建矩阵并增加 `target/` 磁盘占用。

日志方面，Codex 是 Rust 程序，遵循 `RUST_LOG`。TUI 默认把诊断信息写入有界本地存储；如需明文日志，可设置 `log_dir`，例如：

```bash
codex -c log_dir=./.codex-log
tail -F ./.codex-log/codex-tui.log
```

非交互模式 `codex exec` 默认 `RUST_LOG=error`，日志直接内联输出，不需要额外监控日志文件。

## 贡献规则与 CLA

当前 Codex 团队不接受未经邀请的外部代码贡献。建议社区通过 issue、讨论、复现信息、根因分析、设计建议等方式参与。团队可能在问题明确、方案一致、影响优先级较高时邀请外部贡献者提交 PR。

受邀提交 PR 时，应：

- 从 `main` 创建 topic branch。
- 保持变更聚焦，避免混合不相关修复。
- 添加或更新有意义的测试。
- 用户可见行为变化需要更新 README、CLI help 或相关示例。
- 使用 root `just` helper 本地运行格式化、lint 修复与相关测试。
- PR 应说明 What、Why、How，并链接相关 issue。

模型元数据变更需要特别注意：

- 不支持图片的模型必须显式设置 `input_modalities`。
- 省略 `input_modalities` 当前兼容语义是支持文本与图片。
- 支持图片输入的客户端界面应使用同一能力信号。
- 需要补充不支持图片时的行为与 warning 路径测试。

所有贡献者必须签署 CLA。方式是在 PR 评论中写：

```text
I have read the CLA Document and I hereby sign the CLA
```

CLA 授予 OpenAI 及项目接收方对贡献内容的永久、全球、非排他、免版税、不可撤销版权许可与专利许可。贡献者需确认自己有权提交贡献，贡献按 “AS IS” 提供。协议适用美国加州法律。

安全漏洞或负责任 AI 相关问题应发送邮件到 `security@openai.com`。

## 开源基金与许可证

仓库使用 Apache-2.0 License。

Codex open source fund 是一个 100 万美元计划，用于支持使用 Codex CLI 和其他 OpenAI 模型的开源项目。资助以 API credits 形式发放，最高 25,000 美元，滚动审核申请。

## codex-rs 协议 v1

`codex-rs/docs/protocol_v1.md` 定义 Codex 后端协议的术语与预期行为。文档说明代码可能与规格略有差异，但不影响现有 TUI 功能。

核心实体：

- `Model`：当前指 Responses REST API。
- `Codex`：本地运行的核心引擎，可在线程或独立进程中运行，通过 Submission Queue/Event Queue 与 UI 通信；负责接收用户输入、调用模型、执行命令、应用 patch。
- `Session`：Codex 当前配置与状态。初始无 session，通常由 `Op::ConfigureSession` 初始化；重新配置 session 会中止正在运行的任务。
- `Task`：Codex 响应用户输入执行的一段工作。每个 session 同时最多一个 task。收到 `Op::UserTurn` 会启动 task。
- `Turn`：task 中的一轮模型交互与工具执行循环。一个 turn 包括请求模型、接收 SSE、执行命令或 patch、输出消息、必要时等待审批。一个 turn 的输出会成为下一个 turn 的输入；没有输出时 task 结束。

UI 指任何驱动 Codex 的外部应用，包括 CLI/TUI、GUI、IDE 扩展等。Codex 设计为可被任意 UI 实现驱动。

通信接口：

- UI 通过 Submission Queue 向 Codex 发送 `Submission`，其中 `Op` 是 payload enum。
- Codex 通过 Event Queue 向 UI 发送 `Event`，其中 `EventMsg` 是 payload enum。
- `Op` 与 `EventMsg` 都是 `non_exhaustive`，未来可以增加新变体。

常见 `Op`：

- `Op::UserTurn`：发起一轮用户输入，可携带 cwd、模型、沙箱、审批策略、turn 上下文等。
- `Op::UserInput`：旧版用户输入。
- `Op::Interrupt`：中断运行中的 turn。
- `Op::ExecApproval`：批准或拒绝命令执行。
- `Op::UserInputAnswer`：回答 `request_user_input` 工具请求。

常见 `EventMsg`：

- `AgentMessage`、`AgentMessageContentDelta`：模型消息与流式文本。
- `PlanDelta`：计划模式下的流式计划文本。
- `ExecApprovalRequest`：请求用户批准命令。
- `RequestUserInput`：请求用户输入。
- `TurnStarted`、`TurnComplete`：turn 起止元数据。
- `Error`、`Warning`：错误与非致命警告。

`TurnComplete` 中的 `response_id` 可作为 OpenAI `/responses` 的书签，用于未来 session 续接或从早期点 fork。

`Op::UserTurn` 的输入项支持文本、图片、本地图片、显式 skill、显式 mention/app/connector。v1 wire 兼容中，`TurnStarted` 与 `TurnComplete` 仍可序列化为 `task_started` 与 `task_complete`。

协议可运行在任何支持双向流的传输上，例如线程 channel、IPC、stdin/stdout、TCP、HTTP2、gRPC。无 framing 的传输推荐使用 newline-delimited JSON。

## Codex MCP Server Interface

`codex-rs/docs/codex_mcp_interface.md` 描述实验性的 Codex MCP server interface。它是运行在 MCP transport 上的 JSON-RPC API，用于控制本地 Codex 引擎。

基本信息：

- 状态：实验性，可能随时变化。
- server binary：`codex mcp-server` 或 `codex-mcp-server`。
- transport：标准 MCP over stdio，JSON-RPC 2.0，line-delimited。

启动示例：

```bash
codex mcp-server | your_mcp_client
npx @modelcontextprotocol/inspector codex mcp-server
```

主要 v2 RPC：

- thread：`thread/start`、`thread/resume`、`thread/fork`、`thread/read`、`thread/list`
- turn：`turn/start`、`turn/steer`、`turn/interrupt`
- account：`account/read`、`account/login/start`、`account/login/cancel`、`account/logout`、`account/rateLimits/read`
- config：`config/read`、`config/value/write`、`config/batchWrite`
- model/app/collaboration：`model/list`、`app/list`、`collaborationMode/list`

保留的 v1 兼容 RPC：

- `getConversationSummary`
- `getAuthStatus`
- `gitDiffToRemote`
- `fuzzyFileSearch` 及其 session start/update/stop 方法

通知类型包括 v2 typed notifications、`codex/event/*` live agent event stream，以及 fuzzy file search session 通知。

审批由 server 向 client 发起 JSON-RPC 请求：

- `applyPatchApproval { conversationId, callId, fileChanges, reason?, grantRoot? }`
- `execCommandApproval { conversationId, callId, approvalId?, command, cwd, reason? }`

client 必须返回 `{ decision: "allow" | "deny" }`。

模型列表 `model/list` 支持 `limit` 与 `cursor` 分页，返回模型 ID、展示名、描述、支持的 reasoning effort、默认 effort、输入模态、是否支持 personality、是否默认模型、升级建议等。

协作模式 `collaborationMode/list` 返回内置 collaboration mode preset。三态字段可省略以保留当前值，设为 `null` 以清除，或给具体值以更新。内置 preset 不设置模型；Plan preset 会把 reasoning effort 设置为 medium。

工具返回的 MCP `CallToolResult` 会同时提供 `content` 与 `structuredContent`，后者包含 `threadId` 与文本内容，方便偏好结构化结果的 MCP client 使用。

## codex-rs 中的 Bazel

`codex-rs` 使用 Bazel 构建 Rust workspace。Cargo 仍是 crate 与 feature 的事实来源；Bazel 用于 hermetic builds、toolchains 与跨平台 artifact。截至 2026-01-09，该设置仍是实验性。

高层结构：

- `MODULE.bazel` 定义 Bazel 依赖与 Rust toolchain。
- `rules_rs` 从 `codex-rs/Cargo.toml` 与 `Cargo.lock` 导入第三方 crates，并在 `@crates` 下暴露。
- `defs.bzl` 提供 `codex_rust_crate`，封装 `rust_library`、`rust_binary`、`rust_test`，让 Bazel target 与 Cargo 习惯对齐。
- 每个 `codex-rs/*/BUILD.bazel` 通常调用 `codex_rust_crate`，再按需要补充 compile-time/runtime data 或其他自定义配置。

依赖变化流程：

1. 正常更新 `Cargo.toml` 与 `Cargo.lock`。
2. 在仓库根目录运行 `just bazel-lock-update` 更新 `MODULE.bazel.lock`。
3. 提交 Cargo lockfile 与 Bazel lockfile。
4. 运行 `just bazel-lock-check` 验证与 CI 一致。

新增 crate 或 binary 时，应先加入 Cargo workspace，再创建调用 `codex_rust_crate` 的 `BUILD.bazel`。如果测试自身使用 Seatbelt 等无法嵌套 sandbox 的场景，可能需要 `test_tags = ["no-sandbox"]`，但应尽量避免并隔离影响范围。

## Python SDK

Python SDK 位于 `sdk/python`，公共包名为 `openai_codex`，面向 app-server v2。该 SDK 仍是实验性，公共 API 与运行时要求可能在首次公开发布前变化。

要求：

- Python `>=3.10`
- `uv`
- 已安装 `openai-codex-cli-bin` runtime package，或显式传入 `codex_bin` override

安装：

```bash
cd sdk/python
uv sync
source .venv/bin/activate
```

同步入口是 `Codex`，异步入口是 `AsyncCodex`。推荐使用 context manager：

```python
from openai_codex import Codex

with Codex() as codex:
    thread = codex.thread_start(model="gpt-5.4", config={"model_reasoning_effort": "high"})
    result = thread.run("Say hello in one sentence.")
    print(result.final_response)
```

异步代码推荐：

```python
import asyncio
from openai_codex import AsyncCodex

async def main() -> None:
    async with AsyncCodex() as codex:
        thread = await codex.thread_start(model="gpt-5.4", config={"model_reasoning_effort": "high"})
        result = await thread.run("Continue where we left off.")
        print(result.final_response)

asyncio.run(main())
```

鉴权方式：

- `login_api_key(api_key)`：使用 API key 同步完成登录。
- `login_chatgpt()`：浏览器登录，返回带 `auth_url` 的 handle。
- `login_chatgpt_device_code()`：设备码登录，返回 `verification_url` 与 `user_code`。
- 交互式 handle 提供 `wait()` 等待匹配的 login completed notification，提供 `cancel()` 取消。
- `account()` 读取当前账户状态，`logout()` 清除账户状态。

线程与 turn：

- `Thread` 是会话状态。
- `Turn` 是某个 thread 中的一次模型执行。
- 多轮对话是在同一个 `Thread` 上连续运行多个 `Turn`。

常用方法：

- `codex.thread_start(...)`：创建新线程。
- `codex.thread_resume(thread_id, ...)`：恢复已有线程。
- `codex.thread_fork(thread_id, ...)`：fork 线程。
- `codex.thread_list(...)`：列出线程。
- `thread.run(input, ...)`：启动 turn、消费事件直到完成，返回 `TurnResult`。
- `thread.turn(input, ...)`：返回 `TurnHandle`，用于低层控制。
- `turn.stream()`：逐条消费 raw notification，适合进度 UI、超时控制或自定义解析。
- `turn.steer(input)`：向运行中的 turn 追加引导。
- `turn.interrupt()`：中断 turn。

`TurnResult` 包含 turn ID、状态、错误、开始/完成时间、耗时、最终回答、items、token usage 等。若 turn 没有 final-answer 或无 phase 的 assistant message，`final_response` 可能为 `None`。

输入类型：

- `TextInput`
- `ImageInput`
- `LocalImageInput`
- `SkillInput`
- `MentionInput`

普通字符串可作为 `TextInput` 简写，适用于 `thread.run("...")`、`thread.turn("...")` 与 `turn.steer("...")`。

SDK 公共 API 使用 `snake_case` keyword，底层会映射到 wire camelCase。迁移旧代码时需把 `approvalPolicy` 等 camelCase 改为 `approval_policy` 等 snake_case。

错误与重试：

- `retry_on_overload(...)` 用于 transient overload 错误，带指数退避和 jitter。
- `is_retryable_error(exc)` 判断异常是否可重试。
- 不要盲目重试所有错误；`InvalidParamsError` 与 `MethodNotFoundError` 通常意味着输入、runtime 或 schema 版本需要修正。

常见坑：

- 想要上下文连续却每次都新建 thread。
- 忘记 `close()` 或不使用 context manager。
- 在 live start/completed payload 中读 `Turn.items`，而不是使用 `TurnResult.items`。
- 混用 SDK input class 与 raw dict。

