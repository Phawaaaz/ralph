# Ralph Agent Instructions

## Overview

Ralph is an autonomous AI agent loop that runs AI coding tools (Amp, Claude Code, or Aider) repeatedly until all PRD items are complete. Each iteration is a fresh instance with clean context. Aider runs on any model API (OpenAI, Anthropic, Gemini, DeepSeek, OpenRouter, local Ollama, etc. via LiteLLM), so Ralph is not locked to Anthropic models.

## Commands

```bash
# Run the flowchart dev server
cd flowchart && npm run dev

# Build the flowchart
cd flowchart && npm run build

# Run Ralph with Amp (default)
./ralph.sh [max_iterations]

# Run Ralph with Claude Code
./ralph.sh --tool claude [max_iterations]

# Run Ralph with any model API via Aider (requires --model + provider API key env var)
OPENAI_API_KEY=sk-... ./ralph.sh --tool aider --model gpt-4o [max_iterations]
```

## Key Files

- `ralph.sh` - The bash loop that spawns fresh AI instances (supports `--tool amp`, `--tool claude`, or `--tool aider --model <model>`)
- `prompt.md` - Instructions given to each AMP instance
-  `CLAUDE.md` - Instructions given to each Claude Code instance
- `AIDER.md` - Instructions given to each Aider instance (any model API)
- `prd.json.example` - Example PRD format
- `flowchart/` - Interactive React Flow diagram explaining how Ralph works

## Flowchart

The `flowchart/` directory contains an interactive visualization built with React Flow. It's designed for presentations - click through to reveal each step with animations.

To run locally:
```bash
cd flowchart
npm install
npm run dev
```

## Patterns

- Each iteration spawns a fresh AI instance (Amp, Claude Code, or Aider on any model API) with clean context
- Memory persists via git history, `progress.txt`, and `prd.json`
- Stories should be small enough to complete in one context window
- Always update AGENTS.md with discovered patterns for future iterations
- `--tool aider` requires `--model <model>` and the matching provider API key env var (e.g. `OPENAI_API_KEY`, `GEMINI_API_KEY`) — see aider's docs for supported model strings
