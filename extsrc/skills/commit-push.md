---
name: commit-push
description: Commit and push changes in a git session repo - stage all, concise conventional message, push to origin. Use for "commit and push".
---

# Commit and push

Part of the spawn-my-develop methodology (repo session: git_create_session(repository: spawn-my-develop)).

1. Pre-check: `git status --short`; `git branch --show-current`.
   - If unrelated files present in the tree, ask whether to include them.
   - Branch resolution:
     - Empty result (detached HEAD, e.g. session created on a tag/commit):
       the target branch is unclear - STOP and ask the user which branch
       to use (offer `git checkout -b <name>`).
     - Branch exists but has no remote counterpart yet: it is clear which
       branch to use - proceed, and on push use `git push -u origin {branch}`.
     - Always pass `origin {branch}` explicitly to pull/push; do not rely on
       upstream configuration or plain `git pull`.
2. ALWAYS pull before committing: `git pull origin {branch}`. Use `git pull --rebase origin {branch}` only if the repo convention is rebase-based or the user asks for it.
   - Inspect newly fetched commits. If any of them touch the same files or
     functionality that the current working-tree changes are about
     (potentially breaking what was just done), STOP and inform the user:
     - If `git pull` reports merge/rebase conflicts: do not resolve silently.
       Show the conflicting files and propose a merge/resolution variant
       (e.g. rebase ours on top / keep theirs / manual merge), then wait for
       the user's decision.
     - If no hard conflict but incoming commits clearly overlap with the
       current work (same files, same feature area): do not commit yet.
       Point this out to the user with the list of incoming commits and the
       overlap, and wait for confirmation before proceeding.
3. `git add -A && git commit -m "<message>"` - conventional style (`feat:`, `fix:`, `chore:`, `refactor:`), lowercase, English.
   - Append a trailer with the current LLM provider (model) that made the changes:
     `git commit -m "<message>" -m "LLM-Model: <provider/model>"` (resolve the actual
     current provider/model at runtime, e.g. GLM-5.3-flash; never hardcode a stale name).
4. `git push origin {branch}`; report commit hash and push result.
   - Always push right after committing; never leave commits unpushed.
