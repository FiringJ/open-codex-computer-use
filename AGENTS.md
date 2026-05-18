# open-codex-computer-use

这个仓库是一个面向 Agent 协作开发的基础模板。

`AGENTS.md` 故意保持简短，只负责做导航，不负责塞满所有规则。仓库内的 `docs/` 才是本地知识的正式来源。

如果一次代码或流程变更会让某份文档过期，就在同一轮任务里顺手把它改掉。

## 每轮开始先读

- `docs/REPO_COLLAB_GUIDE.md`：仓库级协作、提交、文档同步与测试约定。
- `docs/ARCHITECTURE.md`：仓库整体结构和预期边界。
- `docs/design-docs/core-beliefs.md`：Agent-first 的工作原则和这个模板的设计出发点。

## 代码改完前要读

- `docs/HISTORY_GUIDE.md`：什么时候记 history、怎么命名、怎么脱敏。
- `docs/QUALITY_SCORE.md`：当前质量分层和主要短板。

## 按任务需要选读

- `docs/PLANS_GUIDE.md`：什么时候要写 execution plan，怎么维护。
- `docs/PRODUCT_SENSE.md`：产品价值、取舍方式和优先级判断。
- `docs/RELIABILITY.md`：运行稳定性、观测性和上线前的基本要求。
- `docs/SECURITY.md`：认证、数据处理、外部集成等安全默认约束。
- `docs/SUPPLY_CHAIN_SECURITY.md`：依赖、SBOM、制品 provenance 和仓库级供应链安全默认做法。
- `docs/CICD.md`：仓库的 CI/CD 骨架以及后续如何接入真实项目。
- `docs/FRONTEND.md`：如果仓库包含前端界面，这里记录对应规范。
- `CONTRIBUTING.md`：提 PR 前后的默认检查项和协作要求。
- `docs/releases/README.md`：如何维护面向用户的发布记录。
- `docs/releases/RELEASE_GUIDE.md`：只要任务涉及 bump 版本、打 tag、推 release，先读这份发版必读。
- `docs/references/README.md`：沉淀到仓库里的外部参考资料。

## 工作规则

- 优先选择小而清晰、对仓库和 Agent 都友好的抽象。
- 回复默认跟随用户提问所使用的语言；如果用户切换语言，回复语言也随之切换。
- 如果用户这一轮输入是英文，则直接用英文回复。
- 推送前先同步远端最新代码，再执行 `git push`。
- prompt、规则、架构约束尽量都版本化落在仓库里。
- 复杂任务不要只靠聊天上下文，应该落 execution plan。
- 完成的代码变更要记到 `docs/histories/`。

## Cursor Cloud specific instructions

This is a cross-platform Computer Use MCP server. On the Linux Cloud VM, only the **Go-based Linux/Windows runtimes** and **Node.js tooling** can be built and tested (Swift/macOS requires macOS).

### Key commands

| Task | Command |
|------|---------|
| Go tests (Linux) | `cd apps/OpenComputerUseLinux && go test ./...` |
| Go tests (Windows) | `cd apps/OpenComputerUseWindows && go test ./...` |
| Go tests (CLI helper) | `cd scripts/computer-use-cli && go test ./...` |
| Build Linux binary | `./scripts/build-open-computer-use-linux.sh --arch amd64` |
| CI checks (docs, pinning, syntax) | `./scripts/check-docs.sh && ./scripts/check-action-pinning.sh` |
| Shell syntax check | `find scripts -type f -name '*.sh' -exec bash -n {} \;` |
| Node syntax check | `find scripts -type f -name '*.mjs' -exec node --check {} \;` |
| MCP server test | `echo '{"jsonrpc":"2.0","id":1,"method":"initialize",...}' \| ./dist/linux/amd64/open-computer-use mcp` |

### Environment notes

- **Node.js 24** is required (`nvm use 24`). The update script handles this.
- **Go 1.22+** is pre-installed at `/usr/bin/go`.
- **AT-SPI2 packages** (`python3-gi`, `gir1.2-atspi-2.0`, `gir1.2-gdk-3.0`) are needed for the Linux runtime's Python bridge. These are system packages, not managed by the update script.
- The `make ci` target will fail at `check-repo-hygiene.sh` because some `.github/` files are missing from the repo (pre-existing state). Run CI steps individually or skip `check-repo-hygiene.sh`.
- The Linux runtime's `list_apps` / `get_app_state` / action tools require an active desktop session with D-Bus/AT-SPI2. In headless Cloud VMs, the MCP server still starts and responds to `initialize` / `tools/list`, but tool calls that need a display will return a clear error.
- Built Linux binary lands at `dist/linux/amd64/open-computer-use`.
