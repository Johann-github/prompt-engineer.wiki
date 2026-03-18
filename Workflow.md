# Workflow

The prompt-engineer skill uses an 8-step workflow. Each step builds on the previous one, but you can skip steps, jump back, or let Claude combine steps for simple tasks.

## Step 0: Capture the Goal

You describe what you want the prompt to do in plain language. Claude analyzes your goal to detect:

- **Domain**: code, text, analysis, creative, business, data
- **Complexity**: simple, medium, or complex
- **Target LLM**: Claude, ChatGPT, or general

These drive the suggestions in all later steps.

**Example input:** "I need a prompt that analyzes a CSV with sales data and shows me the key trends"
**Detected:** Domain=Analysis, Complexity=Medium, Target=General

## Step 1: Role / Context

Claude suggests 2-3 specific roles based on your domain. Roles are drawn from the [Domain Presets](Domain-Presets) reference and adapted to your specific goal.

Good roles are specific, not generic:
- "Senior data analyst specializing in sales analytics" (specific)
- "Data expert" (too generic)

You pick from the suggestions or enter your own.

## Step 2: Task Precision

Claude takes your raw goal and reformulates it as a precise prompt instruction. You choose a scope level:

| Scope | What you get |
|-------|-------------|
| **Minimal** | Just the core task |
| **Standard** | Core task + documentation/explanation |
| **Comprehensive** | Core task + docs + tests + edge cases |

## Step 3: Input Data / Context

Claude asks what data, files, code, or background the prompt needs. Suggestions depend on the domain:

- **Code:** tech stack, existing code, API docs, error messages
- **Text:** target audience, tone reference, example texts
- **Analysis:** data format, sample data, KPIs
- **Creative:** style references, mood, constraints
- **Business:** company context, stakeholders, goals

If you don't have inputs ready, Claude helps create placeholders like `{{your_data_here}}`.

## Step 4: Constraints / Rules

Claude suggests constraints typical for your task type, organized as:

- **Do:** positive instructions ("use type hints")
- **Don't:** negative instructions ("no external dependencies")
- **Boundaries:** limits ("max 500 words")

Constraints are one of the highest-impact prompt elements. They prevent common failures before they happen. See [Common Mistakes](Common-Mistakes) for what good constraints prevent.

## Step 5: Output Format

Claude suggests formats matching your task. See [Output Formats](Output-Formats) for the full reference.

The format instruction is often the difference between a useful and useless prompt. "Be concise" is vague. "Max 200 words, 5 bullet points, most important first" is actionable.

## Step 6: Advanced Techniques (Optional)

For medium and complex tasks, Claude suggests 1-3 techniques from the [Techniques](Techniques) reference. For simple tasks, this step is skipped.

You always get a "skip, keep it simple" option. More structure is not always better.

## Step 7: Quick-Check and Assembly

Claude assembles the final prompt and runs an internal 8-point checklist:

1. Clear task?
2. All context included?
3. Output format defined?
4. Examples/constraints present?
5. Minimal length?
6. No common mistakes?
7. Examples follow stated constraints?
8. XML tags properly nested (if used)?

The prompt is presented as a copyable block.

**Assembly order:**
```
[Role/Context]
[Task description]
[Input data / Context block]
[Constraints]
[Output format]
[Examples if any]
```

Claude-targeted prompts use XML tags. ChatGPT-targeted prompts use markdown headers.

## Step 8: Iteration (Optional)

If you test the prompt and come back with feedback ("too long", "missed X", "wrong tone"), Claude:

1. **Diagnoses** the specific issues
2. **Root-causes** each to a prompt section
3. **Makes minimal edits** (doesn't rebuild from scratch)
4. **Shows before/after diffs** with explanations
5. **Re-verifies** against the checklist

## Flexible Navigation

The workflow is sequential but not rigid:

- Skip steps: "Skip to constraints"
- Jump back: "Change the role" or "Go back to step 2"
- Combine steps: For simple tasks, Claude may merge steps automatically
- Exit early: "Just assemble what we have"
