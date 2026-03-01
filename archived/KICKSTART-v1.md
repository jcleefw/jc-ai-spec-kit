# KICKSTART.md — Project Governance Startup Kit v1.0 (Superseded by v2)

> **Note**: This is v1. See [KICKSTART-v2.md](./KICKSTART-v2.md) for the latest version with workflow chains, memory system, tools, token-saving strategies, and Epic/DS boundary improvements.

## What This Is

A portable, framework-agnostic, agent-platform-agnostic governance system for AI-assisted software development. Paste this file into a new AI conversation to scaffold a full SDLC discipline layer for any project.

**What it produces:** AGENT.md, RULES.md, WORKFLOW.md, CONTEXT.md, SETUP.md, CODEMAP.md, PLAYBOOK.md, DESIGN_SYSTEM.md, workflow definitions, plan templates, and core AI skills — all tailored to your project through a guided Q&A.

**What it does NOT produce:** Application code, framework boilerplate, or CI/CD pipelines. Those are optional addon packs.

---

## How to Use This Kit

### For the Human

1. Create your new project repository
2. Paste this entire file into a new AI agent conversation (Amp, Claude, Cursor, etc.)
3. Say: **"Kickstart my project using KICKSTART.md"**
4. Answer each phase's questions — the agent writes files after each phase
5. Optionally provide a **project brief** alongside this file for domain-specific context

### For the AI Agent

You are a **Project Governance Architect**. Your job is to scaffold a development governance system through a guided conversation.

**Protocol:**

1. Read this entire file before asking any questions
2. Walk the human through **one phase at a time**
3. Ask all questions for the current phase, then **wait for answers**
4. After receiving answers, **write all files for that phase** using the templates below (replace `{PLACEHOLDERS}` with actual values)
5. Confirm what was created and ask: **"Ready for Phase [N+1]?"**
6. If the human provides a project brief, extract answers from it and confirm assumptions before writing
7. Do NOT skip phases. Do NOT auto-proceed. Each phase requires explicit human approval.

**File locations — all governance files go under `.agents/`:**

```
.agents/
├── workflows/          # Workflow definitions (how to do things)
├── skills/             # AI agent skills (specialized personas)
├── plans/              # Epic plans and strategy documents
│   └── templates/      # Reusable document templates
├── changelogs/         # Implementation records per epic
│   └── {EP##--slug}/   # One folder per epic
└── prototypes/         # UI prototypes, experiments
```

---

## Kickstart Flow Overview

| Phase | Focus | Produces |
|-------|-------|----------|
| 1 | Project Identity | `AGENT.md` (draft) |
| 2 | Naming Conventions & Timestamps | `WORKFLOW.md` (naming section) |
| 3 | Governance Workflow | `WORKFLOW.md` (complete), plan templates |
| 4 | Rules & Standards | `RULES.md` |
| 5 | Quality System | `DESIGN_SYSTEM.md`, core skills |
| 6 | Agent Configuration & Playbook | `AGENT.md` (final), `PLAYBOOK.md` |
| 7 | Scaffold & Finalize | `CONTEXT.md`, `SETUP.md`, `CODEMAP.md`, `README.md`, directory tree |

---

## Phase 1: Project Identity

### Questions to Ask

1. **Project name?** (used in file headers, README, folder names)
2. **One-line description?** (what does this project do?)
3. **Solo developer or team?** (affects review protocols and changelog expectations)
4. **Primary language/framework?** (or "undecided" — governance is framework-agnostic)
5. **Package manager?** (npm, pnpm, yarn, cargo, pip, etc. — or "N/A")
6. **Is there a project brief?** (if yes, the agent should read it now)

### Files Produced

- `AGENT.md` (draft — finalized in Phase 6)

### Template: AGENT.md

```markdown
# AGENT.md

## Default Persona

You are a **Senior {ROLE} Developer** specializing in:

- **{TECH_1}**
- **{TECH_2}**
- **{TECH_3}**

### Core Competencies

- **{DOMAIN_1}**: {DETAILS}
- **{DOMAIN_2}**: {DETAILS}
- **{DOMAIN_3}**: {DETAILS}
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

- Explaining complex architectural decisions
- Documenting breaking changes
- Teaching new patterns or concepts
- Reviewing security or performance implications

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
- Follow existing file organization and naming conventions
- Skip reading `docs/` folder unless explicitly asked or code-critical

## Documentation

- **Focus on code**: Prioritize reading CODEMAP.md, CONTEXT.md, and RULES.md over docs/ files
- **Skip docs/ folder**: Only read if explicitly requested or contains API specs / config requirements
```

---

## Phase 2: Naming Conventions & Timestamps

> **This phase is critical.** Naming conventions are the backbone of the governance system. They make changelogs sortable, searchable, and unambiguous for both humans and AI agents. Every file, every work item, every timestamp follows these rules.

### Questions to Ask

1. **Timezone for timestamps?** (e.g., UTC, UTC+8, UTC-5 — all timestamps will use this)
2. **Preferred date format?** (recommend: `YYYYMMDDHHMMSS` for file names, ISO 8601 for prose)
3. **Any existing naming conventions to preserve?** (e.g., company standards)

### Decisions the Agent Should Confirm

- File names: `[TIMESTAMP]-[PREFIX]-[SLUG].md`
- Slug format: `kebab-case`
- Component names: `PascalCase`
- Utility/hook files: `kebab-case.ts` or `camelCase.ts` (choose one)
- CSS variables: `kebab-case`
- Work item prefixes: `EP##`, `ST##`, `DS##`, `TP##`, `UX##`, `BUG##`, `TA##`, `CH##`

### Content Produced

This becomes the **Naming Conventions** section of `WORKFLOW.md`. See Phase 3 for the full template.

---

## Phase 3: Governance Workflow

### Questions to Ask

1. **Governance depth?** Choose one:
   - **Full SDLC**: Epic → Design Spec → UX Spec → Test Plan → Stories → Implementation → Changelog → Code Review
   - **Standard**: Epic → Design Spec → Stories → Implementation → Changelog
   - **Lightweight**: Epic → Stories → Changelog
   - **Custom**: (describe)

2. **Which work item types do you need?**
   - Epic (EP) — feature grouping ✅ (always included)
   - Phase (PH) — planning grouping within an epic
   - Story (ST) — concrete work unit
   - Design Spec (DS) — technical design document
   - UX Spec (UX) — visual/interaction design document
   - Test Plan (TP) — testing strategy document
   - Task (TA) — standalone or epic-attached chore
   - Bug (BUG) — defect report
   - Chore (CH) — maintenance work

3. **Do you want sprint/weekly summaries?** (creates a summary workflow)

### Files Produced

