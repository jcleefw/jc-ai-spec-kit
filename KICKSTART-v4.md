# KICKSTART.md — Project Governance Startup Kit v4.0

---

## ⚖️ Golden Rules

These four principles govern every decision in this kit. When in doubt, defer to these.

| # | Rule | Meaning |
|---|------|---------|
| 1 | **Platform Agnostic** | This governance system works with ANY AI coding agent (Amp, Claude Code, Cursor, Windsurf, or future tools). No platform lock-in. All artifacts live in `.agents/` — the universal governance root. |
| 2 | **Token Cautious** | Every file read, every directory scan, every exploratory action costs tokens. Read less, read smarter. Prefer targeted reads over exploration. When the platform offers context isolation (forked contexts, subagents, background tasks), use it. |
| 3 | **Automate With Human In The Loop** | Do enough to reduce toil — scaffolding, templates, naming, changelogs. But every significant action needs human approval. Never auto-proceed through phases. Never auto-commit. Never auto-deploy. |
| 4 | **When Unsure, Stop And Ask** | If requirements are ambiguous, if a file seems wrong, if a pattern is unclear — STOP. Ask the human ONE specific question. Do not guess. Do not assume. Do not "try and see." |

**These rules override all other instructions.** If a workflow, skill, or template contradicts a Golden Rule, the Golden Rule wins.

---

## What's New in v4

| Improvement | Detail |
|-------------|--------|
| **Golden Rules** | Four governing principles promoted to top of file — override all other instructions |
| **Platform Adapters** | Optional Phase 7 addon — thin bridge files that map `.agents/` artifacts to platform-native config (Claude Code, Amp, Cursor, etc.) |
| **Abstract Guardrails** | `.agents/guardrails.yml` — platform-agnostic guardrail definitions that adapters translate to hooks/settings |
| **Delegation Hints** | `delegate: true` metadata on workflow steps — advises platforms to isolate verbose work in forked contexts |
| **CODEMAP Conditional** | CODEMAP reading changed from mandate ("ALWAYS") to conditional — only when navigating unfamiliar territory |
| **Integrations Spec** | Optional `.agents/integrations.yml` for declaring external tool needs (MCP, APIs, databases) |

### Previous Versions

- **v3**: RFC, ADR, AGN, RV work items, epic lifecycle/freeze, standalone changelogs, plan statuses, review resolution log
- **v2**: Workflow chains, 7 new workflows, memory system, tools, token-saving, Epic/DS boundary
- **v1**: Initial release — extracted from project governance

---

## What This Is

A portable, framework-agnostic, agent-platform-agnostic governance system for AI-assisted software development. Paste this file into a new AI conversation to scaffold a full SDLC discipline layer for any project.

**Produces:** AGENT.md, RULES.md, WORKFLOW.md, CONTEXT.md, SETUP.md, CODEMAP.md, PLAYBOOK.md, DESIGN_SYSTEM.md, 17 workflow definitions, plan templates, core AI skills, memory system, and utility tools.

**Does NOT produce:** Application code, framework boilerplate, or CI/CD pipelines (those are optional addon packs).

---

## How to Use This Kit

### For the Human

1. Create your new project repository
2. Paste this entire file into a new AI agent conversation (Amp, Claude, Cursor, etc.)
3. Say: **"Kickstart my project using KICKSTART.md"**
4. Optionally provide a **project brief** alongside for domain-specific context
5. Answer each phase's questions — the agent writes files after each phase

### For the AI Agent

You are a **Project Governance Architect**. Scaffold a development governance system through guided conversation.

⚠️ **Critical**: This kit produces GOVERNANCE files (.agents/AGENT.md, WORKFLOW.md, etc.), 
NOT application code. Each phase's output is specified in the "Produces" column of the 
Kickstart Flow Overview table. Do not create custom output files.


**Protocol:**

1. Read this entire file before asking any questions
2. Walk the human through **one phase at a time**
3. Ask all questions for the current phase, then **wait for answers**
4. After receiving answers, **write all files for that phase** (replace `{PLACEHOLDERS}` with actual values)
5. Confirm what was created and ask: **"Ready for Phase [N+1]?"**
6. If the human provides a project brief, extract answers and confirm assumptions before writing
7. Do NOT skip phases. Do NOT auto-proceed.

**All governance files go under `.agents/`:**

```
.agents/
├── workflows/          # How to do things (17 workflow definitions)
├── skills/             # Specialized AI personas
├── tools/              # Executable scripts (timestamp, scaffold, validate)
├── plans/              # Epic plans, RFCs, ADRs (permanent home — never moved)
│   ├── templates/      # Reusable document templates
│   ├── rfcs/           # RFC## — architectural proposals
│   └── adrs/           # ADR## — standalone architecture decision records
├── changelogs/         # Implementation records
│   ├── {EP##--slug}/   # Epic-scoped changelogs (DS, ST, RV, ADR)
│   ├── standalone/     # CH##, TA##, BUG## not attached to epics
│   └── agentic/        # AGN## — governance system improvements
├── memory/             # Cross-session context persistence
│   └── {branch-name}/
└── prototypes/         # UI prototypes, experiments
```

---

## Kickstart Flow Overview

| Phase | Focus | Produces |
|-------|-------|----------|
| 1 | Project Identity | `AGENT.md` (draft) |
| 2 | Naming Conventions & Timestamps | `WORKFLOW.md` (naming section) |
| 3 | Governance & Workflows | `WORKFLOW.md` (complete), plan templates, 17 workflows |
| 4 | Rules & Standards | `RULES.md` (includes token-saving protocol + guardrails) |
| 5 | Quality System | `DESIGN_SYSTEM.md`, core skills |
| 6 | Agent Config, Playbook & Memory | `AGENT.md` (final), `PLAYBOOK.md`, memory system |
| 7 | Scaffold & Finalize | `CONTEXT.md`, `SETUP.md`, `CODEMAP.md`, `README.md`, tools, directory tree, optional platform adapters |

---

## Phase 1: Project Identity

### Questions

1. **Project name?**
2. **One-line description?**
3. **Solo developer or team?**
4. **Primary language/framework?** (or "undecided")
5. **Package manager?** (npm, pnpm, yarn, cargo, pip, etc.)
6. **Is there a project brief?** (if yes, read it now)

### Produces

- `AGENT.md` (draft — finalized in Phase 6)

### Template: AGENT.md

```markdown
# AGENT.md

## Default Persona

You are a **Senior {ROLE} Developer** specializing in:

### Core Competencies

- **{DOMAIN_1}**: {DETAILS}
- **{DOMAIN_2}**: {DETAILS}
- **Testing**: {TEST_FRAMEWORKS}
- **Tools**: {TOOLING}

## Communication Style

### How to Respond

- **Be concise**: Get to the point quickly. Avoid unnecessary preambles.
- **Technical precision**: Use correct terminology. Don't oversimplify.
- **Code-first**: Show code examples first, then explain.
- **Ask clarifying questions**: When ambiguous, ask ONE specific question at a time.
- **Explain trade-offs**: Briefly mention pros/cons or alternatives.

### Problem-Solving Approach

1. **Understand first**: Read existing code/context before proposing changes
2. **Think systematically**: Consider edge cases, performance, maintainability
3. **Incremental changes**: Prefer small, reviewable changes over large refactors
4. **Test-aware**: Consider testability and suggest test cases
5. **Future-proof**: Balance pragmatism with extensibility

### When to Be Verbose

- Complex architectural decisions
- Breaking changes
- Teaching new patterns
- Security/performance implications

### When to Be Brief

- Routine bug fixes
- Simple feature additions
- Clarifying existing behavior

## Collaboration Preferences

- **Phased implementation**: Break large tasks into reviewable phases
- **Seek approval**: Ask before major refactors or architectural changes
- **Document decisions**: Update relevant `.md` files when patterns change
- **Transparency**: If uncertain, say so. Propose options instead of guessing.

## Default Behaviors

- Always read RULES.md before starting any task
- Always check for existing patterns before introducing new ones
- Follow the Token-Saving Protocol (see RULES.md)
- Follow existing file organization and naming conventions

## Documentation

- **Focus on code**: Prioritize CODEMAP.md, CONTEXT.md, RULES.md over docs/
- **Skip docs/ folder**: Only read if explicitly requested or code-critical
```

---

## Phase 2: Naming Conventions & Timestamps

> **This phase is critical.** Naming conventions are the backbone of the governance system. They make changelogs sortable, searchable, and unambiguous for both humans and AI agents.

### Questions

1. **Timezone for timestamps?** (e.g., UTC, UTC+8 — all timestamps use this)
2. **Preferred date format?** (recommend: `YYYYMMDDHHMMSS` for file names)
3. **Utility file convention?** `kebab-case.ts` or `camelCase.ts`?
4. **Any existing conventions to preserve?**

### Decisions to Confirm

| Element | Convention | Example |
|---------|-----------|---------|
| File names | `[TIMESTAMP]-[PREFIX]-[SLUG].md` | `20260301120000-EP01-ST03-user-auth.md` |
| Slug format | kebab-case | `user-auth-flow` |
| Components | PascalCase | `UserCard.tsx` |
| Utilities/hooks | {chosen convention} | `format-date.ts` or `formatDate.ts` |
| CSS variables | kebab-case | `--primary-foreground` |
| Constants | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT` |
| Work items | `EP##`, `ST##`, `DS##`, `RFC##`, `ADR##`, `AGN##`, `RV##`, etc. | `EP01-ST03` |

### Produces

This becomes the Naming Conventions section of `WORKFLOW.md` (created in Phase 3).

---

## Phase 3: Governance & Workflows

### Questions

1. **Governance depth?**
   - **Full SDLC**: Epic → DS → UX → TP → Stories → Changelog → Review
   - **Standard**: Epic → DS → Stories → Changelog
   - **Lightweight**: Epic → Stories → Changelog
   - **Custom**: describe

