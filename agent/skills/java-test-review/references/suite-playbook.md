# Suite playbook

Suite-level guidance for `java-test-review`: which layer should own each guarantee, how to find redundancy and gaps worth closing, and how to apply changes safely. Not a quota.

## 1. Map guarantees before counting tests

A valuable test owns a meaningful guarantee with an appropriate failure signal. Start from behavior and risk, not annotations or coverage.

### Business-critical

- calculations, eligibility, state transitions, and invariants;
- meaningful accepted and rejected inputs;
- authorization and tenant/data isolation;
- visible errors and compatibility contracts;
- contract-significant persisted state, emitted events, or calls;
- regressions from incidents or expensive failures.

### Operational-critical

- transactions, rollback, locking, concurrency, and consistency;
- idempotency, deduplication, retry/backoff, and poison-message handling;
- API/message schemas, headers, routing, acknowledgements, and outbox behavior;
- relevant database mappings, custom queries, constraints, and migrations;
- timeouts, circuit breakers, fallbacks, and external protocols;
- security filters and configuration conditions;
- materially fragile or deployment-critical startup/wiring.

Require evidence that a listed risk applies to the scoped feature; do not assume all do.

## 2. Target shape and cheapest credible owner

For each feature or coherent flow, start from this shape as a hypothesis, not a quota: one happy-flow integration test, focused unit tests, and specialized boundary tests only where needed. Avoid per-method and per-requirement test quotas; one test may own several tightly related assertions.

