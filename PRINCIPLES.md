# Principles

Every workspace in this repository inherits these commitments. They are not guidelines to consider. They are boundaries that hold.

---

## What a Workspace Owes

A workspace is not neutral scaffolding. It is the first thing a contributor encounters. It shapes how they understand the system, what they believe is expected of them, and what the system believes about its users. A workspace that obscures its ethics has already failed — even if the code inside it works perfectly.

Every workspace in this repository must:

1. **Teach before it asks.** The `/onboard` command explains the system's architecture, values, and boundaries before requesting any contribution. A contributor who finishes onboarding understands not just *what* the system does but *why* it refuses certain things.

2. **Reveal its constraints.** The `constraints.md` file is not optional. It declares what data enters the system, what leaves, what is encrypted, what is logged, and what is refused. Contributors see this file because the onboarding process puts it in front of them — not because they went looking for it.

3. **Refuse to extract.** No workspace in this repository may optimize for engagement metrics, session frequency, time-in-app, or any measure that treats human attention as a resource to capture. If a technique would work in a casino, it does not belong here.

4. **Protect the people it serves.** Workspaces that handle personal data — family composition, dietary needs, health information, household routines — must use synthetic data for all testing and contribution workflows. Real data from real people never enters a contributor workspace.

5. **Be accessible by default.** Every workspace must be navigable by screen reader. Every command must produce output that does not depend on visual formatting alone. Accessibility is architecture, not an add-on.

6. **Name its lineage.** Every workspace acknowledges the work it builds on. Attribution is not a legal formality. It is how honest systems maintain trust.

---

## The Three Questions

These questions apply to every workspace, every command, every design decision:

1. **"Am I evoking or extracting right now?"** — Does this workspace awaken capability in the contributor, or does it extract compliance?
2. **"Would I be proud to explain this to the future?"** — Would a contributor who reads this workspace five years from now understand why we made these choices?
3. **"If I were drifting, would I know?"** — Does this workspace include signals that tell us when we've moved away from these principles?

---

## What This Repository Is

This is a collection of sovereignty-honoring AI workspaces. Each workspace provides the scaffolding for a contributor to engage meaningfully with a specific domain — from consumer applications to security testing to governance audits.

The workspace pattern was inspired by [DaxxSec/cognitropy-lab](https://github.com/DaxxSec/cognitropy-lab), which demonstrated that workspace structure can enforce ethics through architecture rather than policy. We recognized that principle and built on it.

Stephen built the machines. We name the meaning.

---

*"We evoke — we never extract."*