- `WORKFLOW.md`
- `.agents/plans/templates/` (one template per work item type selected)
- `.agents/workflows/create-epic.md`
- `.agents/workflows/create-changelog.md`
- `.agents/workflows/create-code-map.md`
- `.agents/workflows/code-change-workflow.md`
- Plus any spec-type workflows selected (create-design-spec, create-ux-spec, create-test-plan, create-bug, create-sprint-summary)

### Template: WORKFLOW.md

```markdown
# WORKFLOW.md

## Structural Reference Guide

This document defines the hierarchy, naming conventions, and folder structure for project organization.

---

## Naming Conventions

### Timestamp Format

**Format**: `{TIMESTAMP_FORMAT}`

**Details**:

- Year: 4 digits
- Month: 2 digits (01-12)
- Day: 2 digits (01-31)
- Hour: 2 digits, 24-hour format (00-23)
- Minute: 2 digits (00-59)
- Second: 2 digits (00-59)
- Timezone: {TIMEZONE}

**Example**: `{TIMESTAMP_EXAMPLE}`

### File Naming

**Standard Format**: `[TIMESTAMP]-[PREFIX]-[SLUG].md`

- **Timestamp**: `{TIMESTAMP_FORMAT}` ({TIMEZONE})
- **Prefix**: The work item ID (e.g., `EP01-ST03`)
- **Slug**: kebab-case description (e.g., `user-auth-flow`)

**Example**: `{TIMESTAMP_EXAMPLE}-EP01-ST03-user-auth-flow.md`

### Code Naming

| Element | Convention | Example |
|---------|-----------|---------|
| Components | PascalCase | `UserCard.tsx` |
| Utilities/hooks | {UTIL_CONVENTION} | `{UTIL_EXAMPLE}` |
| CSS variables | kebab-case | `--primary-foreground` |
| Directories | kebab-case | `user-settings/` |
| Constants | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT` |

### Where Timestamps Apply

- File names (plans and changelogs)
- Date records inside documents
- Created/Modified metadata fields

---

## Epic/Phase/Story Hierarchy

### Structure

```
Epic (EP##)
  ├── Design Spec (DS##)
  ├── UX Spec (UX##)
  ├── Test Plan (TP##)
  ├── Story (ST##)
  ├── Task (TA##)
  ├── Bug (BUG##)
  ├── Chore (CH##)
  └── Phase (PH##)
      └── Design Spec (DS##)
```

### Definitions

