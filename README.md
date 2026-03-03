# Prompting Best Practices Skill

Make complex tasks clearer before starting work.

## What It Does

Helps agents (and Chris) apply proven prompting patterns:
- **Be Specific** — Turn vague asks into precise requirements
- **Give Context** — Add examples and edge cases
- **Chain Steps** — Break multi-part tasks into explicit stages
- **Set Constraints** — Define scope, length, format, priorities

## When to Use

Before starting complex work:
- Multi-step technical tasks
- Ambiguous requirements
- Cross-agent coordination
- Research/analysis with many moving parts

## Usage

Tell any agent to apply prompting best practices:

> "Before building this, apply prompting best practices to clarify the requirements"

Or agents can self-trigger when detecting complexity:
> "This looks complex. Let me apply prompting best practices first..."

## Examples

See `examples/` for before/after prompts showing each pattern:
- `be-specific.md` — Vague vs precise requirements
- `give-context.md` — Missing vs complete context
- `chain-steps.md` — Monolithic vs staged tasks
- `set-constraints.md` — Unbounded vs constrained outputs
- `checkpoint-iterate.md` — Diving in vs planning first

## Based On

Anthropic's Claude Code prompting research (saved in Chris's KB: kb-2026-02-22-001).
