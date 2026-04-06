# Example: proposal-draft End-to-End Walkthrough

A concise walkthrough of the `proposal-draft` scenario using the rate limiting specification request.

## Request

A user submits: "Write a technical specification for rate limiting on our public API endpoints. Cover algorithm selection, per-client/endpoint configuration, HTTP 429 error responses, and client retry guidance. 2000-4000 words. High priority."

## Stage-by-Stage

### 1. Intake → PM Agent

PM creates the Task Object. `user_goal` stored verbatim. `scenario_type: proposal-draft`, `deliverable_type: specification`, `priority: high`.

### 2. Decomposition → PM Agent

PM invokes **request-decomposition**:
- **scope**: algorithm selection, configuration, error responses, client retry guidance
- **out_of_scope**: internal rate limiting, auth, vendor selection
- **constraints**: 2000-4000 words, HTTP 429, per-client + per-endpoint
- **completion_criteria**: 5 specific evaluable conditions

PM hands off to Research Agent with `action_required`: research algorithms, headers, retry best practices.

### 3. Research Planning → Research Agent

Research invokes **research-planning**:
- RQ1: Algorithm tradeoffs (token bucket vs sliding window vs fixed window)
- RQ2: Standard HTTP rate limit headers
- RQ3: Client retry strategies

### 4. Research Execution → Research Agent

Research executes the plan:
- RQ1: Token bucket recommended (burst tolerance, simplicity). Sources: RFC 6585, Stripe, Cloudflare.
- RQ2: RateLimit-Limit/Remaining/Reset headers (IETF draft), Retry-After (RFC 7231).
- RQ3: Exponential backoff with jitter. Respect Retry-After.

Research hands off to Writer with findings artifact.

### 5. Draft Writing → Writer Agent

Writer invokes **draft-writing**:
- Produces 3100-word specification with sections: Overview, Algorithm Selection, Configuration, Error Responses, Client Retry Guidance, Appendix.
- Sets `current_status: needs_review`.
- Hands off to Reviewer.

### 6. Review → Reviewer Agent

Reviewer invokes **review-checklist**:
- **Blocker**: Client retry section missing Retry-After header interaction.
- **Minor**: "rate" and "throughput" used interchangeably.
- **Verdict**: `revision_required`
- **Revision instructions**: "1. Add Retry-After handling. 2. Standardize on 'request rate'."
- `review_status → revision_required`

### 7. Revision → Writer Agent

Writer applies revisions:
- Adds Retry-After subsection to Client Retry Guidance.
- Standardizes terminology to "request rate".
- Produces draft v2 (3350 words).
- Hands off to Reviewer for re-review.

### 6 (re-review) → Reviewer Agent

Reviewer re-evaluates:
- Retry-After section present and correct. ✓
- Terminology consistent. ✓
- **Verdict**: `accepted`
- `review_status → accepted`
- Hands off to Executor.

### 8. Finalization → Executor Agent

Executor:
- Verifies `review_status: accepted`. ✓
- Verifies all 7 artifacts exist on disk. ✓
- Assembles Final Package with deliverable, artifacts, review history, metadata.
- Sets `approval_status: pending_approval`.

### 9. Human Approval → Human

Human receives Final Package:
- Reads the specification (draft v2).
- Reviews execution trace: 1 revision cycle, no escalations.
- **Decision**: Approved.
- `approval_status → approved`, `approved_by: Human`, `approval_timestamp` recorded.

### 10. Close → Executor Agent

Executor:
- Sets `current_stage: Close`, `current_status: closed`.
- Task is terminal.

## Result

| Field | Final Value |
|---|---|
| current_stage | Close |
| current_status | closed |
| review_status | accepted |
| approval_status | approved |
| total stages executed | 11 (10 + 1 re-review) |
| total revisions | 1 |
| escalations | 0 |
| artifacts | 7 files |

## Key Observations

1. **Review/approval separation worked**: Reviewer flagged a blocker (missing content). After revision, Reviewer accepted. Separately, the human approved the final output. Different stages, different actors, different fields.

2. **Handoff quality preserved context**: The Writer received specific revision instructions. No context was lost between Review and Revision.

3. **State was traceable throughout**: At every stage, the Task Object showed the current stage, status, agent, and latest artifact.

4. **Structured review produced actionable feedback**: The blocker finding had a specific description and recommendation. The Writer knew exactly what to fix.
