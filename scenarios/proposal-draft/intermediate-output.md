# Intermediate Outputs: proposal-draft

Sample outputs from each agent at each stage of the `proposal-draft` scenario, using the rate limiting specification example.

## Stage 2: Decomposition (PM Agent)

**Scope definition artifact** (`task_01HX..._decomposition_scope_v1.json`):

```json
{
  "task_id": "task_01HX9G3K7M2N4P5Q6R7S8T9U0V",
  "scope": "Rate limiting strategy, algorithm selection with rationale, per-client and per-endpoint configuration parameters, HTTP 429 error response format, client retry guidance.",
  "out_of_scope": "Internal service-to-service rate limiting. Authentication and authorization. API gateway vendor selection. Performance benchmarking.",
  "constraints": [
    "2000-4000 words",
    "Must support per-client and per-endpoint limits",
    "Must return standard HTTP 429 responses",
    "High priority — needed by end of week"
  ],
  "completion_criteria": [
    "Algorithm selected with comparison rationale",
    "Per-client and per-endpoint configuration documented",
    "HTTP 429 response format specified with headers",
    "Client retry guidance with backoff strategy",
    "Within 2000-4000 word constraint"
  ],
  "open_questions": [],
  "risks": ["Broad scope may challenge word limit"]
}
```

**Handoff Payload** (PM → Research):

```json
{
  "from_agent": "PM",
  "to_agent": "Research",
  "task_id": "task_01HX9G3K7M2N4P5Q6R7S8T9U0V",
  "stage_from": "Decomposition",
  "stage_to": "Research Planning",
  "summary": "Scope defined: rate limiting spec covering algorithm selection, configuration, error responses, and client retry. Constraints: 2000-4000 words, HTTP 429 required.",
  "artifacts_produced": ["state/tasks/task_01HX9G3K7M2N4P5Q6R7S8T9U0V_decomposition_scope_v1.json"],
  "open_questions": [],
  "risks": ["Broad scope may challenge word limit"],
  "action_required": "Research rate limiting algorithms (token bucket, sliding window, fixed window), HTTP rate limit header standards, and client retry best practices.",
  "success_condition": "Research findings cover algorithm tradeoffs, standard headers, and retry conventions with cited sources.",
  "escalation_note": null,
  "timestamp": "2026-04-07T09:15:00Z"
}
```

## Stage 3: Research Planning (Research Agent)

**Research plan artifact** (`task_01HX..._research-planning_plan_v1.json`):

```json
{
  "task_id": "task_01HX9G3K7M2N4P5Q6R7S8T9U0V",
  "research_questions": [
    {
      "id": "RQ1",
      "question": "What are the tradeoffs between token bucket, sliding window, and fixed window algorithms for HTTP API rate limiting?",
      "scope_area": "algorithm selection",
      "source_types": ["RFC specifications", "API provider documentation", "technical analysis"],
      "min_sources": 3,
      "priority": "high"
    },
    {
      "id": "RQ2",
      "question": "What HTTP headers are standard for communicating rate limit status (RateLimit-*, Retry-After)?",
      "scope_area": "error responses",
      "source_types": ["IETF drafts", "RFC specifications"],
      "min_sources": 2,
      "priority": "high"
    },
    {
      "id": "RQ3",
      "question": "What are recommended client retry strategies after receiving HTTP 429?",
      "scope_area": "client retry guidance",
      "source_types": ["API provider best practice guides", "technical documentation"],
      "min_sources": 2,
      "priority": "medium"
    }
  ],
  "evaluation_criteria": "Technical depth, relevance to HTTP APIs, recency (prefer last 3 years)",
  "constraints": ["Focus on HTTP request-response rate limiting, not stream-based"],
  "estimated_effort": "Moderate"
}
```

## Stage 4: Research Execution (Research Agent)

**Research findings artifact** (`task_01HX..._research-execution_findings_v1.json`):

```json
{
  "task_id": "task_01HX9G3K7M2N4P5Q6R7S8T9U0V",
  "findings": [
    {
      "question_id": "RQ1",
      "question": "Algorithm tradeoffs for HTTP API rate limiting",
      "findings": "Token bucket: allows burst traffic, O(1) per request, configurable burst size and refill rate. Sliding window: smooth traffic distribution, slightly more complex, prevents burst spikes. Fixed window: simplest implementation but suffers from boundary burst problem. Recommendation: token bucket for most HTTP API use cases due to burst tolerance and implementation simplicity.",
      "sources": ["RFC 6585 (HTTP 429)", "Stripe API rate limiting documentation", "Cloudflare rate limiting technical blog (2024)", "Google Cloud API design guide"],
      "confidence": "high"
    },
    {
      "question_id": "RQ2",
      "question": "Standard HTTP rate limit headers",
      "findings": "IETF draft-ietf-httpapi-ratelimit-headers defines: RateLimit-Limit, RateLimit-Remaining, RateLimit-Reset. RFC 7231 defines Retry-After header for 429 responses. Adoption is widespread among major API providers (Stripe, GitHub, Cloudflare).",
      "sources": ["draft-ietf-httpapi-ratelimit-headers-07", "RFC 7231 Section 7.1.3", "GitHub API documentation"],
      "confidence": "high"
    },
    {
      "question_id": "RQ3",
      "question": "Client retry strategies",
      "findings": "Recommended approach: exponential backoff with jitter. Initial delay: 1 second, multiplier: 2x, max delay: 60 seconds. Respect Retry-After header when present. Avoid thundering herd by adding random jitter (0-1s).",
      "sources": ["AWS error retries best practices", "Google API client libraries documentation"],
      "confidence": "high"
    }
  ],
  "open_questions": [],
  "risks": []
}
```

