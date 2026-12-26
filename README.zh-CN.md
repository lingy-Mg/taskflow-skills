# TaskFlow CLI Executor

[English](README.md) · [技能指令](skills/taskflow-cli-executor/SKILL.md) · [更新记录](CHANGELOG.md)

把 TaskFlow 任务编号交给编程助手，它可以先读最新讨论，完成实现和检查，再将结果写回对应项目。技能也支持只读查询、创建、修改、回复，以及按指定范围连续处理多个任务。不同工作区和项目可以使用各自的状态与标签。

**技能和 CLI 需要分别安装。** [Skills CLI](https://github.com/vercel-labs/skills) 负责安装技能指令。实际操作还需要 TaskFlow 的 `tf` 命令、可访问的 TaskFlow 服务及目标项目权限。本仓库只包含技能与说明文档。

## 安装技能

准备 Git、Node.js 22.20 或更高版本及 `npx`。以下两种范围选一种即可。`-y` 会跳过确认，安装前请检查目标范围内是否已有同名技能。

**在当前项目中为 Codex 安装**

```sh
npx skills add lingy-Mg/taskflow-skills --skill taskflow-cli-executor -a codex -y
```

**为当前用户全局安装到 Codex**

```sh
npx skills add lingy-Mg/taskflow-skills --skill taskflow-cli-executor -a codex -g -y
```

使用 Claude Code 或 Cursor 时，将 `-a codex` 换为 `-a claude-code` 或 `-a cursor`。其他支持 [Agent Skills](https://agentskills.io/specification) 的客户端可加载完整的[技能目录](skills/taskflow-cli-executor)，保留 `SKILL.md` 和两份参考文档的相对位置。其他客户端可以忽略 OpenAI 界面配置。

## 获取 TaskFlow CLI

先运行 `tf --version` 和 `tf --help` 确认工具身份。本文按 **TaskFlow CLI 2.1.0** 和 Agent 契约 2 编写。目前没有核实到该 CLI 的公开安装包或下载地址。请向 TaskFlow 实例管理员获取获准使用的安装方式或本地 Python 包，避免误装其他提供 `tf` 命令的工具。

如果拿到的是包含 `pyproject.toml` 的 CLI 包目录，先安装 [uv](https://docs.astral.sh/uv/getting-started/installation/)，再从包目录的上一级执行以下命令。将 `./taskflow-cli` 替换为实际本地路径。

```sh
uv tool install --python 3.12 ./taskflow-cli
uv tool update-shell
```

重新打开终端，运行 `tf doctor --offline`。安装 CLI 后，技能运行无需 TaskFlow 源码仓库。

## 登录并绑定项目

向实例管理员获取可信的服务地址和 CLI 授权码。请替换命令中的大写占位符，在交互式终端登录，等隐藏输入提示出现后再输入授权码。后续命令使用同一个用户配置。

```sh
tf --url SERVICE_URL auth login --client-id local-agent
```

在目标 Git 仓库检查当前生效配置。首次绑定时，填写工作区标识和项目标识符。项目重名时可以使用项目 UUID。

```sh
tf --agent config show
tf init --workspace WORKSPACE_SLUG --project PROJECT_IDENTIFIER
tf --agent project context
tf --agent task search --needs-agent-reply --limit 20
```

核对返回的工作区和项目。绑定文件 `.taskflow.json` 记录服务地址、工作区和项目 UUID，登录凭据保存在用户配置中。请勿公开提交内部绑定信息、操作日志或任务数据。已有绑定与预期不符时先确认目标，避免强制覆盖。

## 使用示例

- “列出当前项目中等待回复的 TaskFlow 任务，只查询，不修改。”
- “创建 TaskFlow 任务，说明 CSV 导出格式。如果项目已有文档标签，请加上它。”
- “只执行 TaskFlow 的 DEMO-42，先读最新回复，再实现并按仓库要求检查。遇到阻塞就说明原因，验证通过后才写总结并完成任务。”

请将示例编号换成真实任务编号。技能从项目配置读取启用的状态键和标签 ID。CLI 2.1.0 的项目上下文不含优先级定义，技能会结合当前命令选项、任务优先级和项目规则判断。评论也会改变任务版本。发生版本冲突时先重读，写入结果不明时按原操作 ID 恢复。

## 排查和更新

| 问题 | 处理方式 |
| --- | --- |
| 找不到技能 | 在对应范围运行 `npx skills list` 或 `npx skills list -g`，核对目标客户端，重新打开会话。 |
| 项目不符 | 写入前核对 `tf --agent config show`、环境变量覆盖项和工作区。 |
| 登录失败或权限不足 | 确认服务地址后运行 `tf --agent doctor`。会话过期时重新登录，权限不足时联系管理员。 |
| 版本冲突或网络超时 | 再次写入前先按[冲突与恢复说明](skills/taskflow-cli-executor/references/execution-loop.md)处理。 |

修改、回复和状态流转见 [CLI 示例](skills/taskflow-cli-executor/references/cli-surface.md)。项目级更新使用 `npx skills update taskflow-cli-executor -p`，全局更新将 `-p` 换成 `-g`。版本变化见[发布记录](https://github.com/lingy-Mg/taskflow-skills/releases)。
