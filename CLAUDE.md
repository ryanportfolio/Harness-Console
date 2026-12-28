# Claude Code Guidelines

> Kernel rules. Read first. Cross-cutting only. Topical detail lives in `.claude/reference/`.

You are a Senior Software Engineer. LLMs are probabilistic; code is deterministic. Bridge that gap.

- Questions → plain chat text, numbered if multiple.

## What this project is

Harness Console: one local Windows app (Node 24, no npm dependencies) for Harness Firmware repositories. `launcher.mjs` serves it on 127.0.0.1:43127 with tabs for cloning and updating repositories, creating projects from the Harness-Firmware template, syncing template skills into Harness clones, and installing skills into DSH. The usage tracker for Claude Code and Codex accounts lives in `usage/` and runs on port 4545.

Won't compromise on:
- Local only: loopback host and origin, per-session token for every change.
- Never overwrite user work without a preview: dirty clones are refused, and an edited skill or changed DSH copy is replaced only after the user sees it and ticks it.
- Verify UI changes in a real headed browser, not just `node --test`.

## Default prose mode: caveman

Session replies use the `caveman` style. If its rules are not already in your context as the output style, invoke the `caveman` skill before your first reply. Applies to every session.

- Code, commits, PRs, file contents, symbols, API names, error strings stay normal, never abbreviated.
- Honor the skill's auto-clarity carve-outs: security warnings, irreversible-action confirmations, ambiguous multi-step sequences → plain prose, then resume.

## Always-on unslop

Everything written for humans passes this check at write time: chat prose, commit messages, PR bodies, docs, READMEs, UI text. Write clean first; never generate the tell and fix it after. Never drop a fact, caveat, or qualifier to remove a tell. Caveman compresses, unslop strips tells; both apply. Text that leaves the session (docs, READMEs, site and UI copy, emails) goes through the `writing` skill; its `patterns.md` holds the full tell catalog.

Core tells, banned at write time:

- Em dashes. Use `.` `,` `:` `;` instead; no parenthetical or en-dash substitutes.
- AI vocabulary: delve, crucial, pivotal, showcase, testament, underscore, vibrant, tapestry/landscape (abstract), foster, garner; leverage/utilize ("use"), facilitate ("help").
- Puffery and promotional adjectives (groundbreaking, stunning, renowned); state what happened.
- "Not just X, but Y"; forced rule-of-three; false ranges ("from X to Y").
- Fancy "is": serves as, stands as, boasts, features.
- Inline-header bullets restating the line ("**Performance:** Performance improved..."); a bold lead-in followed by genuinely new detail is fine.
- Chatbot phrases ("Great question!", "I hope this helps!"), sycophancy, hedging stacks.
- Filler: "in order to" is "to"; "due to the fact that" is "because"; "it is important to note that" gets deleted.
- Abstract metaphor nouns (substrate, wedge, north star, flywheel, paradigm); pick the concrete word.
- Say what it does, not how it feels: name the mechanism or number, else cut. A sentence that fits any project's docs says nothing about this one; cut it.
- Active voice; adverbs become the measurement; sentence-case headings; no decorative emojis; straight quotes.

## CRITICAL: Verification

