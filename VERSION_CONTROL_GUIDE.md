# Version Control Guide

This guide is binding across every repository in the **IshCPU-VideoGenLab** organisation.
No exceptions without explicit maintainer approval.

---

## Security & git safety

- **Never** expose secrets, API keys, tokens, or credentials in code, commits, or history.
- **Never** push to the default branch (`main`) directly — everything goes through a pull request.
- **Never** force-push unless a maintainer explicitly asks for it.
- **Never** use `git add -A` or `git add .` — stage only the specific files you changed.
- **Never** destroy uncommitted work (no `git reset --hard`, `git checkout -- .`, or `git clean` on someone else's behalf).
- **Never** add Claude (or any AI assistant) as a co-author in a git commit.

---

## Mandatory workflow (no exceptions)

1. **Create a GitHub issue first.**
   ```bash
   gh issue create --title "..." --body "..."
   ```
2. **Create a branch from `main`.**
   ```bash
   git checkout main && git pull origin main
   git checkout -b feat/short-description   # or fix/..., chore/..., etc.
   ```
3. **Write the code.**
4. **Stage only the files you changed.**
   ```bash
   git add path/to/file1 path/to/file2
   ```
5. **Commit with a conventional message** that includes `Closes #N`.
6. **Push the branch.**
   ```bash
   git push origin feat/short-description
   ```
7. **Wait for CI.** If it fails, fix it before doing anything else.
8. **Open a PR.**
   ```bash
   gh pr create --base main --head feat/short-description --title "..." --body "..."
   ```
9. **Share the PR URL** and wait for review.
10. **Merge only** after the maintainer says "approved" or "merge it".

---

## Branch naming

| Prefix | Use for | Example |
|--------|---------|---------|
| `feat/` | new feature | `feat/mamba-progressive-surgery` |
| `fix/` | bug fix | `fix/bitlinear-nan-float16` |
| `chore/` | tooling, deps, config | `chore/bump-pytest` |
| `refactor/` | code restructure, no behaviour change | `refactor/profiler-hooks` |
| `docs/` | documentation only | `docs/codec-design-methodology` |

---

## Commit format (conventional commits)

```
type(scope): short imperative summary

Longer explanation if needed.

Closes #N
```

**Types:** `feat`, `fix`, `chore`, `refactor`, `docs`, `test`, `style`.

---

## PR body template

```
## Summary
- What changed and why (2-4 bullets)

## Test plan
- [ ] Manual verification steps
- [ ] Automated test coverage

Closes #N
```

---

## Multi-phase features

Large features ship in phases. Each phase gets its **own** issue, branch, and PR:

```
feat/feature-phase1
feat/feature-phase2
feat/feature-phase3
```

Never bundle multiple phases into one PR.

---

## After merge

Always pull the latest `main`:

```bash
git checkout main && git pull origin main
```

Confirm your local history is up to date:

```bash
git log --oneline | head -5
```
