# Test smells

Code-level signals for `java-test-review`. Each entry lists what to flag, look-alikes to skip, and the default fix. Report a smell only when it costs protection, refactoring resistance, runtime, or readability for code in scope. Check the framework versions in the build before suggesting a framework feature.

## Test doubles and wiring

Choose the double per collaborator, not per test style:

- the real object for cheap, deterministic, in-process logic: records, value objects, mappers, validators, pure domain policies;
- a JDK or lambda double where one fits: `Clock.fixed(...)`, `Supplier<UUID>`;
- a small hand-written fake for an owned port when many tests reuse it;
- a Mockito stub or mock for out-of-process or slow dependencies, interactions that are the outcome (an event published, a payment never requested twice), error injection, collaborators that are expensive to construct, and one-off stubs of large interfaces such as Spring Data repositories;
- framework doubles such as `MockRestServiceServer` or WireMock for HTTP clients.

Smells:

- **Mocked deterministic logic.** Flag: mocks or stubs of records, value objects, mappers, validators, or pure domain logic; stubs that restate a collaborator's rule (`when(taxPolicy.rateFor(DE)).thenReturn(new BigDecimal("0.19"))`); assertions that only show a stubbed value passed through. Skip: collaborators that are slow, nondeterministic, out-of-process, or expensive to build. Fix: use the real object; keep representative cases in the caller's test and leave the collaborator's edge cases to its own tests.
- **Mocked third-party types.** Flag: mocks of types you don't own, such as `ObjectMapper`, `RestTemplate`, `JdbcTemplate`, or vendor SDK clients, with stubs that guess their behavior. Fix: use the real type where it is cheap (`ObjectMapper`) or a framework double (`MockRestServiceServer` for `RestTemplate` or `RestClient`); otherwise wrap it behind an owned port, double the port, and cover the wrapper with an integration or contract test.
- **Mock-heavy subject.** Flag: one class needing many doubles, or a stubbing preamble longer than the behavior it sets up. Skip: a coordinator whose collaborators are each a real boundary and whose test checks the coordination contract. Fix: report it as design feedback instead of adding scaffolding to hide it.
- **Mockito misuse.** Flag: mocks returning mocks or `RETURNS_DEEP_STUBS`; spies or partial mocks of owned classes; `lenient()` or unused stubbings; `ArgumentCaptor` where a returned value or resulting state would show the same thing. Skip: a captor on a boundary call whose payload is the contract, such as an outgoing message or request. Fix: real objects or a fake; assert returned values or state; delete unused stubbings (strict stubs, the `MockitoExtension` default, report them).
- **Spring for a unit.** Flag: `@SpringBootTest` or a slice started to test one class whose collaborators are all `@MockitoBean` or `@MockBean`. Skip: tests whose assertions depend on what Spring adds: HTTP mapping and error bodies, serialization, injection, proxies (`@Transactional`, `@Async`, `@Cacheable`), validation, security, or configuration. Fix: construct the class directly.
- **Hand-rolled wiring.** Flag: `@TestConfiguration` that rebuilds production wiring; container properties wired by hand through `@DynamicPropertySource` where `@ServiceConnection` fits; custom extensions or base classes that set up what a slice or Spring Boot test support already provides. Skip: support the build's versions lack (`@ServiceConnection` needs Spring Boot 3.1+). Fix: framework test support or the narrowest slice.
- **Test-only production code.** Flag: `@VisibleForTesting`, visibility widened for tests, and constructors, setters, or flags that exist only for tests. Skip: seams that also isolate a real boundary, such as an injected `Clock` or port. Fix: test through public behavior, or extract the logic into a type with its own public contract.

## Coupling to implementation or configuration

A test should keep passing through a behavior-preserving refactoring and fail when the behavior breaks.

- **Overspecified interactions.** Flag: `verify` on getters or mapper calls, incidental call order, `verifyNoMoreInteractions`, or exact internal sequences. Skip: interactions that are the contract: a message or event sent, a payment requested, an external call that must not happen. Fix: assert outcomes; verify only contract-significant interactions.
- **Reaching into internals.** Flag: reflection into private fields or methods, assertions on internal state, private methods tested through widened visibility. Fix: assert through the public API; if the logic deserves its own tests, extract it into a type that owns it.
- **Incidental detail.** Flag: assertions on log lines, internal exception messages, `toString`, or recursive comparisons and snapshots that pin incidental fields. Skip: logs that are monitored, and messages that are part of an API error contract. Fix: assert the fields and messages that matter.
- **Tautological expectation.** Flag: expected values computed with the production algorithm or a copy of it. Fix: literal values from a worked example.
- **Configuration echo and framework proof.** Flag: tests that a bean exists, an annotation is present (such as `@Transactional` read by reflection), a property equals its YAML value, standard auto-configuration works, or Jackson, Bean Validation, Spring Data CRUD, Lombok, or records behave as documented. Skip: custom conditions, property transformations, security chains, bean selection, custom mapping or validation composition, and fragile deployment wiring. Fix: delete when the happy-flow test would fail without the bean or setting; otherwise test the behavior the configuration enables (rollback, not the annotation).

