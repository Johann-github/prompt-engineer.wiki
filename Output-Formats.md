# Output Formats

Format instructions are one of the highest-impact parts of a prompt. A vague format produces vague output. This page lists the templates Claude draws from in Step 5.

## Code Output

| Format | When to use | Example instruction |
|--------|------------|-------------------|
| Raw code only | Quick scripts, simple functions | "Return only the code. No explanations." |
| Code + inline comments | Production code, collaboration | "Add inline comments explaining non-obvious logic." |
| Code + separate docs | Libraries, APIs, shared tools | "Return the code, then a Documentation section." |
| Code + tests | TDD, quality-critical code | "Return the implementation file and a test file." |

## Text Output

| Format | When to use | Example instruction |
|--------|------------|-------------------|
| Prose | Narratives, articles, reports | "Write in continuous prose, max N words." |
| Structured markdown | Technical docs, guides | "Use H2/H3 headers, bullet points for 3+ items." |
| Bullet points | TL;DR, executive briefs | "Max 15 words per bullet, ordered by importance." |
| Executive summary | Decision-makers, time-pressed readers | "Bottom line + 3 findings + next step, max 100 words." |

## Data Output

| Format | When to use | Example instruction |
|--------|------------|-------------------|
| JSON | API responses, structured data | "Valid JSON only, no markdown fences." + schema |
| Markdown table | Comparisons, rankings | "Table with columns X, Y, Z. Sort by Z descending." |
| CSV | Data interchange, spreadsheets | "CSV with header row, comma delimiter, UTF-8." |
| YAML | Configuration, structured data | "Valid YAML, 2-space indent, block style for long strings." |

## Mixed Formats

| Format | When to use | Example instruction |
|--------|------------|-------------------|
| Analysis + recommendation | Business decisions | "Findings (bullets) + Analysis (paragraph) + Recommendation (1 action)" |
| Code + explanation | Code reviews, learning | "For each change: diff + what changed + why" |
| Comparison | Evaluating options | "Summary winner + comparison table + trade-off paragraph" |

## Common Anti-Patterns

These format instructions consistently produce poor results:

| Instruction | Problem | Better alternative |
|---|---|---|
| "Be concise" | Too vague | "Max 200 words" |
| "Give me a detailed response" | Encourages padding | "Cover these 4 aspects: ..." |
| "Use a professional tone" | Meaningless to an LLM | Show an example of the tone |
| "Format it nicely" | Undefined | Specify exact format |
| "Return everything" | No boundaries | "Top 10 results sorted by ..." |

## Tips

- **Per-section limits** beat total limits: "3 sentences for findings, 1 paragraph for recommendation" > "300 words total"
- **Negative format instructions** work well: "No introductory paragraph, start directly with the analysis"
- **If the output feeds another system**, specify the exact schema or format it expects
- **For LLMs that tend to be verbose**, add: "Do not include any preamble or closing remarks"
