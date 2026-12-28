# agent-harness

One prompt that makes AI coding agents follow your rules.

Agents ignore advice and obey checks. This harness turns your team's habits into an `AGENTS.md` the agent reads first, and every rule a machine can check into a lint error that tells the agent how to fix it.

## What you get

- **`AGENTS.md`** says what must stay true, not how the code works. Rules a machine checks live in one table; prose is for what only review can catch.
- **File names are rules.** `api.net.ts` may call the network. `routes.http.ts` may import the framework. Anything else fails lint. Agents can't reach for `fetch` in the wrong place, and reviewers stop arguing about it.
- **Oxlint** runs those checks fast enough for every save and every agent turn.
- **Working rules** that stop the usual agent habits: invented UI, dummy data, questions dumped in chat, half-finished branches.
- **A model per role**, so features and reviews get the strongest model and you know which one ran.

## Use it

Open [SETUP.md](SETUP.md), copy the prompt, and paste it into Claude Code, Codex or Cursor at the root of your repo. It ends in a pull request you review.

## The idea

A rule written once gets read. A rule broken twice gets a check, and its prose is deleted. The harness grows by turning reviews into tests, so it never turns into a wiki nobody reads.

## License

MIT
