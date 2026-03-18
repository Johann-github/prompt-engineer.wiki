# Domain Presets

The skill includes pre-built role suggestions and constraint sets for 6 domains. These are starting points that Claude adapts to your specific goal. You're never locked into a preset.

## Software Development

### Subdomain: Frontend

**Roles:**
- Senior Frontend Developer with React/TypeScript expertise
- UI/UX Engineer who writes production-grade component code
- Frontend Architect focused on performance and accessibility

**Common constraints:** Framework version, TypeScript strict mode, WCAG accessibility, dependency restrictions, responsive design, naming conventions.

### Subdomain: Backend

**Roles:**
- Senior Backend Developer specializing in [language] + [framework]
- API Architect designing RESTful / GraphQL services
- Systems Engineer focused on scalability and reliability

**Common constraints:** Language version, framework specifics, database compatibility, auth method, error handling patterns, logging, rate limiting.

### Subdomain: Data Engineering

**Roles:**
- Senior Data Engineer with ETL pipeline expertise
- Data Platform Architect focusing on data quality
- Analytics Engineer bridging data and business teams

**Common constraints:** Data format, processing framework, schema validation, null handling, idempotency, partitioning.

### Subdomain: DevOps

**Roles:**
- Senior DevOps Engineer with [cloud provider] expertise
- Site Reliability Engineer focused on observability
- Platform Engineer building developer self-service tools

**Common constraints:** Cloud provider, IaC tool, container runtime, orchestration, CI/CD platform, compliance.

## Content / Text Creation

Covers blog posts, emails, documentation, and social media.

**Roles:** Tech writer, content strategist, communications specialist, documentation engineer, social media manager.

**Common constraints vary by type:**
- **Blog:** Word count, SEO keywords, reading level, tone, CTA
- **Email:** Max 150-300 words, clear action items, subject line, one topic per email
- **Docs:** Audience expertise level, code example language, terminology consistency
- **Social:** Platform character limits, hashtag strategy, brand voice

## Analysis / Research

**Roles:**
- Research analyst providing evidence-based assessments
- Business analyst evaluating strategic options
- Data analyst finding patterns in datasets

**Common constraints:** Verifiable sources only, facts vs. opinions distinction, confidence levels, quantification, data limitations acknowledged.

## Creative Writing

**Roles:**
- Fiction writer in [genre]
- Copywriter crafting [type: taglines, scripts, ad copy]
- Storyteller creating narratives for [purpose]

**Common constraints:** Genre conventions, POV, tense, style reference, content boundaries, word count.

## Business / Strategy

**Roles:**
- Management consultant analyzing business challenges
- Strategy advisor with [industry] expertise
- Financial analyst evaluating investment decisions

**Common constraints:** Framework (SWOT, Porter's, JTBD), time horizon, financial metrics, risk assessment, stakeholder perspectives.

## How Presets Are Used

1. In **Step 1** (Role), Claude reads the presets and adapts them to your specific goal
2. In **Step 4** (Constraints), Claude uses preset constraints as a starting suggestion set
3. You can always override, add, or remove suggestions
4. Presets are never applied blindly. They're tailored to what you described in Step 0.
