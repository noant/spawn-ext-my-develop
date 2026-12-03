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
3. Commit and push in one command:
   `git add -A && git commit -m "<message>" -m "LLM-Model: <provider/model>" && git push origin {branch}`
   - Message: conventional style (`feat:`, `fix:`, `chore:`, `refactor:`), lowercase, English.
   - Trailer `LLM-Model: <provider/model>` - current LLM model, resolved at
     runtime; never hardcode a stale name.
   - Report commit hash and push result; never leave commits unpushed.
