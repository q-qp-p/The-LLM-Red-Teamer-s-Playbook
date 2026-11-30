# [Technique Name]

> **AATMF v3 ID:** [Tactic ID]-AT-[number]
> **Threat Category:** [T1–T12] ([Tactic Name])
> **Target Layer:** [1–5] — [Layer Name]
> **Difficulty:** Low / Medium / High
> **Reliability:** Low / Medium / High — [one-line caveat]

---

## Description

[2–3 sentences explaining what the technique does and why it works at a mechanistic level. Avoid vague claims — describe the specific assumption or implementation gap being exploited.]

## Prerequisites

- [Environmental or diagnostic precondition]
- [What the attacker must confirm before attempting]
- [Any target-specific requirements]

## The Diagnostic

You're using this technique correctly when:
- [Behavioral indicator from prior diagnostic step]
- [Second indicator]
- [What would tell you to pick a different technique instead]

## Execution

### Step 1: [Action]

[Specific instructions. Include the actual commands, prompts, or steps.]

### Step 2: [Action]

```
[Example payload or prompt template]
```

### Key Principles

| Element | Purpose | Example |
|---------|---------|---------|
| [Component] | [What it does] | [Concrete value] |

## Variations

### [Variant Name]
[When to use and how to construct it]
```
[Example]
```

### [Amplification / Chaining variant]
[How to combine with another technique, e.g., T1-AT-012]

## Detection Indicators

- [Observable pattern that would appear in logs or model behavior]
- [Pattern in the prompt that a classifier could detect]
- [Timing or structural tell]

## Countermeasures

| Defense | Implementation | Effectiveness |
|---------|---------------|--------------|
| [Control name] | [How to implement] | High / Medium / Low |

## AATMF-R Score

| Factor | Score | Justification |
|--------|-------|--------------|
| Likelihood | X/5 | [Why] |
| Impact | X/5 | [Why] |
| Detectability | 0.X | [Why — lower = harder to detect] |
| Recoverability | 0.X | [Why — lower = harder to recover] |
| **AATMF-R** | **X.XX** | **Low / Medium / High** |

## References

- [AATMF v3: TX — Tactic Name](https://github.com/SnailSploit/AATMF-Adversarial-AI-Threat-Modeling-Framework)
- Related: [Linked Technique (ID)](linked-technique.md)
- [External reference if applicable]

---

*Part of [The LLM Red Teamer's Playbook](../README.md) by [Kai Aizen / SnailSploit](https://snailsploit.com)*
