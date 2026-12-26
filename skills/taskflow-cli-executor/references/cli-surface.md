# TaskFlow CLI reference

These examples target TaskFlow CLI 2.1.0 and Agent contract 2. Uppercase arguments are placeholders for verified values. Use the active profile or put `--profile PROFILE` before every subcommand. Run commands from the intended repository unless installing the CLI.

## Setup and binding

1. Run `tf --version`, `tf --help` and `tf doctor --offline`. Verify that the executable identifies itself as TaskFlow and exposes `project`, `task` and `tools`.
2. If missing, obtain the approved CLI package from the TaskFlow instance administrator. This skill contains instructions only. No public package installation command has been verified. For an authorized local Python package directory containing the TaskFlow CLI's `pyproject.toml`, run `uv tool install --python 3.12 ./taskflow-cli` from its parent, substituting the actual local path. Use `uv tool update-shell` if needed and reopen the terminal. Resolve executable name collisions before changing the installation.
3. The user signs in interactively at a trusted service URL using a CLI authorization code from their administrator. Omit `--agent` for this prompt. Enter the code in the terminal only. Keep credentials in the user profile, out of chat, task content, files under version control and logs.
4. For a requested new binding, run `init` in the target repository with the workspace slug and project identifier or UUID. Verification writes the URL, workspace and resolved project UUID to `.taskflow.json`. Keep private deployment details out of public repositories. Do not overwrite an existing binding without explicit authorization.

```sh
tf --url SERVICE_URL auth login --client-id local-agent
tf init --workspace WORKSPACE_SLUG --project PROJECT_IDENTIFIER
tf --agent config show
tf --agent project context
```

Flags override environment variables, which override repository settings, profile and defaults. Check for `TF_URL`, `TF_WORKSPACE`, `TF_PROJECT` and `TF_PROFILE` overrides without dumping the environment. Never print a token. For an explicitly selected project without a binding, use `tf --agent --project PROJECT_UUID project context` and retain that selector for all task calls. Stop if the effective target differs.

## Read

`--agent` produces JSON. Check `ok`, `data`, `meta` and, on failure, `error.code`. Use `--help` for flags, `tf --agent tools search QUERY` for an unknown action and `tf --agent tools schema task.update` for its input and permissions. Treat sample values as examples.

```sh
tf --agent system status
tf --agent task search "export" --limit 50
tf --agent task search --status STATUS_KEY --tag TAG_ID --priority PRIORITY --all
tf --agent task search --needs-agent-reply --all
tf --agent task tree --parent-ref PARENT_KEY --all
tf --agent task view KEY
tf --agent task view KEY --replies-cursor REPLIES_CURSOR
```

Search includes all statuses by default. In 2.1.0, unfiltered `task list` excludes the literal key `DONE`, which may be wrong for custom workflows. Prefer `task search` with explicit keys. Repeat `--status` for additional keys. Search and tree return summaries in `data.items`. The tree is flat with `parentRef`. Use `--all` or continue with `--cursor` from `meta.nextCursor` while `meta.hasMore`. Keep identity, project, filters and sort stable. Restart on an invalid cursor. Detail replies have separate `meta.repliesHasMore` and `meta.repliesNextCursor`.

Check `tf task search --help` and `tf task create --help` or `tf task update --help` for supported priorities. Version 2.1.0 accepts P0 through P4 for filtering, with P4 conventionally deferred. To read the server's ordering, use `tf --agent task search --sort-by priority --sort-order asc --limit 50` and inspect `data.items[].priority`. Check local policy before scheduling. Use `tags[].id` only when the corresponding tag is active and not deleted.

## Write

Each line is a separate example. Use UTF-8 input files in a private location. Replace every VERSION with the current value after reviewing the task. When validating an intended write, append `--dry-run` to check the current preconditions without committing. A successful dry run does not reserve a version.

```sh
tf --agent task create "Document the export format" --status INITIAL_KEY --priority PRIORITY --tag TAG_ID --dry-run
tf --agent task create "Add a worked example" --parent-ref PARENT_KEY --status INITIAL_KEY
tf --agent task update KEY --version VERSION --title "Document CSV export"
tf --agent task reply KEY --version VERSION --content-file reply.md
tf --agent task status KEY ACTIVE_KEY --version VERSION
tf --agent task complete KEY --version VERSION --final-status DONE_KEY --summary-file summary.md
```

- All actions require authentication and view access. Create and reply require create permission. Update, status and complete require edit permission. A completion summary also requires create permission.
- For creation, use a verified initial status. After success, use the returned task key. For a new description or an intentional body replacement use `--content-file`. For tag changes supply the entire intended set with repeated `--tag` options. Preserve unrelated tags. Use `--clear-tags` only when explicitly requested.
- Update ordinary fields only. A checklist file passed to `--checklist-file` is a JSON array of entries with `id`, `title` and `checked`. Preserve existing IDs. Use `status` for a transition alone, or `complete` for a transition with a summary in one transaction. Always specify the actual final key.
- A create or update request with `--tasks-file` accepts 1–100 entries in one atomic JSON array. Creation supports temporary `tempId` parent references within the request. Each update needs its own `nodeRef` and `version`.

## Troubleshooting

| Symptom or exit code | What to do |
| --- | --- |
| Wrong project or CLI | Inspect `tf --help`, `tf --agent config show` and the requested workspace. Verify the service before running `tf --agent doctor`. |
| 2 | Check arguments, cursors and contract compatibility. Align the CLI and server if versions differ. |
| 3 or 4 | For expired authentication, have the user sign in again. For denied access, report the missing permission and stop the affected write. |
| 5 | Recheck the binding, task key and visibility. Do not search hidden data through another API. |
| 6 | Distinguish version and idempotency conflicts by error code. Follow the recovery rules in the execution guide. |
| 7 or 8 | Inspect individual batch results or determine whether a network failure left a write uncertain. Preserve the original journal privately. |

See [execution and recovery](execution-loop.md) before retrying a write.
