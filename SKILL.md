---
name: prompting-best-practices
version: 1.0.0
description: "Apply proven prompting patterns for complex tasks. Use before difficult workflows to plan approach, set constraints, and structure multi-step processes. Based on Anthropic's research."
allowed-tools:
  - Read
  - Write
  - Edit
---

# Prompting Best Practices

Apply proven patterns for effective prompting on complex tasks.

## When to Use This Skill

Trigger this skill BEFORE starting complex work:
- Multi-step technical tasks
- Ambiguous requirements needing clarification
- Coordination across multiple agents or systems
- Research/analysis with many moving parts
- Any task where "I'll just start coding" would be risky

## The Four Core Patterns

### 1. Be Specific
**DON'T:** "Make the dashboard better"
**DO:** "Add a filter dropdown for status (active/completed/archived) and sort buttons for date/priority"

Vague instructions = vague results. Specify:
- Exact inputs/outputs
- Constraints (performance, compatibility, style)
- Success criteria (how do we know it's done?)

### 2. Give Context
**DON'T:** "Write a function to parse dates"
**DO:** "Write a function to parse dates from Chris's health tracker CSV. Format: 'YYYY-MM-DD'. Example input: '2026-02-15,LDL,48'. Example output: Date object for 2026-02-15."

Show 1-2 examples of:
- Input format
- Expected output
- Edge cases you know about

### 3. Chain Steps
**DON'T:** "Analyze Chris's lab results and make recommendations"
**DO:** "First, extract all cholesterol values. Then, compare to reference ranges. Then, calculate % change from baseline. Finally, list 3 actionable recommendations prioritized by impact."

Break complex tasks into explicit stages:
1. What to do first
2. What to do with those results
3. How to combine into final output

### 4. Set Constraints
**DON'T:** "Summarize this article"
**DO:** "Summarize in 2-3 sentences. Focus on actionable insights Chris can use. Omit background/history unless directly relevant to FIRE goal."

Define boundaries:
- Length limits (word count, line count, time)
- Scope (what's in/out)
- Style (technical/casual, terse/detailed)
- Priorities (what matters most?)

## Pro Pattern: Checkpoint + Iterate

For HIGH-RISK tasks (data migrations, API changes, refactors):

1. **Plan first** — "Before building X, write a 5-step plan"
2. **Review plan** — "Does this plan cover [specific risk]?"
3. **Rewind if wrong** — "Actually, approach 2 is better because..."
4. **Refine** — "Update the plan to use approach 2"
5. **Then build** — "Proceed with the refined plan"

## Workflow

When an agent (or Chris) triggers this skill, the agent should:

1. **Restate the task** in your own words
2. **Identify complexity signals:**
   - Multiple tools needed?
   - Unclear success criteria?
   - Coordination across agents?
   - Edge cases not specified?
3. **Apply patterns:**
   - Make vague -> specific
   - Add context/examples where missing
   - Chain steps for multi-part work
   - Set constraints if none given
4. **Propose refined prompt** back to user
5. **Get confirmation** before proceeding

## Examples

See `examples/` directory for before/after prompts demonstrating each pattern.

## Anti-Patterns

- **Assuming context** — "Chris probably wants it dark-themed" (ASK)
- **Scope creep** — Adding features not requested
- **Ambiguity** — "Make it better" or "Fix the bug" without specifics
- **Skipping validation** — Building without confirming understanding

## Success Criteria

This skill is working when:
- Agents catch vague prompts and ask clarifying questions
- Complex tasks get broken into explicit steps
- Fewer "I built the wrong thing" incidents
- Chris says "yes, exactly" more often on first try