## Handoff: Research → Writer

```json
{
  "from_agent": "Research",
  "to_agent": "Writer",
  "task_id": "task_01HX9G3K7M2N4P5Q6R7S8T9U0V",
  "stage_from": "Research Execution",
  "stage_to": "Draft Writing",
  "summary": "Research complete. Token bucket recommended. HTTP 429 + RateLimit-* headers documented. Client retry: exponential backoff with jitter.",
  "artifacts_produced": [
    "state/tasks/task_01HX9G3K7M2N4P5Q6R7S8T9U0V_research-planning_plan_v1.json",
    "state/tasks/task_01HX9G3K7M2N4P5Q6R7S8T9U0V_research-execution_findings_v1.json"
  ],
  "open_questions": [],
  "risks": ["Per-endpoint configuration detail may push draft beyond 4000-word limit"],
  "action_required": "Draft the rate limiting specification. Cover all scope items. Use research findings as source material.",
  "success_condition": "Draft covers algorithm, configuration, error responses, retry guidance. 2000-4000 words.",
  "escalation_note": null,
  "timestamp": "2026-04-07T10:42:00Z"
}
```

## Stage 5: Draft Writing (Writer Agent)

**Draft artifact**: `task_01HX..._draft-writing_draft_v1.md` — 3100-word specification.

**Section outline with completion_criteria mapping:**

| Section | Completion Criterion Addressed |
|---|---|
| 1. Overview | (context) |
| 2. Algorithm Selection: Token Bucket | "Algorithm selected with comparison rationale" |
| 3. Configuration Parameters | "Per-client and per-endpoint configuration documented" |
| 4. Error Responses (HTTP 429) | "HTTP 429 response format specified with headers" |
| 5. Client Retry Guidance | "Client retry guidance with backoff strategy" |
| 6. Appendix: Algorithm Comparison | Supports section 2 rationale |

**Constraint check:** 3100 words (within 2000-4000). ✓

**Handoff** to Reviewer at `2026-04-07T11:45:00Z`.

## Stage 6: Review (Reviewer Agent)

**Review Result** (`task_01HX..._review_v1.json`):

```json
{
  "task_id": "task_01HX9G3K7M2N4P5Q6R7S8T9U0V",
  "reviewer_agent": "Reviewer",
  "stage": "Review",
  "verdict": "revision_required",
  "findings": [
    {
      "category": "completeness",
      "severity": "blocker",
      "description": "Client retry guidance section is present but does not cover the Retry-After header. Completion criteria require retry guidance with backoff strategy — the Retry-After header interaction is missing.",
      "recommendation": "Add subsection on respecting Retry-After header values and how they interact with exponential backoff."
    },
    {
      "category": "clarity",
      "severity": "minor",
      "description": "Sections 2 and 6 use 'rate' and 'throughput' interchangeably when referring to request rate.",
      "recommendation": "Standardize on 'request rate' throughout the document."
    }
  ],
  "revision_instructions": "1. Add Retry-After header handling to the Client Retry Guidance section: when to use the header value vs. exponential backoff, interaction between the two. 2. Replace all occurrences of standalone 'rate' and 'throughput' with 'request rate' for consistency.",
  "re_review_required": true,
  "timestamp": "2026-04-07T12:30:00Z"
}
```

## Stage 7: Revision (Writer Agent)

**Revised draft**: `task_01HX..._draft-writing_draft_v2.md` — Word count: 3350.

**Changes applied per revision_instructions:**

| Instruction | Action Taken |
|---|---|
| "Add Retry-After header handling to Client Retry Guidance" | Added subsection 5.2: "Respecting Retry-After Headers" — covers when to use header value vs. calculated backoff, interaction between the two, fallback when header is absent |
| "Standardize terminology to 'request rate'" | Replaced 7 instances of standalone "rate" and 3 instances of "throughput" with "request rate" across sections 2 and 6 |

**No additional changes made** (revision scope limited to instructions).

**Handoff** to Reviewer for re-review at `2026-04-07T13:30:00Z`.

## Stage 6 (re-review): Reviewer Agent

**Review Result** (`task_01HX..._review_v2.json`):

```json
{
  "task_id": "task_01HX9G3K7M2N4P5Q6R7S8T9U0V",
  "reviewer_agent": "Reviewer",
  "stage": "Review",
  "verdict": "accepted",
  "findings": [
    {
      "category": "completeness",
      "severity": "minor",
      "description": "All completion criteria now addressed. Retry-After handling section is thorough.",
      "recommendation": "Optional: add a brief glossary of rate limiting terms."
    }
  ],
  "revision_instructions": null,
  "re_review_required": false,
  "timestamp": "2026-04-07T14:15:00Z"
}
```

`review_status → accepted`. Handoff to Executor at `2026-04-07T14:20:00Z`.

## Stage 8: Finalization (Executor Agent)

The Executor assembles the Final Package. See [final-output.md](final-output.md).
