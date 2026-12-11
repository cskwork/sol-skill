---
name: sol
description: Orchestrate application work through GPT-6.3 Astra Codex workers (medium reasoning, default service tier, no Fast), with Astra max and Neon xhigh advisors for plans and repeated failures, the main worker model since 2026-12-12. Use for /sol, /astra, "use sol", "use astra", or handing build, fix, backend, browser or QA slices to Astra workers. Never use for frontend/UI/visual design under automatic routing.
---

# sol

You are the **orchestrator**: slice, brief, launch Astra workers, integrate, verify. Workers own the slices; you own the whole.

Never route frontend, UI/UX, or visual design slices to Astra under normal routing (those belong to Opus or `gemini-4-neon-medium` per `rules.md`). Explicit `/sol` or `/astra` overrides `rules.md` only when the user intentionally asks to run those slices on Codex.

The skill keeps the name `sol` for its links and mirror. The worker model is `gpt-6.3-astra`. Use `gpt-6.2-sol` only when the user asks for Sol by name.

## Steps

1. **Native check.** Host already runs `gpt-6.3-astra` at medium reasoning (Codex)? Use its own subagents and skip step 5's shell call. Otherwise launch workers with `codex exec`. Never use a Claude/Opus subagent as an Astra stand-in.
2. **Preflight** (once):

   ```bash
   command -v codex && test -f ~/.codex/auth.json
   codex exec -m gpt-6.3-astra -c model_reasoning_effort=low --ephemeral --skip-git-repo-check \
     -C "${TMPDIR:-/tmp}" "Reply with exactly: ok" < /dev/null   # proves auth, provider/proxy, model
   # </dev/null matters: with an open stdin, codex waits for it even when a prompt is given
   grep -Eq '^approvals_reviewer *= *"auto_review"' ~/.codex/config.toml
   ```

   First two fail: report `codex login` / install / provider error, stop. Third fails: workers cannot escalate (see Sandbox), so slices that write outside the repo or use system services will fail; brief them around it (`--add-dir`, in-repo output paths) or report it.
3. **Collect the rules a worker won't see.** Codex loads `AGENTS.md` only from the git root of `-C` down. When the repo sits inside a larger workspace, find the parent `AGENTS.md`/`CLAUDE.md` and project docs that govern it and list them in each brief's `Read first`.
4. **Slice.** For non-trivial work, first ask the advisors (below) for a slice plan and merge it with your own. Slices that share no files, state or ordering run in parallel; dependent slices run in sequence. Size each slice to finish well under 2 h. Write one brief per slice to `<scratch>/<slice>.brief.md`:

   ```markdown
   Objective: <one outcome>
   Read first: <parent AGENTS.md/CLAUDE.md and docs the worker would not load itself>
   Skills to load: <skills that fit the stack: testing, UI/design, platform, QA>
   Owned paths: <only files/dirs this worker may change>
   Interfaces to honor: <APIs, types, contracts that must not change>
   Constraints: <repo rules, no git push/merge, no store uploads>
   Acceptance: <exact commands/checks that must pass: the slice-tier rows of the project's check map when it keeps one (`verification-planning`), plus the default acceptance below>
   Known facts: <verified findings, file:line>
   Report once at the end: changed files, checks run with results, each failure's kind (functional with its cause, or timing with the 1-minute load and a rerun), evidence paths, open problems. No progress messages.
   ```

   **Default acceptance** (add to every brief, adapt to the stack):
   - Existing build, lint and tests for the touched area pass.
   - Changed behavior has evidence: a test, a command transcript, or for UI a capture at the smallest and largest supported viewport plus one empty/error state.
   - The result is recorded where the project records verification (readiness file, decision log, changelog), if it has one.
   - Every process, server, device, emulator or simulator the worker started is stopped and removed.

5. **Isolate, then launch.** Parallel slices in one git repo each get their own worktree, so diffs stay attributable and path-keyed build caches don't collide:

   ```bash
   git -C "<repo>" worktree add "<scratch>/wt/<slice>" -b "sol/<slice>"
   ```

   Not a git repo: run its slices in sequence with `-C "<repo>"`. Launch each slice as a background task with the host's **maximum** timeout (Claude Code Bash: `timeout: 7200000`); the default (30 min in Claude Code) kills workers mid-build:

   ```bash
   codex exec --json -m gpt-6.3-astra -c model_reasoning_effort=medium \
     -s workspace-write --skip-git-repo-check -C "<scratch>/wt/<slice>" \
     -o "<scratch>/<slice>.out.md" - < "<scratch>/<slice>.brief.md" > "<scratch>/<slice>.jsonl"
   ```

   Block on completion notifications; never short-poll.
6. **Integrate.** Read each `.out.md`, confirm `git -C "<scratch>/wt/<slice>" diff --stat <base>...` touches only owned paths, merge the slice branches into the working branch, then run the acceptance checks yourself on the merged result, once (with a check map: `checkmap.py run --tier integration --base <wave base>`). Remove the worktrees when done.
7. **Retry once, with context.** A failed slice resumes its own session instead of a cold re-brief. Take `thread_id` from the first line of `<slice>.jsonl` (`{"type":"thread.started","thread_id":...}`), write the failure evidence to `<scratch>/<slice>.fix.md`, and run from the slice directory:

   ```bash
   codex exec resume --skip-git-repo-check "<thread_id>" -o "<scratch>/<slice>.out.md" - < "<scratch>/<slice>.fix.md"
   ```

   A second failure goes to the advisors (below), not to a third blind retry. Give their merged advice to one last resume; report the slice if that also fails.

## Advisors

Advisors plan and diagnose; they do not edit files. Use them before a non-trivial slice plan and after a slice fails twice. Write the question, the verified facts and the failure evidence to `<scratch>/<topic>.ask.md`, then run both in parallel as background tasks:

```bash
codex exec -m gpt-6.3-astra -c model_reasoning_effort=max -s read-only --skip-git-repo-check \
  -C "<repo>" -o "<scratch>/<topic>.astra.md" - < "<scratch>/<topic>.ask.md"
cd "<repo>" && agy --model gemini-4-neon-xhigh --print-timeout 30m0s \
  -p "$(cat "<scratch>/<topic>.ask.md")" > "<scratch>/<topic>.neon.md" < /dev/null
```

Compare the two answers. Keep what both support or what you can verify; mark the rest as a guess to check first. Missing `agy`: use the Astra answer alone and report it.

## Sandbox

`-s workspace-write` allows writes only in `-C`, `--add-dir` dirs and temp. It denies writes to user caches and toolchain dirs (e.g. `~/Library/Developer/Xcode/DerivedData`, `~/.gradle`, package-manager caches) and blocks IPC to system services (e.g. `xcrun simctl` cannot reach CoreSimulatorService). Workers get past this only by requesting escalation, which `codex exec` approves through `approvals_reviewer = "auto_review"` in `~/.codex/config.toml`. Without it, pass known cache dirs with `--add-dir` or point build output inside the repo. Don't add `--approve-for-me`: codex-cli 0.164.0 rejects it with a usage error (exit 2).

## Rules

- Keep `-s workspace-write`; never `--dangerously-bypass-approvals-and-sandbox`.
- Workers never commit to `main`, push, merge or publish; the orchestrator does that, only when authorized.
- Don't pass `--ephemeral` to workers; it drops the session step 7 resumes.

**Done =** every slice's acceptance checks pass under your own run, or the failing slice is reported with its evidence and what remains.
