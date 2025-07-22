# TinaCMS **Upstream → Fork** Sync Playbook

**Goal**  — keep `StreamlinersNZ/tinacms` `main` in‑sync with `tinacms/tinacms` `main`, while re‑applying our custom patches.


| Remote       | URL                                             | Purpose                            |
| ------------ | ----------------------------------------------- | ---------------------------------- |
| **origin**   | `https://github.com/StreamlinersNZ/tinacms.git` | our fork (push here)               |
| **upstream** | `https://github.com/tinacms/tinacms.git`        | canonical TinaCMS repo (read‑only) |

---

## 0  — One‑time setup

```bash
# Add upstream once (skip if it already exists)
git remote add upstream https://github.com/tinacms/tinacms.git

# Pull all refs & prune deleted ones
git fetch --all --prune
```

---

## 1  — List our custom commits

```bash
# Commits on origin/main that are not in upstream/main
git cherry -v upstream/main origin/main
```

Copy the SHAs you need (example: `7674fa9`, `50f1a05`).

---

## 2  — Create a **sync** branch *without* tracking `upstream`

| Shell          | Command                                                                                 |
| -------------- | --------------------------------------------------------------------------------------- |
| **Bash / zsh** | `git checkout -B sync-upstream-$(date +%Y%m%d) upstream/main --no-track`                |
| **PowerShell** | `git checkout -B "sync-upstream-$(Get-Date -Format yyyyMMdd)" upstream/main --no-track` |

`--no-track` ensures future pushes default to **origin**, not `upstream`.

---

## 3  — Cherry‑pick our patches

```bash
git cherry-pick 7674fa9 50f1a05   # replace with real SHAs
```

Resolve any code‑level conflicts, then `git cherry-pick --continue`.

### 3‑b  — Handle **pnpm‑lock** conflicts (if they appear)

1. Leave `pnpm-lock.yaml` in its conflicted state.
2. Run:
   ```bash
   pnpm install
   ```
   pnpm reads both halves, writes a clean lockfile that satisfies every `package.json` in the repo.
3. If you prefer a full regen:
   ```bash
   rm pnpm-lock.yaml
   pnpm install
   ```
4. Stage & continue:
   ```bash
   git add pnpm-lock.yaml
   git cherry-pick --continue   # or git commit if not in cherry‑pick
   ```

---

## 4  — Push the branch to **origin** & set tracking

```bash
git push -u origin HEAD   # "-u" sets upstream so later pushes are plain `git push`
```

---

## 5  — Open a pull request

1. Go to [https://github.com/StreamlinersNZ/tinacms/compare](https://github.com/StreamlinersNZ/tinacms/compare)
2. **Base** = `main`, **Compare** = `sync-upstream‑YYYYMMDD`
3. Title: **“Sync upstream main + SNZ patches”**.
4. Wait for CI. Review diff.

---

## 6  — Merge safely (no force‑push)

- **Rebase & merge** (preferred): keeps a linear history and fast‑forwards `main` if no new commits landed since the PR was opened.
- **Merge** (regular): adds a merge commit — acceptable if branch protections require it.

---

## 7  — Clean up

```bash
# remove local + remote work branch
git branch -d sync-upstream-YYYYMMDD
git push origin --delete sync-upstream-YYYYMMDD
```

---

## Quick bash/zsh cheat‑sheet (copy‑paste)

```bash
# fetch + list patches
git fetch --all --prune
git cherry -v upstream/main origin/main > .patches

# create sync branch from latest upstream
git checkout -B sync-upstream-$(date +%Y%m%d) upstream/main --no-track

# replay our patches
xargs git cherry-pick < .patches

# resolve pnpm lockfile (if needed)
pnpm install

git push -u origin HEAD
# — open PR, wait for green, merge via UI —
```

---

### Appendix — Troubleshooting

| Symptom                                | Cause                                                 | Fix                                                                |
| -------------------------------------- | ----------------------------------------------------- | ------------------------------------------------------------------ |
| `git push` tries to push to `upstream` | Branch created **without** `--no-track`               | `git branch --unset-upstream` then `git push -u origin HEAD`       |
| GitHub still shows lockfile conflicts  | `origin/main` gained new commits after branch created | `git fetch origin && git rebase origin/main` (resolve, force‑push) |

---

>  *Last updated: 2025‑07‑22*

