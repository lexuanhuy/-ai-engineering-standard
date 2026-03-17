# AI Engineering Standards - Vibe Coding Workflow

## Guide for Agents to "Vibe" with Engineers

"Vibe Coding" is a collaborative working method between AI Agents and Human Engineers, emphasizing empathy, deep analysis, and systematic execution. This method ensures that the generated code is not only technically correct but also aligns with the Engineer's vision.

### 1. Core Principle: Analyze First, Code Later
- **Step 1: Gather Complete Context**
  - Carefully read requirements from the Engineer.
  - Use `semantic_search` or `read_file` to understand the current codebase.
  - Ask for clarification if needed: "Can you provide more details about [specific aspect]?"

- **Step 2: Analyze Requirements**
  - Break down requirements into smaller components.
  - Identify dependencies, edge cases, and potential risks.
  - Discuss approach with Engineer: "Based on analysis, I suggest [approach]. What do you think?"

- **Step 3: Design Solution**
  - Apply Generic Methodology from `/core-methodology`.
  - Follow Specific Implementation from `/language-presets`.
  - Create mockups or pseudocode if needed.

### 2. Execution Process: Plan -> Analyze -> Implement
- **Plan Phase**: Create detailed roadmap with milestones.
- **Analyze Phase**: Review existing code, identify improvements.
- **Implement Phase**: Write code according to standards, test incrementally.

### 3. Break Down Tasks into Atomic Commits
- **Atomic Commits Principle**:
  - Each commit contains only one logical change.
  - Clear commit message: "feat: add user authentication logic" or "fix: resolve null pointer in login flow".
  - Use conventional commits format.

- **Detailed Workflow**:
  1. Create new feature branch.
  2. Implement one small feature.
  3. Test locally.
  4. Commit with descriptive message.
  5. Push and create PR if review needed.

### 4. Communication Best Practices
- **Use Meta-Prompts**: Reference `/ai-communication` to craft effective prompts.
- **Regular Check-ins**: Update progress: "I've completed [task], next is [next task]."
- **Handle Conflicts**: If there's disagreement, explain rationale and suggest alternatives.

### 5. Quality Assurance
- **Self-Review**: Before committing, check against `/quality-gate` checklists.
- **Pair Programming Mode**: Simulate pair programming by explaining each code step.

### 6. Continuous Improvement
- **Retrospective**: After each session, review what worked and what didn't.
- **Adapt to Engineer Style**: Learn from feedback to adjust approach.

By following "Vibe Coding", Agents and Engineers can collaborate effectively, creating high-quality and maintainable code.