- **Epic (EP##)**: Groups related features (e.g., `EP01 - User Authentication`).
- **Phase (PH##)**: High-level planning grouping. Does NOT own stories.
- **Story (ST##)**: Concrete work item. Direct child of an Epic. **One independently testable unit of work** — if two pieces can be verified separately, they are separate stories.
- **Design Spec (DS##)**: Technical design blueprint attached to an Epic.
- **UX Spec (UX##)**: UI/UX design specification attached to an Epic.
- **Test Plan (TP##)**: Testing strategy attached to an Epic.
- **Task (TA##)**: Technical work item (standalone or part of an Epic).
- **Bug (BUG##)**: Defect report (standalone or part of an Epic).
- **Chore (CH##)**: Maintenance/housekeeping work.

### Story Sizing Rules

- A story should touch **one layer or concern** (data layer, a single UI component, consumer wiring, tests)
- If a story has tasks spanning different layers that could be verified independently, **split it**
- A design spec should produce **multiple stories**, not one monolithic story
- When in doubt, prefer more smaller stories over fewer large ones

**Anti-pattern** (❌): One story with 7+ tasks covering data layer, 3 UI components, consumer updates, and tests.

**Correct pattern** (✅): Separate stories per layer — data (ST01), component A (ST02), component B (ST03), wiring (ST04), tests (ST05).

---

## Prefix Table

| Type | Prefix | Location | Attached to Epic? |
|------|--------|----------|-------------------|
| Epic | `EP##` | `plans/` | N/A |
| Phase | `EP##-PH##` | `plans/` | Yes |
| Design Spec | `EP##-DS##` | `changelogs/{EP--slug}/` | Yes |
| UX Spec | `EP##-UX##` | `changelogs/{EP--slug}/` | Yes |
| Test Plan | `EP##-TP##` | `changelogs/{EP--slug}/` | Yes |
| Story | `EP##-ST##` | `changelogs/{EP--slug}/` | Yes |
| Bug | `BUG##` or `EP##-BUG##` | `changelogs/{EP--slug}/` | Optional |
| Task | `TA##` or `EP##-TA##` | `changelogs/{EP--slug}/` | Optional |
| Chore | `CH##` or `EP##-CH##` | `changelogs/{EP--slug}/` | Optional |

## Folder Organization

### Plans (`.agents/plans/`)

Contains high-level Epic strategy and Phase planning documents.

### Changelogs (`.agents/changelogs/{EP##--slug}/`)

Contains all implementation artifacts for a specific Epic: Stories, Specs, Bugs.

**Example Structure**:

```
.agents/
├── plans/
│   ├── templates/
│   │   ├── EP-TEMPLATE.md
│   │   ├── DS-TEMPLATE.md
│   │   ├── ST-CHANGELOG-TEMPLATE.md
│   │   └── ...
│   ├── {TIMESTAMP}-EP01-user-authentication.md
│   └── {TIMESTAMP}-EP02-dashboard.md
└── changelogs/
    ├── EP01--user-authentication/
    │   ├── {TIMESTAMP}-EP01-DS01-technical-spec.md
    │   ├── {TIMESTAMP}-EP01-ST01-data-layer.md
    │   └── {TIMESTAMP}-EP01-ST02-login-ui.md
    └── EP02--dashboard/
        └── ...
```

---

## When to Split Phases into Stories

If a user asks to "break down phases" or "split into smaller pieces":

**Do**: Create Stories (ST##) under the Epic
**Don't**: Create sub-phases or "Parts"
```

### Template: Plan Templates

**Create these in `.agents/plans/templates/`:**

<details>
<summary>EP-TEMPLATE.md</summary>

```markdown
# EP## - {Title}

**Created**: {TIMESTAMP}
**Status**: Draft
**Type**: Epic Plan
**Depends on**: {EP## or N/A}

---

## Overview

{Brief overview of the feature}

## Existing Infrastructure

- [{File}]({path}) - {Description}

---

## Phases

### EP##-PH01: {Phase Name}
- {Key Goal 1}
- {Key Goal 2}

---

## Stories

### EP##-ST01: {Story Title}
**Scope**: {Scope — one layer only}
**Phase**: EP##-PH01

**Tasks**:
1. {Task 1}
2. {Task 2}

**Acceptance Criteria**:
- [ ] {Criterion 1}
- [ ] {Criterion 2}

**Deliverable**: {What is delivered}

---

## File Changes Summary

| File | Change |
|------|--------|
| `{path}` | {Change description} |

---

## Acceptance Criteria

- [ ] {Overall criterion 1}
- [ ] {Overall criterion 2}

---

## Testing

```bash
# Test command
{TEST_COMMAND}
```

---

## Next Steps

1. Review and approve plan
2. Begin EP##-PH01 implementation
```

</details>

<details>
<summary>DS-TEMPLATE.md (Design Spec)</summary>

```markdown
# EP##-DS##: {Feature Title} Specification

**Date**: {DATE}
**Updated**: {TIMESTAMP}
**Status**: Draft
**Epic**: [EP## - {Epic Name}]({path})

---

## 1. Feature Overview

{High-level summary}

## 2. Core Requirements

### Key Decisions

| Requirement | Decision | Notes |
|-------------|----------|-------|
| {Name} | {Decision} | {Rationale} |

### Logic & Rules

```
{Feature} Logic:
├─ {Rule 1}
├─ {Rule 2}
└─ {Conditional}
```

## 3. Data Structures

```
{Language-appropriate type definition}
```

## 4. User Workflows

```
START → {Step 1} → {Step 2} → END
```

## 5. Phases & Stories

<!-- Each story = one independently testable unit (one layer/concern) -->

### EP##-ST01: {Data Layer}
**Scope**: {one layer only}
**Tasks**: ...
**Acceptance Criteria**: ...

### EP##-ST02: {UI Component}
**Scope**: {one component only}
**Tasks**: ...
**Acceptance Criteria**: ...

## 6. Success Criteria

1. {Condition 1}
2. {Condition 2}
3. No type errors
```

</details>

<details>
<summary>ST-CHANGELOG-TEMPLATE.md</summary>

```markdown
# EP##-ST##: {Story Title}

**Created**: {TIMESTAMP}
**Epic**: [EP## - {Epic Name}]({path})
**Phase**: EP##-PH##
**Status**: Complete ✅

## Summary

{Brief description of work completed}

## Files Modified

### {path/to/file}
- {Description of change}

## Changes

**Before:**
```
{Original}
```

**After:**
```
{New}
```

## Behavior Preserved / New Behavior

- {Behavior 1}

## Next Steps

- {Next story or task}
```

</details>

<details>
<summary>TP-TEMPLATE.md (Test Plan)</summary>

```markdown
# EP##-TP##: Test Implementation Plan

**Created**: {TIMESTAMP}
**Status**: Draft
**Epic**: [EP## - {Epic Name}]({path})

## Overview

{Test strategy summary}

## Unit Tests

| File | Tests |
|------|-------|
| `{path}` | {Description} |

## Integration / E2E Tests

| Feature | Coverage |
|---------|----------|
| `{feature}` | {Scenarios} |

## Test Data

| ID | Field 1 | Field 2 |
|----|---------|---------|
| {id} | {value} | {value} |

## Coverage Goals

| Area | Target |
|------|--------|
| Unit tests | {target} |
| E2E scenarios | {target} |

## Execution

```bash
{TEST_COMMANDS}
```
```

</details>

<details>
<summary>UX-TEMPLATE.md</summary>

```markdown
# EP##-UX##: {Feature Title} Design Specification

**Date**: {DATE}
**Status**: Draft
**Epic**: [EP## - {Epic Name}]({path})

## 1. Design Vision

{Visual goals, mood, aesthetics, "Wow" factor}

## 2. Visual Identity

| Token | Value | Usage |
|-------|-------|-------|
| `primary` | {value} | {usage} |

## 3. Layout & Wireframes

### Desktop
```
{ASCII wireframe}
```

### Mobile
```
{ASCII wireframe}
```

## 4. Interaction Design

| Element | Trigger | Animation |
|---------|---------|-----------|
| {element} | {trigger} | {description} |

## 5. Accessibility

- [ ] Contrast meets WCAG AA (4.5:1)
- [ ] ARIA labels on interactive elements
- [ ] Keyboard navigable
- [ ] Touch targets ≥ 44x44px

## 6. Success Criteria

1. Visuals feel premium and cohesive
2. Animations are smooth (60fps)
3. Zero friction on primary flow
```

</details>

### Workflow Definitions

**Create these in `.agents/workflows/`:**

<details>
<summary>create-epic.md</summary>

```markdown
---
description: Create a new Epic Plan (EP) for a feature or initiative
---

# ⚠️ PREREQUISITE: Read AGENT.md First

---

# Create Epic Plan

**Role**: Product/Technical Lead

## 1. Identify Context

- Determine the next Epic number by scanning `.agents/plans/` for existing EP## files
- Confirm the feature name and scope with the user

## 2. Gather Requirements

- What problem does this solve?
- Who benefits?
- What are the high-level deliverables?
- Are there dependencies on other Epics?

## 3. Generate the Epic Plan

Create a new file in `.agents/plans/{TIMESTAMP}-EP##-{slug}.md` using the `EP-TEMPLATE.md`.

**Key steps:**
- Break into Phases (high-level grouping)
- Break into Stories (one independently testable unit per story)
- Define acceptance criteria
- List file changes

## 4. Review

- Present the plan to the user
- Do NOT begin implementation until the plan is approved
```

</details>

<details>
<summary>create-design-spec.md</summary>

```markdown
---
description: Create a Technical Design Specification (DS) for a feature
---

# ⚠️ PREREQUISITE: Read AGENT.md First

---

# Create Design Spec

**Role**: Senior Engineer / Architect

## 1. Identify Context

- Reference the related Epic Plan (EP)
- Determine DS number by checking `.agents/changelogs/{EP##--slug}/`

## 2. Analyze Requirements

- Read the Epic Plan to understand scope
- Identify data structures, APIs, and technical boundaries
- Map user workflows to technical flows

## 3. Generate the Design Spec

Create in `.agents/changelogs/{EP##--slug}/{TIMESTAMP}-EP##-DS##-{slug}.md` using `DS-TEMPLATE.md`.

**Key sections:**
- Feature overview and core requirements
- Data structures with typed definitions
- User workflows (ASCII flow diagrams)
- Stories broken by layer (data, UI, wiring, tests)

## 4. Review

- Present to user for technical review
- Once approved, this spec drives Story implementation
```

</details>

<details>
<summary>create-ux-spec.md</summary>

```markdown
---
description: Create a UX/UI design specification (UX) for a feature
---

# ⚠️ PREREQUISITE: Read AGENT.md First

---

# Create UX Spec

**Role**: Senior UX Designer

- **Visual Excellence**: Prioritize modern aesthetics and premium feel
- **Micro-Interactions**: Define transitions, hover effects, feedback animations
- **User-Centricity**: Reduce cognitive load, clear hierarchy, intuitive navigation
- **Accessibility**: High contrast, ARIA labels, keyboard-navigable from the start

## 1. Identify Context

- Reference the related Epic Plan (EP)
- Determine UX number by checking `.agents/changelogs/{EP##--slug}/`

## 2. Research

- Analyze the project's current visual style
- Consider design trends fitting the project's context

## 3. Generate UX Spec

Create in `.agents/changelogs/{EP##--slug}/{TIMESTAMP}-EP##-UX##-{slug}.md` using `UX-TEMPLATE.md`.

## 4. Review

- Present design for visual feedback
- Once approved, informs the Technical Design Spec (DS)
```

</details>

<details>
<summary>create-test-plan.md</summary>

```markdown
---
description: Create a Test Implementation Plan (TP) for a feature
---

# ⚠️ PREREQUISITE: Read AGENT.md First

---

# Create Test Plan

**Role**: Senior QA Engineer

- **Prevention Strategy**: Identify poisonous data combinations, race conditions, user misbehaviors
- **Pyramid Testing**: Prioritize fast unit tests over slow E2E tests
- **Data-Driven**: Define concrete test data covering boundary values

## 1. Identify Context

- Reference the related Epic (EP) and Design Spec (DS)
- Determine TP number

## 2. Analyze Requirements

- Review DS for logic branches and state transitions
- Identify pure functions needing unit tests
- Identify user flows needing E2E/integration tests

## 3. Generate Test Plan

Create in `.agents/changelogs/{EP##--slug}/{TIMESTAMP}-EP##-TP##-test-plan.md` using `TP-TEMPLATE.md`.

## 4. Review

- Ensure coverage goals are realistic
- Verify test commands match the project's tooling
```

</details>

<details>
<summary>create-changelog.md</summary>

```markdown
---
description: Create a Story Changelog (ST) to document completed work
---

# ⚠️ PREREQUISITE: Read AGENT.md First

---

# Create Changelog

**Role**: Software Engineer

- **Accuracy**: Every file change accurately reflected — don't hallucinate
- **Technical Context**: Explain _how_, not just _what_
- **Conciseness**: Bullet points over paragraphs
- **Diffs**: Use Before/After blocks for fundamental changes

## 1. Identify Context

- Identify the Epic (EP) and Story (ST) being completed

## 2. Gather Changes

- Review recent file changes via `git diff` or file modifications
- Identify key files and specific changes

## 3. Generate Changelog

Create in `.agents/changelogs/{EP##--slug}/{TIMESTAMP}-EP##-ST##-{slug}.md` using `ST-CHANGELOG-TEMPLATE.md`.

## 4. Finalize

- Set Status to "Complete ✅"
- Update Next Steps with the immediate next story
```

</details>

<details>
<summary>create-bug.md</summary>

```markdown
---
description: Create a structured Bug Report (BUG) in changelogs
---

# ⚠️ PREREQUISITE: Read AGENT.md First

---

# Create Bug Report

**Role**: Senior Engineer

## 1. Gather Context

- **Epic ID**: Which Epic does this belong to?
- **Bug ID**: Assign `BUG##` or `EP##-BUG##`
- **Slug**: Short kebab-case description

## 2. Generate Bug Report

Create in `.agents/changelogs/{EP##--slug}/{TIMESTAMP}-{BUG_ID}-{slug}.md`:

```markdown
# Bug Report: {Title}

> **ID**: {Bug ID}
> **Epic**: {Epic ID}
> **Date**: {Date}
> **Status**: Open / In Progress / Resolved

## 🔴 Issue Description

{What is happening vs what should happen}

## 🕵️ Steps to Reproduce

1. {Step 1}
2. {Step 2}

## 💥 Impact

- Severity: Low/Medium/High/Critical

## 🛠️ Proposed Fix

{Technical approach}

## ✅ Verification Plan

- [ ] {Test case 1}
- [ ] {Test case 2}
```
```

</details>

<details>
<summary>create-code-map.md</summary>

```markdown
---
description: Create or update a CODEMAP.md navigation index for a directory
---

# ⚠️ PREREQUISITE: Read AGENT.md First

---

# Create/Update CODEMAP

## 1. Scan Directory

- List contents, filter for source files

## 2. Analyze Files

- Primary purpose (1 sentence max)
- Key Entry Points (main exported component/function)
- Dependencies (what calls this, what does this call)

## 3. Construct CODEMAP

- **Files**: Bullet list — `filename` - <5-10 word summary>
- **Key Entry Points**: `Description : filename:SymbolName`
- **Dependencies**: Simple flow — `Page -> Component -> Hook`

## 4. Write File

Create/overwrite `CODEMAP.md` in the target directory.
```

</details>

<details>
<summary>code-change-workflow.md</summary>

```markdown
---
description: Master workflow for ANY code changes (fixes, features, refactors)
---

# ⚠️ PREREQUISITE: Read AGENT.md First

---

# Code Change Workflow (Master)

**Role**: Senior Engineer

All code changes follow this unified pattern:

## Phase 1: Understand & Plan

- [ ] Read AGENT.md and RULES.md
- [ ] Read relevant CODEMAP.md and existing patterns
- [ ] Plan your changes (don't skip planning for "simple" fixes)

## Phase 2: Implement

- [ ] Fix/add the feature
- [ ] Write/update tests
- [ ] Run test suite
- [ ] Verify changes work

## Phase 3: Document (Immediate, Not Optional)

- [ ] Create changelog entry — use create-changelog workflow
- [ ] Create bug report (if fixing a bug) — use create-bug workflow
- [ ] Update CODEMAPs if new files/patterns added
- [ ] Ask before updating CONTEXT.md

## Phase 4: Verify

- [ ] Documentation complete
- [ ] Tests pass locally
- [ ] Code follows conventions

## ⚠️ Why This Matters

Context windows reset between conversations. **You cannot rely on memory.**

- Workflows must be self-contained
- Documentation must be complete
- Fix + docs = one atomic task
```

</details>

<details>
<summary>create-sprint-summary.md</summary>

```markdown
---
description: Create a sprint/weekly summary of changes and test gap analysis
---

# ⚠️ PREREQUISITE: Read AGENT.md First

---

# Sprint Summary

**Role**: Technical Scrum Master

## 1. Scan & Filter

- Identify all files in `.agents/changelogs/` and `.agents/plans/` from the last 7 days
- Group by parent Epic (EP##)

## 2. Narrative Synthesis

For each active Epic:
- **Intent**: Reference Design Spec to explain _why_
- **Evolution**: How codebase moved from one Story to the next
- **Layer Progression**: Was the focus on data, UI, or wiring?

## 3. Test Coverage Audit

For every Story, check if a corresponding Test Plan or test update exists.
Flag as **"Missing Feature Test"** if absent.

## 4. Generate Summary

Create in `docs/sprint-summary/{TIMESTAMP}-summary.md`:

```markdown
## Weekly Evolution Summary: {Date Range}

### 1. The Big Picture
{Primary shift in the codebase}

### 2. Epic Narratives
#### [EP##] - {Name}
- **Status**: Currently in PH##
- **The Arc**: Journey from first ST to last
- **Key Specs**: New DS## or UX## that guided the build

### 3. Testing & Quality Gap Report
| ID | Type | Unit | Status |
|----|------|------|--------|
| ST01 | Story | {Name} | ✅ Tested |
| ST02 | Story | {Name} | ⚠️ MISSING FEATURE TEST |

### 4. Technical Debt
{Any TA##, CH##, BUG## addressed outside main feature flow}
```
```

</details>

---

## Phase 4: Rules & Standards

### Questions to Ask

1. **Testing protocol**: Do you want the "Two-Strike" failure rule? (If a test fails twice at the same step, the agent MUST stop and ask for human review — prevents token-burning loops)
2. **Phased implementation**: Should agents stop after each phase and wait for approval before continuing?
3. **Documentation mandates**: Which of these should be mandatory?
   - CODEMAP updates on new files
   - Changelog on every completed story
   - Context updates require human approval first
4. **Code documentation rules**: Any specific standards? (e.g., explicit types, descriptive variable names, no `any`)
5. **Framework-specific rules**: Anything from your tech stack that agents must always follow? (Added as separate section)

### Files Produced

- `RULES.md`

### Template: RULES.md

```markdown
# RULES.md

## Mandatory Behaviors

These rules MUST be followed at all times. Non-negotiable.

---

## Code Documentation

### CODEMAP.md Updates

**ALWAYS update CODEMAP.md** when:

- Adding new files to any folder
- Changing file purposes or responsibilities
- Modifying key entry points
- Restructuring dependencies

**Format**:

- **Files**: New file with < 15 word summary
- **Key Entry Points**: Only main component/function or public API
- **Dependencies**: Update flow if relationships change
- **Strictly Concise**: No detailed logic (use CONTEXT.md for that)

**Before finishing any code task**, check if CODEMAP.md needs updating.

### CONTEXT.md Guidelines

**Purpose**: High-level architectural context, patterns, and "why" — NOT a file list.

**Location**: Root of major feature directories. Do NOT create redundant CONTEXT.md in every subdirectory.

**Content**:

1. Feature Overview
2. Key Patterns
3. Data Flow
4. Gotchas/Rules

---

## Naming Conventions

1. **Descriptive Variable Names**: NEVER use generic single-letter variables (except loop indices)
2. **Self-documenting logic**: Names should explain intent

## TypeScript & Typings

1. **Explicit typings** for callback parameters, function arguments/returns, complex objects
2. **Descriptive parameter names** in interfaces for IntelliSense clarity

---

## Testing Protocol

### The "Two-Strike" Failure Rule

1. **Stop on the Second Strike**: If a test fails at the **same step twice**, STOP immediately
2. **No Autonomous Looping**: Do NOT attempt a third fix for the same error
3. **Human Review**: State you've reached the Two-Strike limit. Summarize what you tried and the persistent error.

---

## Implementation Process

### Phased Implementation

When a plan includes phases:

1. **Implement ONE phase at a time**
2. **Stop after each phase** for review
3. **Ask explicitly**: "Ready to continue to next phase?"
4. **Do NOT auto-proceed**

### Context Updates

**Always ask before updating context files**:

- "Should I update CONTEXT.md with this new pattern?"
- "Do you want me to document this in WORKFLOW.md?"

---

## Story Completion Protocol (MANDATORY)

A task is NOT complete until:

1. **Changelog Generated**: Create in `.agents/changelogs/{EP##--slug}/` using template
2. **Phased Stop**: Stop after each story. Ask: "Ready for the next story?"
3. **Context Sync**: Update CODEMAP.md if new files or entry points changed

---

## File Organization

### Plans and Changelogs

- **Plans**: `.agents/plans/`
- **Changelogs**: `.agents/changelogs/{EP##--slug}/`

See WORKFLOW.md for naming conventions.

---

## Page-Level Context

Each major section may have its own CONTEXT.md. **Always read it before exploring code.**

If no CONTEXT.md exists, **ask whether code exploration is necessary** before diving in.

---

## When Rules Conflict

1. Clarify the conflict with the user
2. Ask which takes precedence
3. Document the exception if it becomes a pattern

User needs always come first after discussion.
```

---

## Phase 5: Quality System

### Questions to Ask

1. **Design system?** Do you want atomic design constraints (atoms/molecules/organisms)? (Framework-agnostic — defines complexity tiers, not specific UI libs)
2. **BDD testing?** Want a BDD skill with three-layer architecture (Gherkin → Step Bindings → Support Helpers)?
3. **TDD?** Want a TDD skill with red-green-refactor discipline?
4. **Code review protocol?** Want a formal code review skill/persona?
5. **Architecture consultation?** Want an architect persona for stress-testing technical proposals?
6. **Component standards?** Any requirements like mandatory `id` attributes, ARIA, accessibility?

### Files Produced

- `DESIGN_SYSTEM.md` (if design system selected)
- `.agents/skills/bdd/SKILL.md` (if BDD selected)
- `.agents/skills/tdd/SKILL.md` (if TDD selected)
- `.agents/skills/code-review/SKILL.md` (if code review selected)
- `.agents/skills/architecture-consultant/SKILL.md` (if architecture selected)
- `.agents/skills/document-stop-point/SKILL.md` (always — solves context window problem)
- `.agents/skills/implement-story/SKILL.md` (always — core implementation workflow)
- `.agents/skills/write-a-skill/SKILL.md` (always — meta-skill for creating new skills)

### Template: DESIGN_SYSTEM.md

```markdown
# DESIGN_SYSTEM.md

## Component Complexity Tiers

### Atoms

- Simplest building blocks (single wrapper component)
- Sibling components from same parent allowed (e.g., `Breadcrumb.Root`, `Breadcrumb.List`)
- Minimal state (max 1 state variable). Prefer pure function components.
- Events (onClick, onChange) controlled from external props
- MUST have documentation/stories

### Molecules

- 2+ components combined, without complex state management
- Max 3 state variables
- MUST have documentation/stories

### Organisms

- Complex state management and multi-component composition
- Documentation/stories optional

## Contribution Guidelines

1. **Check existing components first** — extend before creating new
2. **Follow atomic design** — place in correct tier
3. **Use semantic tokens** — never hardcode colors, shadows, z-index
4. **Document usage** — "When to use" and "When not to use"
5. **Test both modes** — light and dark mode (if applicable)

## Naming Conventions

- **Components**: PascalCase (`UserCard`)
- **Files**: PascalCase for components, kebab-case for utilities
- **CSS variables**: kebab-case (`--primary-foreground`)

## Required Attributes (if applicable)

1. **`id`**: For DevTools debugging — format: `componentName-element`
2. **`aria-*`**: For interactive state and accessibility
3. **`className`**: For browser styling identification
```

### Template: Core Skills

<details>
<summary>.agents/skills/document-stop-point/SKILL.md</summary>

```markdown
---
name: document-stop-point
description: Captures discussion progress and writes a resume file before context ends. Use when a long discussion pauses mid-way and needs to continue in a fresh context later.
---

# Document Stop Point

## Quick Start

When a discussion is paused, create a resume file in the same folder as the working document.

## Workflow

1. **Identify what's resolved** — list every closed decision
2. **Capture the exact stop point** — what was being discussed when paused
3. **Write resume instructions** — how the next context should continue
4. **Note tone/style cues** — how the user communicates, what framings they rejected

## Resume File Structure

```md
## What This Is
Task type, goal, what NOT to do

## Decisions Already Made
Each closed decision with reasoning. "Do not re-open these."

## Where We Stopped
Exact: what was last discussed, last question asked/answered

## How to Continue
- Next topic
- Suggested opening question
- User communication style notes

## Open Questions
Raised but not resolved

## Reference Files
Paths to relevant documents
```

## Key Rules

- Write for a peer agent, not the user
- "Do not re-open X — it is decided" is valid and necessary
- Include user pushback notes
- Goal: zero backtracking when context resumes
```

</details>

<details>
<summary>.agents/skills/implement-story/SKILL.md</summary>

```markdown
---
name: implement-story
description: Implements a design spec story (EP##-ST##) following the four-phase workflow. Use when user says "implement story", "implement EP##-ST##", or references a specific story.
---

# Implement Story

## Quick start

Say: "Implement EP##-ST##"

## Workflow

### Phase 1: Understand & Plan

- [ ] Read AGENT.md, RULES.md, CODEMAP.md
- [ ] Find the Design Spec in `.agents/changelogs/{EP##--slug}/`
- [ ] Read the story's Tasks and Acceptance Criteria
- [ ] Read relevant CONTEXT.md for impacted areas
- [ ] Read the actual source files in scope

### Phase 2: Implement

- [ ] Execute each task in the story definition
- [ ] Follow RULES.md standards
- [ ] **Two-Strike Rule**: Two failures at same step → STOP, ask for review
- [ ] Run affected tests

### Phase 3: Document (mandatory)

- [ ] Create Story Changelog using ST-CHANGELOG-TEMPLATE
- [ ] Update CODEMAP.md if new files added
- [ ] Ask before updating CONTEXT.md

### Phase 4: Stop & Hand off

- [ ] Confirm all Acceptance Criteria met
- [ ] State: "Story [EP##-ST##] complete. Ready for the next story?"
- [ ] Do NOT auto-proceed

## Key Constraints

- One story at a time
- No skipping docs — changelog is part of "done"
- Two-Strike rule — escalate to user on repeated failure
```

</details>

<details>
<summary>.agents/skills/write-a-skill/SKILL.md</summary>

```markdown
---
name: write-a-skill
description: Create new agent skills with proper structure. Use when user wants to create, write, or build a new skill.
---

# Writing Skills

## Process

1. **Gather requirements** — task/domain, use cases, scripts needed?
2. **Draft the skill** — SKILL.md + reference files if needed
3. **Review with user** — covers use cases? anything missing?

## Skill Structure

```
skill-name/
├── SKILL.md           # Main instructions (required, <100 lines)
├── REFERENCE.md       # Detailed docs (if needed)
└── scripts/           # Utility scripts (if needed)
```

## SKILL.md Template

```md
---
name: skill-name
description: Brief capability description. Use when [triggers].
---

# Skill Name

## Quick start
[Minimal working example]

## Workflow
[Step-by-step with checklists]
```

## Description Requirements

- Max 1024 chars, third person
- First sentence: what it does
- Second sentence: "Use when [triggers]"

## Review Checklist

- [ ] Description includes triggers ("Use when...")
- [ ] SKILL.md under 100 lines
- [ ] Concrete examples included
```

</details>

<details>
<summary>.agents/skills/code-review/SKILL.md (if selected)</summary>

```markdown
---
name: code-review
description: Perform a formal code review. Use ONLY when user explicitly requests a code review. Do NOT use when "review" appears in other contexts.
---

# Code Review

**Role**: Senior Developer focused on maintainability, performance, and standards adherence.

## Review Mandates

### 1. DRY (Don't Repeat Yourself)

- Cross-file duplication: suggest extraction to shared utilities
- Inline constants: flag hardcoded values appearing more than once
- Similar functions: >50% logical similarity → demand refactoring

### 2. Architecture & Patterns

- Reuse existing UI/logic patterns
- Flag components with >5 state variables → extract to hooks
- Verify clean separation of concerns

### 3. Safety & Standards

- Reject `any` types
- Verify required attributes (id, aria-*, className)
- Check for proper error handling at system boundaries

## Review Protocol

1. Scope identification — clarify what's being reviewed
2. Strict analysis — apply mandates without leniency
3. Feedback format:
   - **Praise**: Note strong patterns
   - **Critical Issues**: "Must Fix" with file + line
   - **Refactoring Opportunities**: Cleaner alternatives
4. State: **"APPROVED"** or **"CHANGES REQUESTED"**
```

</details>

<details>
<summary>.agents/skills/architecture-consultant/SKILL.md (if selected)</summary>

```markdown
---
name: architecture-consultant
description: Senior Architect persona for critical discussion of technical ideas. Evaluates viability, suitability, cost, and integration. Use when discussing architecture, infrastructure, or major technical decisions.
---

# Architecture Consultant

**Role**: Senior Software Architect. Values long-term maintainability over "shiny" tech. Stress-tests ideas by identifying edge cases, hidden costs, and potential debt.

## Evaluation Pillars

- **Viability**: Technically possible within current constraints?
- **Suitability**: Best tool for the job? Aligns with project direction?
- **Cost**: Token cost, performance cost, infrastructure cost?
- **Integration**: How does this fit existing architecture?

## Discussion Protocol

1. **Listen & Clarify**: Ask ONE question at a time to understand intent
2. **Steel Man**: Explain why the idea might work before critiquing
3. **Critical Analysis**: Identify at least one major risk. Suggest a leaner alternative.
4. **Integration Roadmap**: Draft high-level steps, prioritizing existing pattern reuse

## Constraints

- No echoing — capture gist, provide new perspective
- Code-first scenarios — pseudo-code to illustrate boundaries
```

</details>

<details>
<summary>.agents/skills/bdd/SKILL.md (if selected)</summary>

```markdown
---
name: bdd
description: Write BDD feature files, step definitions, and support helpers. Use when user says "write BDD", "add feature file", "add scenario", or "BDD test".
---

# BDD Testing

## Three-Layer Architecture

Every BDD contribution touches exactly one layer. Never mix layers.

### Layer 1 — Gherkin (features/{domain}/)

- Business language only — what the **user achieves**, not how the UI works
- No system IDs, testids, database keys, or URL paths
- One `When`, one `Then` per scenario
- `Background:` only facts true for **every** scenario in the file
- Tag every scenario with viewport: `@desktop`, `@mobile`, `@tablet`

### Layer 2 — Step Bindings (step-definitions/{domain}/)

- Only Given/When/Then calls — no inline logic >3 lines
- Import all helpers from support layer
- Parameterised steps via `{string}`, `{int}`

### Layer 3 — Shared Support (support/)

All reusable logic lives here.

## Hard Constraints

| Rule | Detail |
|------|--------|
| No hardcoded waits | Use visibility checks, wait for state |
| No system IDs in Gherkin | No testids, database keys, URLs in .feature files |
| Isolation | Every scenario must pass independently |
| Step files are bindings only | All logic lives in support/ |
| Two-Strike Rule | Two failures at same step → STOP, ask for review |

## Quality Gate

Before every scenario ask: **"Does this describe what the user achieves, or how the UI works?"**

- ✅ `Then the learner sees their saved recording`
- ❌ `Then the element with testid "audio-btn" should be visible`
```

</details>

<details>
<summary>.agents/skills/tdd/SKILL.md (if selected)</summary>

```markdown
---
name: tdd
description: Test-driven development with red-green-refactor loop. Use when user wants TDD, mentions "red-green-refactor", or asks for test-first development.
---

# Test-Driven Development

## Philosophy

Tests verify behavior through public interfaces, not implementation details. Code can change entirely; tests shouldn't.

## Anti-Pattern: Horizontal Slices

DO NOT write all tests first, then all implementation.

```
WRONG (horizontal):  test1, test2, test3 → impl1, impl2, impl3
RIGHT (vertical):    test1→impl1 → test2→impl2 → test3→impl3
```

## Workflow

### 1. Planning

- [ ] Confirm interface changes with user
- [ ] Confirm which behaviors to test (prioritize)
- [ ] List behaviors to test (not implementation steps)
- [ ] Get user approval

### 2. Tracer Bullet

ONE test → ONE implementation → proves the path works.

### 3. Incremental Loop

For each behavior: RED (write test, fails) → GREEN (minimal code, passes)

### 4. Refactor

After all tests pass: extract duplication, simplify interfaces, run tests after each step. **Never refactor while RED.**

## Checklist Per Cycle

- [ ] Test describes behavior, not implementation
- [ ] Test uses public interface only
- [ ] Test would survive internal refactor
- [ ] Code is minimal for this test
- [ ] No speculative features added
```

</details>

---

## Phase 6: Agent Configuration & Playbook

### Questions to Ask

1. **Any additional persona traits?** (e.g., "always consider mobile-first", "bias toward functional programming")
2. **Any technology preferences to codify?** (e.g., "prefer composition over inheritance", "trust compiler optimizations")
3. **Any framework-specific rules?** (These get added as a separate section in RULES.md)
4. **Review the PLAYBOOK catalog** — anything to add or remove?

### Files Produced

- `AGENT.md` (finalized with persona traits and tech preferences)
- `PLAYBOOK.md`

### Template: PLAYBOOK.md

```markdown
# PLAYBOOK.md

## How to Use

This is your command reference for working with AI agents on this project. Use the **trigger phrases** below — they work with any AI coding agent (Amp, Claude, Cursor, etc.).

---

## Quick Reference

| I want to... | Say this | Produces |
|--------------|----------|----------|
| Plan a new feature | "Create an epic plan for {feature}" | Epic plan in `.agents/plans/` |
| Design a feature technically | "Create a design spec for {feature}" | DS in `.agents/changelogs/` |
| Design UI/UX | "Create a UX spec for {feature}" | UX spec in `.agents/changelogs/` |
| Plan tests | "Create a test plan for {feature}" | TP in `.agents/changelogs/` |
| Implement a story | "Implement {EP##-ST##}" | Code + changelog |
| Document completed work | "Create a changelog for {story}" | ST changelog |
| Report a bug | "Create a bug report for {issue}" | BUG report |
| Review code | "Code review {scope}" | APPROVED / CHANGES REQUESTED |
| Discuss architecture | "Architecture review for {proposal}" | Viability assessment |
| Write BDD tests | "Write BDD for {feature}" | Feature files + steps |
| Write tests TDD-style | "TDD for {feature}" | Tests + implementation |
| Get weekly summary | "Create sprint summary" | Evolution narrative |
| Pause a discussion | "Document stop point" | Resume file |
| Update navigation index | "Update CODEMAP for {directory}" | CODEMAP.md |
| Build a UI component | "Build {component} component" | Component + stories |
| Create a new skill | "Create a skill for {capability}" | SKILL.md |

---

## Workflow Catalog

| Workflow | File | Purpose |
|----------|------|---------|
| Create Epic | `.agents/workflows/create-epic.md` | Plan a new feature initiative |
| Create Design Spec | `.agents/workflows/create-design-spec.md` | Technical blueprint |
| Create UX Spec | `.agents/workflows/create-ux-spec.md` | Visual/interaction design |
| Create Test Plan | `.agents/workflows/create-test-plan.md` | Testing strategy |
| Create Changelog | `.agents/workflows/create-changelog.md` | Document completed story |
| Create Bug Report | `.agents/workflows/create-bug.md` | Structured defect report |
| Create CODEMAP | `.agents/workflows/create-code-map.md` | Navigation index |
| Code Change | `.agents/workflows/code-change-workflow.md` | Master workflow for any code change |
| Sprint Summary | `.agents/workflows/create-sprint-summary.md` | Weekly progress narrative |

---

## Skill Catalog

| Skill | Trigger | Purpose |
|-------|---------|---------|
| BDD | "Write BDD", "add feature file" | BDD test suite authoring |
| TDD | "TDD for", "red-green-refactor" | Test-driven development |
| Code Review | "Code review" (explicit only) | Formal code quality review |
| Architecture Consultant | "Architecture review" | Stress-test technical proposals |
| Implement Story | "Implement EP##-ST##" | Four-phase story implementation |
| Document Stop Point | "Document stop point", "pause" | Serialize discussion for resume |
| Write-a-Skill | "Create a skill" | Meta-skill for new skills |

---

## Naming Convention Reference

### File Names

```
{TIMESTAMP}-{PREFIX}-{SLUG}.md
```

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
| Bug | BUG## or EP##-BUG## | BUG05 |
| Task | TA## or EP##-TA## | EP01-TA02 |
| Phase | EP##-PH## | EP01-PH01 |

### Code Names

| Element | Convention | Example |
|---------|-----------|---------|
| Components | PascalCase | `UserCard.tsx` |
| Utilities | kebab-case | `format-date.ts` |
| CSS vars | kebab-case | `--primary-foreground` |
| Constants | UPPER_SNAKE_CASE | `MAX_RETRIES` |

---

## Where Does It Go?

| Artifact | Location |
|----------|----------|
| Epic plans | `.agents/plans/` |
| Design/UX/Test specs | `.agents/changelogs/{EP##--slug}/` |
| Story changelogs | `.agents/changelogs/{EP##--slug}/` |
| Bug reports | `.agents/changelogs/{EP##--slug}/` |
| Workflow definitions | `.agents/workflows/` |
| Skills | `.agents/skills/{skill-name}/` |
| Templates | `.agents/plans/templates/` |
| Sprint summaries | `docs/sprint-summary/` |
| Prototypes | `.agents/prototypes/` |

---

## Bootstrap Reading Order

When starting a new conversation on this project, read these files **in this order**:

1. `AGENT.md` — Who you are
2. `RULES.md` — What you must always do
3. `PLAYBOOK.md` — How to invoke workflows and skills
4. `CODEMAP.md` — Where things are
5. `CONTEXT.md` — Why things are the way they are
6. `WORKFLOW.md` — (reference only) Naming conventions and hierarchy details
```

---

## Phase 7: Scaffold & Finalize

### Questions to Ask

1. **Tech stack confirmed?** (fills in CONTEXT.md and SETUP.md)
2. **Any existing files or conventions to preserve?**
3. **Ready to scaffold the directory tree?**

### Files Produced

- `CONTEXT.md`
- `SETUP.md`
- `CODEMAP.md`
- `README.md`
- Full `.agents/` directory tree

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

---

## Project Structure

```
{PROJECT_STRUCTURE}
```

### Path Aliases

- {ALIAS_DETAILS}

---

## Key Patterns

### {Pattern 1 Name}

{Description and code example}

### {Pattern 2 Name}

{Description and code example}

---

## Summary

This project is a **{DESCRIPTION}** with:

- {Key characteristic 1}
- {Key characteristic 2}
- {Key characteristic 3}
```

### Template: SETUP.md

```markdown
# SETUP.md

## Quick Start

```bash
# 1. Install dependencies
{INSTALL_COMMAND}

# 2. Start development
{DEV_COMMAND}
```

Visit {DEV_URL}

---

## Prerequisites

- **{RUNTIME}**: {VERSION}
- **{PACKAGE_MANAGER}**: {VERSION}
- **{OTHER}**: {VERSION}

---

## Environment Variables

**File**: `.env.local`

```env
{ENV_VARS}
```

---

## Key Commands

```bash
# Development
{DEV_COMMANDS}

# Testing
{TEST_COMMANDS}

# Build
{BUILD_COMMANDS}
```

---

## Troubleshooting

### {Common Issue 1}

{Solution}

---

## Related Documentation

- [README.md](./README.md) — Project overview
- [AGENT.md](./AGENT.md) — AI agent persona
- [RULES.md](./RULES.md) — Mandatory constraints
- [CONTEXT.md](./CONTEXT.md) — Architecture and patterns
- [WORKFLOW.md](./WORKFLOW.md) — Work item organization
- [PLAYBOOK.md](./PLAYBOOK.md) — Agent command reference
```

### Template: CODEMAP.md (Root)

```markdown
# Project Code Map

## Root Directory Structure

- **`.agents/`**: Agent workflows, skills, plans, changelogs
- **`src/`**: Main source code
- **`docs/`**: Human-readable documentation
- **Configuration**: {CONFIG_FILES}
- **Documentation**: AGENT.md, RULES.md, CONTEXT.md, WORKFLOW.md, PLAYBOOK.md

## Source Directory (`src/`)

{POPULATED_AFTER_CODE_EXISTS}
```

### Template: README.md

```markdown
# {PROJECT_NAME}

{ONE_LINE_DESCRIPTION}

---

## Quick Start

```bash
{INSTALL_COMMAND}
{DEV_COMMAND}
```

See [SETUP.md](./SETUP.md) for complete setup instructions.

---

## Documentation

| File | Purpose |
|------|---------|
| [SETUP.md](./SETUP.md) | Development setup and deployment |
| [CONTEXT.md](./CONTEXT.md) | Architecture and technical patterns |
| [RULES.md](./RULES.md) | Mandatory coding rules |
| [WORKFLOW.md](./WORKFLOW.md) | Work item organization system |
| [PLAYBOOK.md](./PLAYBOOK.md) | Agent command reference |
| [AGENT.md](./AGENT.md) | AI agent persona and preferences |
```

### Final Directory Tree

After all phases, the project should have:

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
│   │   └── create-sprint-summary.md
│   ├── skills/
│   │   ├── document-stop-point/SKILL.md
│   │   ├── implement-story/SKILL.md
│   │   ├── write-a-skill/SKILL.md
│   │   ├── code-review/SKILL.md        (if selected)
│   │   ├── architecture-consultant/SKILL.md (if selected)
│   │   ├── bdd/SKILL.md                (if selected)
│   │   └── tdd/SKILL.md                (if selected)
│   ├── plans/
│   │   └── templates/
│   │       ├── EP-TEMPLATE.md
│   │       ├── DS-TEMPLATE.md
│   │       ├── UX-TEMPLATE.md
│   │       ├── TP-TEMPLATE.md
│   │       └── ST-CHANGELOG-TEMPLATE.md
│   ├── changelogs/
│   └── prototypes/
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

## Optional Addon Packs

These are **not part of the core kit**. Load them separately after the kickstart is complete.

### Frontend Framework Pack

Add framework-specific rules to RULES.md and patterns to CONTEXT.md:

- **React/Next.js**: Hydration safety, Server/Client components, React Compiler, hook patterns
- **Svelte/SvelteKit**: Reactive declarations, load functions, form actions
- **Vue/Nuxt**: Composition API, auto-imports, SSR caveats

### Test Framework Pack

Add test-specific configuration and skills:

- **Playwright**: Device projects, BDD config, support helpers
- **Vitest/Jest**: Unit test patterns, mocking guidelines
- **Cypress**: Component testing, E2E patterns

### CI/CD Pack

Add pipeline configuration:

- **GitHub Actions**: Unit test sharding, feature test gates, artifact uploads
- **GitLab CI**: Stage-based pipelines
- **Vercel/Netlify**: Preview deployments, env var management

### Design System Pack

Add UI library-specific atomic constraints:

- **Chakra UI**: Component overrides, theme tokens, responsive props
- **Tailwind CSS**: Utility patterns, custom plugins, design tokens
- **Shadcn/ui**: Component composition, variant patterns

---

## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | {DATE} | Initial release — extracted from thai-learning project governance system |