## False confidence

- **Weak or missing assertions.** Flag: no assertion, only `assertNotNull` or "no exception thrown", or extensive stubbing that ends in checking a stubbed value. Skip: a `verify` on a contract-significant interaction, and "does not throw" when that is the specified behavior. Fix: strengthen around a real guarantee or delete; setup complexity does not prove value.
- **Swallowed failures.** Flag: `try`/`catch` blocks that pass whether or not the exception occurs, and assertions in callbacks or async code that may never run. Fix: `assertThatThrownBy` or `assertThrows`; check that callbacks ran, polling async results with Awaitility.
- **Rolled-back integration tests.** Flag: test-managed transactions (`@Transactional` on the test, the `@DataJpaTest` default) where the guarantee depends on commit or on production code's own transaction handling: constraint violations raised at flush or commit, `@TransactionalEventListener` after commit, visibility to another transaction, a missing `@Transactional`, or lazy loading after the production transaction ends. Skip: assertions that depend on none of these. Fix: don't run the test inside a test transaction when the guarantee depends on commit or on production code's own transaction handling, and clean up data explicitly; flushing inside the test is enough when only flush-time behavior matters (`saveAndFlush`, `EntityManager.flush()`).
- **Dormant tests.** Flag: `@Disabled`, commented-out, or permanently skipped tests with no owner or issue. Fix: repair or delete; a disabled test protects nothing.

## Nondeterminism

- **Flaky timing and shared state.** Flag: `Thread.sleep`, wall-clock time, unseeded randomness or random IDs in asserted values, dependence on test order (`@Order`), shared mutable or static state, and `@DirtiesContext` used to mask leaked state. Fix: inject a `Clock` or supplier; poll with a timeout (Awaitility) instead of sleeping; build fresh fixtures per test; reset state instead of discarding the context.

## Fixtures and shared test code

- **Fixture combinatorics.** Flag: large builders or object mothers creating near-identical graphs, tests varying irrelevant fields, setup that dominates the behavior. Fix: minimal valid fixtures with defaults, behavior-named local helpers, and compact parameterized tables.
- **Relevant data out of sight.** Flag: values that decide the outcome hidden in shared fixtures, while irrelevant fields are spelled out in the test. Fix: show the deciding values in the test and default the rest.
- **Infrastructure heavier than the tests.** Flag: deep abstract base-test hierarchies, custom JUnit extensions, helpers used once or switched by boolean flags, builders or mothers larger than the tests that use them, and test utilities shared by unrelated classes. Skip: shared setup that keeps a slow resource, such as a container or Spring context, started once. Fix: inline single-use helpers and prefer readable local setup over shared indirection.

## Readability and naming

- **Long or vague names.** Flag: names that don't state the behavior (`testProcess2`, `shouldWork`), or that chain conditions: more than one "And", chronology ("AfterXOccurred"), implementation words (`callsRepositoryAndMapper`), or the method name plus every precondition. A length around 50 to 60 characters is a prompt to look, not a limit. Skip: the project's naming style (`should...`, given/when/then, `method_scenario_result`); shorten within it. Fix: state the expected behavior and only the condition that distinguishes the test from its neighbors. Move context shared by the class's tests into the class name, or a `@Nested` class if the project uses them, and setup detail into the arrange block. A pile-up of conditions often means a domain term exists ("overdue", "shipped"), the test checks too much, or a parameterized test fits (`@ParameterizedTest(name = ...)`). Offer one alternative when it is clear, and two or three with a short trade-off when it is a judgment call.
  - Example: `refundsFullAmountWhenOrderIsCancelledAndPaymentIsCapturedAndShipmentHasNotStartedAfterCustomerRequest` in `OrderCancellationTest` could become `refundsFullAmountBeforeShipment` if shipment status distinguishes it from its neighbors; `refundsFullAmount()` in a `@Nested class BeforeShipment` if several tests share that condition; or `refundsCapturedPaymentInFull` if the capture state is the point.
- **Hidden structure.** Flag: several actions in one test, arrange/act/assert hard to tell apart, loops or conditionals in the test body, or a test that only makes sense after opening base classes or helpers. Skip: an integration scenario that deliberately walks a flow with assertions per step. Fix: one action per test; split or parameterize; inline helpers that hide the scenario.
- **Unhelpful assertions.** Flag: `assertTrue(a.equals(b))`, boolean checks on collections or optionals, custom messages that restate the code. Fix: specific AssertJ assertions that report the difference.
