# Quick Mode

Quick Mode skips the interactive workflow and delivers a finished prompt directly. Claude applies all 8 steps internally, makes reasonable defaults, and presents the result.

## When to Use

- You know exactly what you want and don't need guidance
- You want speed over fine-tuning
- You'll iterate afterward if needed

## How to Trigger

Use phrasing that signals "just do it":

- "Create a prompt for analyzing customer churn"
- "Just make me a prompt that writes unit tests"
- "Build a prompt for a salary negotiation email"

The key difference from Guided Mode: you're not asking "help me build a prompt" (guided), you're saying "give me a prompt" (quick).

## What Happens Internally

Claude still runs the full framework:

1. Detects domain and complexity
2. Picks a fitting role
3. Sets scope to "standard+" for complex topics
4. Identifies required inputs and creates placeholders
5. Selects domain-appropriate constraints
6. Picks a matching output format
7. Adds techniques only if they clearly help
8. Runs the 8-point quality checklist

None of this is shown to you. You just get the result.

## Output Length

Quick Mode targets **20-30 lines** for the generated prompt. For complex topics, Claude outputs a focused core version and offers to expand specific sections.

## After Delivery

Claude always offers:

> "Want me to walk through the decisions I made, or adjust anything?"

From there you can:
- Ask for explanations of specific choices
- Request changes to individual sections
- Switch to Guided Mode for a specific step ("let me reconsider the constraints")
- Trigger the Iteration path with feedback ("the output was too long")

## Example

**Input:** "Create a prompt for analyzing customer churn data and recommending retention strategies"

**Output:** A ~25-line prompt with analyst role, two-stage analysis pipeline (churn patterns + retention recommendations), data placeholders, structured output format, and data-driven constraints. Delivered directly, no questions asked.
