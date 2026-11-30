# HarborStats Repo Guide

This repository has multiple areas with different responsibilities. Start at the repo root for orientation, then follow the more specific guide for the area you are editing.

## Repo Layout

- `web/`: main Next.js application, database schema, scripts, and tests
- `devops/`: backup and restore scripts and operational docs
- `.github/`: CI workflows

## Instruction Scope

- If you are working in `web/`, follow `web/AGENTS.md` for app-specific rules, commands, testing, and framework guidance.
- More specific `AGENTS.md` files override this root guide within their subtree.
- Keep repo-wide changes aligned with the root `README.md`, and keep app-only conventions scoped to `web/`.

## Default Working Conventions

- Treat `web/` as the primary product surface.
- Run app commands from `web/`, not from the repo root.
- Keep deployment and infrastructure changes scoped to `devops/` unless the task explicitly spans both app and ops.
- Prefer small, targeted changes that match existing project structure.
- Every state-changing action must be recorded in the audit system. When you implement a new
  action, record it via `recordAudit()` — see "Audit Requirements" in `web/AGENTS.md`.

## Infrastructure Details

This repo is public. Never write details of the personal infrastructure the site runs on into files, commit messages, PR or issue text, or code comments: machine and host names, the hardware, other repositories (compose stacks, dotfiles), deploy and update tools, LAN addresses, ports, host paths, or the proxy, tunnel and monitoring setup. Write "the home server" or "the host" instead. The `deploy (prod)` job reads the host's address from the `DEPLOY_URL` variable and its token from the `DEPLOY_TOKEN` secret, both in the `prod` environment, so neither belongs in the workflow.

## Commit Messages

Use the Conventional Commits format: `type(scope): subject`.

- Types: `feat`, `fix`, `refactor`, `style`, `test`, `docs`, `chore`.
- Scope is optional but preferred; use the area touched. Established scopes include `ui`,
  `stats`, `games`, `players`, `admin`, `db`, `security`, `pwa`, `components`, `devops`,
  `agents`.
- Subject: imperative mood, lowercase, no trailing period (e.g.
  `fix(db): enforce the 0-30 score range with a check constraint`).
- One logical change per commit; explain non-obvious context in the body, not the subject.

## Common Entry Points

- Start with `README.md` at the repo root for overall project context.
- Use `web/README.md` for lower-level app setup and command details.
- Use `devops/README.md` for deployment, backup, and restore workflows.
