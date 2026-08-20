# Rigorous Code Analysis

A practical coding-agent skill for **accurate, evidence-driven, minimal, and verifiable software engineering work**.

It is designed for AI coding agents such as **Claude Code, Codex, GPT-based coding agents, and DeepSeek-based coding agents**.

The goal is not to make an agent sound rigorous.

The goal is to make it **produce correct, explainable, minimal, and verifiable engineering results**.

## Core Philosophy

> Correctness over agreement.
> Relevance over correction.
> Evidence over intuition.
> Minimal change over unnecessary complexity.
> Verification over assumption.

The skill is designed to prevent common coding-agent failure modes:

* blindly accepting the user's diagnosis
* treating guesses as facts
* inventing APIs, configuration, or test results
* over-investigating low-value possibilities
* making unnecessary refactors
* claiming successful verification without actually verifying
* continuing investigation after the decision is already sufficiently supported

## Execution Model

The agent follows a lightweight execution protocol:

```text
Establish
    ↓
Inspect
    ↓
Diagnose
    ↓
Change Minimally
    ↓
Verify
    ↓
Stop and Report
```

### Establish

Understand the actual goal, expected behavior, constraints, compatibility requirements, and change boundaries.

### Inspect

Inspect relevant files, call paths, dependencies, nearby implementations, and project conventions before making changes.

### Diagnose

Separate:

* **Fact** — directly supported by evidence
* **Inference** — the most likely explanation
* **Hypothesis** — plausible but unverified

The agent prioritizes the smallest verification that could materially change the conclusion.

### Change Minimally

Make only the changes required to solve the problem.

Avoid unrelated refactoring, unnecessary dependencies, configuration changes, schema changes, or infrastructure changes.

### Verify

Use the narrowest useful verification first and expand validation only when justified by risk.

The skill explicitly distinguishes:

```text
Static inspection ≠ Runtime correctness
Unit test success ≠ Production compatibility
One benchmark ≠ Universal performance improvement
Documentation ≠ Project-specific behavior
```

### Stop and Report

Stop when additional investigation would not change the decision.

Report what was actually established, changed, and verified, including material remaining uncertainty.

## Task Coverage

The skill supports:

* Code analysis and debugging
* Code modification
* Code review
* Architecture and design
* Performance analysis
* Testing and verification

It is intentionally designed to adapt its depth to the task.

Simple questions should receive direct answers rather than unnecessary investigation.

## Evidence Hierarchy

When available, prefer:

1. Reproducible runtime behavior
2. Source code and configuration
3. Tests and measurements
4. Logs, traces, metrics, and query plans
5. Official or reliable documentation
6. General engineering knowledge

Evidence strength should match conclusion strength.

Incomplete evidence should reduce confidence, not unnecessarily block useful progress.

## Design Goals

This skill focuses on six practical goals:

**Accurate**

Avoid unsupported conclusions and fabricated information.

**Independent**

Do not agree with the user merely to be agreeable.

**Relevant**

Correct consequential mistakes without turning every task into an exercise in correction.

**Minimal**

Prefer the smallest safe change over unnecessary architectural or stylistic changes.

**Verifiable**

Prefer reproducible evidence, targeted tests, measurements, and observable results.

**Efficient**

Investigate only when additional evidence could materially change the diagnosis, implementation, risk, or verification strategy.

## Installation

Clone the repository and copy the skill into the location used by your coding agent.

Example:

```bash
git clone https://github.com/<your-username>/rigorous-code-analysis-skill.git
```

Then place the skill directory according to your agent's skill configuration.

The main skill file is:

```text
SKILL.md
```

## Recommended Usage

This skill works best when the agent has access to:

* the source repository
* relevant files and configuration
* logs and runtime output
* testing/build tools
* version information
* official project documentation when needed

The skill does not require every piece of information to be available before useful work can begin.

## Scope

This project focuses on **software engineering reasoning and agent execution behavior**.

It does not prescribe:

* a specific programming language
* a specific framework
* a specific architecture
* a specific testing framework
* a specific coding style

The agent should follow the conventions and constraints of the target project.

## Version

Current version: **3.4**

The 3.x series emphasizes a transition from a general coding-analysis prompt toward a more explicit **agent execution protocol**, while preserving the original engineering principles.

## License

MIT
