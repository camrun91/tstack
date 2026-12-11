# tstack (camrun91 skills)

Personal agent-skills repo forked from [t3dotgg/tstack](https://github.com/t3dotgg/tstack) and expanded for multi-provider [T3 Code](https://github.com/pingdotgg/t3code) workflows alongside `t3-pstack` (`poteto-mode`).

## What's different in this repo

- **4-provider T3 model setup:** Reads `~/.config/t3-pstack/models.md` and calls `orchestrator_capabilities` across Antigravity (`gemini-4-neon`), Claude (`claude-opus-5-5` / `claude-sonnet-5-5`), Codex (`gpt-6.1-sol` / latest Sol), and Cursor / Grok Build (`grok-4.7` / `composer-2.5`).
- **Independent review + Gemini 4 Neon panel rules:** `council`, `sol-loop`, and `review-pr` enforce cross-family review (no same-family self-review) and include `antigravity/gemini-4-neon` per your global review rules, with graceful fallback when `cursor/grok-4.7` hits `resource_exhausted`.
- **`full-stop` as the safe default:** Team repos (e.g. `youversion/*`) and external OSS repos stop at a ready, unmerged PR with immediate draft/`WIP:` protection on pushback. `full-send` refuses to bypass human approval gates.
- **Real CI & bot support:** `babysit-pr` and `scripts/pr-wait` support **Greptile** and **Devin Review** (with bot-only author matching so humans named Devin are never filtered, failed gating bot checks exit non-zero, and check-free personal/Foundry PRs resolve cleanly under `--until green`).
- **Repo conventions & non-`main` bases:** `file-pr`, `modernize`, `catch-up`, `takeover`, `sol-loop`, and `babysit-pr` honor `beta` / `feature/*` base branches, Conventional Commit PR/commit linters, Jira `YPE-*` references, protected/automation-owned files (such as `Localizable.xcstrings`), and `/deslop`.
- **4 custom workflow skills built for your daily work:** `jira-to-pr`, `review-pr`, `sdk-parity`, and `foundry-deploy`.
- **Multi-harness install:** `install.sh` symlinks into `~/.agents/skills`, `~/.claude/skills`, `~/.codex/skills`, and `~/.gemini/config/skills` without clobbering `t3-pstack`.

## Skills

### Custom workflow skills (new in this repo)

| Skill | Say | What it does |
|---|---|---|
| `jira-to-pr` | "jira to pr" / paste a `YPE-*` link | Reads the Jira ticket via MCP, validates if it still reproduces and which repo owns the root cause, then executes through `full-stop` with `(YPE-XXXX)` conventions. |
| `review-pr` | "review PR #..." | Multi-family read-only audit of someone else's PR using your 4-provider `models.md` panel; verifies every finding against live code, checks mergeability/CI, and drafts/posts a `@camrun91` review only after confirmation. |
| `sdk-parity` | "sdk parity" | Coordinates feature, localization, and developer-hub docs parity across Swift, Kotlin, React, React Native (Expo), and `platform-localization` with per-SDK worktrees/PRs, feature-branch targeting, and bot-owned catalog guardrails. |
| `foundry-deploy` | "deploy to foundry" | Safely rsyncs Foundry VTT modules (`irl-dice-packs`, `animater`, `archivist-sync`, etc.) after verifying branch/HEAD vs `origin/main`, `module.json` version, dev exclusions, and a `--dry-run` diff. |

### Customized `tstack` skills

| Skill | Say | What it does |
|---|---|---|
| `full-stop` | "full stop" | **Default autonomous PR flow.** Proves, cross-family reviews, files, and babysits a PR, then stops ready for human review/merge. Immediately marks `WIP:`/draft on pushback. |
| `full-send` | "full send" | Same as `full-stop`, plus auto-merge when explicitly authorized (personal repos or explicit opt-in; never bypasses required human approval). |
| `council` | "council" | Multi-provider review loop using your `models.md` panel (Claude Opus, GPT Sol, Grok 4.7, Gemini 4 Neon) with PR scoreboard. |
| `sol-loop` | "sol loop" | Tight iterative cross-family review loop using your configured Codex Sol model (paired with Gemini 4 Neon in `poteto-mode`, or cross-family substitute if parent is Codex). |
| `file-pr` | "file a PR" | Files a short, problem-first PR honoring repo Conventional Commit titles, Jira `YPE-*` links, non-`main` bases, `/deslop`, Verification, and model attribution. |
| `takeover` | "take over" | Finishes someone else's PR, branch, or T3 agent thread while preserving contributor credit. |
| `babysit-pr` | "babysit" | Watches a PR through CI, Greptile, and Devin Review (`watch_pull_request` in T3 Code, `pr-wait` elsewhere) and fixes real findings. |
| `modernize` | "modernize" | Rebases an aging PR onto its real target base and honestly judges `MODERNIZE` / `REWORK` / `CLOSE`. |
| `catch-up` | "catch up" | Stale-thread triage against live GitHub/Jira: drops and settles obsolete threads, or modernizes active ones with a 15-second ELI5. |
| `leaving-pr-comments` | (automatic) | Formats agent-authored GitHub comments with a `> [!NOTE]` attribution callout on behalf of `@camrun91`. |

## How this fits with `t3-pstack` (`poteto-mode`)

These skills are designed to **complement** `t3-pstack` without colliding with it:

| Situation | Use `tstack` | Use `t3-pstack` (`poteto-mode`) |
|---|---|---|
| Take a ticket to a green, reviewed, unmerged PR | `full-stop` | `poteto-mode` (`autopilot-full` playbook, only for multi-PR parallel swarms) |
| Fast scored multi-model PR/diff review loop | `council` or `sol-loop` | `interrogate` (repro-only adversarial) or `thermos` (bug + quality audit) |
| Recap an active chat since your last message (read-only) | — | `/ketchup` |
| Triage an old/stale thread (drop + settle, or rebase + ELI5) | `catch-up` | `poteto-mode` (`session-pickup` playbook, to resume an active trail) |
| Take over a teammate's or contributor's PR | `takeover` | — |
| Decide whether an old PR should still exist + rebase it | `modernize` | `fix-merge-conflicts` (mechanical conflict fix only) |
| Post GitHub comments on your behalf | `leaving-pr-comments` | — |

Some skills call others. Install all of them together:

- `jira-to-pr` uses `full-stop`, `file-pr`, `babysit-pr`, and `sol-loop` (or `council`).
- `review-pr` uses `leaving-pr-comments`.
- `sdk-parity` uses `file-pr` and `full-stop`.
- `full-send` uses `sol-loop` (or `council`), `file-pr`, and `babysit-pr`.
- `full-stop` uses `full-send`.
- `takeover` uses `modernize`, `file-pr`, `babysit-pr`, and `leaving-pr-comments`.
- `file-pr`, `babysit-pr`, `modernize`, and `catch-up` use `leaving-pr-comments`.

## Install

Run `./install.sh` to symlink all skills into your active harness skill directories (`~/.agents/skills`, `~/.claude/skills`, `~/.codex/skills`, and `~/.gemini/config/skills`):

```bash
git clone https://github.com/camrun91/tstack
cd tstack
./install.sh --dry-run   # preview symlinks first
./install.sh             # install symlinks
```

To remove the symlinks later:

```bash
./install.sh --uninstall
```

## Requirements

- An authenticated [GitHub CLI](https://cli.github.com) (`gh`).
- `python3` for `babysit-pr`'s `pr-wait` script.
- T3 Code (`delegate_task` + `orchestrator_capabilities`) and `~/.config/t3-pstack/models.md` for `council` and `sol-loop`.

## License

[MIT](LICENSE)
