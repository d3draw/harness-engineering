# Codex Integration Notes

How Codex fits into Harness Engineering workflows, what it should own, and what it should not.

## Recommended Role

Codex is best suited for **isolated, sandboxed execution** of well-defined tasks with structured inputs and outputs. In the Harness Engineering model, Codex can serve as the execution backend for specific agent stages — particularly Research Execution and Draft Writing.

Codex is a tool, not an orchestrator. It runs a defined task and returns a result. It does not manage workflow state, make routing decisions, or interact with humans.

## What Codex Should Own

| Use Case | Stage | Why Codex Fits |
|---|---|---|
| Research Execution | Research Execution | Codex can process a structured research plan and produce findings in a sandboxed environment. The input is well-defined (research plan + scope), and the output is structured (findings artifact). |
| Draft Writing | Draft Writing | Codex can generate a draft from structured inputs (scope + research findings + format requirements). The task is self-contained and produces a single artifact. |

## What Codex Should NOT Own

| Concern | Why |
|---|---|
| Orchestration | Codex does not maintain state across invocations. It cannot manage a multi-stage workflow. |
| State management | Codex does not read or write the Task Object. The coordinator handles state updates based on Codex output. |
| Review judgment | Review requires evaluating quality against criteria, comparing against scope, and producing structured findings. This needs the review-checklist skill and access to multiple artifacts. Codex's single-task model is too narrow. |
| Approval decisions | Approval is a human action. Codex cannot participate. |
| Decomposition | Decomposition requires interpreting ambiguous user goals and making scoping decisions. This is better handled interactively (PM agent via OpenClaw or Claude Code). |
| Escalation handling | Codex cannot interact with humans during execution. Escalation requires human-in-the-loop. |

## Best Use Cases in Detail

### Research Execution via Codex

**Input package construction:** The coordinator reads the research plan artifact from disk and inlines its content into the input package. Codex receives the full JSON object, not a file path — Codex has no access to the workspace filesystem.

**Input package:**
```json
{
  "task_id": "task_01HX...",
  "stage": "Research Execution",
  "research_plan": {
    "_note": "Inlined from state/tasks/{task_id}_research-planning_plan_v1.json by the coordinator",
    "questions": ["What are the tradeoffs between token bucket and sliding window?", "What HTTP headers are standard for rate limiting?"],
    "source_types": ["technical documentation", "RFC specifications", "industry blog posts"],
    "evaluation_criteria": "Relevance to public API rate limiting, recency (last 3 years), technical depth"
  },
  "scope": "Rate limiting strategy for public API endpoints",
  "constraints": ["Focus on algorithms applicable to HTTP APIs", "Include at least 3 sources per question"],
  "output_format": "Structured findings JSON with questions, findings, sources, and confidence levels"
}
```

**Expected output:**
```json
{
  "task_id": "task_01HX...",
  "stage": "Research Execution",
  "status": "complete",
  "findings": [
    {
      "question": "What are the tradeoffs between token bucket and sliding window?",
      "findings": "Token bucket allows burst traffic, simpler to implement...",
      "sources": ["RFC 6585", "Stripe API docs", "Cloudflare blog 2024"],
      "confidence": "high"
    }
  ],
  "open_questions": [],
  "risks": []
}
```

### Draft Writing via Codex

**Input package:**
```json
{
  "task_id": "task_01HX...",
  "stage": "Draft Writing",
  "scope": "Rate limiting strategy, algorithm selection, configuration, error responses, client retry guidance",
  "research_findings_path": "state/tasks/task_01HX..._research-execution_findings_v1.json",
  "deliverable_type": "specification",
  "constraints": ["2000-4000 words", "Must include per-client and per-endpoint limits", "Must document HTTP 429 response format"],
  "completion_criteria": ["Covers algorithm, configuration, error responses, retry guidance", "Includes per-client and per-endpoint support"]
}
```

**Expected output:** A markdown document matching the deliverable_type specification, plus a status object:
```json
{
  "task_id": "task_01HX...",
  "stage": "Draft Writing",
  "status": "complete",
  "artifact_path": "draft_v1.md",
  "word_count": 3200,
  "open_questions": [],
  "risks": []
}
```

## Runtime Caveats

1. **No persistent state.** Codex does not retain state between invocations. All context must be provided in the input package.
2. **No internet access (some configurations).** Codex may run in a sandboxed environment without network access. Research Execution may be limited to reasoning over provided materials rather than live web research.
3. **Timeout limits.** Codex tasks have execution time limits. Large drafts or extensive research may need to be broken into sub-tasks.
4. **No interactive input.** Codex cannot ask clarifying questions during execution. All ambiguity must be resolved before the Codex task is launched.
5. **Output parsing required.** The coordinator must parse Codex output and map it to the appropriate artifact format and Task Object update.

## Fallback Strategy

If Codex fails or is unavailable:

1. **First fallback**: Route the task to an OpenClaw agent session with the same inputs. The agent session has the same skill procedures and can produce the same output format.
2. **Second fallback**: Route to a Claude Code interactive session where a human can guide the execution.
3. **Failure recording**: Log the Codex failure in the Task Object (increment retry_count) and include the failure details in the Handoff Payload's escalation_note.

The coordinator should not silently switch runtimes. The Task Object should record which runtime was used for each stage.
