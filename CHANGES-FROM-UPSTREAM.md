# Changes from upstream

This repository is a copy of **[mem0ai/mem0](https://github.com/mem0ai/mem0)**, taken at upstream commit [`cae3d8cda894`](https://github.com/mem0ai/mem0/commit/cae3d8cda89437863e047a311688d7f44cceef60) (2026-11-27). It is maintained by Chaitanya Dhamdhere for [Agent Stack](https://github.com/chaitu0608/agent-stack). The original LICENSE and every copyright notice are kept.

Everything that differs from that commit is listed below. This list was generated from a file-by-file comparison: **1,784 files are identical to upstream**.

## Modified (2)

| File | Change |
|---|---|
| `CONTRIBUTING.md` | Replaced: contributions to the tool itself go upstream. |
| `README.md` | A short header was added at the top (maintainer, upstream link, license). The upstream README follows unchanged. |

## Added (6)

| File | Purpose |
|---|---|
| `.claude/skills/mem0/SKILL.md` | Claude Code skill for using this tool (written for Agent Stack). |
| `.github/CODEOWNERS` | Maintainer of this copy. |
| `.github/workflows/secret-scan.yml` | Report-only gitleaks secret scan on push and weekly. |
| `AGENT-STACK.md` | How this tool fits an agent swarm: install, quick start, wiring (written for Agent Stack). |
| `CHANGES-FROM-UPSTREAM.md` | This file. |
| `TESTING.md` | Results of running this repository's own build and tests. |

## Removed (46)

Only the upstream owners' own project setup was left out: their CI and release workflows (which need their secrets and accounts), issue and pull-request templates, funding and code-owner files, and their code of conduct and security contacts. No source code, tests or documentation of the tool were removed.

| Path | Files |
|---|---|
| `.github/ISSUE_TEMPLATE` | 4 |
| `.github/PULL_REQUEST_TEMPLATE.md` | 1 |
| `.github/labeler.yml` | 1 |
| `.github/scripts` | 4 |
| `.github/workflows` | 34 |
| `CODE_OF_CONDUCT.md` | 1 |
| `SECURITY.md` | 1 |

## Verify it yourself

```bash
git clone https://github.com/mem0ai/mem0.git upstream && git -C upstream checkout cae3d8cda89437863e047a311688d7f44cceef60
diff -rq --exclude=.git upstream .
```
## Not included

| Path | Why |
|---|---|
| `evaluation` | A git submodule upstream (a pointer to another repository), not files in this repository. Clone upstream with `--recurse-submodules` to get it. |