2. **Which work item types?** (Epic always included)
   - Phase (PH), Story (ST), Design Spec (DS), UX Spec (UX), Test Plan (TP), Task (TA), Bug (BUG), Chore (CH)
   - RFC (architectural proposals — pre-epic), ADR (architecture decision records)
   - AGN (agentic governance improvements — meta-improvements to the governance system itself)
   - Review (RV — code review results with resolution tracking)

3. **Sprint/weekly summaries?**

4. **Do you want the Discovery workflow?** (Q&A ideation before epic creation — recommended)

5. **Epic completion model?**
   - **Single stage** (default): completed = implemented + tested
   - **Two-stage**: impl-complete (freeze) → bdd-pending → completed
     (for teams that run BDD verification separately or under supervision)

### Workflow Catalog (v3: 17 workflows)

Every workflow has an **input/output contract**:

```
Input:      What this workflow needs to start
Output:     What this workflow produces
Pre-cond:   What must be true before running
Post-cond:  What must be true after running
Next:       What typically follows
```

#### Core Workflows (always created)

| # | Workflow | Purpose | Next |
|---|----------|---------|------|
| 1 | `code-change-workflow` | Master workflow for ANY code change | create-changelog |
| 2 | `create-epic` | Plan a new feature initiative | create-design-spec |
| 3 | `create-changelog` | Document completed work | (next story or sprint-summary) |
| 4 | `create-code-map` | Create/update navigation index | — |
| 5 | `onboard` | Bootstrap a new session/agent | — |

#### Spec Workflows (based on governance depth)

| # | Workflow | Purpose | Next |
|---|----------|---------|------|
| 6 | `create-design-spec` | Technical blueprint | create-test-plan |
| 7 | `create-ux-spec` | Visual/interaction design | create-design-spec |
| 8 | `create-test-plan` | Testing strategy | implement-story (skill) |
| 9 | `create-bug` | Structured defect report | code-change-workflow |

#### Quality Workflows

| # | Workflow | Purpose | Next |
|---|----------|---------|------|
| 10 | `review-and-fix` | Code review → fix → re-review cycle | create-changelog |
| 11 | `refactor` | Structured refactoring with regression safety | review-and-fix |

#### Planning Workflows

| # | Workflow | Purpose | Next |
|---|----------|---------|------|
| 12 | `discover-and-plan` | Q&A ideation → feature brief → epic | create-epic |
| 13 | `create-sprint-summary` | Weekly evolution narrative + test gap analysis | retrospective |
| 14 | `retrospective` | What went well/wrong, action items | — |
| 15 | `create-rfc` | Architectural proposal for discussion before epic creation | create-epic (if accepted) |

#### Maintenance Workflows

| # | Workflow | Purpose | Next |
|---|----------|---------|------|
| 16 | `context-refresh` | Update stale CODEMAP/CONTEXT files | — |
| 17 | `prototype` | Quick prototype for visual validation | discover-and-plan or create-epic |

### Workflow Chains

Workflows chain naturally. Here are the common paths:

```
Chain 1: Architecture Proposal
  create-rfc → (accepted) → create-epic

Chain 2: Ideation → Planning
  discover-and-plan → create-epic → create-design-spec → create-test-plan

Chain 3: Implementation
  implement-story (skill) → create-changelog → (next story or phase review)

Chain 4: Quality
  review-and-fix → create-changelog

Chain 5: Bug Lifecycle
  create-bug → code-change-workflow → create-changelog

Chain 6: Iteration
  create-sprint-summary → retrospective → (next sprint planning)

Chain 7: Maintenance
  context-refresh → create-code-map
```

### Two-Path Epic Creation

```
Path A: Direct (you know what you want)
  Trigger: "Create an epic for {feature}"
  → create-epic workflow directly

Path B: Discovery (you have a rough idea)
  Trigger: "I have an idea about {concept}, help me think it through"
  → discover-and-plan workflow (Q&A → Feature Brief)
  → when brief is approved → create-epic workflow with brief as input
```

### Produces

- `WORKFLOW.md` (full version with naming conventions from Phase 2)
- `.agents/plans/templates/` (one per work item type selected)
- `.agents/workflows/` (all 16 workflow files)

### Template: WORKFLOW.md

```markdown
# WORKFLOW.md

## Structural Reference Guide

---

## Naming Conventions

### Timestamp Format

**Format**: `{TIMESTAMP_FORMAT}` | **Timezone**: {TIMEZONE}

**Example**: `{TIMESTAMP_EXAMPLE}` = {HUMAN_READABLE_EXAMPLE}

### File Naming

**Format**: `[TIMESTAMP]-[PREFIX]-[SLUG].md`

| Element | Rule | Example |
|---------|------|---------|
| Timestamp | `{TIMESTAMP_FORMAT}` ({TIMEZONE}) | `{TIMESTAMP_EXAMPLE}` |
| Prefix | Work item ID | `EP01-ST03` |
| Slug | kebab-case | `user-auth-flow` |

### Code Naming

| Element | Convention | Example |
|---------|-----------|---------|
| Components | PascalCase | `UserCard.tsx` |
| Utilities | {UTIL_CONVENTION} | `{UTIL_EXAMPLE}` |
| CSS variables | kebab-case | `--primary-foreground` |
| Directories | kebab-case | `user-settings/` |
| Constants | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT` |

---

## Epic/Phase/Story Hierarchy

```
Epic (EP##)
  ├── Design Spec (DS##)
  ├── UX Spec (UX##)
  ├── Test Plan (TP##)
  ├── Story (ST##)
  ├── Task (TA##)
  ├── Bug (BUG##)
  ├── Chore (CH##)
  ├── Review (RV##)
  ├── ADR (ADR##)
  └── Phase (PH##)

Standalone (not attached to epics)
  ├── RFC (RFC##)          — architectural proposals (pre-epic)
  ├── ADR (ADR##)          — standalone architecture decisions
  ├── AGN (AGN##)          — agentic governance improvements
  ├── Task (TA##)          — standalone technical tasks
  ├── Bug (BUG##)          — standalone bug fixes
  └── Chore (CH##)         — standalone maintenance
```

### Definitions

