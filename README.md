# SWPA Kit

**A production process for apps built with AI agents, from the first idea to a signed-off release.**

[Polski](README_PL.md)

AI agents write code fast. They also skip tests, forget decisions and call things "done" too early. SWPA (*Standardowe Wytyczne Produkcji Aplikacji*, Standard Guidelines for Application Production) gives them a process to follow, and checks that they follow it.

> This repository is a product page. The kit itself is commercial and lives in a private repository, so there is no code to install here.

## Who it is for

- Solo developers and small teams who build with Claude Code, Codex or another agent that reads `AGENTS.md`.
- People who run a project through AI agents and want evidence of quality, not just an agent's word for it.
- Makers of apps, games, backends and VR/AR projects who intend to release them.

## What is inside

1. **A process in stages**: from the idea and scope, through planning and building in milestones, to acceptance and publication. You decide at the key points.
2. **A rule catalogue**: more than 200 rules covering tests, security, privacy, releases, licences and more. Each one says how it is checked.
3. **Safeguards**: automatic checks on your computer and in CI that stop common agent mistakes before they reach the main version.
4. **Auditors**: separate agent roles that review the work and report problems instead of quietly fixing them.
5. **Document templates**: scope, plan, tests, data, recovery and release documents, ready to fill in.
6. **Manual testing**: spreadsheets for human testers, with results that go back to the agent.
7. **Optional modules**: interface, games and game engines, app stores, backend, VR/AR, portfolio and an economy mode that watches your AI usage limit.

The kit comes in Polish and English.

## How it works

```text
idea  →  scope  →  plan  →  build in milestones  →  audit  →  your acceptance  →  release
```

You install the kit into a project folder with a small wizard or a single command. From then on the agent works inside the process, and you approve what matters.

![SWPA installation wizard: choosing a project, the agent, the level and the modules](images/wizard-en.png)

*The installation wizard. Example projects; version details and some hints are simplified.*

## Layout of the kit

A simplified view, not the actual file list:

```text
SWPA Kit
├── Process            the stages and the project levels
├── Rules              the core catalogue and optional modules
├── Agent guidance     how an agent works in the project
├── Auditors           compliance, code, interface, user experience
├── Safeguards         local checks and CI
├── Templates          project documents
├── Manual tests       sheets for human testers
└── Installer          wizard, command line, updates
```

## Built with SWPA

[Somnus](https://github.com/Maqjack/somnus), a free and open source app by the same author.

## What it does not do

SWPA lowers the risk of mistakes. It does not guarantee bug-free software, does not replace a lawyer and does not stop someone who deliberately bypasses the checks.

## Getting the kit

**The kit is not on sale yet.** It will be available as a subscription on [Patreon (SimpleCraftStudio)](https://www.patreon.com/c/SimpleCraftStudio). Follow the page to hear when it opens.

Questions before you buy? Open an [issue](../../issues). Issues are public, so please leave out private details.

## Licence

© 2026 Maciej Jackowicz (Maqjack), SimpleCraftStudio. All rights reserved. This page is not open source; see [LICENSE.txt](LICENSE.txt). The kit is sold under its own licence.

SWPA is an independent product, not affiliated with or endorsed by the makers of the tools named here.
