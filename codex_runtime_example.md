# Codex 运行时 Context 触发示例

本文用几个覆盖开发周期的 query 示例，说明 Codex 在本仓库运行时，哪些项目内容会进入 agent context。

一个简单心智模型是：

- `AGENTS.md` 和 skills 元数据是开场默认上下文。
- 具体文件进入 context，通常来自 query 指向、skill 触发、搜索命中、工具输出或 Codex 主动打开。
- `README.md`、`docs/`、源码、测试、普通 Markdown 不会因为存在于仓库中就自动全文进入 context。

## 1. 熟悉项目

Query：

```text
先帮我理解这个仓库的架构，重点看 codex-rs/core、tui、app-server 之间的关系
```

会进入 context：

- 默认：`AGENTS.md`
- 默认：`.codex/skills/*/SKILL.md` 的元数据列表
- 通过搜索/读取触发：`README.md`
- 通过搜索/读取触发：`codex-rs/README.md`
- 通过搜索/读取触发：相关 crate 的 `Cargo.toml`
- 通过搜索/读取触发：`codex-rs/core/README.md`、`codex-rs/app-server/README.md` 等局部 README
- 不会自动进入：全部源码，只会按需读相关文件

## 2. 实现功能

Query：

```text
在 codex-rs/tui 里给聊天输入框增加一个小功能：按 Alt+Enter 插入换行，保留 Enter 发送
```

会进入 context：

- 默认：根 `AGENTS.md`
- 如果读到或修改 `codex-rs/tui/src/bottom_pane/`：子目录 `codex-rs/tui/src/bottom_pane/AGENTS.md`
- 按规则会读：`codex-rs/tui/styles.md`
- 按需读取：`chat_composer.rs`、`paste_burst.rs`、相关 tests/snapshots
- 如果涉及 UI 输出：会触发 snapshot 规则，需要关注 `insta` snapshot
- 不会自动进入：整个 `docs/`，除非行为文档要求更新

## 3. 修 bug

Query：

```text
修一下 codex exec 在网络被禁用时的错误提示，它现在太含糊了
```

会进入 context：

- 默认：`AGENTS.md`
- 按需搜索：`codex exec`、network disabled、error message 相关源码
- 可能读取：`docs/exec.md`、`docs/sandbox.md`，但这两个主要是外部文档入口
- 重要规则：`AGENTS.md` 明确禁止新增或修改 `CODEX_SANDBOX_NETWORK_DISABLED_ENV_VAR`、`CODEX_SANDBOX_ENV_VAR` 相关代码
- 测试时：相关 crate 的测试文件进入 context

## 4. 改配置或 API

Query：

```text
给 app-server v2 增加一个 thread/rename 方法，并更新协议类型和文档
```

会进入 context：

- 默认：`AGENTS.md`
- 重点触发 `AGENTS.md` 的 app-server API 规则
- 按需读取：`codex-rs/app-server-protocol/src/protocol/v2.rs`
- 按需读取：`codex-rs/app-server-protocol/src/protocol/common.rs`
- 按需读取或更新：`codex-rs/app-server/README.md`
- 可能触发：`just write-app-server-schema`
- 测试目标：`just test -p codex-app-server-protocol`

## 5. 改依赖

Query：

```text
把 codex-rs/tui 里的某个 Rust 依赖升级到最新兼容版本，并修掉编译问题
```

会进入 context：

- 默认：`AGENTS.md`
- 按需读取：`codex-rs/Cargo.toml`
- 按需读取：相关 crate 的 `Cargo.toml`
- 按需读取或修改：`codex-rs/Cargo.lock`
- 规则触发：依赖变更后要跑 `just bazel-lock-update`
- 规则触发：再跑 `just bazel-lock-check`
- 按需读取：`codex-rs/docs/bazel.md`

## 6. 写测试

Query：

```text
这个 agent 行为改动需要补测试，帮我找合适的测试位置并加覆盖
```

会进入 context：

- 默认：`AGENTS.md`
- 可能触发 skill：`code-review-testing`
- 按 skill 读取：`.codex/skills/code-review-testing/SKILL.md`
- 按需读取：`codex-rs/core/tests/suite`、`core_test_support`、相关测试 helper
- 规则影响：优先 integration tests，断言尽量比较完整对象，使用 `pretty_assertions::assert_eq`

## 7. 做最终 review

Query：

```text
review 我当前分支的改动，重点找 breaking changes、测试缺口和上下文注入风险
```

会进入 context：

- 默认：`AGENTS.md`
- 触发 skill：`code-review`
- `code-review` 会进一步要求使用：
  - `code-review-breaking-changes`
  - `code-review-change-size`
  - `code-review-context`
  - `code-review-testing`
- 会读取：当前 git diff
- 会按需读取：被改文件及邻近实现
- 会按需读取：相关测试、协议、README/API 文档
- 输出会偏 code review 格式：先列 findings，带文件和行号

## 8. 更新 PR 描述

Query：

```text
根据当前分支改动，帮我更新 PR 标题和正文，保留已有图片和链接
```

会进入 context：

- 默认：`AGENTS.md`
- 触发 skill：`codex-pr-body`
- 按 skill 读取：`.codex/skills/codex-pr-body/SKILL.md`
- 会读取：git diff 或 commits
- 可能调用：`gh pr view`、`gh pr edit`
- 会读取：现有 PR body，尤其保留图片、链接、上下文
- 不应把本地绝对路径写进 PR body

## 9. 监控 PR

Query：

```text
帮我 watch 这个 PR 的 CI 和 review comments，有失败就诊断
```

会进入 context：

- 默认：`AGENTS.md`
- 触发 skill：`babysit-pr`
- 按 skill 读取：`.codex/skills/babysit-pr/SKILL.md`
- 可能读取：
  - `.codex/skills/babysit-pr/scripts/gh_pr_watch.py`
  - `.codex/skills/babysit-pr/references/heuristics.md`
  - `.codex/skills/babysit-pr/references/github-api-notes.md`
- 会调用 GitHub/CI 相关命令或 API
- 如果失败看起来由当前分支导致，才会读源码并修；不会乱改 flaky 或 infra 问题

## 10. 诊断 issue

Query：

```text
看一下这个 openai/codex issue 是不是 bug，需要我们怎么回复：https://github.com/openai/codex/issues/12345
```

会进入 context：

- 默认：`AGENTS.md`
- 触发 skill：`codex-bug`
- 按 skill 读取：`.codex/skills/codex-bug/SKILL.md`
- 会通过 GitHub API 读取 issue 和 comments
- 按需读取：相关源码、文档、测试
- 输出通常包括：复现信息、是否是 bug、缺失信息、建议回复或下一步

