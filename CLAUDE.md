@AGENTS.md

Rules in `.claude/rules/` load automatically when you read or edit matching files; check the table in AGENTS.md before starting work in a new area.

## Personal fork

- `develop` = `upstream/develop` + a short series of fork patches, listed in `FORK.md` and rebased at every upstream sync (`sync-upstream.yml`). Keep the series small: fold follow-ups into their patch instead of stacking commits.
- Prefer putting fork-only changes in fork-only files (`FORK.md`, workflows, new files) over editing upstream files; every edited upstream line is a future rebase conflict.

### Comments & commits

Upstream's no-comment rule (AGENTS.md) applies to fork code too.

- In upstream files, the rare allowed comment for fork-only code starts with `Fork:`.
- Config files (YAML, `.env`, Dockerfile, nginx): one line for each non-obvious setting, nothing that restates the key.
- Never: our own issue/PR numbers, history ("now", "used to", "fix:"), section banners, emojis, French. An upstream issue link that tells when to drop a workaround is fine.
- Commits: `type(scope): summary`, imperative, lowercase, ≤ 72 chars, English. Body: why, in short prose.
- PRs: problem, cause, fix in 1–2 paragraphs; a `- [x]` checklist of the checks actually run.