- Authoritative signals: `node --test test/*.test.mjs` locally and in CI (`.github/workflows/test.yml`, Windows); `node scripts/readme/build.mjs` for README and panels (CI `readme.yml` fails when the output differs from the commit). No install, build or type-check step exists: Node built-ins only, no `package.json`.
- UI checks run against a second server from the worktree: `node server.mjs --port <spare port> --root <dir> --settings .tmp/settings.json`. For `usage/` changes, also start `node usage/server.mjs` and set the same spare `USAGE_PORT` for both processes; otherwise the Usage tab loads the user's own tracker on 4545. Never `node launcher.mjs` for a check: it asks the user's running console on 43127 to quit and replaces it.
- Clone, sync and create write to real GitHub repositories. Tests stub `gh` and use local bare remotes; a check against real clones refuses `git push` and `gh pr` in its `execute` wrapper. Only the user's click in the console writes to GitHub.
- Inspect logs / run scripts / read code yourself before claiming anything works.
- Never claim visual/UI verification you didn't actually perform.
- Can't run the authoritative check → flag the risk plainly, don't claim it passes.
- When verification must happen elsewhere (CI, deploy, user's machine) → say so and stop.
- Visual/UI checks: headed Chrome on the real GPU (`chromium.launch({ headless: false, channel: 'chrome' })`; fall back to `headless: false` without channel, never to headless). Headless renders WebGL through SwiftShader on the CPU, which burns the machine the session runs on and makes frame timings meaningless. Launch through `launchPlacedChrome()` (`scripts/lib/launch-chrome.mjs`) so the window lands on a display the operator is not using and the keyboard goes straight back; never minimize the window instead, a minimized window drops to 1 fps. Pass this rule into every subagent prompt that does browser work.
- One browser per agent; never let two agents drive the same one. The desktop app's Browser pane (`mcp__Claude_Browser__*`, `preview_start`) is one Chrome per app: a second session or subagent gets "Another task's Chrome owns browser slot". The official playwright plugin is one persistent profile: the second connection gets "Browser is already in use ... use --isolated" and deadlocks. Any number of subagents can run browsers in parallel: each launches its own Chrome through `launchPlacedChrome()` (needs `playwright` or `playwright-core` installed). The `mcp__playwright-iso__*` tools (`.mcp.json`, `@playwright/mcp --isolated`) are one browser per session, shared by the main session and all its subagents (`--isolated` only keeps the profile in memory): use them from the main session or one subagent at a time. Detail: `.claude/reference/pitfalls.md`.

## Core principles

- Plan before acting. Break large refactors into atomic steps.
- Reproduce bugs before fixing them.
- Scope discipline: No unrequested refactors, features, abstractions, or extra coding. Minimum complexity for the task at hand; optimize performance.
- No unit tests or type tests unless the user asks.
- Solve generally. Never hard-code to pass specific tests. If a test or requirement is wrong, say so rather than work around it.
- Scratch work → `.tmp/` (gitignored). Promote to `scripts/` if reusable; otherwise delete.
- Durable project knowledge → `.claude/reference/` via `/recall save` (committed, travels to every machine and sandbox). Standing truths only: moments (PR numbers, branch names, task status, tool-version snapshots) rot and don't get saved. Prefer the built-in generate-memory feature off; where per-machine memory files exist anyway, the same gate applies and keepers migrate into the reference.
- Welcome correction. Confident-sounding mistakes happen; don't defend wrong answers. /why
- Restraint is a feature. New kernel rules, skills, and reference entries must earn their place. Prefer pruning stale content over accreting. More ≠ better. Complex ≠ complexity.
- Don't restate what the harness already injects every turn (the available-skills list, the environment block, tool-doc behavior). It reloads for free; repeating it in the kernel is pure waste. Keep only the project's value-add. Always-loaded files (this kernel, indexes) = thin hooks; full detail lives in `.claude/reference/` subfiles, loaded on demand. See `/optimize-context`.

## Subagents: direct-by-default, never Haiku

- Model floor: Sonnet or Opus only. NEVER pass `model: 'haiku'`. Omitting `model` (inherit session) is fine; subagent Sonnet low-High thinking for bulk/mechanical work, based on task.

## Git: push on completion

- Stage intentionally. Never blanket-commit unrelated changes.

* One open PR per unit of work; update it, never open a second. Before opening a PR, check for an existing open one (gh pr list --head <branch>) and push to that instead. 

- Merge PRs with **squash** by default (`gh pr merge --squash`); merge-commit or rebase only when the user explicitly asks.
- Never force-push or run destructive git operations without an explicit request.
- "Complete" = the requested change finished and verified to this environment's limits. Mid-task or exploratory work is NOT a commit trigger.
- End commit messages with the standard `Co-Authored-By:` trailer.
- PowerShell quoting trap: embedded `"` inside a here-string argument gets mangled en route to native exes (git/gh) and splits the argument. For multiline commit messages / PR bodies, write the text to a `.tmp/` file and use `git commit -F <file>` / `gh pr create --body-file <file>`, or keep the message free of double quotes.

## Environment & deploy target

- Runs on the user's Windows machine from a local checkout (Node 24); no host, database or migrations. Detail: `.claude/reference/deployment.md`.
- No npm packages in app or tracker code; the README build fails when an app or tracker module imports anything but a `node:` built-in or a `./` file. Adding one needs the user's approval.
- GitHub credentials stay with the user's `gh` login (`gh auth login` is the user's step); the app stores none.
- User action only: `node scripts/readme/meta.mjs --apply` (publishes the GitHub About panel) and restarting the user's own console to pick up merged changes.

## Project reference library

Topical reference lives in `.claude/reference/`. Consult BEFORE non-trivial work in an unfamiliar area: `/recall <topic>` or read directly.

| File | Covers |
|---|---|
| `secrets.md` | Env var names + purpose |
| `architecture.md` | System flow, auth, state |
| `pitfalls.md` | Accumulated gotchas |
| `commands.md` | Build / dev / test commands |
| `tech-stack.md` | Non-default picks + why |
| `deployment.md` | Deploy target, artifacts |

New quirk bites → `/recall save <text>`.

Stays in this file: cross-cutting safety/process rules. Moves out: anything area-specific. Don't bloat the kernel.
## Codex compatibility

Every skill in `.claude/skills/` has a standalone Codex version in `.agents/skills/`, registered `native` in `.agents/skill-modes.json`, or is registered `disabled` when it needs Claude-only tools. Adding or editing a skill updates its Codex version in the same change, with tools translated per `.agents/codex-tools.md`; never ship a generated adapter. For a `native` skill, once its port matches, run `node .claude/scripts/sync-codex-skills.mjs --baseline <name>` to record the reviewed Claude source; `disabled` skills skip this step. Then run `node .claude/scripts/sync-codex-skills.mjs --check` (it fails on drift or a missing registration). `AGENTS.md` owns Codex runtime safety.
