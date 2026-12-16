---
title: toolkit
description: rs-toolkit is the open-source toolkit that brings regenerative software to your coding agent. plyn adds ∗∗∗plain support to your editor.
sidebar_position: 30
---

# Toolkit

[rs-toolkit](https://github.com/plainlang/rs-toolkit) (regenerative software toolkit) brings [regenerative software](/regenerative-software) to your coding agent. It is a set of skills that give the agent two core abilities:

- **`/capture`**: turn existing code into ∗∗∗plain specs.
- **`/regenerate`**: turn the specs into working, tested code.

It also helps you write new specs and keep them accurate as the software evolves. It works with Claude Code, Codex, GitHub Copilot, ForgeCode, OpenCode, and any agent that reads a standard skills directory.

To read and edit the specs yourself, add [plyn](#plyn-for-your-editor), the ∗∗∗plain extension for Visual Studio Code, Cursor, and Zed.

## Install

Run this in your project folder:

```bash
npx @plainlang/rs-toolkit install
```

The installer asks which agent you use and whether to install for this project or for all of them. Regenerating code also requires Python 3.8 or newer.

If you have plain-forge installed, run `npx @plainlang/rs-toolkit@latest update` instead. rs-toolkit is its new name, and the update migrates your install.

## How it works

1. **Capture.** You describe what you want, or point to the code you already have. rs-toolkit interviews you or reads the code, and writes the specification in ∗∗∗plain.
2. **Regenerate.** rs-toolkit reads the specs, resolves module dependencies, and generates implementation code together with conformance tests that check the code against the specs.
3. **Evolve.** When requirements change, you change the specification. rs-toolkit keeps it consistent and regenerates the software. Bugs are traced back to the spec and fixed there, not in the generated code.

## Where to start

Run these skills by name inside your coding agent:

| Skill | When to use it |
| --- | --- |
| `/capture` | You have existing code and want specs for it |
| `/forge-plain` | You are starting a new project |
| `/add-feature` | You want to add a feature to a project that already has specs |
| `/regenerate` | The specs are ready and you want the code |
| `/debug-specs` | The generated code has a bug |

The [rs-toolkit README](https://github.com/plainlang/rs-toolkit#readme) lists every skill and install option.

## plyn for your editor

[plyn](https://github.com/plainlang/plyn) works alongside rs-toolkit. Your agent writes the specs, and plyn helps you read, review, and edit them:

- **Syntax highlighting** makes specs easier to read.
- **Error checks** flag undefined, unused, duplicate, and cyclic concepts, and misspelled section names.
- **Navigation** takes you to where a concept is defined and everywhere it is used.
- **Rename** changes a concept across the whole workspace.

**[Install plyn from the Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=Codeplain.plyn)**, or search for `plyn` in the Extensions view of Visual Studio Code or Cursor. For Zed, follow the [steps in the plyn README](https://github.com/plainlang/plyn#installation).

## License

rs-toolkit and plyn are MIT licensed and developed in the open at [github.com/plainlang](https://github.com/plainlang).
