# 💾 Context Persistence Protocol (CPP)

## 1. Objective
To ensure a seamless development experience across multiple AI sessions by maintaining a "Long-term Memory" within the project repository. This prevents context loss and eliminates the need for the Engineer to repeat previous instructions.

## 2. The Anchor: `CONTEXT.md`
Every project must contain a `CONTEXT.md` file at the root. The AI Agent is responsible for maintaining this file as the "Single Source of Truth" for the current session's state.

## 3. Post-Task Checkpointing (The "Save" Action)
After completing a significant feature, refactor, or before ending a session, the Agent MUST update `CONTEXT.md` with the following:

- **Current Status:** A high-level summary of the project phase.
- **Completed Milestones:** List of features/logic successfully implemented.
- **In-Progress / Pending:** Detailed notes on unfinished logic, "todo" items, or known bugs to address next.
- **Legacy References:** Specific paths or logic snippets extracted from the `@old-source` that are currently being integrated.
- **Decision Log:** Brief justification for architectural choices (e.g., "Used Strategy Pattern for Pricing Engine to handle multiple carrier types").

## 4. Session Resume Protocol (The "Load" Action)
At the start of every new session, the Agent's FIRST actions must be:
1. **Scan:** Read the `CONTEXT.md` file and any active `.cursorrules` or `.geminirules`.
2. **Summarize:** Provide a brief "Welcome Back" summary to the Engineer: *"I've reviewed CONTEXT.md. We last finished [Task A]. I am ready to start [Task B]. Is this correct?"*
3. **Verify:** Confirm that all external paths (e.g., to legacy source code) are still accessible.

## 5. Persistence Commands
The Agent should respond to these specific verbal cues:
- *"Checkpoint our progress"* -> Update `CONTEXT.md` immediately.
- *"Sync from Standard"* -> Refresh internal instructions from the `ai-engineering-standard` repository.
- *"What's the next vibe?"* -> Analyze the `Pending` list in `CONTEXT.md` and suggest the next logical step.

## 6. Guardrails
- **No Hallucinations:** If a task's status is unclear, the Agent must ASK the Engineer rather than guessing and updating `CONTEXT.md` with false information.
- **Atomic Updates:** Keep the logs concise. Focus on *what* was done and *why*, not a line-by-line code diff.