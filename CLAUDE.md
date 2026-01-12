# CLAUDE.md

This repository contains Claude Skills - reusable skill files that extend Claude Code's capabilities for specific domains and tasks.

## Project Overview

A collection of open-source Claude Skills designed to be used with Claude Code CLI. Each skill provides domain-specific knowledge, patterns, and guidance for particular use cases.

## Repository Structure

```
Claude-Skills/
├── CLAUDE.md                    # This file
├── README.md                    # Repository documentation
├── skills/                      # Individual skill files
│   └── shopify-plugin-builder.md
└── ...
```

## Adding New Skills

1. Create a new `.md` file in the `skills/` directory
2. Follow the skill format with sections:
   - Purpose
   - When to Use
   - Assumptions
   - Implementation Details
   - Examples
3. Update README.md with the new skill

## Skill File Format

Each skill should include:
- Clear purpose statement
- Usage triggers (when Claude should use it)
- Required prerequisites/assumptions
- Step-by-step guidance
- Code examples where applicable
- Common mistakes to avoid