- **Happy-flow integration.** Enter through the real HTTP, messaging, scheduling, or facade boundary; exercise the primary success path with enough Spring wiring; assert externally visible output and essential persisted or emitted effects. Keep setup representative and contract-focused; do not create a mega-test or mirror unit branch coverage and intermediate interactions.
- **Focused unit tests.** Plain JUnit for class-owned decisions, branch boundaries, validation and error translation, contract-significant collaborator calls, separable retry or idempotency logic, and expensive edge-case matrices. Choose doubles per collaborator ([test smells](test-smells.md#test-doubles-and-wiring)); avoid Spring startup, broad fixture graphs, incidental call-order verification, trivial delegation, and framework-generated behavior.
- **Specialized boundary tests.** Only for distinct guarantees the happy flow and units cannot credibly protect, such as API/security, JPA/query/transaction, message/broker, external-protocol, retry/fallback, or conditional-configuration behavior. Use the narrowest credible slice, contract, persistence, or infrastructure test; do not re-prove Spring Boot or library behavior.

Use the narrowest layer that can genuinely observe the guarantee.

| Guarantee | Usually preferred owner |
|---|---|
| Pure business rule or branch | Plain JUnit unit test |
| One class's orchestration/error decision | Unit test with real objects, fakes, or mocks at boundaries |
| Primary successful feature wiring | One end-to-end-ish Spring integration test |
| HTTP mapping, validation, or security | Happy-flow integration if covered; otherwise focused `@WebMvcTest` or WebFlux equivalent |
| Custom repository query or JPA mapping | Focused `@DataJpaTest` or infrastructure integration test |
| Transaction or locking behavior | Integration test with real transaction/database semantics |
| JSON or event schema | Focused serialization or contract test |
| Broker acknowledgement or routing | Focused broker/infrastructure integration test |
| External protocol mapping | Client contract test with a realistic stub; real service only when necessary |
| Conditional custom configuration | Small context test only when the happy flow does not load and exercise it |

Mocks cannot make a unit test credibly own framework wiring, transactions, queries, serialization, or broker semantics.

When narrowing a boundary test, preserve the infrastructure semantics its assertions depend on. Check database-engine differences, transaction boundaries, and whether failures occur at flush or commit; the test annotation alone does not establish equivalence.

## 3. Suite-level trimming patterns

Code-level patterns (overspecified interactions, Spring for a unit, configuration echo, fixture combinatorics, weak assertions) are in the [test smells](test-smells.md).

- **Duplicate happy paths**
  - **Signal:** Similar success scenarios and assertions across service units, controller slices, repository tests, and `@SpringBootTest`.
  - **Default move:** Let one integration test own cross-layer wiring and the visible happy flow. Keep units for class-owned decisions and boundary tests for unique contracts.
- **Integration matrices**
  - **Signal:** A full application context or container-backed integration stack is used for every rule variant, invalid input, or collaborator response.
  - **Default move:** Keep one representative success and infrastructure-dependent failures; move business-rule matrices to focused or parameterized units.
- **Avoidable context or container startup**
  - **Signal:** Test classes start separate contexts because they differ only in mocked beans, properties, or profiles, or invalidate the context without needing to; containers start per class.
  - **Default move:** Consolidate configurations or share infrastructure only where test semantics and isolation remain intact. Check reuse and lifecycle before claiming startup savings.
- **Exception duplication**
  - **Signal:** The same failure appears at domain, service, controller, and integration layers without layer-specific assertions.
  - **Default move:** Keep the decision at domain/service level and a boundary test only for a distinct status, error body, event, rollback, or other contract.

## 4. Distinguish overlap from different risks

Similar execution is legitimate when tests own different guarantees, for example:

- retry eligibility in a unit versus active retry proxy/annotation in integration;
- idempotency decisions versus database uniqueness/locking;
- authorization rules versus enforcement by the web security chain;
- serialization contract versus flow-level business state;
- transaction orchestration versus rollback with a real database.

Name the distinct guarantees before declaring overlap.

## 5. Triage gaps

Coverage tools find candidates; the review decides which deserve test code, with the same value bar as deletions.

### Sources

- **JaCoCo.** Read an existing report before running anything. Maven writes `target/site/jacoco/` (`jacoco.csv` has per-class missed and covered counts to sort by; `jacoco.xml` has per-line detail), with `jacoco-it/` or `jacoco-aggregate/` for integration or multi-module reports. Gradle writes `build/reports/jacoco/<task>/` (HTML by default; XML and CSV only when enabled).
- **Report trust.** Check that the report is newer than the code in scope and which test phases it covers. If JaCoCo is configured and the report is missing or stale, regenerate it without asking, with the repository's required flags: `mvn test` (add `jacoco:report` when the report goal isn't bound to the test phase) or `gradle test jacocoTestReport`. Tests that run in later phases, such as Failsafe `*IT` classes or a separate Gradle `integrationTest` task, count only when their phase ran with the JaCoCo agent; when the project has them, also run their phase or task (`mvn verify`, `gradle integrationTest`) and include their coverage.
- **PIT.** If a report already exists, treat surviving mutants as leads to weak assertions or missing cases, not proof.
- **crap4java.** When available, its complexity-and-coverage ranking helps prioritize.
- **Guarantee map.** Line coverage cannot show handling that is missing entirely, such as no guard against a duplicate submission. Report those as risks to confirm, not as `add` actions.

Covered is not protected: a branch executed by a test whose assertions would not notice it breaking (an integration test that checks only status 200) is a gap. Prefer `strengthen` on the test that already runs it.

### Worth a test

Recommend `add` or `strengthen` when the risk a test would remove clearly outweighs its cost, and present borderline cases as decisions with pros and cons. Weigh these factors together; none decides alone:

- **Likelihood:** branching complexity, recent churn or bug history (`git log`), reachability from external input, concurrency or timing, tricky arithmetic (rounding, currency, time zones).
- **Impact:** money, data loss or corruption, security or tenant isolation, compliance, irreversible external effects, customer-visible errors.
- **Caught elsewhere:** the type system, failure at startup, another test layer, monitoring and alerting. Silent failures weigh more than loud ones.
- **Cost:** lines, setup, runtime, and the layer the test needs.

Usually not worth a test: accessors, records, Lombok or other generated code, trivial delegation, logging, configuration exercised at startup, and `equals`, `hashCode`, or `toString` without custom rules. For unreachable defensive code, suggest deleting the code instead.

## 6. Decide

| Category | Use when | Action |
|---|---|---|
| Safe trim | Another retained test clearly owns the guarantee, or the test only re-proves framework/library behavior. | `delete` or `merge` |
| Low-value guarantee | The test owns a real guarantee that no retained test owns, but its cost outweighs the risk it covers. | `delete`, presented as a decision |
| Cheaper layer | A valuable guarantee sits at an unnecessarily expensive layer. | `convert`, naming the retained assertions |
| Worth closing | A guarantee has no protecting test, or only one whose assertions would not notice the break, and the risk clearly outweighs the cost of a test. | `strengthen`, else `add` at the cheapest credible layer |
| Accepted gap | Uncovered code whose risk is small next to the cost of a test. | List in one grouped line |
| Confirmation required | Intent may encode an undocumented production, regulatory, compatibility, security, or incident-derived requirement. | Present as a decision |

Among changes of similar risk, prefer those that save the most observed cost: duplicate slow integrations and avoidable context or container startup first, minor helper cleanup last.

## 7. Apply changes safely

When edits are requested:

1. Run focused existing tests when practical and record the baseline.
2. Delete, convert, or simplify in small groups with explicit guarantee mappings; do not change production behavior unless separately requested.
3. Preserve known-defect regressions unless their guarantee is clearly transferred or the developer chose to drop it.
4. For `add` or `strengthen`, confirm when cheap that the new assertion would fail against the regression it targets.
5. Run focused tests after each meaningful group when feedback is reasonably fast, then required module tests and lint/type/static checks.
6. Report unrun tests, environmental failures, uncertain guarantees, and relevant validation results.

When cheap, measure net test LOC, methods/classes removed, converted, or added, Spring context/container starts removed, focused runtime before/after, and duplicated fixture/helper code removed. Measurements support rather than replace the guarantee map.

## 8. Example action table

| Priority | Location | Action | Evidence | Guarantee owner | Change risk |
|---|---|---|---|---|---|
| 1 | `RefundService#refund`: partial-capture branch | `add` a unit test | Uncovered in JaCoCo; the branch decides the refund amount; two refund fixes in the last year (`git log`) | New `RefundServiceTest#refundsOnlyCapturedAmount` | Low |
| 2 | `CheckoutIT#placesOrder` | `strengthen` | Asserts only status 201; nothing checks the persisted order or the emitted `OrderPlaced` event | Same test, asserting both effects | Low |
| 3 | `OrderFlowIT`: five invalid-quantity tests | `convert` four to a parameterized unit test; keep one | All five run through the full integration stack to check one validator rule | `OrderValidatorTest#rejectsInvalidQuantity` (rule); the kept `OrderFlowIT` test (400 error body) | Low |
| 4 | `PriceCalculatorTest`: `TaxPolicy` mocked in 12 tests | `simplify` | Stubs restate the tax rates; the real `TaxPolicy` is pure and cheap to build | Same tests with the real `TaxPolicy` | Low |
