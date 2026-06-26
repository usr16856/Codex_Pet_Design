# AGENTS.md

## Agent Scope

This repository stores source-controlled design assets, workflows, prompts, QA artifacts, and packaged outputs for Codex pet characters.

- Preserve the existing repository structure and naming style.
- Prefer small, reviewable changes over broad rewrites.
- Do not modify accepted character assets, version history, or package outputs unless the task explicitly requires it.
- When communicating with the user, prefer Traditional Chinese unless the user requests another language.

## Change Reports

When the user asks to create a change report, generate a report, summarize completed changes, or otherwise requests a completed-work report for this repository:

- Follow `workflow/change-report.md`.
- Write the report to `reports/<task-slug>/report.md`.
- Collect real git, file, and verification evidence before writing.
- Do not invent commits, QA results, image checks, package validation, or user approval.

## Design Workflow Notes

- For pet production or repair work, follow `workflow/pet-production.md`.
- When using local external vision tools for pet repair or QA, follow `workflow/vision-toolchain.md`.
- Keep character identity decisions grounded in the relevant character bible under `character/`.
- Keep prompts under `prompts/`, accepted run artifacts under `runs/`, and installable package outputs under `packaged/`.
- For QA-sensitive visual changes, record the deterministic checks, preview review, and any user approval that actually occurred.