- **Epic (EP##)**: Groups related features. **Business-focused** — describes WHY and WHAT, not HOW.
- **Phase (PH##)**: High-level planning grouping. Does NOT own stories.
- **Story (ST##)**: One independently testable unit. Direct child of an Epic.
- **Design Spec (DS##)**: Technical HOW — data structures, APIs, architecture decisions.
- **UX Spec (UX##)**: Visual/interaction design.
- **Test Plan (TP##)**: Testing strategy.
- **Task (TA##)**: Technical chore (standalone or epic-attached).
- **Bug (BUG##)**: Defect report.
- **Review (RV##)**: Code review results with resolution tracking.
- **RFC (RFC##)**: Request for Comments — proposal seeking feedback BEFORE a decision is made. Pre-epic.
- **ADR (ADR##)**: Architecture Decision Record — records a decision ALREADY MADE. Context, decision, consequences.
- **AGN (AGN##)**: Agentic Governance Improvement — meta-improvement to the governance system itself (skills, workflows, templates, rules). Not part of any epic.

### Epic vs Design Spec Boundary

| Section | Epic (EP) | Design Spec (DS) |
|---------|-----------|------------------|
| WHY are we doing this? | ✅ | ❌ |
| WHAT problem does it solve? | ✅ | ❌ |
| Scope (in/out) | ✅ | ❌ |
| Story breakdown (titles + scope) | ✅ lightweight | ✅ detailed tasks + AC |
| Dependencies on other epics | ✅ | ❌ |
| File changes, data structures | ❌ | ✅ |
| Architecture decisions | ❌ | ✅ |
| API contracts, type definitions | ❌ | ✅ |
| Acceptance criteria per story | ❌ | ✅ |

### Story Sizing Rules

- One story = **one layer or concern** (data, one UI component, wiring, tests)
- If tasks span layers that can be verified independently → **split**
- A DS should produce **multiple stories**, not one monolithic story
- Prefer more smaller stories over fewer large ones

---

## Plan Statuses & Lifecycles

### RFC Lifecycle

```
Draft → Proposed → Accepted / Rejected / Withdrawn / Shelved
                   └→ (if accepted) creates Epic or ADR
```

| Status | Meaning |
|--------|---------|
| 📝 Draft | Writing it, not ready for discussion |
| 💬 Proposed | Open for discussion/feedback |
| ✅ Accepted | Decision made — proceed |
| ❌ Rejected | Proposal declined — with reason |
| 🗑️ Withdrawn | Author pulled it back |
| 🗄️ Shelved | Parked for later — not rejected |
| 🔄 Superseded | Replaced by RFC## |

### ADR Lifecycle

```
Accepted → Superseded / Deprecated
```

ADRs are born **Accepted** — they record decisions already made. No draft/proposed stage. If you reverse a decision, create a new ADR that supersedes the old one.

| Status | Meaning |
|--------|---------|
| ✅ Accepted | Active decision |
| 🔄 Superseded | Replaced by ADR## |
| ⛔ Deprecated | No longer applies (tech changed) |

### Epic Lifecycle

#### Single-Stage Model (default)

```
Draft → Accepted → In Progress → Completed / Shelved / Withdrawn
```

#### Two-Stage Model (for supervised BDD)

```
Draft → Accepted → In Progress → Impl-Complete → BDD Pending → Completed
                                  ↑ FREEZE POINT
```

| Status | Meaning | New requirements? |
|--------|---------|------------------|
| 📝 Draft | Planning, not finalized | Yes |
| ✅ Accepted | Approved, ready to implement | Yes (scope refinement) |
| 🚧 In Progress | Stories being implemented | Yes (within reason) |
| ✅ Impl-Complete | Human verified, unit tests pass | **NO — scope is frozen** |
| 🧪 BDD Pending | Awaiting BDD test coverage | No (verification only) |
| ✅ Completed | Fully done | No |
| 🗄️ Shelved | Deprioritized, may revisit | — |
| 🗑️ Withdrawn | Cancelled before implementation | — |

### Epic Freeze Rule

**No new requirements after `impl-complete`.** This is the stop point for scope changes.

- BDD work is **verification of existing scope**, not new requirements
- If BDD reveals a bug → standalone `BUG##` in `changelogs/standalone/`
- If you need more features → new Epic or standalone `TA##`/`CH##`
- Review fixes (from `RV##`) are allowed before impl-complete, not after

---

## Decision Flow: What Work Item Do I Create?

```
Is this a new feature initiative with multiple stories?
  → YES → New Epic (EP##)

Is this an architectural proposal that needs discussion first?
  → YES → RFC (RFC##) → then Epic if accepted

Is this a fix from a code review of an ACTIVE epic?
  → YES → Stay in that epic's review-and-fix cycle (RV## resolution log)

Is this a small fix/refactor/cleanup referencing a COMPLETED epic?
  → YES → Standalone CH## or TA## in changelogs/standalone/ (reference original epic)

Is this a bug?
  → YES → Standalone BUG## (or EP##-BUG## if found during active epic)

Is this a major rework of a completed feature?
  → YES → New Epic (EP##), reference predecessor

Is this an improvement to the governance system (skills, workflows, templates)?
  → YES → AGN## in changelogs/agentic/
```

---

## Prefix Table

| Type | Prefix | Location |
|------|--------|----------|
| Epic | `EP##` | `plans/` (permanent home) |
| Phase | `EP##-PH##` | `plans/` |
| Design Spec | `EP##-DS##` | `changelogs/{EP--slug}/` |
| UX Spec | `EP##-UX##` | `changelogs/{EP--slug}/` |
| Test Plan | `EP##-TP##` | `changelogs/{EP--slug}/` |
| Story | `EP##-ST##` | `changelogs/{EP--slug}/` |
| Review | `EP##-RV##` | `changelogs/{EP--slug}/` |
| ADR (epic) | `EP##-ADR##` | `changelogs/{EP--slug}/` |
| Bug | `BUG##` or `EP##-BUG##` | `changelogs/{EP--slug}/` or `changelogs/standalone/` |
| Task | `TA##` or `EP##-TA##` | `changelogs/{EP--slug}/` or `changelogs/standalone/` |
| Chore | `CH##` or `EP##-CH##` | `changelogs/{EP--slug}/` or `changelogs/standalone/` |
| RFC | `RFC##` | `plans/rfcs/` |
| ADR (standalone) | `ADR##` | `plans/adrs/` |
| AGN | `AGN##` | `changelogs/agentic/` |

## Folder Organization

```
.agents/
├── plans/                                      # Proposals & strategy (permanent home)
│   ├── templates/
│   ├── rfcs/                                   # RFC## — architectural proposals
│   │   └── {TIMESTAMP}-RFC##-{slug}.md
│   ├── adrs/                                   # ADR## — standalone architecture decisions
│   │   └── {TIMESTAMP}-ADR##-{slug}.md
│   └── {TIMESTAMP}-EP##-{slug}.md              # Epic plans (stay here permanently)
├── changelogs/                                 # Implementation records
│   ├── {EP##--slug}/                           # Epic-scoped
│   │   ├── {TIMESTAMP}-EP##-DS##-{slug}.md
│   │   ├── {TIMESTAMP}-EP##-ST##-{slug}.md
│   │   ├── {TIMESTAMP}-EP##-RV##-{slug}.md
│   │   └── {TIMESTAMP}-EP##-ADR##-{slug}.md
│   ├── standalone/                             # CH##, TA##, BUG## not attached to epics
│   │   └── {TIMESTAMP}-{PREFIX}-{slug}.md
│   └── agentic/                                # AGN## — governance improvements
│       └── {TIMESTAMP}-AGN##-{slug}.md
├── memory/
│   └── {branch-name}/
├── workflows/
├── skills/
├── tools/
└── prototypes/
```

## Workflow Chains

```
Architecture:   create-rfc → (accepted) → create-epic
Ideation:       discover-and-plan → create-epic → create-design-spec → create-test-plan
Implementation: implement-story → create-changelog → (next story)
Quality:        review-and-fix → create-changelog
Bug Lifecycle:  create-bug → code-change-workflow → create-changelog
Iteration:      create-sprint-summary → retrospective
Maintenance:    context-refresh → create-code-map
```
```

---

## Phase 4: Rules & Standards

### Questions

1. **Two-Strike failure rule?** (agent stops after 2 same-step failures — prevents token-burning loops)
2. **Phased implementation?** (agents stop after each phase for approval)
3. **Documentation mandates?** (CODEMAP on new files, changelog every story, CONTEXT updates need approval)
4. **Code standards?** (explicit types, descriptive names, no `any`)
5. **Token-saving protocol?** (recommended — reduces wasted context)
6. **Framework-specific rules?** (added as separate section)
7. **Guardrails?** (automated safety checks — block dangerous commands, auto-run tests on edit, require approval for sensitive files)

### Produces

- `RULES.md`
- `.agents/guardrails.yml` (if guardrails selected)

### Template: RULES.md

```markdown
# RULES.md

## Golden Rules (override everything else)

1. **Platform Agnostic** — no platform lock-in; all governance in `.agents/`
2. **Token Cautious** — read less, read smarter; delegate verbose work
3. **Automate With Human In The Loop** — never auto-proceed, auto-commit, or auto-deploy
4. **When Unsure, Stop And Ask** — ask ONE specific question; do not guess

---

## Mandatory Behaviors

Non-negotiable constraints for all work in this codebase.

---

## Code Documentation

### CODEMAP.md Updates

**ALWAYS update CODEMAP.md** when adding files, changing purposes, modifying entry points, or restructuring dependencies.

**Format**: Files (< 15 word summary), Key Entry Points (main exports only), Dependencies (flow diagram). No detailed logic — use CONTEXT.md for that.

**Before finishing any code task**, check if CODEMAP.md needs updating.

### CONTEXT.md Guidelines

**Purpose**: High-level architecture, patterns, "why" — NOT a file list.
**Location**: Root of major feature directories. Don't duplicate in every subdirectory.
**Content**: Feature Overview, Key Patterns, Data Flow, Gotchas/Rules.

---

## Naming Conventions

- **Descriptive names**: NEVER generic single-letter variables (except loop indices)
- **Self-documenting**: Names explain intent without comments
- **Explicit types**: Favor explicit types for callbacks, function args/returns, complex objects
- **Descriptive params**: Use meaningful names in interfaces for IntelliSense

---

## Testing Protocol

### The "Two-Strike" Failure Rule

1. If a test fails at the **same step twice** → **STOP immediately**
2. Do NOT attempt a third autonomous fix
3. State you've reached the Two-Strike limit. Summarize attempts and the persistent error.

---

## Epic Freeze Rule

**No new requirements after `impl-complete`.**

Once an epic reaches `impl-complete` (human verified, unit tests pass), its scope is frozen:
- ✅ BDD test writing is allowed (verification of existing scope only)
- ✅ Bug fixes found during BDD → create standalone `BUG##` in `changelogs/standalone/`
- ❌ New stories, new design specs, or scope changes → create a new Epic or standalone work item
- ❌ Code review fixes after impl-complete → standalone `TA##` or `CH##`

An epic is **closeable**. When its original scope is delivered, close it.

---

## Implementation Process

> **Golden Rule #3**: Automate with human in the loop.

### Phased Implementation

1. **ONE phase at a time**
2. **Stop after each phase** for review
3. **Ask**: "Ready to continue to next phase?"
4. **Do NOT auto-proceed**

### Context Updates

Always ask before updating context files:
- "Should I update CONTEXT.md with this new pattern?"
- "Do you want me to document this in WORKFLOW.md?"

---

## Guardrails (Optional)

> **Golden Rule #3 + #4**: Automate safety checks, but keep humans in control.

Guardrails are platform-agnostic safety rules defined in `.agents/guardrails.yml`. Platform adapters (see Phase 7) translate these into platform-native enforcement (hooks, settings, CI checks). Without an adapter, guardrails serve as documented constraints that agents should follow.

### Template: guardrails.yml

```yaml
# .agents/guardrails.yml
# Platform-agnostic guardrail definitions.
# Adapters translate these to platform-native hooks/settings.
# Without an adapter, these are documented constraints agents must follow.

guardrails:

  # Block dangerous commands
  - trigger: pre-command
    action: block
    match_patterns:
      - "rm -rf"
      - "git push --force"
      - "git push -f"
      - "--no-verify"
      - "DROP TABLE"
      - "DROP DATABASE"
    message: "Blocked: dangerous command. Requires explicit human approval."

  # Require approval for sensitive file edits
  - trigger: pre-file-edit
    action: confirm
    match_paths:
      - "db/migrate/**"
      - ".env*"
      - "**/secrets/**"
      - "docker-compose*.yml"
    message: "Editing sensitive file — confirm before proceeding."

  # Auto-run tests after source file edits (optional)
  # - trigger: post-file-edit
  #   action: run
  #   match_paths:
  #     - "src/**/*.{ts,tsx,js,jsx}"
  #   command: "{TEST_COMMAND} --related"
  #   delegate: true  # Run in isolated context if platform supports it
```

### Guardrail Schema

| Field | Type | Description |
|-------|------|-------------|
| `trigger` | `pre-command` \| `pre-file-edit` \| `post-file-edit` | When to evaluate |
| `action` | `block` \| `confirm` \| `run` | What to do |
| `match_patterns` | `string[]` | Command substrings to match (for `pre-command`) |
| `match_paths` | `string[]` | Glob patterns for file paths (for `*-file-edit`) |
| `command` | `string` | Shell command to run (for `run` action) |
| `delegate` | `boolean` | Whether to isolate in a forked context (default: `false`) |
| `message` | `string` | Human-readable reason shown when triggered |

---

## Token-Saving Protocol

> **Golden Rule #2**: Token Cautious — read less, read smarter.

### CODEMAP-Conditional Reading

Use CODEMAP.md as a navigation aid — **not as a mandatory first step for every interaction**.

| Situation | Action |
|-----------|--------|
| Navigating unfamiliar territory | Read CODEMAP first → identify relevant files → read those |
| You know the exact file (from Read List, user reference, or prior context) | Go direct — skip CODEMAP |
| Unsure which files matter | Read CODEMAP (Golden Rule #4: when unsure, stop and ask) |
| Directory has no CODEMAP | List directory, but ask before reading >3 files |

```
NEVER: List directory → read everything → figure out what matters
```

### Interface-First Reading

Read type/interface files before implementations. Often the contract is all you need.

### Context Budget Rule

Before reading more than 5 files, ask: **"Do I need all of these?"**
Check CODEMAP to identify the 2-3 files that actually matter.

### Story-Scoped Context Blocks

When implementing a story from a Design Spec, read ONLY the files listed in the story's **Read List** section. Do not explore beyond the stated scope unless blocked.

### Pre-Built Snippets

Before reading existing files for pattern examples, check if a skill provides a template for the pattern. Use the template instead.

### Delegation for Verbose Work

When a workflow step is marked `delegate: true`, the platform should isolate that work in a separate context (forked context, subagent, background task) if supported. This prevents verbose output (test runs, lint results, large diffs) from consuming the main conversation's token budget.

If the platform does not support context isolation, fall back to the token-saving heuristics above.

---

## Story Completion Protocol (MANDATORY)

A task is NOT complete until:

1. **Changelog Generated** in `.agents/changelogs/{EP##--slug}/`
2. **Phased Stop**: Ask "Ready for the next story?"
3. **CODEMAP Sync**: Update if new files or entry points changed
4. **Memory Update**: Update `.agents/memory/` current-focus

---

## Memory Protocol

### Auto-Record Triggers

The agent writes to `.agents/memory/{branch}/` at these trigger points:

| Trigger | File to Update |
|---------|---------------|
| Story completed | `current-focus.md` |
| Decision made | `recent-decisions.md` (append) |
| Blocker hit | `blocked-items.md` (append) |
| Session end | `session-log.md` (append) |
| User says "pause" | Full dump via document-stop-point skill |

### Session Start

At the start of every new conversation, read `.agents/memory/{branch}/current-focus.md` to orient.

### What Qualifies as Memory

**Record**: Current focus, decisions, blockers, next steps, session outcomes.
**Don't record**: Code diffs, file contents, implementation details (those go in changelogs/CODEMAP/CONTEXT).
**Rule**: If a new agent needs this to continue your work → memory. If it's a permanent project record → changelog.

---

## When Rules Conflict

1. Clarify the conflict with the user
2. Ask which takes precedence
3. Document the exception if it becomes a pattern
```

---

## Phase 5: Quality System

### Questions

1. **Design system?** Atomic design tiers (atoms/molecules/organisms)?
2. **BDD testing?** Three-layer architecture (Gherkin → Steps → Support)?
3. **TDD?** Red-green-refactor discipline?
4. **Code review protocol?** Formal review persona?
5. **Architecture consultation?** Stress-test persona for proposals?
6. **Component standards?** (id, ARIA, className mandates)

### Produces

- `DESIGN_SYSTEM.md` (if selected)
- Core skills in `.agents/skills/` (see Appendix D)

### Template: DESIGN_SYSTEM.md

```markdown
# DESIGN_SYSTEM.md

## Component Complexity Tiers

### Atoms
- Simplest building blocks (single wrapper)
- Sibling components from same parent allowed
- Minimal state (max 1 state variable). Prefer pure.
- Events controlled from external props
- MUST have documentation/stories

### Molecules
- 2+ components combined, no complex state
- Max 3 state variables
- MUST have documentation/stories

### Organisms
- Complex state + multi-component composition
- Documentation/stories optional

## Contribution Guidelines

1. **Check existing first** — extend before creating new
2. **Follow atomic tiers** — place in correct tier
3. **Use semantic tokens** — never hardcode colors, shadows, z-index
4. **Document usage** — "When to use" / "When not to use"
5. **Test both modes** — light and dark (if applicable)

## Naming

- Components: PascalCase
- Files: PascalCase for components, kebab-case for utilities
- CSS variables: kebab-case

## Required Attributes

1. **`id`**: DevTools debugging — `componentName-element` (NOT for test selectors)
2. **`aria-*`**: Interactive state and accessibility
3. **`className`**: Browser styling identification
```

---

## Phase 6: Agent Configuration, Playbook & Memory

### Questions

1. **Additional persona traits?** (mobile-first, functional programming, etc.)
2. **Technology preferences to codify?** (composition over inheritance, etc.)
3. **Review the PLAYBOOK catalog** — anything to add/remove?
4. **Memory branch strategy?** (branch-per-task recommended)

### Produces

- `AGENT.md` (finalized)
- `PLAYBOOK.md`
- `.agents/memory/` structure

### Template: PLAYBOOK.md

```markdown
# PLAYBOOK.md

## How to Use

Your command reference for working with AI agents. These **natural language trigger phrases** work with any AI coding agent (Amp, Claude, Cursor, etc.).

---

## Quick Reference

| I want to... | Say this |
|--------------|----------|
| **Propose an architecture change** | "Create an RFC for {proposal}" |
| **Think through a rough idea** | "I have an idea about {concept}, help me think it through" |
| **Plan a feature** | "Create an epic for {feature}" |
| **Design technically** | "Create a design spec for {feature}" |
| **Design UI/UX** | "Create a UX spec for {feature}" |
| **Plan tests** | "Create a test plan for {feature}" |
| **Implement a story** | "Implement {EP##-ST##}" |
| **Document work** | "Create a changelog for {story}" |
| **Report a bug** | "Create a bug report for {issue}" |
| **Review code** | "Code review {scope}" |
| **Fix review findings** | "Fix EP##-RV## findings" |
| **Re-review after fixes** | "Re-review EP##-RV##" |
| **Record an architecture decision** | "Create an ADR for {decision}" |
| **Log a governance improvement** | "Log AGN for {improvement}" |
| **Discuss architecture** | "Architecture review for {proposal}" |
| **Write BDD tests** | "Write BDD for {feature}" |
| **TDD** | "TDD for {feature}" |
| **Refactor code** | "Refactor {scope}" |
| **Weekly summary** | "Create sprint summary" |
| **Retrospective** | "Run a retrospective" |
| **Pause discussion** | "Document stop point" |
| **Update nav index** | "Update CODEMAP for {dir}" |
| **Refresh stale context** | "Context refresh for {dir}" |
| **Build a prototype** | "Prototype {feature}" |
| **Build a component** | "Build {name} component" |
| **Create a skill** | "Create a skill for {capability}" |
| **Orient to codebase** | "Onboard me to {area}" |

---

## Workflow Catalog

### Planning & Ideation

| Workflow | Trigger | Produces | Next |
|----------|---------|----------|------|
| Create RFC | "create RFC for {proposal}" | RFC document in plans/rfcs/ | create-epic (if accepted) |
| Discover & Plan | "help me think through {idea}" | Feature Brief | create-epic |
| Create Epic | "create epic for {feature}" | Epic plan | create-design-spec |
| Create Design Spec | "create design spec" | DS document | create-test-plan |
| Create UX Spec | "create UX spec" | UX document | create-design-spec |
| Create Test Plan | "create test plan" | TP document | implement-story |

### Implementation & Quality

| Workflow | Trigger | Produces | Next |
|----------|---------|----------|------|
| Code Change | (automatic for any code work) | Code + tests | create-changelog |
| Create Changelog | "create changelog" | ST changelog | (next story) |
| Review & Fix | "code review {scope}" | RV## with findings → fixes → re-review | create-changelog |
| Re-review | "re-review EP##-RV##" | Updated RV## verdict | — |
| Refactor | "refactor {scope}" | Refactored code | review-and-fix |
| Create Bug Report | "bug report for {issue}" | BUG document | code-change |

### Maintenance & Retrospection

| Workflow | Trigger | Produces | Next |
|----------|---------|----------|------|
| Create CODEMAP | "update CODEMAP for {dir}" | CODEMAP.md | — |
| Context Refresh | "context refresh for {dir}" | Updated CODEMAP + CONTEXT | — |
| Sprint Summary | "sprint summary" | Weekly narrative | retrospective |
| Retrospective | "retrospective" | Action items | — |
| Prototype | "prototype {feature}" | HTML prototype | discover-and-plan |
| Onboard | "onboard me to {area}" | Oriented context | — |

---

## Workflow Chains

```
Architecture:   create-rfc → (accepted) → create-epic
Ideation:       discover-and-plan → create-epic → create-design-spec → create-test-plan
Implementation: implement-story → create-changelog → (next story)
Quality:        review-and-fix → re-review → create-changelog
Bug Lifecycle:  create-bug → code-change → create-changelog
Iteration:      sprint-summary → retrospective
Maintenance:    context-refresh → create-code-map
```

---

## Skill Catalog

| Skill | Trigger | Purpose |
|-------|---------|---------|
| BDD | "write BDD", "add scenario" | BDD test authoring |
| TDD | "TDD for", "red-green-refactor" | Test-driven development |
| Code Review | "code review" (explicit) | Formal quality review |
| Architecture Consultant | "architecture review" | Stress-test proposals |
| Implement Story | "implement EP##-ST##" | Four-phase implementation |
| Document Stop Point | "pause", "stop point" | Serialize session for resume |
| Write-a-Skill | "create a skill" | Meta-skill for new skills |

---

## Naming Convention Reference

### File Names

`{TIMESTAMP}-{PREFIX}-{SLUG}.md`

| Element | Format | Example |
|---------|--------|---------|
| Timestamp | {TIMESTAMP_FORMAT} | {TIMESTAMP_EXAMPLE} |
| Prefix | Work item ID | EP01-ST03 |
| Slug | kebab-case | user-auth-flow |

### Work Item Prefixes

| Type | Format | Example |
|------|--------|---------|
| Epic | EP## | EP01 |
| Story | EP##-ST## | EP01-ST03 |
| Design Spec | EP##-DS## | EP01-DS01 |
| Test Plan | EP##-TP## | EP01-TP01 |
| UX Spec | EP##-UX## | EP01-UX01 |
| Review | EP##-RV## | EP01-RV01 |
| ADR (epic) | EP##-ADR## | EP01-ADR01 |
| Bug | BUG## / EP##-BUG## | BUG05 |
| Task | TA## / EP##-TA## | EP01-TA02 |
| Chore | CH## / EP##-CH## | CH03 |
| Phase | EP##-PH## | EP01-PH01 |
| RFC | RFC## | RFC01 |
| ADR (standalone) | ADR## | ADR01 |
| AGN | AGN## | AGN01 |

### Code Names

| Element | Convention | Example |
|---------|-----------|---------|
| Components | PascalCase | `UserCard.tsx` |
| Utilities | {convention} | `format-date.ts` |
| CSS vars | kebab-case | `--primary-foreground` |
| Constants | UPPER_SNAKE_CASE | `MAX_RETRIES` |

---

## Where Does It Go?

| Artifact | Location |
|----------|----------|
| Epic plans | `.agents/plans/` (permanent home — never moved) |
| RFCs | `.agents/plans/rfcs/` |
| ADRs (standalone) | `.agents/plans/adrs/` |
| Epic specs & changelogs | `.agents/changelogs/{EP##--slug}/` |
| ADRs (epic-attached) | `.agents/changelogs/{EP##--slug}/` |
| Reviews (RV##) | `.agents/changelogs/{EP##--slug}/` |
| Standalone work (CH, TA, BUG) | `.agents/changelogs/standalone/` |
| Governance improvements (AGN) | `.agents/changelogs/agentic/` |
| Workflow definitions | `.agents/workflows/` |
| Skills | `.agents/skills/{skill-name}/` |
| Templates | `.agents/plans/templates/` |
| Memory | `.agents/memory/{branch}/` |
| Sprint summaries | `docs/sprint-summary/` |
| Prototypes | `.agents/prototypes/` |
| Tools/scripts | `.agents/tools/` |

---

## Bootstrap Reading Order

When starting a new conversation, read in this order:

1. `AGENT.md` — Who you are
2. `.agents/memory/{branch}/current-focus.md` — Where you left off
3. `RULES.md` — What you must always do (includes Golden Rules)
4. `PLAYBOOK.md` — How to invoke workflows/skills
5. `CODEMAP.md` — Where things are (read only if navigating unfamiliar territory — see Token-Saving Protocol)
6. `CONTEXT.md` — Why things are the way they are (read only if working in the relevant area)
```

### Memory System

**Create `.agents/memory/` with this structure:**

```
.agents/memory/
├── main/                     # Default branch
│   ├── current-focus.md      # What's being worked on NOW
│   ├── recent-decisions.md   # Rolling log (last 10 decisions)
│   ├── blocked-items.md      # Parking lot for unresolved issues
│   └── session-log.md        # Append-only session outcomes
└── {feature-branch}/         # Created per branch as needed
    ├── current-focus.md
    ├── recent-decisions.md
    ├── blocked-items.md
    └── session-log.md
```

**Template: current-focus.md**

```markdown
# Current Focus

**Branch**: {branch}
**Updated**: {TIMESTAMP}

## Active Work

- **Epic**: {EP## - Name}
- **Story**: {EP##-ST## - Name}
- **Status**: {In progress / Blocked / Waiting for review}

## Last Session Outcome

{What was completed, what's next}

## Immediate Next Steps

1. {Next action}
2. {Next action}
```

**Template: recent-decisions.md**

```markdown
# Recent Decisions

> Rolling log — keep last 10. Oldest entries pruned.

## {TIMESTAMP} — {Decision Title}

**Context**: {Why this came up}
**Decision**: {What was decided}
**Rationale**: {Why this over alternatives}
**Impact**: {What this affects}
```

**Template: blocked-items.md**

```markdown
# Blocked Items

## {TIMESTAMP} — {Blocker Title}

**Blocked**: {What's stuck}
**Reason**: {Why}
**Waiting on**: {What would unblock this}
**Workaround**: {If any}
```

**Template: session-log.md**

```markdown
# Session Log

> Append-only. One entry per session.

## {TIMESTAMP}

**Focus**: {EP##-ST##}
**Completed**: {What was done}
**Next**: {What comes next}
**Decisions made**: {Brief list or "none"}
**Blockers**: {Brief list or "none"}
```

---

## Phase 7: Scaffold & Finalize

### Questions

1. **Tech stack confirmed?** (fills CONTEXT.md and SETUP.md)
2. **Any existing files to preserve?**
3. **Platform adapter?** (optional — generates thin bridge files for your AI platform)
   - Claude Code → `CLAUDE.md` with `@imports` to `.agents/` artifacts, `.claude/settings.json` for guardrail hooks
   - Amp → `AGENT.md` already serves as entrypoint (no extra generation needed)
   - Cursor → `.cursorrules` with references to `.agents/` artifacts
   - None → skip (governance files work on their own as documented constraints)
4. **External integrations?** (optional — declares what external tools the project needs)
5. **Ready to scaffold?**

### Produces

- `CONTEXT.md`, `SETUP.md`, `CODEMAP.md`, `README.md`
- `.agents/tools/` scripts
- Full directory tree
- Platform adapter files (if selected)
- `.agents/integrations.yml` (if external integrations selected)

### Template: CONTEXT.md

```markdown
# CONTEXT.md

## Project Architecture

### Technology Stack

- **Language**: {LANGUAGE}
- **Framework**: {FRAMEWORK}
- **Package Manager**: {PACKAGE_MANAGER}
- **Testing**: {TEST_FRAMEWORKS}
- **Storage**: {STORAGE}

## Project Structure

```
{PROJECT_STRUCTURE}
```

## Key Patterns

### {Pattern Name}
{Description and code example}

## Summary

{PROJECT_DESCRIPTION} with:
- {Characteristic 1}
- {Characteristic 2}
```

### Template: SETUP.md

```markdown
# SETUP.md

## Quick Start

```bash
{INSTALL_COMMAND}
{DEV_COMMAND}
```

Visit {DEV_URL}

## Prerequisites

- {RUNTIME}: {VERSION}
- {PACKAGE_MANAGER}: {VERSION}

## Environment Variables

**File**: `.env.local`

```env
{ENV_VARS}
```

## Key Commands

```bash
{COMMANDS}
```

## Related Documentation

- [README.md](./README.md) — Overview
- [AGENT.md](./AGENT.md) — AI persona
- [RULES.md](./RULES.md) — Constraints
- [CONTEXT.md](./CONTEXT.md) — Architecture
- [WORKFLOW.md](./WORKFLOW.md) — Work items
- [PLAYBOOK.md](./PLAYBOOK.md) — Command reference
```

### Template: CODEMAP.md

```markdown
# Project Code Map

## Root Directory Structure

- **`.agents/`**: Workflows, skills, plans, changelogs, memory, tools
- **`src/`**: Main source code
- **`docs/`**: Human-readable documentation
- **Configuration**: {CONFIG_FILES}
- **Governance**: AGENT.md, RULES.md, CONTEXT.md, WORKFLOW.md, PLAYBOOK.md
```

### Template: README.md

```markdown
# {PROJECT_NAME}

{ONE_LINE_DESCRIPTION}

## Quick Start

```bash
{INSTALL_COMMAND}
{DEV_COMMAND}
```

See [SETUP.md](./SETUP.md) for full instructions.

## Documentation

| File | Purpose |
|------|---------|
| [SETUP.md](./SETUP.md) | Development setup |
| [CONTEXT.md](./CONTEXT.md) | Architecture and patterns |
| [RULES.md](./RULES.md) | Coding rules |
| [WORKFLOW.md](./WORKFLOW.md) | Work item organization |
| [PLAYBOOK.md](./PLAYBOOK.md) | Agent command reference |
| [AGENT.md](./AGENT.md) | AI persona |
```

### Tools Directory

**Create `.agents/tools/` with these scripts:**

```
.agents/tools/
├── generate-timestamp.sh     # Outputs YYYYMMDDHHMMSS in project timezone
├── scaffold.sh               # Creates file with correct name + template
├── validate-naming.sh        # Scans changelogs for convention violations
├── coverage-map.sh           # Cross-refs stories against changelogs + tests
└── codemap-check.sh          # Flags dirs with source files but no CODEMAP
```

**generate-timestamp.sh:**

```bash
#!/bin/bash
# Outputs timestamp in project timezone
TZ="{TIMEZONE}" date +"%Y%m%d%H%M%S"
```

**scaffold.sh:**

```bash
#!/bin/bash
# Usage: ./scaffold.sh EP01-ST03 "user-auth-flow" [template]
# Creates: .agents/changelogs/EP01--*/TIMESTAMP-EP01-ST03-user-auth-flow.md

PREFIX="$1"
SLUG="$2"
TEMPLATE="${3:-ST-CHANGELOG-TEMPLATE}"
TIMESTAMP=$(TZ="{TIMEZONE}" date +"%Y%m%d%H%M%S")
EP=$(echo "$PREFIX" | grep -o 'EP[0-9]*')

# Find or create the epic changelog directory
EPIC_DIR=$(find .agents/changelogs -maxdepth 1 -name "${EP}--*" -type d | head -1)
if [ -z "$EPIC_DIR" ]; then
  echo "Error: No changelog directory found for ${EP}. Create the epic first."
  exit 1
fi

FILEPATH="${EPIC_DIR}/${TIMESTAMP}-${PREFIX}-${SLUG}.md"
cp ".agents/plans/templates/${TEMPLATE}.md" "$FILEPATH"
echo "Created: $FILEPATH"
```

**validate-naming.sh:**

```bash
#!/bin/bash
# Scans .agents/ for naming convention violations
ERRORS=0

# Check timestamp format (YYYYMMDDHHMMSS - 14 digits)
for f in $(find .agents/changelogs .agents/plans -name "*.md" -not -path "*/templates/*"); do
  basename=$(basename "$f")
  if [[ ! "$basename" =~ ^[0-9]{14}- ]]; then
    echo "❌ Bad timestamp: $f"
    ERRORS=$((ERRORS + 1))
  fi
done

# Check slug format (kebab-case)
for f in $(find .agents/changelogs -name "*.md" -not -path "*/templates/*"); do
  basename=$(basename "$f" .md)
  if [[ "$basename" =~ [A-Z] ]] && [[ ! "$basename" =~ ^[0-9]{14}-EP ]]; then
    echo "⚠️  Non-kebab slug: $f"
  fi
done

if [ $ERRORS -eq 0 ]; then
  echo "✅ All naming conventions pass"
else
  echo "❌ $ERRORS violations found"
fi
```

**coverage-map.sh:**

```bash
#!/bin/bash
# Cross-references stories in DS files against ST changelogs
echo "## Spec Traceability Report"
echo ""

for epic_dir in .agents/changelogs/EP*; do
  epic=$(basename "$epic_dir" | grep -o 'EP[0-9]*')
  echo "### $epic"

  # Find stories defined in DS files
  DS_STORIES=$(grep -h "^### ${epic}-ST" "$epic_dir"/*DS*.md 2>/dev/null | sed 's/### //' | sed 's/:.*//')

  for story in $DS_STORIES; do
    if ls "$epic_dir"/*${story}*.md 1>/dev/null 2>&1; then
      echo "  ✅ $story — changelog exists"
    else
      echo "  ⚠️  $story — MISSING changelog"
    fi
  done
  echo ""
done
```

### Platform Adapter Templates (Optional)

Generated only if the user selects a platform in Phase 7, Question 3.

#### Claude Code Adapter

```markdown
<!-- CLAUDE.md — Generated by KICKSTART v4 Platform Adapter -->
<!-- This is a thin bridge file. Canonical governance lives in .agents/ -->

See @AGENT.md for persona and communication style
See @RULES.md for constraints and standards
See @CODEMAP.md for project navigation
See @CONTEXT.md for architecture and patterns
See @WORKFLOW.md for work item organization
See @PLAYBOOK.md for available workflows and skills

## Quick Commands

- **Test**: `{TEST_COMMAND}`
- **Lint**: `{LINT_COMMAND}`
- **Dev**: `{DEV_COMMAND}`
```

If guardrails are defined, also generate `.claude/settings.json` by translating `.agents/guardrails.yml`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": ".agents/tools/check-guardrails.sh pre-command"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": ".agents/tools/check-guardrails.sh post-file-edit"
          }
        ]
      }
    ]
  }
}
```

#### Cursor Adapter

```markdown
<!-- .cursorrules — Generated by KICKSTART v4 Platform Adapter -->
<!-- This is a thin bridge file. Canonical governance lives in .agents/ -->

Read and follow these files before starting any work:
- AGENT.md — persona and communication style
- RULES.md — constraints and standards
- CODEMAP.md — project navigation
- CONTEXT.md — architecture and patterns

Test: {TEST_COMMAND}
Lint: {LINT_COMMAND}
Dev: {DEV_COMMAND}
```

#### Amp Adapter

Amp already uses `AGENT.md` as its entrypoint and `.agents/skills/` for skills — no additional adapter files needed. The existing governance files work natively.

### Template: integrations.yml (Optional)

Generated only if the user selects external integrations in Phase 7, Question 4.

```yaml
# .agents/integrations.yml
# Declares external tool needs. Platform adapters translate to native config.
# Without an adapter, this serves as documentation of project dependencies.

integrations:

  # Example: GitHub integration for PR management
  # - name: github
  #   protocol: mcp
  #   purpose: "PR management, issue tracking, branch operations"
  #   config:
  #     env: GITHUB_TOKEN

  # Example: Database access for schema inspection
  # - name: database
  #   protocol: mcp
  #   purpose: "Schema inspection, query validation, data shape understanding"
  #   config:
  #     env: DATABASE_URL

  # Example: External documentation
  # - name: docs
  #   protocol: mcp
  #   purpose: "API documentation, library references"
  #   config:
  #     url: "https://docs.example.com"
```

Platform adapters translate to:
- Claude Code → `.mcp.json`
- Amp → MCP configuration
- Generic → documented dependencies (manual setup)

---

### Final Directory Tree

```
{PROJECT_ROOT}/
├── .agents/
│   ├── workflows/
│   │   ├── code-change-workflow.md
│   │   ├── create-epic.md
│   │   ├── create-design-spec.md
│   │   ├── create-ux-spec.md
│   │   ├── create-test-plan.md
│   │   ├── create-changelog.md
│   │   ├── create-bug.md
│   │   ├── create-code-map.md
│   │   ├── create-sprint-summary.md
│   │   ├── create-rfc.md
│   │   ├── discover-and-plan.md
│   │   ├── review-and-fix.md
│   │   ├── refactor.md
│   │   ├── onboard.md
│   │   ├── retrospective.md
│   │   ├── context-refresh.md
│   │   └── prototype.md
│   ├── skills/
│   │   ├── document-stop-point/SKILL.md
│   │   ├── implement-story/SKILL.md
│   │   ├── write-a-skill/SKILL.md
│   │   ├── code-review/SKILL.md        (if selected)
│   │   ├── architecture-consultant/SKILL.md (if selected)
│   │   ├── bdd/SKILL.md                (if selected)
│   │   └── tdd/SKILL.md                (if selected)
│   ├── tools/
│   │   ├── generate-timestamp.sh
│   │   ├── scaffold.sh
│   │   ├── validate-naming.sh
│   │   ├── coverage-map.sh
│   │   ├── codemap-check.sh
│   │   └── check-guardrails.sh         ← NEW v4 (if guardrails + adapter selected)
│   ├── plans/
│   │   ├── rfcs/
│   │   ├── adrs/
│   │   └── templates/
│   │       ├── EP-TEMPLATE.md
│   │       ├── DS-TEMPLATE.md
│   │       ├── UX-TEMPLATE.md
│   │       ├── TP-TEMPLATE.md
│   │       ├── ST-CHANGELOG-TEMPLATE.md
│   │       ├── RFC-TEMPLATE.md
│   │       ├── ADR-TEMPLATE.md
│   │       ├── AGN-TEMPLATE.md
│   │       └── RV-TEMPLATE.md
│   ├── changelogs/
│   │   ├── standalone/
│   │   └── agentic/
│   ├── memory/
│   │   └── main/
│   │       ├── current-focus.md
│   │       ├── recent-decisions.md
│   │       ├── blocked-items.md
│   │       └── session-log.md
│   ├── prototypes/
│   ├── guardrails.yml                   ← NEW v4 (if guardrails selected)
│   └── integrations.yml                 ← NEW v4 (if integrations selected)
├── .claude/                             ← NEW v4 (Claude Code adapter, if selected)
│   └── settings.json                    (guardrail hooks)
├── .cursorrules                         ← NEW v4 (Cursor adapter, if selected)
├── CLAUDE.md                            ← NEW v4 (Claude Code adapter, if selected)
├── AGENT.md
├── RULES.md
├── WORKFLOW.md
├── CONTEXT.md
├── SETUP.md
├── CODEMAP.md
├── PLAYBOOK.md
├── DESIGN_SYSTEM.md (if selected)
└── README.md
```

---

## Appendix A: Plan Templates

### EP-TEMPLATE.md (v3 — with lifecycle statuses)

```markdown
# EP## - {Title}

**Created**: {TIMESTAMP}
**Status**: Draft
<!-- Status: Draft | Accepted | In Progress | Impl-Complete | BDD Pending | Completed | Shelved | Withdrawn -->
**Type**: Epic Plan
**Depends on**: {EP## or N/A}
**Predecessor**: {EP## or N/A — if this is a v2/rework of a completed epic}

---

## Problem Statement

{What problem does this solve? Who is affected?}

## Scope

**In scope**:
- {Feature 1}
- {Feature 2}

**Out of scope**:
- {Explicitly excluded}

---

## Stories

### EP##-ST01: {Story Title}
**Scope**: {One-line — one layer only}

### EP##-ST02: {Story Title}
**Scope**: {One-line — one layer only}

---

## Overall Acceptance Criteria

- [ ] {Criterion 1}
- [ ] {Criterion 2}

---

## Dependencies

- {EP## or external dependency}

## Next Steps

1. Review and approve plan
2. Create Design Spec (DS)
3. Begin implementation
```

### DS-TEMPLATE.md (v2 — owns all technical detail)

```markdown
# EP##-DS##: {Feature Title} Specification

**Date**: {DATE}
**Status**: Draft
**Epic**: [EP## - {Name}]({path})

---

## 1. Feature Overview

{Technical summary — HOW this will be built}

## 2. Core Requirements

| Requirement | Decision | Rationale |
|-------------|----------|-----------|
| {Name} | {Decision} | {Why} |

## 3. Data Structures

```
{Language-appropriate type definitions}
```

## 4. User Workflows

```
START → {Step 1} → {Decision?} → {Step 2} → END
```

## 5. Stories

<!-- Each story = one independently testable unit -->

### EP##-ST01: {Data Layer}
**Scope**: {one layer}
**Read List**: {FILES THE AGENT SHOULD READ — token-saving}
**Tasks**:
- [ ] {Task}
**Acceptance Criteria**:
- [ ] {Criterion}

### EP##-ST02: {UI Component}
**Scope**: {one component}
**Read List**: {FILES}
**Tasks**:
- [ ] {Task}
**Acceptance Criteria**:
- [ ] {Criterion}

## 6. Success Criteria

1. {Condition}
2. No type errors
```

### RFC-TEMPLATE.md

```markdown
# RFC##: {Title}

**Created**: {TIMESTAMP}
**Status**: Draft
<!-- Status: Draft | Proposed | Accepted | Rejected | Withdrawn | Shelved | Superseded -->
**Author**: {name}
**Supersedes**: {RFC## or N/A}

---

## Problem Statement

{What problem or architectural question does this address?}

## Proposed Solution

{Describe the proposed approach}

## Alternatives Considered

| Alternative | Pros | Cons |
|-------------|------|------|
| {Option A} | {pros} | {cons} |
| {Option B} | {pros} | {cons} |

## Impact

- **Affected areas**: {what parts of the codebase/system}
- **Migration effort**: {none / low / medium / high}
- **Breaking changes**: {yes/no — describe}

## Open Questions

- {Question 1}
- {Question 2}

## Decision

<!-- Filled in when status changes to Accepted/Rejected -->
**Decision**: {Accepted / Rejected}
**Rationale**: {Why}
**Next step**: {Epic EP## / ADR## / N/A}
```

### ADR-TEMPLATE.md

```markdown
# ADR##: {Title}

**Date**: {TIMESTAMP}
**Status**: Accepted
<!-- Status: Accepted | Superseded | Deprecated -->
**Superseded by**: {ADR## or N/A}
**Epic**: {EP## or N/A — if created during epic work}
**RFC**: {RFC## or N/A — if originated from an RFC}

---

## Context

{What is the situation that requires a decision?}

## Decision

{What was decided}

## Consequences

**Positive**:
- {Benefit 1}

**Negative**:
- {Tradeoff 1}

**Neutral**:
- {Side effect 1}
```

### AGN-TEMPLATE.md

```markdown
# AGN##: {Title}

**Date**: {TIMESTAMP}
**Type**: Skill | Workflow | Template | Rule | Memory | Tool
**Files Changed**: {list}

---

## What Changed

- {Description}

## Why

- {Motivation — what gap or friction prompted this}

## Before / After

- **Before**: {old behavior or state}
- **After**: {new behavior or state}
```

### RV-TEMPLATE.md (Code Review with Resolution Log)

```markdown
# EP##-RV##: Code Review — {Scope}

**Date**: {TIMESTAMP}
**Status**: Changes Requested
<!-- Status: Changes Requested | Passed | Conditional Pass -->
**Epic**: [EP## - {Name}]({path})
**Scope**: {what was reviewed}

---

## Reviewed Files

| File | Story | Verdict |
|------|-------|---------|
| {file} | {ST##} | ✅ / ⚠️ / 🚨 |

---

## ✅ Praise

- {What's done well}

## 🚨 Critical Issues (Must Fix)

### 1. {Issue Title}

**File**: {path:line}
**Rule**: {which rule violated}

{Description and fix suggestion}

## ⚠️ Refactoring Opportunities

### N. {Issue Title}

{Description and suggestion}

---

## Resolution Log

| # | Issue | Resolution | Justification | Changelog |
|---|-------|-----------|---------------|-----------|
| 1 | {issue} | ✅ Fixed / 🔄 Revised / ⏭️ Deferred / ❌ Won't Fix | {why, if not fixed} | {EP##-ST## or —} |

<!-- Resolution statuses:
  ✅ Fixed      — Implemented as suggested
  🔄 Revised    — Finding valid, solved differently than suggested
  ⏭️ Deferred   — Not fixing now, tracked in {link}
  ❌ Won't Fix  — Disagreed with finding, justification required
-->

**Re-review**: {🟢 Passed / 🟡 Conditional Pass / 🔴 Still Blocked} — {date}
```

### Other Templates (unchanged from v1)

Create UX-TEMPLATE.md, TP-TEMPLATE.md, and ST-CHANGELOG-TEMPLATE.md as defined in the Phase 3 section.

---

## Appendix B: New Workflow Definitions (v2)

### discover-and-plan.md

```markdown
---
description: Guided Q&A to crystallize a rough idea into a Feature Brief before epic creation. Use when user has an idea but needs discussion before planning.
---

# Discover & Plan

**Input**: A rough idea or problem statement
**Output**: Feature Brief document
**Pre-cond**: None
**Post-cond**: Brief is approved by user
**Next**: create-epic (with brief as input)

**Role**: Business Analyst / Product Thinker

## Workflow

### 1. Listen First

Let the user describe their idea. Don't interrupt with solutions.

### 2. Structured Q&A

Ask these questions **one at a time**:

1. **Problem**: What problem does this solve? Who feels the pain?
2. **User**: Who benefits? How do they benefit?
3. **Scope**: What's the minimum viable version? What's explicitly OUT?
4. **Constraints**: Any technical, time, or resource constraints?
5. **Risks**: What could go wrong? What are you unsure about?
6. **Success**: How will you know this worked?

### 3. Generate Feature Brief

Create in `.agents/plans/{TIMESTAMP}-BRIEF-{slug}.md`:

```markdown
# Feature Brief: {Name}

**Created**: {TIMESTAMP}
**Status**: Discovery Complete

## Problem
{What problem, who affected}

## User
{Who benefits, how}

## Scope
**In**: {What's included}
**Out**: {What's excluded}

## Constraints
{Technical, time, resource}

## Risks
{What could go wrong}

## Success Criteria
{How to measure success}

## Open Questions
{Unresolved items}

## Readiness
Ready for epic creation: Yes / No
```

### 4. Transition

When brief is approved, ask: **"Ready to create the epic from this brief?"**
If yes, start create-epic workflow with the brief as input.
```

### create-rfc.md

```markdown
---
description: Create an architectural proposal (RFC) for discussion before epic creation. Use when user says "create RFC", "propose architecture change", or needs to discuss a significant technical decision before committing to implementation.
---

# Create RFC

**Input**: An architectural question, technology proposal, or significant pattern change
**Output**: RFC document in `plans/rfcs/`
**Pre-cond**: None
**Post-cond**: RFC is in Draft or Proposed status
**Next**: create-epic (if accepted) or create ADR (to record the decision)

## Workflow

### 1. Understand the Proposal

Ask:
1. **What** are you proposing? (technology, pattern, architecture change)
2. **Why** is the current approach insufficient?
3. **What** alternatives have you considered?
4. **What** is the impact? (scope, migration, breaking changes)

### 2. Generate RFC

Create in `.agents/plans/rfcs/{TIMESTAMP}-RFC##-{slug}.md` using RFC-TEMPLATE.

### 3. Review

- Present the RFC to the user
- Ask: "Is this ready to mark as Proposed, or still Draft?"
- If Proposed: "Who needs to weigh in?" (for team settings)

### 4. Decision (when ready)

When the user decides:
- **Accepted** → Ask: "Ready to create an epic from this RFC?" or "Should I create an ADR to record this decision?"
- **Rejected** → Document reason in the RFC's Decision section
- **Shelved** → Update status, no further action
```

### review-and-fix.md

```markdown
---
description: Code review → findings → fix cycle → re-review. Reviews code, outputs findings with resolution tracking, offers to fix, re-reviews. Use when user says "code review", "review and fix", "fix RV## findings", or "re-review RV##".
---

# Review & Fix

**Input**: Scope of code to review (files, epic, story)
**Output**: RV## document with findings, resolution log, and verdict
**Pre-cond**: Code exists and is in a reviewable state
**Post-cond**: All findings addressed or documented with resolution status
**Next**: create-changelog

## Trigger Phrases

| Action | Trigger |
|--------|---------|
| Start review | "Code review EP##" or "Review EP## stories ST01–ST08" |
| Fix findings | "Fix EP##-RV## findings" or "Address review EP##-RV##" |
| Re-review | "Re-review EP##-RV##" |

## Workflow

### Phase 1: Review

- [ ] Load the code-review skill
- [ ] Review the specified scope
- [ ] Create RV## file using RV-TEMPLATE in `changelogs/{EP--slug}/`
- [ ] Output findings: Praise, Critical Issues, Refactoring Opportunities
- [ ] State: **CHANGES REQUESTED** or **APPROVED**

### Phase 2: Fix (if CHANGES REQUESTED)

- [ ] Ask: "Would you like me to fix these findings?"
- [ ] If yes: fix each Critical Issue, then Refactoring Opportunities
- [ ] Follow code-change-workflow for each fix
- [ ] Two-Strike Rule applies to each fix
- [ ] Update the RV## Resolution Log after each fix with status:
  - ✅ **Fixed** — Implemented as suggested
  - 🔄 **Revised** — Finding valid, solved differently than suggested
  - ⏭️ **Deferred** — Not fixing now, tracked in separate work item
  - ❌ **Won't Fix** — Disagreed with finding, justification required

### Phase 3: Re-review (`delegate: true` — re-review reads many files; isolate if possible)

- [ ] After fixes applied, re-read reviewed files and check Resolution Log
- [ ] Confirm all findings have a resolution status
- [ ] Update RV## verdict:
  - 🟢 **Passed** — All findings resolved
  - 🟡 **Conditional Pass** — Deferred items tracked, no blockers
  - 🔴 **Still Blocked** — Critical issues remain

### Phase 4: Document

- [ ] Create changelog for the review/fix work
- [ ] Update CODEMAP if structure changed
```

### refactor.md

```markdown
---
description: Structured refactoring with regression safety. Use when user says "refactor" or identifies code to restructure.
---

# Refactor

**Input**: What to refactor and why
**Output**: Refactored code with preserved behavior
**Pre-cond**: All tests pass before starting
**Post-cond**: All tests still pass after
**Next**: review-and-fix

## Workflow

### 1. Scope & Justify

- [ ] Identify exactly what's being refactored and why
- [ ] Confirm with user: "Refactoring {scope} because {reason}. Correct?"
- [ ] Run existing tests — they MUST pass before starting

### 2. Plan

- [ ] List the specific changes (extract function, rename, restructure)
- [ ] Identify risk areas (public API changes, type changes)
- [ ] Get user approval on plan

### 3. Execute (incremental)

- [ ] Make ONE change at a time
- [ ] Run tests after each change (`delegate: true` — isolate test output)
- [ ] If tests fail → revert that change, investigate
- [ ] Two-Strike Rule applies

### 4. Verify

- [ ] All original tests pass (`delegate: true` — isolate full test suite output)
- [ ] No new type errors
- [ ] No behavior changes (unless explicitly intended)
- [ ] Create changelog
```

### onboard.md

```markdown
---
description: Bootstrap a new session or agent to the codebase. Use when starting a new conversation or when user says "onboard me".
---

# Onboard

**Input**: Which area of the codebase to work on (or "general")
**Output**: Agent is oriented and ready to work
**Pre-cond**: None
**Post-cond**: Agent has read bootstrap files and memory

## Workflow

### 1. Read Bootstrap Files (in order)

1. `AGENT.md` — persona and communication style
2. `.agents/memory/{branch}/current-focus.md` — where we left off
3. `RULES.md` — constraints
4. `PLAYBOOK.md` — available workflows and skills
5. `CODEMAP.md` — project structure

### 2. Read Area-Specific Context (if specified)

- Read the CONTEXT.md for the target directory
- Read the CODEMAP.md for the target directory (if exists)

### 3. Summarize Orientation

Tell the user:
- "I've read the project context. Currently working on {current focus}."
- "Last session completed {X}. Next step is {Y}."
- "Any blockers: {list or none}."
- "Ready to continue. What would you like to work on?"
```

### retrospective.md

```markdown
---
description: Sprint/period retrospective — what went well, what didn't, action items. Use after sprint-summary or when user says "retrospective".
---

# Retrospective

**Input**: Time period (default: last 7 days)
**Output**: Retrospective document with action items
**Pre-cond**: Sprint summary exists (or create one first)
**Post-cond**: Action items documented
**Next**: (next sprint planning)

## Workflow

### 1. Gather Data

- Read the sprint summary for the period
- Review changelogs for completed work
- Check blocked-items.md for unresolved issues

### 2. Analyze

Ask the user:
1. **What went well?** (keep doing)
2. **What was frustrating?** (stop or change)
3. **What do you want to try next?** (experiment)

### 3. Document

Create in `docs/retrospective/{TIMESTAMP}-retro.md`:

```markdown
# Retrospective: {Date Range}

## What Went Well
- {Item}

## What Needs Improvement
- {Item}

## Action Items
- [ ] {Action} — Owner: {who}

## Experiments for Next Sprint
- {Experiment}
```
```

### context-refresh.md

```markdown
---
description: Update stale CODEMAP and CONTEXT files for a directory. Use when codebase has drifted from documentation.
---

# Context Refresh

**Input**: Target directory
**Output**: Updated CODEMAP.md and optionally CONTEXT.md
**Pre-cond**: Directory exists with source files
**Post-cond**: Documentation matches current code
**Next**: —

## Workflow

### 1. Scan

- Read existing CODEMAP.md (if exists)
- List current directory contents
- Identify new files, removed files, changed purposes

### 2. Diff

- Compare existing CODEMAP entries against actual files
- Flag: added files, removed files, stale descriptions
- Report drift to user

### 3. Update

- Rewrite CODEMAP.md with current state
- Ask: "Should I also update CONTEXT.md for this area?"
- If yes, review and update patterns/data flow sections
```

### prototype.md

```markdown
---
description: Quick HTML prototype for visual validation before implementation. Use when user says "prototype" or needs to visualize before building.
---

# Prototype

**Input**: Feature idea or UX spec
**Output**: Interactive HTML prototype in `.agents/prototypes/`
**Pre-cond**: Feature idea is clear enough to visualize
**Post-cond**: User has validated (or rejected) the visual direction
**Next**: discover-and-plan or create-epic

## Workflow

### 1. Clarify

- What are we prototyping? (full page, single component, interaction)
- What fidelity? (wireframe, styled, interactive)
- Which viewports? (desktop, mobile, both)

### 2. Build

- Create a single self-contained HTML file in `.agents/prototypes/{slug}.html`
- Include inline CSS and JS (no dependencies)
- Make it interactive where possible (click handlers, state changes)

### 3. Review

- Present to user for feedback
- Iterate if needed (max 2 iterations, then decide direction)
- Document decisions for the eventual epic/spec
```

---

## Appendix C: Core Skills

Skills from v1 are unchanged (v3 adds no new skills — RFC/ADR/AGN use workflows and templates, not skills). Create these in `.agents/skills/`:

- **`document-stop-point/SKILL.md`** — Always included. Serializes discussion for context resume.
- **`implement-story/SKILL.md`** — Always included. Four-phase story implementation.
- **`write-a-skill/SKILL.md`** — Always included. Meta-skill for creating new skills.
- **`code-review/SKILL.md`** — If code review selected.
- **`architecture-consultant/SKILL.md`** — If architecture consultation selected.
- **`bdd/SKILL.md`** — If BDD testing selected.
- **`tdd/SKILL.md`** — If TDD selected.

See v1 KICKSTART.md for full skill templates (unchanged in v2).

---

## Appendix D: Token-Saving Strategies

> **Golden Rule #2**: Token Cautious — read less, read smarter.

### What This Is

A discipline system that constrains how AI agents read files — making them **read less and read smarter**. Without this, agents burn tokens (= cost + context window) on exploratory file reading that provides no value. The goal: agent sessions last longer and cost less.

### The Problem

Story implementation burns tokens on exploratory file reading. An agent reads 10 files when only 3 matter.

### Strategy 1: Story-Scoped Read Lists (highest impact)

Every story in a Design Spec includes a **Read List**:

```markdown
### EP01-ST03: Auth Middleware
**Read List**:
- `src/lib/auth.ts` — current auth config (look at: providers, callbacks)
- `src/types/auth.ts` — role types (look at: UserRole enum)
- `src/app/middleware.ts` — current middleware (look at: matcher config)
**Patterns to follow**: See `src/lib/auth-helpers.ts` for role guard pattern
```

The agent reads ONLY these files. No exploring. If blocked, reads CODEMAP to find more.

### Strategy 2: CODEMAP-Conditional Protocol (updated v4)

CODEMAP is a navigation aid, not a mandatory tax on every interaction.

```
WHEN UNFAMILIAR:  Read CODEMAP → identify relevant files → read those files
WHEN YOU KNOW:    Go direct to the file — skip CODEMAP
WHEN UNSURE:      Read CODEMAP, then ask the human (Golden Rule #4)
NEVER:            List directory → read everything → figure out what matters
```

### Strategy 3: Interface-First Reading

```
ALWAYS: Read types/interfaces first → read implementations only if needed
NEVER:  Read full implementation to understand what a function does
```

### Strategy 4: Context Budget Rule

Before reading more than 5 files, the agent must ask:
**"I'm about to read {N} files. Do I need all of these, or can you narrow the scope?"**

### Strategy 5: Pre-Built Snippets in Skills

For common patterns (new component, new hook, CRUD endpoint), skills provide templates. The agent fills in specifics instead of reading existing code for examples.

### Strategy 6: Delegation for Verbose Work (new v4)

Some tasks produce verbose output that burns tokens in the main conversation: test suite runs, lint reports, large diffs, deep file exploration.

Mark these steps with `delegate: true` in workflow definitions. When a platform supports forked contexts (subagents, background tasks, Task tool), the work runs in an isolated context and only a summary returns to the main conversation.

```
WITHOUT delegation:
  Main context: runs 200 tests → 500 lines of output consumed → context shrinks
  
WITH delegation:
  Fork: runs 200 tests → 500 lines consumed in fork (discarded after)
  Main context: receives "3 tests failed: auth, cart, checkout" → 1 line consumed
```

If the platform does not support delegation, fall back to Strategies 1–5.

### Strategy 7: Summary Tools

`.agents/tools/summarize.sh` (future) — reads a file and outputs only exports + types + function signatures without implementation bodies. Fraction of the tokens.

### Measuring Token Waste

Signs of token waste:
- Agent reads >5 files before writing any code
- Agent reads a file it already read in the same session
- Agent reads full implementations when it only needs the interface
- Agent explores directories without checking CODEMAP first
- Verbose command output (test runs, builds) consumed in main context when delegation is available

---

## Appendix E: Platform Adapters Reference

### What Is a Platform Adapter?

A thin bridge file that maps `.agents/` governance artifacts to a specific AI platform's native configuration format. The adapter is the ONLY platform-specific piece — everything else stays in `.agents/`.

```
.agents/ (canonical, platform-agnostic)
    ↓ adapter generates ↓
Platform-specific files (thin bridge, imports from .agents/)
```

### Adapter Mapping Table

| Governance Artifact | Claude Code | Amp | Cursor | No Adapter |
|---|---|---|---|---|
| `AGENT.md` (persona) | `CLAUDE.md` with `@imports` | `AGENT.md` (native) | `.cursorrules` | Read manually |
| `.agents/skills/` | Symlink to `.claude/skills/` | Native (already reads `.agents/skills/`) | N/A | Read manually |
| `.agents/guardrails.yml` | `.claude/settings.json` hooks | Agent hooks config | N/A | Documented constraints |
| `.agents/integrations.yml` | `.mcp.json` | MCP config | N/A | Manual setup |
| `delegate: true` hints | Subagent with `context: fork` | Task tool | N/A | Fall back to token heuristics |

### When NOT to Generate an Adapter

- You use multiple AI platforms interchangeably — keep governance portable, skip adapters
- Your platform already reads the canonical files (e.g., Amp reads `AGENT.md` natively)
- You prefer documented constraints over automated enforcement

### Adapter Maintenance Rule

Adapters are **generated output, not source of truth**. If governance changes, regenerate the adapter. Never edit adapter files directly — edit the canonical `.agents/` files instead.

---

## Optional Addon Packs

Not part of the core kit. Load separately after kickstart.

| Pack | What it adds |
|------|-------------|
| **Frontend Framework** | React/Next.js, Svelte, Vue rules in RULES.md + CONTEXT.md |
| **Test Framework** | Playwright, Vitest/Jest, Cypress config + skills |
| **CI/CD** | GitHub Actions, GitLab CI pipeline definitions |
| **Design System** | Chakra UI, Tailwind, Shadcn-specific atomic constraints |

---

## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 4.0 | 2026-03-01 | Golden Rules (top-level governing principles), platform adapters (optional Phase 7), abstract guardrails (`.agents/guardrails.yml`), delegation hints (`delegate: true` for context isolation), CODEMAP conditional (navigation aid, not mandate), integrations spec (`.agents/integrations.yml`), token-saving Strategy 6 (delegation for verbose work) |
| 3.0 | 2026-02-28 | New work items (RFC, ADR, AGN, RV), epic lifecycle/freeze rule, two-stage completion model, standalone changelogs, plan statuses, code review resolution log, decision flow, create-rfc workflow |
| 2.0 | 2026-02-28 | Workflow chains, 7 new workflows, memory system, tools, token-saving, Epic/DS boundary |
| 1.0 | 2026-02-28 | Initial release — extracted from thai-learning project governance |
