---
name: commit-push
description: Stage all, commit with a concise conventional message, push to origin.
---

# Commit and push

1. Pre-check: `git status --short`; `git branch --show-current`.
   - If unrelated files present, ask whether to include them.
   - Branch resolution:
     - Empty result (detached HEAD): target branch unclear - STOP and ask
       which branch to use (offer `git checkout -b <name>`).
     - Branch has no remote counterpart: clear - proceed, push with
       `git push -u origin {branch}`.
     - Always pass `origin {branch}` explicitly; never rely on upstream.
2. ALWAYS pull first: `git pull origin {branch}`; `--rebase` only if repo convention or user asks.
   - If incoming commits touch the same files/functionality as the current
     changes (potentially breaking them), STOP and inform the user:
     - Conflicts: do not resolve silently - show conflicting files, propose
       a resolution (rebase ours / keep theirs / manual), wait for decision.
     - No conflict but clear overlap: show incoming commits and the overlap,
       wait for confirmation before committing.
3. `git add -A && git commit -m "<message>"` - conventional style (`feat:`, `fix:`, `chore:`, `refactor:`), lowercase, English.
   - Append a trailer with the current LLM provider (model) that made the changes:
     `git commit -m "<message>" -m "LLM-Model: <provider/model>"` (resolve the actual
     current provider/model at runtime, e.g. GLM-5.3-flash; never hardcode a stale name).
4. `git push origin {branch}`; report commit hash and push result.
   - Always push right after committing; never leave commits unpushed.
