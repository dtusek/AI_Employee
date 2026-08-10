# Codex workflow

## Default: LOW token mode
- Start from the file, feature, error, or command named in the task. Do not scan the whole repository by default.
- Use targeted search (`rg`, exact paths, focused queries) before opening broad documentation.
- Read only files needed for the current task. Skip archives, generated output, logs, exports, snapshots, fixtures, and dependency trees unless required.
- Do not invoke sub-agents, browser research, or broad orchestration unless explicitly requested or clearly necessary.
- Prefer one implementation pass plus targeted verification. Do not repeatedly re-read unchanged files.
- Run the smallest relevant test/lint/build target first. Run full suites only for cross-cutting changes.
- Keep plans, command output, diffs, progress notes, and final summaries concise.

## Modes
- `LOW` is default.
- `NORMAL` may inspect directly related modules and tests.
- `DEEP` may scan architecture or use sub-agents only when explicitly requested or genuinely repository-wide.

## Safety
- Preserve existing project conventions, security rules, CI requirements, and source-of-truth boundaries.
- Before edits, check `git status -sb`; inspect only relevant diffs. Never overwrite unrelated work or use destructive git commands without explicit approval.

## Completion
Report only: what changed, files changed, checks run, and real remaining risks.