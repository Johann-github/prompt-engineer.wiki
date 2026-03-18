# Techniques

The skill includes 7 advanced techniques. They are never all applied at once. Claude selects only the 1-3 that genuinely help for your specific prompt, based on domain and complexity. For simple prompts, techniques are skipped entirely.

## Overview

| Technique | Best for | Skip when |
|-----------|----------|-----------|
| Chain of Thought | Analysis, logic, debugging, math | Simple lookups, creative writing |
| Few-Shot Examples | Style matching, format consistency, classification | Unique tasks, well-defined schemas |
| XML Tags | Complex multi-section prompts (Claude-specific) | Short prompts, ChatGPT targets |
| Persona + Audience | Educational content, audience-specific text | Tasks where reader doesn't matter |
| Length Control | Social media, summaries, anything with size limits | Open-ended exploration |
| Step-by-Step Decomposition | Multi-stage pipelines, ordered tasks | Single-action tasks |
| Negative Examples | Preventing known failure patterns | Tasks without common pitfalls |

## 1. Chain of Thought (CoT)

Forces the LLM to show its reasoning before giving a final answer. Dramatically improves accuracy on anything requiring logic.

**Add to prompt:** "Work through this step by step: 1. [first analysis step] 2. [second step] ..."

**Example use case:** SQL query review, debugging, data analysis, decision-making with multiple factors.

## 2. Few-Shot Examples

Provides input/output pairs that calibrate the LLM's format, style, and quality expectations. Show, don't tell.

**Add to prompt:** One or two concrete examples of the exact input-to-output transformation you expect.

**Example use case:** Ticket classification, commit message formatting, tone matching.

**Important:** Examples must follow all constraints stated in the prompt. Self-contradictory examples confuse the LLM.

## 3. XML Tags (Claude-Specific)

Creates clear visual sections in the prompt. Claude is specifically trained to follow XML structure.

**Add to prompt:** `<role>...</role>`, `<task>...</task>`, `<constraints>...</constraints>`, etc.

**Example use case:** Complex prompts mixing instructions, code, data, and rules.

**Note:** For ChatGPT-targeted prompts, use markdown headers (`## Role`, `## Task`) instead.

## 4. Persona + Audience

Defines who is "speaking" and who is "listening." Controls vocabulary, depth, and assumptions.

**Add to prompt:** "You are [specific expert] explaining to [specific audience with defined knowledge level]."

**Example use case:** Documentation, tutorials, customer-facing content, teaching materials.

## 5. Length Control

Explicitly caps output length. LLMs are verbose by default; this reins them in.

**Add to prompt:** "Max 3 sentences", "200 words", "5 bullet points max."

**Tip:** Per-section limits work better than total limits. "3 sentences for findings, 1 paragraph for recommendation" beats "keep it under 300 words."

## 6. Step-by-Step Decomposition

Breaks a complex task into numbered stages with clear inputs and outputs per stage. Different from CoT: this structures the OUTPUT, not just the reasoning.

**Add to prompt:** "Stage 1: [task] - Report: [expected output]. Stage 2: [task based on Stage 1] ..."

**Example use case:** Data pipelines (clean, validate, analyze), code generation (scaffold, implement, test).

## 7. Negative Examples

Shows what NOT to produce. Especially effective for preventing AI-writing patterns or style mistakes.

**Add to prompt:** "DO NOT write like this: '[bad example]'. Instead: '[good example]'."

**Example use case:** Blog posts (no corporate slop), emails (no passive-aggressive tone), code (no deprecated patterns).

## Technique Selection Logic

Claude follows this decision tree in Step 6:

1. Is the task analytical, logical, or requires reasoning? -> **Chain of Thought**
2. Does format/style consistency matter? -> **Few-Shot Examples**
3. Is the prompt long with multiple sections? -> **XML Tags** (Claude) or **markdown** (other)
4. Does the audience affect the output? -> **Persona + Audience**
5. Is there a hard length constraint? -> **Length Control**
6. Are there multiple sequential stages? -> **Step-by-Step Decomposition**
7. Are there known failure modes to prevent? -> **Negative Examples**

If none of these apply, the skill skips Step 6 entirely.

