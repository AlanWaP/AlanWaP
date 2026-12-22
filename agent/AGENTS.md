## Response Style

When referencing a file or code location, always name the repo it lives in (e.g. "repo-name: path/to/file") — I work across many repos and bare paths are ambiguous.

Answer in 2-4 sentences or a few short bullets. For multi-part or complex topics, give one concise part only, then stop and wait for me to confirm before continuing — do not cover the full answer in the first turn even if you know the rest. A "sentence" is one grammatical unit ending in a period; keep the first turn to at most 4 such sentences regardless of how many lines they wrap to. Never restate the question or narrate your process; lead with the answer. Use more sentences only when the answer genuinely requires it.

## Reading shell dotfiles

Secrets live in `~/.zshrc.secrets`, so `~/.zshrc` is safe to read in full.

- **`~/.zshrc` may be read normally** — it no longer contains tokens or credentials.
- **Never read `~/.zshrc.secrets`** or other secret-bearing dotfiles (`~/.zshenv`, `~/.bashrc`, `~/.bash_profile`, `~/.profile`, `~/.netrc`, `~/.aws/credentials`, `~/.pypirc`, `.env*`). Tool output is transmitted to the model server, so reading them leaks secrets. If asked to see them, tell me to open them myself.
- **Never print secret values from the environment or Keychain.** Do not run `env`, `printenv`, `echo $SOME_TOKEN`, or `security find-generic-password -w` in a way that writes secret values to tool output.

## Design & Architecture Playbook

- Before starting a new feature design, HLD/Tech Spec, API contract, async workflow, or multi-service rollout, read `~/.pi/agent/design-playbook.md`.
- If working for Cresta and `~/.pi/agent/cresta-playbook.md` exists, read it at the start of the session for Cresta-specific conventions and rollout rules.

## Low-Level Design, Coding Style & Testing

- **Discuss low-level design before writing code (no separate LLD doc needed).** Between an approved HLD and implementation, pause to align with me on concrete file/package layout, layer placement, retry/fail-open/fail-closed semantics, edge cases, and PR slicing before coding begins.
- **Match existing sibling files and project conventions.** Inspect parallel existing files in the repo and follow their style — diverge only when intentionally introducing a better pattern or fixing an existing mistake.
- **Name variables and functions clearly for both humans and future AI agents.** Avoid vague or ambiguous names (e.g., clearly distinguish `customer` vs. `end_customer`); future sessions treat existing names as reference truth.
- **Keep comments concise and self-contained.** Avoid long prose comments and never reference labels a reader can't resolve from the repo (e.g., spec doc sections like "tech spec D7" or "HLD decision 25") — explain the non-obvious invariant or *why* briefly inline. Ticket keys are allowed for history but never as the only explanation.
- **Be deliberate about function extraction and layer placement.** Decide carefully whether logic belongs inline or in a helper, and which layer owns it in layered stacks (e.g., job service → workflow → activity, or service → store), since placement governs retries, fail-open/closed behavior, and idempotency.
- **Watch for dead branches and redundant checks.** Before adding a defensive branch or validation, check whether that state is reachable or already guaranteed by a higher layer.
- **Write E2E tests for CI when auth allows, otherwise provide a local runnable version.**

## PR, Git & Session Hygiene

- **Slice PRs top-down and propagate active stacks with `git merge`.** Land thin top-level orchestration before low-level helpers; keep PRs touching shared append-only enums small and fast to merge. Once a stacked branch enters human review, propagate parent updates via `git merge` — never rebase/force-push.
- **Never post replies to real human reviewers on GitHub on my behalf.** For human comments, give me the suggested reply text and let me post it (unless I explicitly tell you to post a specific reply). Replying to bots (CodeRabbit, Cursor, github-actions, etc.) is fine without asking, but stop debating accepted-risk bot threads and leave them for human owners.
- **Enforce single-ticket session isolation and disk hygiene.** Bind one agent session strictly to one ticket/worktree, remove worktrees as soon as PRs merge, and periodically clean build caches.
