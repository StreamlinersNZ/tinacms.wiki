# TinaCMS **Upstream → Fork** Sync Playbook

**Goal** — keep `StreamlinersNZ/tinacms` `main` in‑sync with `tinacms/tinacms` `main`, while having a custom branch `streamliners-main` that we use for our changes.


| Remote       | URL                                             | Purpose                            |
| ------------ | ----------------------------------------------- | ---------------------------------- |
| **origin**   | `https://github.com/StreamlinersNZ/tinacms.git` | our fork (push here)               |
| **upstream** | `https://github.com/tinacms/tinacms.git`        | canonical TinaCMS repo (read‑only) |


---

# Sync our fork with upstream

Use the _Sync fork_ button on our fork to perform this where it will update our `main` branch to be in sync with the `tinacms/tinacms` `main` branch

<img width="936" height="137" alt="image" src="https://github.com/user-attachments/assets/8f19ddb8-8846-476b-afef-e723c540aae9" />


# Working with our fork

## One‑time setup

```bash
# Add upstream once (skip if it already exists)
git remote add upstream https://github.com/tinacms/tinacms.git

# Pull all refs & prune deleted ones
git fetch --all --prune
```


## Update our custom branch with upstream

### Rebase custom branch off main

This is the perferred approach to keep a clean branch that isn't full of `merged main into...` commits and only have our small changeset.

After [syncing our fork with upstream](#sync-our-fork-with-upstream), you can now rebase our custom branch off main

(in our fork)
```bash
# Pull all refs & prune deleted ones
git fetch --all --prune

# Change over to our custom branch
git checkout streamliners-main

# Rebase off main
git rebase origin/main
```

If you get any conflicts on pnpm-lock.yaml file then always accept their changes during the rebase to regenerate at the end.

#### Handle **pnpm‑lock** conflicts (if they appear)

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

### Push the branch to **origin** & set tracking

```bash
git push --set-upstream origin streamliners-main
```

After running this once you can simply run `git push` to push to the origin branch.

>  *Last updated: 2025‑08‑26*

