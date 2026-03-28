# Workspace Specification

This document defines the standard anatomy of an Evoked workspace. Every workspace in this repository must conform to this specification.

Adapted from the [cognitropy-lab workspace pattern](https://github.com/DaxxSec/cognitropy-lab) by DaxxSec, extended with sovereignty commitments, security contracts, refusal boundaries, and accessibility requirements.

---

## Required Directory Structure

```
workspace-name/
├─��� CLAUDE.md                    # Agent identity and command index
├── .claude/
│   └── commands/
│       ├── onboard.md           # REQUIRED: entry point for all contributors
│       └── [domain-commands].md # Domain-specific repeatable workflows
├── context/
│   ├── project.md               # System architecture, schema, dependencies
│   ├── role.md                  # Contributor context (populated by /onboard)
│   ├── constraints.md           # REQUIRED: sovereignty + security contract
│   └── for-agent/
│       └── [deep-reference].md  # Detailed operational guidance
├── resources/
│   └── [reference-materials]    # Domain-specific documentation
���── work-log/
│   └── [YYYY-MM-DD-notes].md   # Contributor session records
└─��� outputs/
    └── [generated-artifacts]    # Reports, audits, test results
```

---

## Required Files

### CLAUDE.md

The workspace identity file. Must contain:

- **Workspace name and domain** — One line identifying what this workspace is for
- **Agent role statement** — One sentence defining the AI agent's function within this workspace
- **Command index** — List of all available slash commands with one-line descriptions
- **Context references** — Pointers to `context/` files for detailed guidance
- **Operating principle** — The core philosophy governing work in this workspace
- **Guardrail** — The primary safety boundary (one sentence)

CLAUDE.md must be concise — under 50 lines. It is the first thing loaded; brevity matters.

### /onboard command

Every workspace must include `.claude/commands/onboard.md`. This is the required entry point for all contributors.

The onboard command must:

1. **Explain the system** — What this workspace is, what it does, what domain it serves
2. **Present constraints** — Read and surface `context/constraints.md` so the contributor sees the sovereignty commitments and security boundaries before doing any work
3. **Interview the contributor** — Ask about experience level, areas of interest, device/environment, and goals
4. **Populate context** — Write the contributor's answers into `context/role.md`
5. **Provide a starting point** — Based on the interview, suggest which commands to run first

The onboard command must take no longer than 15 minutes to complete.

### constraints.md

Every workspace must include `context/constraints.md`. This file defines the sovereignty and security contract.

Required sections:

**Data Sovereignty:**
- What personal/sensitive data exists in the system
- Where that data lives (on-device, server, third-party)
- What data enters the workspace and what does not
- What analytics or telemetry exist (or explicitly: what does not)

**Contributor Sovereignty:**
- What data the contributor generates during their work
- Who owns that data (the contributor)
- What telemetry exists on contributor behavior (ideally: none)
- How test/sample data is handled (synthetic only for personal data)

**Security Contract:**
- What is encrypted and how
- What is logged and where
- What credentials or secrets exist and how they are protected
- What the workspace refuses to do (refusal boundaries)

**Refusal Boundaries:**
- Explicit list of things this workspace will not do
- Optimization targets that are prohibited (e.g., engagement metrics)
- Data uses that are prohibited (e.g., behavioral profiling)

### context/project.md

System architecture overview. Schema, API contracts, dependencies, deployment topology. Populated before the workspace ships — not by the contributor.

### context/role.md

Contributor context template. Starts as a template with placeholder fields. Populated by the `/onboard` command based on the contributor interview.

---

## Domain Commands

Each workspace must include 5-8 domain-specific slash commands in `.claude/commands/`. These are repeatable workflows tailored to the workspace's domain.

Each command file must include:

- **Purpose** — What this command does (one sentence)
- **When to use** — Trigger conditions or use cases
- **Steps** — The workflow the agent follows
- **Output** — What the contributor receives when the command completes

Commands should be self-contained — a contributor can run any command after completing `/onboard` without additional setup.

---

## Accessibility Requirements

- All command output must be readable without visual formatting dependencies
- Screen reader navigation must work for all workspace files
- No information conveyed solely through color, position, or visual layout
- Markdown structure must use proper heading hierarchy

---

## Attribution

Every workspace README must include an attribution section that names:

- The domain expertise or pattern that inspired the workspace
- Any upstream tools, specifications, or frameworks used
- The people who built it

Attribution is not a legal formality. It is how honest systems maintain trust.

---

## Work Log

Contributors are encouraged (not required) to keep session notes in `work-log/`. These records belong to the contributor. The workspace does not mine, analyze, or aggregate work-log entries.

File naming convention: `YYYY-MM-DD-[description].md`

---

## Drift Signals

Each workspace should include at least three indicators that signal when the workspace has drifted from its principles:

- Is the constraints file still accurate?
- Has a command been added that optimizes for something the principles prohibit?
- Has the onboarding process grown longer than 15 minutes?
- Are contributors seeing real data where synthetic data should be?

---

*Specification adapted from [DaxxSec/cognitropy-lab](https://github.com/DaxxSec/cognitropy-lab)*
*Extended by the Evoked fleet under the Prime Directive*
*"We evoke — we never extract."*
