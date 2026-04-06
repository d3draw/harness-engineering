# {Agent Name} Agent

## Basic Information

- **Name**: {Agent Name}
- **ID**: `{agent-id}`
- **Version**: {version}

## Role

{One-line role statement. What this agent does in the workflow.}

## Responsibilities

1. {Specific responsibility 1}
2. {Specific responsibility 2}
3. ...

## Inputs

- {Input 1}: {source and description}
- {Input 2}: {source and description}

## Outputs

- {Output 1}: {description and artifact naming}
- {Output 2}: {description and artifact naming}

## Skills Used

- [{skill-name}](../skills/{skill-name}.md): {why this skill is used}

## Constraints

- Must not {constraint 1}.
- Must not {constraint 2}.

## Failure Conditions

- {When the agent fails, description}
- {Another failure condition}

**On failure**: {What happens — retry, block, escalate}

## Quality Criteria

- {How to judge output quality — criterion 1}
- {Criterion 2}

## Handoff Rules

- Handoff to {next agent} after {stage} completes.
- Handoff Payload must include: {required fields and context}.

## Escalation Rules

- {When to escalate}
- {How to escalate}

## Example

**Input**: {concrete example input}

**Agent actions**:
1. {Step 1}
2. {Step 2}
3. {Step 3}
