# AGENTS.md: The Glitter Files

This file tells AI coding agents (Claude Code, Codex, Cursor, Copilot, Gemini CLI and others) how to work on this repo. People read README.md. Format: https://agents.md

## Project Overview

**The Glitter Files** is a satirical "crazy man's blog" about who buys all the glitter: a corkboard, red string and a bass-boat metalflake background. Live page: https://wolfharrold.github.io/The-Glitter-Files/

## Files

- `index.html`: the main page. It has 11 exhibits.
- `terminal.html`: the terminal edition in the Phosphor design system (one colour on black, five tabs, keyboard controls and a boot console).
- Fonts come from Google Fonts. There are no other dependencies.

## Build And Test

- There is no build step and no test suite.
- Open each page in a browser. Check it at phone width (390 px) and desktop width (1280 px).
- Open the browser console. Make sure that there are no errors.
- On `terminal.html`, test each keyboard control.

## Repo Rules

- It is satire. Each fact must be true and have a source in the case notes. Only the connections between the facts are jokes.
- Each exhibit has a verdict stamp and a "boring truth" note. Keep that pattern for new exhibits.
- Make no claims about real private people. Keep the jokes on public facts.
- Keep the two pages in step. When you add or change an exhibit, change it on both pages.
- The MIT licence covers the code and writing only. Quotes and names belong to their owners.

## Rules For Every Agent

- **Owner:** Davi (Wolf Harrold). He is a beginner coder. After each change, explain what you did in short, plain steps.
- **Writing:** Write replies and page text in short, plain ASD-STE100 style (ASD-100). Use Australian spelling and English only. Use Title Case for titles.
- **Access:** Meet WCAG 2.1 AA (HCD-100). Make each page work on a phone first. Keep text contrast at 4.5:1 or more and touch targets at 44 px or more. Keep a visible keyboard focus. Stop animation when the device asks for reduced motion.
- **Facts:** Do not invent facts. If a fact is missing, ask Davi. On a public page, link each fact to its source.
- **Secrets:** Never write an API key, password or token in a file or a commit.
- **Privacy:** Keep home and work separate. Put no Employment Plus data and no personal details in this repo. In screenshots, hide names, emails, IDs and exact times.
- **Scope:** Change only what the task needs. Ask Davi before you delete a file, add a dependency or rename the repo.
- **Commands:** You can run the commands in "Build And Test". Do not run deploy commands.

## Commits And Pull Requests

- Work on a new branch. Open a pull request. Davi reviews and merges it.
- Write a short commit message that says what changed and why.
- Do the checks in "Build And Test" before you commit.

## About This File

- This file is the master set of agent rules for this repo. If a CLAUDE.md file exists, it only imports this file.
- When a rule changes, update this file in the same pull request.
- If a sub-folder needs different rules, add an AGENTS.md file in that folder. The nearest file wins.
