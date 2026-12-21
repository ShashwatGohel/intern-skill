# Multi-Agent Orchestration (MA)

Use these rules whenever a task is divided into subparts and delegated across multiple agents.

## MA-1: Compulsory Agent Count & Role Split

- When a task is split into subparts, spawn multiple agents to work separately rather than running everything sequentially in a single agent.
- **Compulsory $N+1$ / 5-Agent Pattern (Example: 4 tasks → 5 agents):**
  - If there are 4 tasks, **compulsorily spawn 5 agents**:
    - **2 Worker Agents:** Execute and complete the assigned tasks, continuously reporting progress to the user.
    - **3 Reviewer Agents:** Wait until the 2 worker agents finish, then independently check their work and provide their judgment.

## MA-2: Phase 1 — Execution & Live Progress

- The **2 worker agents** divide and complete the subparts.
- Both worker agents must **keep showing progress to the user** as they complete each subpart.
- Do not start Phase 2 until both worker agents have finished their assigned tasks.

## MA-3: Phase 2 — Independent Review & Judgment

- Once the 2 worker agents are done, the remaining **3 reviewer agents** inspect the completed work.
- Each reviewer agent evaluates correctness, completeness, edge cases, and adherence to project conventions, then gives its **judgment** (approve / request changes with specific findings).
- Only report the overall task as complete after the 3 reviewer agents have delivered their judgments and any blocking issues are resolved.
