You are about to set up the memory system for this project from scratch.
Your goal is to create a lean, high-signal CLAUDE.md and a set of
supporting files using Progressive Disclosure.

## PHASE 1 — Explore (use Plan Mode, do NOT write any files yet)

Silently explore the codebase. Specifically:
- Read package.json / pyproject.toml / go.mod / Cargo.toml (whichever exists)
- Read README.md if present
- List top-level directories and infer the project structure
- Identify: language/runtime, test framework, build/lint commands, key entry points
- Note anything unusual or non-obvious (monorepo? multiple services? custom scripts?)

## PHASE 2 — Interview me

Use the AskUserQuestion tool to ask me the following, ONE AT A TIME:

1. What is the purpose of this project? (WHY it exists)
2. What are the main components / services / packages? (WHAT it is)
3. What commands are needed to build, test, and run? (HOW to work on it)
4. Are there conventions I care about that Claude wouldn't infer from the code?
   (branch naming, PR rules, preferred libraries, things to avoid)
5. Are there recurring workflows I'll run daily? (deploy, migration, codegen, etc.)
6. What would break if Claude didn't know about it?

Do NOT ask obvious questions. Stop interviewing when you have enough to write
a complete, useful CLAUDE.md. Then summarize what you've collected and ask
for my approval before writing anything.

## PHASE 3 — Create the file structure

Create the following structure. Follow ALL constraints below.

### File: CLAUDE.md (project root)

CONSTRAINTS — non-negotiable:
- Target: 50–100 lines MAX. Shorter is better.
- Every line must be universally applicable to every session.
- Format: WHY → WHAT → HOW. Use markdown headers and bullets.
- Include: build/test/run commands, non-obvious conventions, repo layout summary.
- Exclude: code style rules (belongs in linter), detailed API docs, anything
  Claude can infer by reading the code, self-evident practices.
- For sections that only apply sometimes (testing, deployment, database),
  wrap them in: <important if="you are [specific condition]"> ... </important>
- Use @path imports for any content longer than 5–6 lines.
- Add a comment at the top (HTML comment) for maintainers:
  <!-- Keep this file under 100 lines. Move details to agent_docs/. -->

### Directory: agent_docs/

Create one markdown file per topic that was too detailed for CLAUDE.md.
Name files clearly: building.md, testing.md, architecture.md, deployment.md, etc.

Rules for agent_docs/ files:
- Use file:line references instead of copy-pasting code snippets.
  (e.g., "See src/server.ts:42 for the middleware chain")
- Each file should answer ONE question a developer would ask.
- Keep each file under 80 lines.

In CLAUDE.md, add a section like:
  ## Reference docs (read only when relevant)
  - @agent_docs/building.md — how to build and run locally
  - @agent_docs/testing.md — test setup and conventions
  (etc.)

### File: CLAUDE.local.md (if I mentioned personal preferences)

Add to .gitignore. Personal sandbox URLs, local env overrides, personal shortcuts.

## PHASE 4 — Review and finalize

After writing all files:
1. Show me a summary of what was created and why each section exists.
2. Ask: "Is there anything that should be removed, moved, or added?"
3. Apply my feedback, then commit with message:
   "chore: add CLAUDE.md memory system"