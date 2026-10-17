# Vibecoding Harness

A reusable, language-agnostic starting structure for agent-assisted software projects. It makes ownership boundaries, data contracts, task state, and fuzz-testing expectations explicit while leaving implementation language and framework to each adopting project.

## Start with the project contract

1. Set the project goal in `.harness/goal.md` and `harness.json`.
2. Map real team/agent communication and context ownership in `docs/architecture/context-map.md`.
3. Create one context definition from `templates/context/` for each owned boundary. Name its owner, paths, contract, data invariants, and collaborators.
4. Configure a command in `harness.json` for every entry in `validation.requiredChecks`.
5. Mark the manifest `active` only when every context has an owner and contract, and all required validation commands are configured.

The starter manifest is intentionally `template` and has no application contexts or configured command adapter. That state is not ready for application implementation.

## Required validation interface

Every active manifest configures a command for each `requiredChecks` entry. This is command availability, not a requirement to execute every command for every task. Run `format`, `lint`, `static`, and `unit` on each change; run `contract` for published-contract changes and affected consumers; run `fuzz-smoke` for changes affecting fuzzable boundaries or state transitions; run `fuzz-full` before release or after high-risk boundary changes. See `docs/testing/` for coverage and evidence requirements.

## Orchestration state

`.harness/` holds the pinned goal, current plan, task states, blockers, and observation inbox. The persistent orchestrator and interactive worker runtime are a later layer; this starter defines their state and delegation contract without binding them to a particular agent platform.

## No application stack is selected

The starter contains no runtime dependency, package manager, or application implementation. Add an adapter for the project’s own language and tools instead of changing the shared validation vocabulary.
