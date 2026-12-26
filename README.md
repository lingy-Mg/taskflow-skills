# TaskFlow CLI Executor

[简体中文](README.zh-CN.md) · [Skill instructions](skills/taskflow-cli-executor/SKILL.md) · [Changelog](CHANGELOG.md)

Give a coding agent a TaskFlow task key, ask it to check the discussion, and have it report verified work back to the right project. The skill also supports read-only searches, task creation, edits, replies and bounded queue execution across workspaces.

**Two separate installs are involved.** The [Skills CLI](https://github.com/vercel-labs/skills) installs the agent instructions. TaskFlow operations require a compatible `tf` executable, access to a TaskFlow service and permission for the target project. This repository contains only the skill and its documentation.

## Install the skill

Use Git and Node.js 22.20 or newer with `npx`. Choose one scope. Check for a same-name skill first, since `-y` skips confirmation.

**Codex in the current project**

```sh
npx skills add lingy-Mg/taskflow-skills --skill taskflow-cli-executor -a codex -y
```

**Codex for your user account**

```sh
npx skills add lingy-Mg/taskflow-skills --skill taskflow-cli-executor -a codex -g -y
```

For Claude Code or Cursor, replace `-a codex` with `-a claude-code` or `-a cursor`. Other [Agent Skills](https://agentskills.io/specification) clients can load the entire [skill directory](skills/taskflow-cli-executor). Keep both references alongside `SKILL.md`. The OpenAI interface metadata is optional for other clients.

## Get the TaskFlow CLI

Check `tf --version` and `tf --help` first. The commands below target **TaskFlow CLI 2.1.0** and Agent contract 2. No public package or download for this CLI has been verified. Ask your TaskFlow instance administrator for an approved installation or the local Python package. Avoid installing an unrelated tool that also provides `tf`.

If you received the package directory containing its `pyproject.toml`, install [uv](https://docs.astral.sh/uv/getting-started/installation/) and run these commands from the parent directory. Replace `./taskflow-cli` with the actual local path.

```sh
uv tool install --python 3.12 ./taskflow-cli
uv tool update-shell
```

Open a new terminal and run `tf doctor --offline`. The skill can run with an installed CLI without a TaskFlow source checkout.

## Sign in and bind a project

Ask the instance administrator for the trusted service URL and a CLI authorization code. Replace the uppercase placeholders. Run login interactively and enter the code at the hidden prompt. Use the same profile throughout.

```sh
tf --url SERVICE_URL auth login --client-id local-agent
```

In the target Git repository, check the effective configuration. For a new binding, specify the workspace slug and project identifier. Use a UUID to disambiguate projects if needed.

```sh
tf --agent config show
tf init --workspace WORKSPACE_SLUG --project PROJECT_IDENTIFIER
tf --agent project context
tf --agent task search --needs-agent-reply --limit 20
```

Verify the returned workspace and project. The binding stores the URL, workspace and project UUID in `.taskflow.json`. Credentials stay in your user profile. Keep private bindings, journals and task data out of public commits. Do not force a rebind when the existing target differs.

## Try it

- “List TaskFlow tasks awaiting a reply in this project. Do not make changes.”
- “Create a TaskFlow task to document the CSV export format. Use the project's documentation tag if it exists.”
- “Work only on TaskFlow task DEMO-42. Read the latest replies, implement the change and run the repository checks. Report any blocker. Complete it with a summary only if verified.”

Replace the fictional key with a real one. The skill resolves enabled status keys and tag IDs from the project. CLI 2.1.0 omits priority definitions from context, so the agent checks live CLI options, task priorities and project rules. A reply changes the task version. Conflicting updates require a fresh review, and a lost response requires the original operation ID.

## Troubleshoot and update

| Problem | Next step |
| --- | --- |
| Skill missing | Run `npx skills list` or `npx skills list -g` in the chosen scope. Check the agent target and reopen the agent session. |
| Wrong project | Check `tf --agent config show`, environment overrides and the workspace before writing. |
| Login or permissions | Verify the service, run `tf --agent doctor` and sign in again if expired. Ask the administrator for missing access. |
| Conflict or timeout | Follow the [recovery instructions](skills/taskflow-cli-executor/references/execution-loop.md) before attempting another write. |

See the [CLI examples](skills/taskflow-cli-executor/references/cli-surface.md) for edits, replies and transitions. To update this project installation, run `npx skills update taskflow-cli-executor -p`. For a global installation use `-g` instead. Check [releases](https://github.com/lingy-Mg/taskflow-skills/releases) for changes.
