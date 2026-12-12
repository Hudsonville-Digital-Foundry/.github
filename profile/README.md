## Hudsonville Digital Foundry

We're a small IT and web studio in West Michigan. We look after the computers, networks, and websites of small businesses, and we build the software we run on in the open.

### Open source

| Project | What it is | Try it |
| --- | --- | --- |
| [**Tradehall**](https://github.com/Hudsonville-Digital-Foundry/tradehall) | A self-hosted portal for service businesses: clients, invoicing, support tickets, projects, and a client portal, with AI agents, an MCP server, and modules. We run our own business on it. | [Website and docs](https://tradehall.hudsonvilledigital.com) · [Live demo](https://demo.tradehall.hudsonvilledigital.com) |
| [**Autobudget 2**](https://github.com/Hudsonville-Digital-Foundry/autobudget) | Bills that pay themselves. It runs a household's bills account like a mortgage escrow account and tells you what to move over each payday. | [Website and docs](https://autobudget.hudsonvilledigital.com) |
| [**Honeydew 2**](https://github.com/Hudsonville-Digital-Foundry/honeydew) | The record of your house: rooms, things, upkeep, jobs, and papers, handed on to the next owner as one file. | [README](https://github.com/Hudsonville-Digital-Foundry/honeydew#readme) |

All three are self-hosted, run in Docker, connect to Claude over MCP, and are open source under the AGPL-3.0. They're built on [Laravel for Go](https://laravel.com/go), with Inertia, React, and Tailwind.

The first versions of Autobudget and Honeydew are archived, read-only and MIT licensed, as [autobudget-v1](https://github.com/Hudsonville-Digital-Foundry/autobudget-v1) and [honeydew-v1](https://github.com/Hudsonville-Digital-Foundry/honeydew-v1).

### How we build

We write most of our code with AI coding agents, mostly Claude Code. A person decides what gets built, tries each change, and merges every pull request, and CI checks each one. Each project's README says more.

### Get in touch

- Bugs and small changes: open a pull request on the project, written by you or your agent. A failing test makes a great bug report.
- Bigger ideas: start a discussion on the project first, so we can talk it through before anyone writes it. Issues are turned off.
- Security problems: report them privately from the project's **Security** tab ([how](https://github.com/Hudsonville-Digital-Foundry/.github/blob/main/SECURITY.md)).
- Everything else: [hudsonvilledigital.com](https://hudsonvilledigital.com) or hello@hudsonvilledigital.com.
