# Setup

Paste the prompt below into your coding agent (Claude Code, Codex, Cursor) from the root of your repository. One run sets up the repo, and the agent opens a PR for you to review.

```
Set up this repository's agent harness. Keep every file short. Change nothing you were not asked to change.

1. AGENTS.md at the root (with CLAUDE.md as a one-line pointer to it). Sections: Workflow, Product rules, UI rules, Engineering rules, and "Checked by a machine" as the last one: a table of Rule | Check. A rule a machine can check lives only in that table. A rule broken twice gets a check (types first, then lint or a test whose error names the fix), and its prose is deleted. Fill the sections from what this repo already does; leave a section empty rather than invent rules.

2. File names are rules. A file's suffix says what it may do: `*.net.ts` may call `fetch`, `*.http.ts` may import the web framework, `*.<lib>.ts` may import <heavy SDK> (one suffix per library worth fencing off). Enforce this with Oxlint (dev dependency plus a `lint` script): in `.oxlintrc.json`, turn on `no-restricted-globals` (fetch) and `no-restricted-imports` as errors everywhere, and switch each one off for its suffix with `overrides`. Rename files that break the rules. Never add a lint exception. Add the row to the table.

3. Add these rules to AGENTS.md under Workflow:
   - Ask every question through the agent's question tool, never as a list in chat. Recommended option first, labelled "(Recommended)". Each question must make sense on its own.
   - Reuse existing components and design tokens; ask before creating a new one. The same kind of element uses the same component everywhere.
   - Add no helper text, badges, counters or buttons nobody asked for. Never repeat what is already on screen. No dummy data unless asked.
   - No comments in code. At most one or two lines at the top of a file or function. The only comment allowed inside code marks a workaround for a third-party bug we can't fix, with a link to the exact upstream issue, so nobody wastes time trying to fix it here.
   - Version what others depend on. Every new HTTP API starts at `/v1/`. Internal modules or interfaces that are likely to change significantly get a version too (`v1/` folder or `*V1` export). A breaking change ships as `v2` next to `v1`, never as an edit to `v1`. Don't version code that only one caller uses.
   - Read the code, not only the docs. Prefer built-in tools over custom code.
   - "Only plan" or "just tell me" means no code changes. For long work, give an ETA and update it.
   - Finish code changes with a mergeable PR and a clean working tree.

4. Model per role. Add a short "Models" section to AGENTS.md: one line per role (feature, bug fix, review, prose) naming the model and reasoning effort to use. Default to the strongest model at high effort for code and review.

Run lint and the tests. Show me one file breaking the suffix rule and the error it gets. Then open the PR.
```

Replace the `*.<lib>.ts` line with your own libraries, or delete it.
