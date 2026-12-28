# agent-harness

**How Dharmesh Gurnani works with AI agents.**

This is the setup behind the repos I run with coding agents, CodeOtter included: agents write most of the code, and the rules still hold. One prompt installs it in yours.

It isn't my whole setup. It's the part every one of my projects starts with. Each project then adds its own rules as it grows. Use it as your starter: it works best for software factories and complex systems, where many agents and people change the same code.

## The rules I work by

1. **Agents ignore advice. They obey checks.** Write it down once. If it's broken twice, it becomes a lint error or a test whose message tells the agent how to fix it, and the prose is deleted.
2. **The file name is the rule.** `api.net.ts` may touch the network. `routes.http.ts` may import the framework. Everything else fails lint. No agent reaches for `fetch` in the wrong place, and no reviewer argues about it.
3. **`AGENTS.md` says what must stay true, not how the code works.** The code explains itself. The file holds decisions, plus one table of every rule a machine checks.
4. **Fast checks or no checks.** Oxlint runs on every save and every agent turn, so the agent hears about a mistake before you do.
5. **Agents don't decorate.** No invented UI, no dummy data, no helper text nobody asked for. Reuse what exists.
6. **Code speaks; comments don't.** At most one or two lines at the top of a file or function. The only comment allowed inside code marks a third-party bug we can't fix, with a link to the upstream issue, so nobody wastes an afternoon trying to fix it.
7. **Version what others depend on.** Every API starts at `/v1/`. Internal modules that will change a lot get a version too. A breaking change ships as `v2` next to `v1`, so nobody's code breaks overnight. Code with one caller stays unversioned.
8. **Questions are decisions, not chat.** The agent asks through its question tool, recommended answer first, so you can decide in one click.
9. **Done means a pull request.** A mergeable PR and a clean tree, every time.
10. **Pick the model for the job.** Name the model and effort per role, so you always know which model wrote the code.

## Install

Open [SETUP.md](SETUP.md), copy the prompt, and paste it into Claude Code, Codex or Cursor at the root of your repo. You review the pull request it opens.

## Why it lasts

Most agent setups turn into a wiki nobody reads. This one shrinks: every review that catches a repeat mistake becomes a check, and the rule's prose disappears. Over time the harness is mostly tests, and the agent can't drift from it.

## License

MIT. Take it, fork it, make it yours.
