# Document Template

Template for deliverable documents produced during Draft Writing. Adapt the structure based on `deliverable_type`.

---

## {Title}

**Task ID**: {task_id}
**Scenario**: {scenario_type}
**Deliverable Type**: {deliverable_type}
**Version**: v{n}
**Date**: {date}

---

### 1. Overview

{Brief summary of what this document covers and its purpose. Derived from user_goal and scope.}

### 2. Background

{Context necessary to understand the deliverable. Sourced from research findings.}

### 3. {Section per Scope Item}

{One or more sections covering each item defined in scope. Each section should:
- Address a specific scope item.
- Incorporate relevant research findings.
- Provide sufficient detail for the target audience.
}

### 4. {Additional Sections as Needed}

{Structure depends on deliverable_type:
- **Specification**: Parameters, Configuration, Error Handling
- **Report**: Findings, Analysis, Recommendations
- **Proposal**: Approach, Timeline, Resources, Risks
}

### 5. Constraints and Limitations

{Document any constraints that bound this deliverable (from Task Object constraints). Note any limitations due to research gaps or scope boundaries.}

### 6. References

{Sources used, mapped from research findings. Format: [Source Name] — Description.}

---

## Deliverable Type Variations

### Specification
1. Overview
2. Background / Problem Statement
3. Proposed Solution
4. Technical Details (per scope item)
5. Configuration / Parameters
6. Error Handling
7. Appendix

### Report
1. Executive Summary
2. Background
3. Findings
4. Analysis
5. Recommendations
6. References

### Proposal
1. Executive Summary
2. Problem Statement
3. Proposed Approach
4. Scope and Deliverables
5. Timeline
6. Resources
7. Risks and Mitigations
8. Budget (if applicable)

---

## Usage Notes

- The document title should match the Task Object `title`.
- Version number must match the artifact version in the file name.
- Sections should map to scope items — if a scope item has no section, it is not covered.
- Research findings should be attributed (not copied without context).
- The document must meet all `constraints` from the Task Object.
