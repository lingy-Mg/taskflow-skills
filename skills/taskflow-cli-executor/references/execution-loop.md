# Execute and recover TaskFlow work

## Select the work

- For named keys, inspect only those tasks and any context necessary to understand them. Respect limits such as “one task”, “draft only” or “no status changes”.
- For an authorized queue, read `tf --agent project context` and scan `tf --agent task search --needs-agent-reply --all` first. Then search every eligible enabled status in the `in_progress` and `todo` categories. Use `tf --agent task search --status STATUS_KEY --all` per key, or repeat the flag. For large projects, follow every cursor instead. Deduplicate by project and task key.
- Order candidates by human input needing attention, work in progress, then pending work. Within each group use the project's priority rules and a stable key tie-breaker. Distinguish review, waiting, deferred and closed work using the actual status labels and policy. A human reply can need an answer without authorizing reopening, implementation or approval.
- If status meanings are unclear, keep transitions pending until resolved. Do not invent tasks when the queue is empty.

## Work on a task

1. Run `tf --agent task view KEY`. Review `data.node` and `data.replies`. Read earlier replies with `--replies-cursor` as needed. Check parent context, acceptance criteria, approval requirements and dependencies. A missing required decision is a blocker.
2. If execution includes progress tracking and the task needs a transition, choose an enabled active key. Run `tf --agent task status KEY ACTIVE_KEY --version VERSION` using the version you reviewed. Skip redundant transitions. Check the response and retain the resulting version.
3. Perform the actual work and run the applicable repository checks. Preserve unrelated changes. Follow the project's commit rules within the user's authorization. Pushing, publishing and external communication require their own authorization.
4. Reread before reporting back. Reconcile new replies, decisions and changes with the work and its verification. If someone already completed the work, avoid duplicate summaries or transitions. After any write, including a reply, read the current version before another write.
5. For verified completion, choose an enabled completion key. Record what changed, evidence from checks and any limitations. Write the summary and state atomically with `tf --agent task complete KEY --version VERSION --final-status DONE_KEY --summary-file summary.md`. Use a private UTF-8 file and replace placeholders with reviewed values.
6. If blocked, describe what is missing, its impact and the action needed. When authorized and supported by the project, use the same atomic command with an appropriate **non-completed** waiting or review key. If no suitable state exists, preserve the state and report the blocker to the user. Post a reply only when authorized.
7. Verify the returned key and state. For a queue, rescan within scope after each item. Track unresolved blockers to avoid looping on the same unchanged tasks. Stop at the requested limit, on user instruction, when a fresh scan finds no eligible work, or when remaining work is blocked.

## Recover safely

| Situation | Action |
| --- | --- |
| `VERSION_CONFLICT` | Reread the task and relevant discussion. Reconcile edits and permissions. Drop obsolete changes. If a revised write is still needed, use the reviewed version in a new operation. Never substitute `actualVersion` into an old decision. |
| Lost response or timeout | The CLI persists an operation ID before sending. Recover the original ID and request from the error or private journal. Replay the same command with `--operation-id ORIGINAL_ID`, same service, actor, project, action, version and payload, including the original file contents. Verify the result and reread current state. |
| `IDEMPOTENCY_CONFLICT` | Compare the journal and original request. Never reuse the ID for a changed payload. If the outcome is uncertain, reconcile it before considering a new write. |
| Missing journal or repeated failure | Check current state for evidence of success. If still uncertain, report the ambiguity and stop that write. Avoid duplicate creates and comments. |
| Authentication, permission or contract error | Stop the affected operation. Restore the correct account, permission or compatible client through the authorized channel. Never switch identities to force a write. |

For a batch, each action commits separately. `dependsOn` controls order and skipping on failure. It never substitutes a new version. `tf --agent batch --file operations.json --dry-run` checks current conditions only. To recover an unchanged batch, use `tf --agent batch --resume JOURNAL_PATH`. Reads run again and writes replay against the server for authorization and idempotency checks. Review item-level results. Keep journals, payloads and task content private.
