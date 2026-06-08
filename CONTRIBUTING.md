# Contributing to IshCPU-VideoGenLab

Welcome, and thank you for your interest in CPU-native video generation. This lab is built on the
belief that generative video shouldn't require a GPU — and contributions that push that thesis
forward are very welcome. This guide explains how to get set up and how we work.

> For the full set of git rules, also read the
> [Version Control Guide](https://github.com/IshCPU-VideoGenLab/.github/blob/main/VERSION_CONTROL_GUIDE.md).

---

## Local setup

Each repo is a standalone Python package. To work on one:

```bash
git clone https://github.com/IshCPU-VideoGenLab/<repo>.git
cd <repo>

python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate

pip install -r requirements.txt
pip install -e .
```

---

## The issue-first rule

**No PR without an issue.** Every change starts with a GitHub issue describing the problem or the
feature. This keeps work discoverable and reviewable.

```bash
gh issue create --title "..." --body "..."
```

Your branch and PR then reference that issue number with `Closes #N`.

---

## Branch naming

Name your branch by the kind of work and a short description:

- `feat/...` — a new feature → `feat/mamba-progressive-surgery`
- `fix/...` — a bug fix → `fix/bitlinear-nan-float16`
- `docs/...` — documentation only → `docs/codec-design-methodology`
- `chore/...` — tooling, deps, config
- `refactor/...` — restructuring with no behaviour change

For multi-phase features, suffix the phase: `feat/feature-phase1`, `feat/feature-phase2`, …

---

## Commit messages

We use [conventional commits](https://www.conventionalcommits.org/): `type(scope): summary`.
Examples from this project's domain:

```
feat(profiler): add per-module FLOPs estimation
fix(mamba): clamp delta values to prevent NaN in float16 scan
docs(codec): add GOP structure diagram to design doc
```

Include `Closes #N` in the commit body to auto-close the issue on merge.

---

## Pull request checklist

Before requesting review, make sure:

- [ ] There is a linked issue (`Closes #N`).
- [ ] The branch is named correctly and based on the latest `main`.
- [ ] Only the files you changed are staged — no `git add .` / `git add -A`.
- [ ] CI passes (lint, tests, build).
- [ ] New behaviour has test coverage.
- [ ] The PR body uses the template (Summary + Test plan).
- [ ] No secrets, keys, or credentials are committed.

What reviewers look for: correctness, test coverage, clarity, and that the change stays scoped to
its issue.

---

## What NOT to do

- ❌ No force-pushing (unless a maintainer explicitly asks).
- ❌ No direct commits to `main` — everything goes through a PR.
- ❌ No `git add -A` or `git add .` — stage specific files only.
- ❌ No AI co-authors in commit messages.

---

## Asking questions

Open an issue and apply the **`question`** label. We'd rather you ask early than guess.
