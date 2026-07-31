# Merge Notes — Pulling `origin/main` into local `main`

**Date:** 2026-07-25
**Remote:** https://github.com/mayank953/Live-Class-2026.git
**Merge commit:** `1458001` (Merge remote-tracking branch 'origin/main')

---

## What happened

- Local `main` had **uncommitted changes** (modified/deleted tracked files + several new untracked folders).
- `origin/main` was **10 commits ahead**.
- The remote **renamed a directory**:
  `Class 4 - Agents in Python` → `Class 4 & 5 and 6.5  - Agents in Python`
  while local had modified `_06_project_zero_agent.py` inside the *old* path → **rename-vs-modify conflict**.

## Approach taken (and why)

1. **Committed local work first** (`3415c76`) instead of `git stash` + `pop`.
   - Stash/pop would have hit the **exact same** conflicts (the conflict comes from the remote rename, not from how work was saved).
   - A real commit is safer than the stash stack and is fully reversible.
2. Ran `git merge origin/main` and resolved conflicts.
3. Compile-checked the Python file, then committed the merge.

### To undo the whole thing (if ever needed)
```bash
git reset --hard fd7b072      # back to pre-merge state
git merge --abort             # only if mid-merge
```

## Conflict resolution decisions

**File:** `Class 4 & 5 and 6.5  - Agents in Python/Project 0/_06_project_zero_agent.py`

| Conflict | Local (HEAD) | Remote (origin/main) | Resolution |
|---|---|---|---|
| `get_weather()` | Real OpenWeatherMap API call + `add_number`/`sub_number` | `SAMPLE_WEATHER` dict lookup | **Kept local** — `SAMPLE_WEATHER` is never defined/imported; `TOOL_SCHEMAS` references `add_number`/`sub_number` |
| `TOOLS_BY_NAME` | dict with weather/add/sub | redundant `get_currency` stub (already defined at line 59) | **Kept local**, dropped stub, and made final dict include **all four** tools: `get_weather`, `add_number`, `sub_number`, `get_currency` |

File compiles clean (`python -m py_compile`).

## New content pulled in from remote
- `Class 6  - Langchain Starts/` (langchain basics/agents, uv.lock, etc.)
- `Class 7 - Langchain/` — `Langchain Practical/langchain-course/` + reference notebooks
- Renamed `Class 4 & 5 and 6.5  - Agents in Python/`

---

## ⚠️ Outstanding action items (NOT yet done)

1. **`node_modules/` was committed by accident.**
   The pre-merge commit ran before the new `.gitignore` took effect, so
   `Agent_3.0/node_modules/`, `graphify-out/`, `graphify-raw/`, `.venv` artifacts,
   `.DS_Store`, and `.env` files got tracked. Recommend untracking before push:
   ```bash
   git rm -r --cached Agent_3.0/node_modules
   # + other ignored cruft, then commit
   ```

2. **`.env` files are tracked** (e.g. `Class 7 - Langchain/.../langchain-course/.env`)
   in the incoming remote commits — **may contain live API keys** already exposed
   on the remote. Verify and rotate keys if real secrets are present.

3. **Not pushed yet.** Local is `ahead 2, behind 0` of `origin/main`.
   Clean up items 1–2 *before* pushing to avoid baking cruft/secrets into shared history.
