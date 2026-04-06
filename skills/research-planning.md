# Skill: Research Planning

## Basic Information

- **Name**: Research Planning
- **ID**: `research-planning`
- **Version**: 1.0
- **Used by**: Research Agent

## Purpose

Convert a defined scope into a structured research plan with specific questions, source types, and evaluation criteria.

## When to Use

- At the Research Planning stage, after receiving the scope definition from the PM Agent.
- When research needs to be systematic rather than ad-hoc.

## When Not to Use

- When the scope is so narrow that research is a single lookup.
- When the user has already provided all the source material.

## Required Background Knowledge

- Understanding of the deliverable_type to determine what kind of evidence is needed.
- Ability to identify appropriate source types for the domain.
- Understanding of what constitutes evaluable research criteria.

## Inputs

| Input | Source | Description |
|---|---|---|
| scope | Task Object | What the task covers |
| constraints | Task Object | Hard requirements that may affect research focus |
| completion_criteria | Task Object | What the deliverable must cover (drives research questions) |
| Handoff Payload | PM Agent | Context from decomposition, including action_required |

## Procedure

1. **Review scope and completion_criteria.** Identify the knowledge areas that must be covered in the deliverable.

2. **Derive research questions.** For each major scope area, formulate 1-3 specific research questions. Questions should be answerable with evidence, not opinion.

3. **Identify source types.** For each question, specify what kind of sources are appropriate: technical documentation, academic papers, RFC specifications, industry reports, case studies, etc.

4. **Define evaluation criteria.** Specify how to judge whether a source or finding is good enough: relevance, recency, technical depth, authority.

5. **Set coverage targets.** For each question, specify the minimum number of sources or findings needed. This prevents premature conclusion.

6. **Note constraints on research.** If time, access, or scope limits affect what can be researched, document them.

## Decision Rules

- If a research question cannot be answered with available sources: note it as a research risk, do not remove the question.
- If scope is very broad: prioritize questions that directly support completion_criteria.
- If multiple source types are available: prefer primary sources (specs, docs) over secondary (blog posts, opinions).

## Output Format

Research plan artifact: `{task_id}_research-planning_plan_v1.json`

```json
{
  "task_id": "...",
  "research_questions": [
    {
      "id": "RQ1",
      "question": "Specific research question",
      "scope_area": "Which part of scope this supports",
      "source_types": ["type1", "type2"],
      "min_sources": 2,
      "priority": "high | medium | low"
    }
  ],
  "evaluation_criteria": "How to judge source and finding quality",
  "constraints": ["Any limitations on research scope or method"],
  "estimated_effort": "Brief estimate of research complexity"
}
```

## Exception Handling

| Exception | Action |
|---|---|
| Scope too vague to derive specific questions | Return to PM Agent via rollback, request clearer scope |
| No appropriate source types identifiable | Note in research plan as risk, proceed with available sources |
| Completion criteria require knowledge outside the domain | Flag as open_question, proceed with available scope |

## Validation Checklist

- [ ] At least one research question per major scope area.
- [ ] Each question has identified source types.
- [ ] Evaluation criteria are defined.
- [ ] Questions are specific enough to be answerable.
- [ ] Priority is assigned to each question.
- [ ] Coverage targets are set.

## Failure Cases

| Failure | Result |
|---|---|
| No research questions can be derived | Rollback to Decomposition for scope clarification |
| Research plan is a copy of the scope with "research" prepended | Retry — questions must be specific, not restated scope |
| All questions are low priority | Review against completion_criteria — at least some must be high |

## Example

**Input**: scope = "Rate limiting strategy, algorithm selection, configuration parameters, error responses, client retry guidance"

**Output**:
```json
{
  "task_id": "task_01HX...",
  "research_questions": [
    {
      "id": "RQ1",
      "question": "What are the tradeoffs between token bucket, sliding window, and fixed window algorithms for HTTP API rate limiting?",
      "scope_area": "algorithm selection",
      "source_types": ["RFC specifications", "API provider documentation", "technical blog posts"],
      "min_sources": 3,
      "priority": "high"
    },
    {
      "id": "RQ2",
      "question": "What HTTP headers are standard for communicating rate limit status to clients?",
      "scope_area": "error responses",
      "source_types": ["RFC specifications", "IETF drafts"],
      "min_sources": 2,
      "priority": "high"
    },
    {
      "id": "RQ3",
      "question": "What are recommended client retry strategies after receiving HTTP 429?",
      "scope_area": "client retry guidance",
      "source_types": ["API provider documentation", "best practice guides"],
      "min_sources": 2,
      "priority": "medium"
    }
  ],
  "evaluation_criteria": "Relevance to public HTTP APIs, recency (last 3 years preferred), technical depth sufficient for specification-level detail",
  "constraints": ["Focus on algorithms applicable to HTTP request-response patterns"],
  "estimated_effort": "Moderate — well-documented domain with established standards"
}
```
