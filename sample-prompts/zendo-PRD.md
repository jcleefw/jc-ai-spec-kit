Product Brief: "ZenDo" — The Stoic Task Manager
Concept: A Todo web app that doesn't just list tasks, but enforces "Focus blocks." You can only have three active tasks at a time. To add a fourth, you must complete one or "Archive" one with a written reason (triggering the ADR/Changelog logic).

1. Project Identity (Phase 1 Testing)
Project Name: ZenDo

Description: A minimalist, constraint-based task manager for deep work.

Developer: Solo Developer (testing human-approval loops).

Tech Stack: Next.js (App Router), TypeScript, Tailwind CSS, Lucide Icons.

Package Manager: pnpm.

2. The "Stress Test" Requirements (Phase 3-5 Testing)
To see if the kit handles complex governance, we will pretend we need to solve these:

The "Three-Task" Rule: A technical constraint in the logic that should be documented in a Design Spec (DS).

Persistence Strategy: We need to decide between localStorage or a Supabase backend. This is a perfect candidate for an RFC (Phase 3).

Atomic Components: We'll use your Design System (Phase 5) to build Atoms (Buttons), Molecules (Task Items), and Organisms (Task List).

3. Safety & Performance (Phase 4 & 7 Testing)
Guardrails: We’ll set a guardrail to block rm -rf and require confirmation for editing the .env file.

Platform Adapter: We will target Claude Code to test the CLAUDE.md and settings.json generation.

How I will "Mock" this to test your kit:
As the Project Governance Architect, I will follow your Protocol exactly:

I will not skip ahead. I'll start at Phase 1 and ask the specific identity questions.

I will use the Brief above to pre-fill answers, but I will ask you to confirm them to respect the "Human in the loop" Golden Rule.

I will simulate "Uncertainty" at one point to test Golden Rule #4 (Stop and Ask).

I will generate the .agents/ directory structure exactly as specified, ensuring the generate-timestamp.sh and other tools use the correct timezone we define in Phase 2.a