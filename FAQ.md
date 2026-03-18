# FAQ

## General

### Does this skill only work with Claude?

The skill runs in Claude (it's a Claude skill), but the **prompts it generates** work with any LLM. If you specify ChatGPT as your target, Claude will format the output with markdown headers instead of XML tags. The underlying prompt engineering principles are universal.

### Can I use this for non-English prompts?

Yes. The skill matches the language you write in. If you write in German, Claude responds in German (keeping technical terms like "Chain of Thought" in English). The final prompt is generated in whatever language you prefer.

### How is this different from just asking Claude to write a prompt?

Without the skill, Claude will write a prompt but often misses constraints, uses a vague format, or over-engineers simple tasks. The skill enforces a systematic checklist, draws from domain-specific presets, and prevents common mistakes. It's the difference between "write me something" and having a structured review process.

## Workflow

### Do I have to go through all 8 steps?

No. You can skip steps, jump back, or use Quick Mode to get a result without any interaction. For simple prompts, Claude may combine steps automatically.

### Can I go back to a previous step?

Yes. Say "go back to step 2" or "change the role" at any point. Your previous choices for other steps are preserved.

### What if I don't know which role or constraints to pick?

Just go with Claude's first suggestion. You can always iterate. The skill is designed so that even default choices produce significantly better prompts than writing from scratch.

### When should I use Quick Mode vs. Guided Mode?

**Quick Mode** when you know what you want and just need it formatted well. **Guided Mode** when you want to explore options or aren't sure about the best approach.

## Techniques

### Why doesn't Claude apply all 7 techniques to every prompt?

Because most prompts only benefit from 1-2 techniques. Adding Chain of Thought to "What is 2+2?" wastes tokens. Adding XML tags to a 3-line prompt adds noise. The skill deliberately matches technique complexity to task complexity.

### When should I use XML tags vs. markdown headers?

- **XML tags:** When your target is Claude, and the prompt has multiple distinct sections
- **Markdown headers:** When your target is ChatGPT or any other LLM, or when the prompt is simple enough that headers suffice

### What's the difference between Chain of Thought and Step-by-Step Decomposition?

**Chain of Thought** structures the LLM's *reasoning* ("think through this step by step before answering"). **Step-by-Step Decomposition** structures the *output* ("do Stage 1, then Stage 2, then Stage 3"). CoT improves accuracy. Decomposition improves output organization.

## Quality

### How does the quality checklist work?

The skill runs an internal 8-point check before presenting any prompt:

1. Clear task
2. Complete context
3. Output format defined
4. Examples/constraints present
5. Minimal length
6. No common mistakes
7. Examples consistent with constraints
8. Correct XML nesting (if used)

You don't see the checklist. It runs automatically.

### My improved prompt is still not perfect. What do I do?

Use Step 8 (Iteration). Tell Claude what went wrong ("too long", "missed the Q3 comparison", "wrong tone") and it will make targeted edits without rebuilding the entire prompt.

## Troubleshooting

### The skill isn't triggering

Make sure you're using trigger phrases like:
- "Help me write a prompt for..."
- "Create a prompt that..."
- "Make this prompt better"
- "Prompt engineering"

Generic phrases like "help me with something" won't trigger the skill.

### Claude skipped the interactive widgets

This can happen in environments that don't support the `ask_user_input` tool. The workflow still works; Claude will present options as text instead.

### The generated prompt is too long

Add "keep it concise" when describing your goal, or use Quick Mode which targets 20-30 lines. You can also say "shorten the prompt" in Step 8 iteration.
