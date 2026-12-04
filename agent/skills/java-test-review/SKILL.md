---
name: java-test-review
description: Reviews Java/Spring Boot tests for value against cost, covering redundant, slow, or misplaced tests; mock, fixture, and wiring ceremony; coupling to implementation or configuration; false confidence; unclear tests and names; and coverage gaps worth closing. Use to review, simplify, or trim the tests of a class, diff, feature, or module, or to judge which uncovered code deserves tests. For production-code readability or design use java-clean-code or java-clean-solid.
compatibility: Java and Spring Boot projects using Maven or Gradle; best suited to JUnit 5, Mockito, AssertJ, Spring Boot Test, MockMvc/WebTestClient, Testcontainers or stub-based integrations, and JaCoCo or PIT reports when present.
---

# java-test-review

Goal: a lean, readable, trustworthy suite in which every test protects a guarantee worth its maintenance and runtime cost, at the cheapest layer that can credibly observe it.

## Default posture

- Default to read-only recommendations; edit tests only when explicitly asked. Running the build's tests to regenerate a missing or stale coverage report is allowed.
- Apply one value bar in both directions. Delete, merge, or simplify a test whose cost exceeds the guarantee it protects; add or strengthen one only when an unprotected guarantee is likely or costly enough to justify the test code. Optimize confidence against cost, not LOC, coverage, or test counts.
- Discover, assess, and recommend; the developer decides. Never drop a guarantee silently: present removing the last test that owns a guarantee, and adding or skipping a test for a borderline gap, as a decision with pros and cons.
- Shared line execution does not prove duplication, and covered lines are not necessarily protected.
- Follow repository instructions, conventions, and enforced quality gates; flag a conflict rather than bypassing them. Wasteful test conventions may be challenged; name each proposed or applied departure in the report.

## Judging a test

Ask of each test or coherent group:

1. **Protection:** would it fail if the behavior it claims to check broke?
2. **Refactoring resistance:** would it keep passing through a behavior-preserving refactoring?
3. **Speed:** does it pay only the runtime its guarantee needs?
4. **Maintainability:** can a reader follow it in place, and is its setup proportional to what it checks?

A gap is a guarantee worth protecting for which no test passes question 1.

## References

- [Test smells](references/test-smells.md): code-level signals for test doubles and wiring, implementation coupling, false confidence, nondeterminism, fixtures, readability, and naming. Read before concluding any review.
- [Suite playbook](references/suite-playbook.md): guarantee mapping, target shape and layer ownership, suite-level trimming, overlap, gap triage, decisions, and safe edits. Read for feature, module, or suite scope; when coverage gaps are in question; before recommending `add`, `convert`, or a deletion or merge that relies on a test in another layer; and before applying changes.

## Workflow

1. **Scope.** Identify the target (test class, diff, feature or flow, module), the production code it covers, build tool, Java and Spring Boot versions, test frameworks, repository instructions, and quality gates (coverage or mutation thresholds, mandated test layers). For a diff, read the changed tests, the production code they target, and directly affected tests. For a class or diff, widen to suite-level mapping only when cross-layer redundancy or a gap is suspected.
2. **Map guarantees.** Infer critical guarantees from requirements, production branches, API and event schemas, persistence, security, transactions, retries, idempotency, and failure handling. Treat uncertain guarantees as questions, not disposable behavior.
3. **Inventory.** For each test or coherent group, record its layer and runtime cost, entry point, real versus doubled collaborators, observable assertion, owned guarantee, overlap, and setup brittleness. Group tests by role to keep the inventory short.
4. **Assess.** Apply the four questions and the test smells. At wider scope, assign each guarantee to the cheapest credible layer. When gaps are in question at any scope, triage them with the suite playbook.
5. **Recommend actions.** Label each `keep`, `delete`, `merge`, `convert`, `simplify`, `strengthen`, or `add`, with the evidence below.
6. **Validate.** Check that every retained business and operational guarantee still has an owning test, and state residual uncertainty. For requested edits, follow the playbook's safe-edit steps.

| Action | Evidence |
|---|---|
| `keep` | Report only for a test that looks redundant or costly; give the distinct guarantee or diagnostic role it owns. |
| `delete`, `merge` | The retained test and assertion that would fail for the relevant regression (a context that fails to start counts), or why the removed test protects no guarantee worth its cost. Executing the same path or loading the same bean is not enough. |
| `convert` | The destination layer and test, and the assertions that carry over. |
| `simplify` | What changes in setup, doubles, fixtures, assertions, or names, and why the guarantee is unaffected. |
| `strengthen` | The assertion to add and the regression it would catch. |
| `add` | The guarantee, why it is likely or costly to break, the destination test and layer, and a rough size. |

## Guardrails

- Removing the last test for a negative-path, security, transaction, concurrency, idempotency, retry, schema, compatibility, or incident-regression guarantee is always a decision, never a safe trim.
- For each proposed deletion, look for regression intent in the test's name, comments, and issue references; when intent is still unclear, inspect relevant history. Present unresolved incident-derived guarantees as decisions.
- Do not mock the class under test, private or static internals, DTO accessors, records, Lombok output, or Spring merely to retain a test.
- Keep a test only for a distinct guarantee or diagnostic role; prefer deleting an unnecessary test over building utilities for it.
- Add tests only for triaged gaps: no coverage targets, per-method tests, or tests of framework-generated behavior. Prefer strengthening an assertion in a test that already runs the code over writing a new test.
- When test setup pain comes from production design (too many collaborators, infrastructure inside domain logic), report it as design feedback and mention that `java-clean-solid` can go deeper. Recommend a production seam only when it also improves design or isolates a real boundary.
- Use parameterization and shared fixtures only when they reduce duplication that remains after redundant tests are removed, without hiding scenario intent.

## Output

Report only material findings: fixing them must protect a likely or costly guarantee, noticeably cut runtime or maintenance cost, or make a test noticeably easier to follow. A test that bends a rule of thumb but is simple, stable, and readable is not a finding. If nothing is material, say so in a few lines; do not invent reductions, gaps, or nits.

Order findings by risk, then cost:

1. critical guarantees unprotected, or protected only by a test that gives false confidence;
2. slow or redundant tests and layers;
3. tests coupled to implementation in code that changes;
4. mock, fixture, and wiring ceremony;
5. readability and naming.

Give each finding its location, action, evidence, guarantee owner (the retained or destination test), and change risk. Group repeated instances of one smell into one finding with representative locations. Mark a finding that depends on runtime, framework, or domain facts you could not confirm as context-dependent and state the assumption. List at most 5 findings for a class or diff, 10 for a feature or module, and 15 for a suite unless the user asks for everything; when more qualify, end with `Not listed: N lower-priority findings (areas: ...)`.

Then state scope, assumptions, accepted gaps (one grouped line, when gaps were triaged), unresolved risks, and the validation run or planned. Separate safe changes from decisions: a deletion or merge whose guarantee no retained test owns, and anything needing product or operational confirmation. Add the current suite shape, a proposed portfolio by layer, or a guarantee map only when it helps the decision. Give LOC, runtime, or maintenance savings only with a defensible basis, labeled as estimates when unmeasured.
