# i-need-check-skill

A Claude Code skill for turning any new requirement into a reviewable design before code is written. It works for any project type and tech stack.

It walks through a short workflow: restate the request, look for similar products or tools, work out how the real-world or business behavior actually works, build an interactive HTML prototype, stop for review, then break the approved design into modules, files, classes and methods.

[中文说明](README.zh-CN.md)

## What it does

1. **Restate and size the request** — goal, scope, non-goals, constraints, success criteria.
2. **Ask only the questions that change the design** — including a required question whenever there is more than one reasonable implementation path.
3. **Research similar work** — products, tools, simulators, developer logs, papers. If nothing useful exists, it says so and moves on.
4. **Model the real-world or business behavior** — step-by-step actions, constraints, state changes, interactions, costs, failure modes, units and limits.
5. **Build the design page** — a reviewable HTML page with a working interactive demo, mechanism specs, a configuration table, acceptance criteria, open questions and defects.
6. **Stop for review** — the design is not approved until the user explicitly says so. Objections go back into the design and demo.
7. **Break it down** — implementation order, modules, exact files, classes, methods, parameters, failure cases and tests. For non-software work, modules map to real objects such as process steps, deliverables or document sections.
8. **Implement in order** — only after the design and breakdown are approved.

## Install

Copy the whole folder into your Claude Code skills directory:

```text
macOS / Linux:  ~/.claude/skills/i-need-check-skill
Windows:        %USERPROFILE%\.claude\skills\i-need-check-skill
```

No build step and no runtime dependencies. Copying the folder is the install.

## Usage

Invoke it directly:

```text
/i-need-check-skill design a booking flow with cancellation, timeout and retry rules
```

Or just describe a new feature. It works for software and non-software work, solo and team projects. The skill is written to trigger on new requirements, feature ideas, systems, interactions, tools, workflows and simulation/physics work. It does not trigger on small bug fixes or routine edits.

## Output

Design files are written to the workspace root (or a directory you specify), not to a global folder:

```text
<workspace>/.ineedcheck/
  README.md
  <Feature>_Design_<YYYY-MM-DD>.html
  <Feature>_Implementation_<YYYY-MM-DD>.md
  <Feature>_Issues_<YYYY-MM-DD>.md   # optional
```

The HTML page is the review artifact. The Markdown file is the implementation breakdown. Both are generated only after the workflow reaches that stage.

## The design page

The default page style is a fixed "Design Dossier" visual tone: paper background, serif headings, calm numbered sections, red-line callouts. The skill generates the page from `references/design-page-style.md` and `references/design-html-spec.md`. If the user specifies a brand, an existing design system or a different visual style, that takes priority.

The page is expected to contain:

1. Requirements and goals
2. Problem and current state
3. Design principles
4. Interactive demo (2D, state machine or parameter sandbox) + a written guide
5. Mechanism specs (states, formulas, timing, edge cases)
6. Basis and simplifications (real-world rules or internal fiction rules)
7. Configuration table
8. Acceptance criteria
9. Questions, defects and red-line items
10. References and trade-offs
11. Decisions and open questions
12. Modules and tests
13. Revision log

The demo guide is required: purpose, steps, what to watch, what each control does, success path, failure path, mapped specs/acceptance, and known limitations. A demo without that text is not finished.

## Rules the skill treats as non-negotiable

- The demo must explain itself and match its own behavior.
- Failures, unverified assumptions and unfinished parts must be reported, not hidden.
- The actual requirement cannot be simplified, replaced or downgraded without explicit user approval.
- References, data, test results and approvals must not be fabricated.
- Questions and defects found during the work must be listed, even when the user did not mention them.
- Illegal, infringing or self-harming requirements are flagged in red and block implementation until resolved.

## Repository layout

```text
i-need-check-skill/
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

## Requirements

- Claude Code with skill support.
- A browser to review the HTML design page.
- No runtime dependencies.

## Scope

Use it for new features, systems, tools, workflows, processes and reality-based simulations — in any project type.

Do not use it for bug fixes, crash investigation, copy changes, constant tweaks or tasks that already have a fixed implementation recipe. The skill has a small-change path for minor work, but it does not force a full design page onto a one-line change.

## Notes

- `.ineedcheck/` is workspace-local. Decide with the project owner or your team whether to commit it.
- The interactive demo is a rule prototype, not final UI or visual design.
