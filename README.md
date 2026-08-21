# DevPilot AI

I built DevPilot AI as a Bun + TypeScript based AI developer assistant that works in both CLI and Telegram modes. It helps with codebase Q&A, step-by-step planning, and controlled code changes through an approval flow before applying edits.

## What I built

- I created an AI coding assistant that can be used from the terminal or through Telegram
- It supports three working modes:
  - Ask Mode for codebase questions
  - Plan Mode for generating and executing task plans
  - Agent Mode for staging code changes safely
- I added a review and approval system so that no file or shell change is applied directly without confirmation

## Tech stack used

- Bun
- TypeScript
- OpenRouter
- AI SDK agent loop (`ai`)
- Telegraf
- Commander
- Clack Prompts
- Chalk
- Figlet
- Diff
- Marked / Marked Terminal
- Firecrawl

## Core features I implemented

- Dual interface support: CLI + Telegram bot
- Owner-only Telegram access for controlled usage
- Read-only codebase analysis tools for Q&A and planning
- Staged file creation, modification, deletion, and shell execution
- Diff-based approval workflow before applying changes
- Optional web research support using Firecrawl

## Telegram bot commands

- `/start` — show welcome/help message
- `/ask <question>` — ask questions about the project
- `/plan <goal>` — generate a plan and choose steps to run
- `/agent <task>` — let the agent work on the codebase with approval

## Environment variables

- `OPENROUTER_API_KEY`
- `OPENROUTER_DEFAULT_MODEL`
- `TELEGRAM_BOT_TOKEN`
- `TELEGRAM_OWNER_ID`
- `FIRECRAWL_API_KEY` (optional)

## Why this project is useful

- I designed it to make AI-assisted development accessible from both terminal and chat
- It improves safety by staging edits before applying them
- It combines planning, research, and code execution into one workflow
