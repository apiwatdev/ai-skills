---
name: project-foundation
description: Discover, define, review, and document a high-level software project foundation before implementation. Use when starting a project, establishing requirements, choosing a tech stack, designing system architecture or UI design direction, or reviewing and updating existing foundation documents.
---

# Project Foundation

Create a concise, reusable, project-local source of truth for human developers and AI agents. Keep this skill independent of any framework, language, platform, or project type.

## Scope

- Project overview, objectives, users, scope and success criteria.
- Functional and non-functional requirements, constraints.
- Technology choices and rationale.
- High-level architecture and system design: boundaries, responsibilities, data flow, integrations, security and deployment direction.
- UI/UX design direction when the project has a user-facing interface.
- Decisions, alternatives, assumptions, risks and open questions.

Do not generate application code, detailed API contracts, database schemas, implementation tasks, deployment scripts, or production infrastructure. Stop after the foundation is reviewed and documented.

## Workflow

1. **Discover:** Establish the target project and whether this is a new or existing project. Inspect available project documents and repository files for an existing project, without modifying them. Identify conflicting or missing evidence. Ask for the project workspace if it is not clear.
2. **Gather:** Ask focused questions about the goal, users, scope, core capabilities, quality attributes, constraints and preferences. Reuse answers already provided. Prefer one material question at a time when exploring uncertainty. Offer a concise draft or alternatives where helpful; challenge unsupported assumptions and avoid unnecessary questioning.
3. **Design:** Propose the simplest viable architecture and technology choices, with rationale and trade-offs. Identify components, system boundaries, major flows, external dependencies, security and deployment approach at a high level. Do not assume a stack or infrastructure without confirmation.
4. **UI direction (conditional):** Determine whether a user-facing interface is in scope. If yes, establish visual style, semantic color palette, typography, spacing, layout, component direction, responsive behavior, accessibility and key user flows. Suggest alternatives if preferences are unknown; do not select an unconfirmed palette as final. For a non-UI project, omit DESIGN.md and document why it is not applicable.
5. **Review:** Present the proposed document list, high-level decisions, inconsistencies, assumptions and open questions. Confirm the project owner agrees with the content and target paths before writing files. Material unresolved decisions remain visibly open; do not label them confirmed. Distinguish approved foundation with open items from fully ready for implementation.
6. **Generate:** Use the templates in [assets/templates](assets/templates/) for project-local Markdown. Adapt headings to project complexity, keep documents concise, and link rather than duplicate facts. Create or update AGENTS.md as the entry point for AI agents, preserving existing instructions.
7. **Validate and stop:** Check that requirements trace to high-level components, the tech stack matches architecture, constraints and decisions agree, UI direction is applicable, and links resolve. Report files written, outstanding decisions and readiness. Do not start implementation unless separately requested.

## Output contract

Default paths relative to the target project's root (not this skill repository):

| Path | Purpose |
| --- | --- |
| docs/PROJECT.md | Overview, goals, scope, stakeholders, success criteria |
| docs/REQUIREMENTS.md | Functional/non-functional requirements, constraints |
| docs/TECH_STACK.md | Technology selection, rationale and alternatives |
| docs/ARCHITECTURE.md | High-level system design, components, data flow and integrations |
| docs/DESIGN.md | Conditional UI/UX design foundation |
| docs/DECISIONS.md | Decision log, assumptions, risks, open questions |
| AGENTS.md | Project context index and agent working rules |

Use existing equivalent document paths when appropriate; avoid duplicates. Load only the needed templates. In a chat without file access, provide the reviewed Markdown and proposed paths instead of claiming files were written.

## Operating rules

- Separate Confirmed, Proposed, Assumption, Unknown/TBD and Not Applicable. Existing code and docs are evidence of current state, not automatic approval of future changes.
- Do not fabricate requirements, metrics, dependencies, design tokens or architectural decisions. If proposing examples, label them Proposed.
- Keep requirements testable at a high level. Use stable IDs (FR-01, NFR-01, D-01) when helpful.
- Preserve existing documents and custom agent instructions. Show affected paths and changes before applying updates; do not overwrite unrelated content.
- No Git push, deployment, execution of scripts, secret collection or destructive actions as part of this skill.
- Avoid secrets and credentials in all documents. Follow the project's language preferences.
- Use Markdown and optional Mermaid diagrams; provide a readable textual summary of important architecture.
- Revisit only affected documents on update; mark superseded decisions rather than silently erasing history.
- A foundation is ready only when essential decisions are confirmed and blocking questions resolved; otherwise report remaining blockers.

## Usage

- "Use project-foundation to design a new project at a high level."
- "Use project-foundation to discover and document this existing repository."
- "Review our project foundation and propose updates to architecture and tech stack."

The deliverable is the agreed foundation, not a full development plan.
