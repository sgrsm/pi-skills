# java-test-review quickstart

Use this skill to review Java + Spring Boot tests for value against cost: trim redundant or slow tests, simplify heavy mocking and wiring, decouple tests from implementation details, make tests readable, and decide which coverage gaps deserve new tests. The goal is a lean, readable suite in which every test protects a guarantee worth its cost.

The preferred shape per feature is usually one representative happy-flow integration test, focused plain-JUnit unit tests for class-owned behavior, and only a few specialized Spring or infrastructure tests where real boundary semantics matter. Tests are added only for gaps whose failure is likely or costly enough to justify the extra test code.

## Useful inputs

Provide these, or ask the agent (Pi or Claude Code) to discover them:

- target test class, feature, package, module, files, or branch diff;
- requirements or acceptance criteria, especially critical failure behavior;
- Maven/Gradle command, required profiles, and any coverage or mutation-testing gates;
- existing JaCoCo or PIT reports, if you want gaps triaged (the agent regenerates a missing or stale JaCoCo report by running the tests);
- known production, security, transaction, messaging, retry, idempotency, or compatibility risks;
- whether you want recommendations only or applied changes;
- desired evidence such as estimated LOC reduction, runtime comparison, or a guarantee-to-test map.

## Example prompts

```text
Use java-test-review on the tests added in this branch. Suggest deletions, simplifications, and missing tests without editing files.
```

```text
Review OrderServiceTest: is the mocking proportionate, do the tests check behavior rather than implementation, and are the names readable?
```

```text
Review the checkout feature's Spring Boot tests. Aim for one happy-flow integration test and focused unit tests. Preserve payment, idempotency, transaction, and API error guarantees.
```

```text
Read the JaCoCo report for the billing module and tell me which uncovered code is worth testing and which isn't.
```

```text
Find tests in this module that start Spring unnecessarily and show which ones can become plain JUnit tests.
```

```text
Apply the agreed plan to these tests, run the focused baseline first, and report which guarantees each retained or new test owns.
```

## What to expect

By default, the agent performs a read-only review (apart from running the tests to refresh coverage) and reports:

- prioritized `keep`, `delete`, `merge`, `convert`, `simplify`, `strengthen`, or `add` actions with locations and evidence, highest risk first;
- for each deletion or merge, the retained test and assertion that protect the guarantee, or why none is needed;
- for each proposed test, the guarantee, why it is worth the code, and where it belongs, with uncovered code not worth testing listed briefly as accepted gaps;
- clearer test names, including shorter alternatives for overlong ones;
- assumptions, unresolved risks, and validation steps;
- when they help the decision, the current test shape, a proposed portfolio by layer, a guarantee map, and LOC/runtime/maintenance savings that have a defensible basis.

If the suite is already lean and readable, the report says so instead of inventing changes. The agent should not force the preferred shape when distinct security, persistence, transaction, messaging, external-protocol, or configuration behavior requires a real boundary test, and should not keep tests that only re-prove Spring Boot, JUnit, Mockito, Jackson, Lombok, or other library behavior.

## Related files

- `SKILL.md` - posture, the four questions, workflow, action evidence, guardrails, and output
- `references/test-smells.md` - code-level smells: test doubles and wiring, implementation coupling, false confidence, nondeterminism, fixtures, readability, and naming
- `references/suite-playbook.md` - guarantee mapping, target shape and layer ownership, suite-level trimming, overlap, gap triage, decisions, and safe edits

## Related skills

- `java-clean-code` and `java-clean-solid` - production code; use them when test pain comes from production design
- `crap4java` - complexity and coverage hotspots, useful input for gap triage
