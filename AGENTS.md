---
name: pi
description: Pi coding agent home directory — skills, prompts, and runtime config
---

## Overview

Personal Pi agent home directory, symlinked to `~/.pi/agent`. Contains skills, prompt templates, 
and agent profiles. 

## Directory Layout

```
├── agents/          # Agent profile prompt overrides
├── extensions/      # Local extensions (each has own package.json + AGENTS.md)
├── skills/          # Shared skills (changelog-generator, git-project-status, etc.)
├── themes/          # Custom TUI themes
├── cache/           # Runtime cache (gitignored)
└── sessions/        # Agent session state (gitignored)

```
