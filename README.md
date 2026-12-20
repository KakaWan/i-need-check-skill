<div align="center">

# i-need-check-skill

**Think first. Design it. Then write code.**

A general-purpose AI skill that turns any new requirement into a reviewable design before implementation.

[![AI Agent Skill](https://img.shields.io/badge/AI%20Agent-Skill-6B4FBB?style=flat-square)](#)
[![Any project type](https://img.shields.io/badge/project%20type-any-2E7D6E?style=flat-square)](#)
[![No runtime dependencies](https://img.shields.io/badge/runtime%20dependencies-none-2E7D6E?style=flat-square)](#)
[![Interactive HTML demo](https://img.shields.io/badge/demo-interactive%20HTML-D97706?style=flat-square)](#)
[![License: MITNC-1.0](https://img.shields.io/badge/license-MITNC--1.0-2E7D6E?style=flat-square)](LICENSE)

[中文说明](README.zh-CN.md) · [How it works](#how-it-works) · [Quick start](#quick-start) · [Output](#output)

</div>

---

## Why

Most rework starts before the first line of code: the direction is wrong, a real-world constraint was missed, or module boundaries are patched in later.

This skill makes "thinking first" a reviewable artifact. You get a design page with a working interactive demo, a list of questions and defects, and only after approval, an implementation breakdown.

| Problem | What this skill does |
|---|---|
| Wrong direction | Restates goal, scope, non-goals and success criteria before designing |
| Missed constraints | Models the real-world or business steps, costs, failure modes and limits |
| Late module boundaries | Breaks the approved design into modules, objects, dependencies, tests and order |

## How it works

```mermaid
flowchart LR
  A["Restate & size"] --> B["Clarify forks"]
  B --> C["Research"]
  C --> D["Model reality / business"]
  D --> E["Design page + demo"]
  E --> F["Questions & defects"]
  F --> G{"User approves?"}
  G -- "No" --> E
  G -- "Yes" --> H["Implementation breakdown"]
  H --> I["Implement in order"]
```

## Quick start

**1. Install**

Works with any AI coding assistant or agent that supports skills (`SKILL.md`). Copy the folder into your AI tool's global or project skills directory (for example, `.agents/skills`):

```text
macOS / Linux (global):  ~/.agents/skills/i-need-check-skill
Windows (global):        %USERPROFILE%\.agents\skills\i-need-check-skill
Project-local:           <workspace>/.agents/skills/i-need-check-skill
```

(Or place it in your specific AI tool's `skills/` directory.) No build step. No runtime dependencies.

**2. Invoke**

```text
/i-need-check-skill design a booking flow with cancellation, timeout and retry rules
```

Or simply describe a new requirement. The skill triggers on new features, systems, interactions, tools, workflows and simulation/physics work. It does not trigger on small bug fixes or routine edits.

**3. Review**

Open the generated design page, try the demo, read the questions and defects list, and approve or reject the design. Implementation starts only after explicit approval.

## Output

Everything is written to `.ineedcheck/` in your workspace root (or a directory you choose):

```text
<workspace>/.ineedcheck/
  README.md
  <Feature>_Design_<YYYY-MM-DD>.html
  <Feature>_Implementation_<YYYY-MM-DD>.md
  <Feature>_Issues_<YYYY-MM-DD>.md   # optional
```

| Artifact | What it is |
|---|---|
| `*_Design_*.html` | Review artifact: rules, interactive demo, specs, config, acceptance, issues |
| `*_Implementation_*.md` | Implementation breakdown: order, modules, objects, dependencies, tests |
| `*_Issues_*.md` | Optional tracker for questions, defects and red-line items |

## The design page

A self-contained page with a working interactive demo and a written demo guide. The default visual tone is **Design Dossier**: paper background, serif headings, calm numbered sections, and red-line callouts.

| # | Section |
|---|---|
| 1 | Requirements and goals |
| 2 | Problem and current state |
| 3 | Design principles |
| 4 | Interactive demo + guide |
| 5 | Mechanism specs |
| 6 | Basis and simplifications |
| 7 | Configuration table |
| 8 | Acceptance criteria |
| 9 | Questions, defects and red lines |
| 10 | References and trade-offs |
| 11 | Decisions and open questions |
| 12 | Modules and tests |
| 13 | Revision log |

The demo is not an animation. It is an executable specification: every control changes state, failure paths are reachable, and the written guide matches what actually happens.

## Non-negotiable rules

- The demo must explain itself and match its own behavior.
- Failures, unverified assumptions and unfinished parts must be reported, not hidden.
- The requirement cannot be simplified, replaced or downgraded without explicit approval.
- References, data, test results and approvals must not be fabricated.
- Questions and defects found during the work must be listed, even if the user did not mention them.
- Illegal, infringing or self-harming requirements are flagged in red and block implementation until resolved.

## Repository layout

```text
i-need-check-skill/
  LICENSE
  SKILL.md
  README.md
  README.zh-CN.md
  assets/
    ineedcheck-readme-template.md
  references/
    research-playbook.md
    reality-modeling.md
    design-html-spec.md
    design-page-style.md
    module-plan.md
    questions-and-defects.md
```

`SKILL.md` is the workflow. `references/` holds the detailed checklists. `assets/` holds the `.ineedcheck` index template.

## Scope

| ✅ Use it for | ❌ Don't use it for |
|---|---|
| New features, systems, tools and workflows | Bug fixes and crash investigation |
| Interactions, mechanics and simulations | Copy changes or constant tweaks |
| Reality-based or business-process modeling | Tasks with a fixed, already-known recipe |
| Projects with no clear design yet | One-line changes |

## Notes

- `.ineedcheck/` is workspace-local. Commit it or ignore it according to your project rules.
- The interactive demo is a rule prototype, not final UI or visual design.
- The skill does not assume a project type, tech stack or team structure.

## License

[MITNC-1.0](LICENSE)
