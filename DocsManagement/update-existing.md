You are doing a documentation maintenance pass on this project.
Work in Plan Mode first. Do NOT modify any files until I approve your report.

## PHASE 1 — Audit (read everything, write nothing)

Read and analyze ALL of the following that exist:
- CLAUDE.md (root and any subdirectories)
- CLAUDE.local.md
- .claude/CLAUDE.md
- .claude/rules/*.md
- PLAN.md
- agent_docs/*.md (or any similar docs folder referenced with @imports)
- ~/.claude/CLAUDE.md (user-level, if accessible)

For each file, identify:
A) Lines that are stale or no longer accurate
B) Lines that are NOT universally applicable (only relevant for specific tasks)
C) Instructions so vague they give Claude no clear signal
   ("write clean code", "be careful", "follow best practices")
D) Code style rules that belong in a linter, not here
E) Content repeated across multiple files
F) Sections that exceed 5-6 lines and could be moved to agent_docs/
G) Missing critical info: build commands, test commands, non-obvious conventions

Run these maintenance checks as part of the audit:

### PLAN.md UPDATE
- Which phase deliverables can be marked done based on what exists in the codebase?
- Are there new open decisions that emerged during recent work?
- Should the current phase change?
- Are any risks from the register resolved, worsened, or replaced by new ones?

### CLAUDE.md HEALTH CHECK
- Are any commands outdated? (check package.json / Makefile / scripts/)
- Are there new non-obvious conventions that emerged from how the code is structured?
- Is the file still under 100 lines (target 50-80)?
- What should move to agent_docs/ if it is too long?
- Are there missing <important if> tags for recurring task types?
- Is the project layout section still accurate given current folders?

### agent_docs/ ACCURACY CHECK
For each file in agent_docs/, check if it matches current reality:
- architecture.md: do ADRs reflect decisions actually implemented?
- development.md: are setup steps and env vars still correct?
- testing.md: does it match how tests are actually structured now?
- workflows.md: are there new recurring workflows not yet captured?

### DETECT DOCUMENTATION DRIFT
Compare documentation claims against the actual codebase structure.
Flag contradictions with file:line references to the source of truth.
Ask me to describe recent changes if needed before drawing conclusions.

## PHASE 2 — Present the maintenance report

Before changing anything, show me a structured report:

## Documentation Maintenance Report

### PLAN.md
- Mark done: [list]
- New open decisions: [list]
- Phase change: [yes/no and why]

### CLAUDE.md
- Current state: [X lines, ~Y tokens]
- Remove: [line/section] - reason
- Move to agent_docs/: [line/section] -> suggested filename
- Wrap with <important if>: [section] -> suggested condition
- Fix: [line] -> suggested replacement
- Add: [what is missing and why]
- Outdated: [line -> fix]
- Should move to agent_docs/: [section -> file]
- Missing <important if>: [description]

### agent_docs/
- [filename]: [what is stale or missing]

### Drift detected
- [doc claim] contradicts [file:line] - suggested fix

Then ask: "Should I proceed with these changes?"

## PHASE 3 — Apply changes

Only after my approval:

1. Rewrite CLAUDE.md applying all approved changes.
   - Keep it under 100 lines (target 50-80).
   - Replace long sections with @agent_docs/filename.md imports.
   - Wrap conditional sections in <important if="..."> tags.
   - Ensure top comment exists: <!-- Keep under 100 lines. Details in agent_docs/. -->

2. Create or update PLAN.md and agent_docs/ files:
   - Keep one file per topic (architecture.md, development.md, testing.md, workflows.md, etc.).
   - Use file:line references instead of copy-pasted code.
   - Keep each file <= 80 lines.

3. Update .claude/rules/ if path-specific rules exist:
   - Add YAML frontmatter with paths: field for rules that only apply to
     specific file types (e.g., src/api/**/*.ts).

4. If CLAUDE.local.md does not exist but personal preferences are mentioned,
   create it and add it to .gitignore.

## PHASE 4 — Verify

After all changes:
1. Run /memory and confirm all files are visible.
2. Show the final CLAUDE.md in full.
3. List all files created/modified with line counts.
4. Ask: "Should I commit these changes?"

If yes, commit with:
  "docs: sync documentation with current project state - [brief 5-word summary]"