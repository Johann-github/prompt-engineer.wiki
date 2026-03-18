# Improvement Path

The Improvement Path activates when you paste an existing prompt and ask Claude to make it better. Instead of the guided 8-step workflow, it follows a diagnostic approach.

## How It Works

### 1. Analysis

Claude evaluates your prompt against the quality checklist:

| Element | Possible scores |
|---------|----------------|
| Task | Present / Weak / Missing |
| Role/Context | Present / Weak / Missing |
| Input Data | Present / Weak / Missing |
| Constraints | Present / Weak / Missing |
| Output Format | Present / Weak / Missing |

### 2. Gap Identification

Claude identifies which specific elements are missing or weak, and checks for [Common Mistakes](Common-Mistakes) anti-patterns.

### 3. Narrowing (if needed)

If your task is too broad (could produce 10+ different valid outputs), Claude asks you to narrow it before rewriting. It won't pick a topic for you.

**Example:**
- "Write about AI" is too broad (10,000 possible articles)
- Claude asks: "What angle of AI? Developer tools? Ethics? Business impact?"
- You pick, then Claude proceeds

### 4. Scoring

Each element gets a score. Claude shows this as a table so you see the gaps at a glance.

### 5. Improvement Suggestions

Ranked by impact. The highest-impact fix is always listed first. Often the single biggest improvement is narrowing a vague task, not adding more constraints.

### 6. Rewrite

Claude rewrites the prompt with all improvements applied.

### 7. Before/After Diff

A comparison table showing what changed and why:

| Change | Why |
|--------|-----|
| Added role (tech journalist) | Sets vocabulary and perspective |
| Narrowed "AI" to "AI code assistants" | Makes the topic specific enough to write about |
| Set word count (800-1000) | Prevents 3000-word essays |
| Added negative examples | Prevents corporate AI slop |

## Trigger Phrases

Any of these will activate the Improvement Path:

- "Make this prompt better: [prompt]"
- "Here's my prompt, improve it: [prompt]"
- "My prompt doesn't work well: [prompt]"
- "Fix this prompt: [prompt]"
- "This prompt gives me bad results: [prompt]"

## Example

**Before:**
```
Write me a good blog post about AI.
```

**Analysis:** 1/5 elements present (task is weak), 4 anti-patterns detected

**After:**
```
You are a tech journalist who explains complex technology to a
non-technical audience without dumbing it down.

Write a blog post about how AI code assistants are changing the
daily workflow of software developers.

Target audience: Tech-curious professionals who don't code but
work with development teams.

Structure:
- Hook opening (anecdote or surprising stat, max 2 sentences)
- The shift: what developers do differently now (3-4 examples)
- The nuance: what AI assistants are bad at
- What this means for the reader's team
- Closing with one actionable takeaway

Constraints:
- 800-1000 words
- Conversational but informed tone
- No buzzwords: avoid "revolutionary", "game-changing"
- No generic AI history intro
```
