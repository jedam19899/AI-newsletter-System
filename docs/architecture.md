# Architecture: AI Newsletter System

## System Overview

The AI Newsletter System is a multi-agent content generation pipeline that automates the entire newsletter creation process—from research to delivery.

---

## Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           REQUEST PROCESSING FLOW                           │
└─────────────────────────────────────────────────────────────────────────────┘

    ┌─────────────────┐
    │ Schedule        │
    │ Trigger         │
    │ (Cron: Daily)   │
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │ Code Node       │──────────────────────────────────────┐
    │ (Topic Rotation)│  Selects today's topic from array    │
    └────────┬────────┘                                      │
             │                                               │
             ▼                                               │
    ┌─────────────────┐                                      │
    │ Tavily Search   │  Initial broad research              │
    │ (3 results)     │  Returns: titles, snippets, URLs     │
    └────────┬────────┘                                      │
             │                                               │
             ▼                                               │
    ┌─────────────────┐                                      │
    │ Planning Agent  │  Analyzes research                   │
    │ (GPT-5-mini)    │  Outputs: title + 3 subtopics        │
    └────────┬────────┘                                      │
             │                                               │
             ▼                                               │
    ┌─────────────────┐                                      │
    │ Structured      │  Ensures JSON format:                │
    │ Output Parser   │  {title: "...", topics: [...]}       │
    └────────┬────────┘                                      │
             │                                               │
             ▼                                               │
    ┌─────────────────┐                                      │
    │ Split Out       │  Creates 3 parallel branches         │
    │ (Parallel)      │  One for each topic                  │
    └────────┬────────┘                                      │
             │                                               │
    ┌────────┼────────┐                                      │
    │        │        │                                      │
    ▼        ▼        ▼                                      │
┌───────┐┌───────┐┌───────┐                                  │
│Topic 1││Topic 2││Topic 3│  Deep research per topic         │
│Tavily ││Tavily ││Tavily │  (includes raw content)          │
└───┬───┘└───┬───┘└───┬───┘                                  │
    │        │        │                                      │
    ▼        ▼        ▼                                      │
┌───────┐┌───────┐┌───────┐                                  │
│Writer ││Writer ││Writer │  Section Writer Agent            │
│Agent  ││Agent  ││Agent  │  Writes standalone section       │
└───┬───┘└───┬───┘└───┬───┘                                  │
    │        │        │                                      │
    └────────┼────────┘                                      │
             │                                               │
             ▼                                               │
    ┌─────────────────┐                                      │
    │ Aggregate       │  Combines all sections               │
    │                 │                                      │
    └────────┬────────┘                                      │
             │                                               │
             ▼                                               │
    ┌─────────────────┐                                      │
    │ Editor Agent    │  Final polish:                       │
    │ (GPT-5)         │  - Add intro/conclusion              │
    │                 │  - Standardize citations             │
    │                 │  - HTML formatting                   │
    └────────┬────────┘                                      │
             │                                               │
             ▼                                               │
    ┌─────────────────┐                                      │
    │ Gmail           │  Creates draft in inbox              │
    │ (Create Draft)  │  Ready for review/send               │
    └─────────────────┘                                      │
```

---

## Design Decisions

### 1. Multi-Agent Separation

| Agent | Responsibility | Why Separate? |
|-------|---------------|---------------|
| Planning | Structure & topics | Focus on organization, not writing |
| Writer | Section content | Parallelizable, specialized prompts |
| Editor | Final polish | Different skill: editing vs. writing |

**Benefit:** Each agent can be optimized independently.

### 2. Model Selection

| Agent | Model | Rationale |
|-------|-------|-----------|
| Planning | GPT-5-mini | Simple classification task |
| Writer | GPT-5-mini | Cost-effective for drafts |
| Editor | GPT-5 | Quality matters for final output |

**Benefit:** Balances cost and quality where it matters most.

### 3. Parallel Section Writing

The Split Out node processes all 3 topics simultaneously:
- **Before:** 3 sections × 30 seconds = 90 seconds
- **After:** 3 sections in parallel = 30 seconds

**Benefit:** 3x faster execution.

### 4. Structured Output Parsers

JSON schema enforcement ensures:
- Planning Agent always returns `{title, topics[]}`
- Editor Agent always returns `{subject, preview, content}`

**Benefit:** Reliable data flow between nodes.

---

## Data Flow Example

### Input (After Tavily Search)
```json
{
  "results": [
    {"title": "AI Agents Transform Business...", "url": "..."},
    {"title": "No-Code Platforms See 200% Growth...", "url": "..."},
    {"title": "Enterprise AI Adoption Accelerates...", "url": "..."}
  ]
}
```

### Planning Agent Output
```json
{
  "title": "AI Automation Weekly: Enterprise Adoption & No-Code Revolution",
  "topics": [
    "Enterprise AI agent deployment strategies",
    "No-code platform market growth analysis",
    "Business transformation through automation"
  ]
}
```

### Editor Agent Output
```json
{
  "subject": "AI Automation Weekly: What Enterprises Are Doing Now",
  "preview": "Enterprise AI adoption hits 65%, no-code platforms surge...",
  "content": "<h2>Introduction</h2><p>This week brings exciting...</p>..."
}
```

---

## Error Handling

All agents use `onError: "continueErrorOutput"`:
- Failed research → Returns empty, skips section
- Failed writing → Section omitted, others continue
- Failed editing → Raw sections delivered

**Benefit:** Partial success is better than total failure.

---

## Token Optimization

| Optimization | Implementation |
|--------------|----------------|
| Concise prompts | System prompts under 500 tokens |
| Mini models | Simple tasks use GPT-5-mini |
| Content limits | "≤1000 words" hard limit |
| Structured output | No wasted tokens on formatting |
