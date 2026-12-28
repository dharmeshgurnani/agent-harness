# agent-harness

**How Dharmesh Gurnani works with AI coding agents.**

A starter `AGENTS.md` and lint setup for Claude Code, Codex and Cursor. Every one of my projects begins with it. Agents write most of the code, and the rules still hold. Built for software factories and complex systems.

> Agents ignore advice. They obey checks.

## What it sets up

- **`AGENTS.md`**: the rules every agent reads first, plus a table of every rule a machine checks.
- **File names are rules**: `*.net.ts` may call the network, `*.http.ts` may import the framework. Oxlint fails everything else.
- **No comment noise**: one or two lines at the top of a file or function, plus links to upstream bugs.
- **Versioned APIs**: `/v1/` from day one, and `v2` next to it, never on top of it.
- **Clean agent habits**: no invented UI or dummy data, questions as one-click decisions, every task ends in a PR.
- **A model per role**, so you know which model wrote what.
- **[plain-replies](skills/plain-replies/SKILL.md)**, a skill for agent replies you can act on at once and cannot misread.

## Install

Paste the prompt in [SETUP.md](SETUP.md) into your coding agent at the root of your repo. Review the PR it opens.

MIT.
