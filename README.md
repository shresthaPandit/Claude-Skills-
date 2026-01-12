# Claude Skills

A collection of open-source skills for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) - Anthropic's official CLI for Claude.

## What are Claude Skills?

Claude Skills are markdown files that extend Claude Code's capabilities by providing domain-specific knowledge, patterns, and step-by-step guidance for particular tasks. When you add a skill to your project, Claude Code can leverage that expertise to help you build better software faster.

## Available Skills

| Skill | Description |
|-------|-------------|
| [Shopify Plugin Builder](skills/shopify-plugin-builder.md) | Design, architect, and scaffold production-ready Shopify apps that are App Store compliant, secure, scalable, and optionally AI-enabled |

## How to Use

### Option 1: Copy to Your Project

1. Copy the desired skill file(s) to your project's `.claude/skills/` directory
2. Claude Code will automatically use the skill when relevant

### Option 2: Reference from This Repo

1. Clone this repository
2. Point Claude Code to the skill files when needed

## Skill Categories

### E-commerce
- **Shopify Plugin Builder** - Build Shopify apps with OAuth, webhooks, billing, and AI integration

### Coming Soon
- WooCommerce Integration
- Stripe Payment Flows
- More skills in development...

## Contributing

Contributions are welcome! To add a new skill:

1. Fork this repository
2. Create a new skill file in the `skills/` directory
3. Follow the skill format (see [Skill Template](#skill-template))
4. Submit a pull request

### Skill Template

```markdown
# Skill Name

## Purpose
What this skill helps Claude accomplish.

## When to Use This Skill
- Trigger condition 1
- Trigger condition 2

## Assumptions
- Required knowledge/setup
- Dependencies

## Implementation Details
Step-by-step guidance, code examples, and best practices.

## Common Mistakes to Avoid
- Mistake 1 and how to fix it
- Mistake 2 and how to fix it
```

## License

MIT License - feel free to use these skills in your projects.

## Links

- [Claude Code Documentation](https://docs.anthropic.com/en/docs/claude-code)
- [Anthropic](https://www.anthropic.com)
