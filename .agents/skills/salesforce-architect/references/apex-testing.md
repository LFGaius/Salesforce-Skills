# Apex unit testing guidance

Use these practices whenever creating or reviewing Apex test classes. They
adapt Salesforce's [Apex Unit Testing Best Practices and Code Coverage
Requirements](https://help.salesforce.com/s/articleView?id=000385650&language=en_US&type=1)
to this skill's layered architecture.

## Test behavior, not coverage

- Salesforce production deployments require at least 75% overall Apex code
  coverage, and every trigger must have some coverage under the usual local-test
  deployment rules. Check the chosen deployment test level: specified-test
  deployments have component-level coverage requirements. Aim for useful
  behavioral coverage, not tests whose only purpose is to execute lines.
- Cover each supported use case, including positive and negative behavior and
  both single-record and bulk execution. Good behavioral coverage normally
  satisfies the numeric gate as a consequence.
- Test a class or architectural boundary with focused methods. Do not create
  one test that attempts to validate the entire application, and do not repeat
  every service scenario through a thin controller.
- Exercise every meaningful conditional branch, including ternary branches,
  null or empty inputs, and valid and invalid inputs.

## Arrange deterministic, isolated data

- Create the records a test needs; do not depend on data already present in an
  org. Keep `SeeAllData=false`, which is the default, unless a documented
  platform constraint genuinely requires org data.
- Build shared baseline records in `@TestSetup` when that reduces duplication.
  Add scenario-specific data in the test method so the reason for each record
  stays clear.
- Reuse a focused `<Scope>UnitTestUtils` class for shared factories or setup
  methods across test classes. Create it when the first genuinely reusable
  fixture appears; keep scenario assertions in the owning test class. Do not
  make a single utility class that hides every test's data assumptions.
- Create and insert test data before `Test.startTest()`. Put the operation being
  measured or the asynchronous enqueue inside the `startTest`/`stopTest`
  boundary. Use one focused boundary per test method.
- Do not delete test records during cleanup; Salesforce rolls back test data.
- Never infer creation order from record IDs. When result order matters, make
  production queries deterministic with `ORDER BY` and assert that order. When
  order is not part of the contract, compare sets or maps instead of list
  positions.
- Comment non-obvious test-data assumptions and expected outcomes. Prefer
  expressive factory or helper names over comments that merely restate code.

## Assert outcomes and failures

- Mark test classes and methods with `@IsTest` and use assertions that show the
  expected and actual outcome with a useful failure message.
- Prefer the `Assert` class, such as `Assert.areEqual`, `Assert.isTrue`, and
  `Assert.fail`, for explicit intent. Use `System.Assert` if a project class
  named `Assert` shadows it. Respect an established test convention when
  changing existing tests.
- Assert observable business results: returned values, persisted field values,
  created or absent related records, validation errors, queued work, or emitted
  side effects that the test can inspect.
- A negative test must fail if the expected error does not occur. If using
  `try`/`catch`, assert the exception type or message in the catch block and add
  a failing assertion immediately after the call that should have thrown.
  Do not catch and ignore exceptions.
- Tests should not leak unexpected exceptions. Catch only errors that are part
  of the behavior being verified; otherwise let the test fail with the original
  diagnostic.
- Use `System.runAs` when sharing or user-context behavior is part of the
  requirement. Create the user explicitly and assert the context-dependent
  outcome.

## Prove bulk safety

- Add a bulk test for trigger handlers, domains, and services that process
  collections. Use at least 20 records, following Salesforce's guidance; use a
  full trigger batch of 200 when the risk involves governor limits or batch-edge
  behavior.
- Assert outcomes across the collection, not just the first record.
- Keep the production operation inside `Test.startTest()` and `Test.stopTest()`
  so governor-limit use from data setup does not obscure the behavior under
  test.

## Apply the architecture boundaries

- Domain tests prove object rules, field changes, filtering, defaults, and
  validations with direct, focused inputs where possible.
- Service tests prove the complete business outcome across the records the
  service coordinates, including DML, empty input, and bulk behavior.
- Selector tests create known records, call the selector, and verify filtering,
  selected fields, empty input, and deterministic ordering when order is part
  of the selector contract.
- Controller, invocable, and REST tests prove parameter validation, boundary
  mapping, handled errors, and response DTOs. Leave business permutations to
  service or domain tests.
- Trigger tests prove that each event delegates correctly and that the
  end-to-end database event produces the expected outcome. Put detailed rule
  permutations in the corresponding domain or service test.
- Test the [trigger switch](automation-settings.md) with active, inactive,
  and missing lookup results where the test context permits. Only an inactive
  match should skip dispatch. Verify that independent callers still work.
  Test validation rules with the referenced record present in both states.
- Async and callout tests use the appropriate test boundary and mocks, then
  assert the final observable outcome after `Test.stopTest()`.

## Review checklist

Before considering an Apex change complete, verify:

```text
[ ] Tests are focused by class or architectural boundary.
[ ] Positive, negative, single-record, and bulk cases are covered.
[ ] Every meaningful conditional branch is exercised.
[ ] Test data is isolated from org data and created before Test.startTest().
[ ] Ordered results use ORDER BY; assertions do not rely on sequential IDs.
[ ] Expected exceptions are asserted and unexpected exceptions fail the test.
[ ] Assertions prove business outcomes with useful failure messages.
[ ] User-context behavior uses System.runAs when relevant.
[ ] Each trigger has coverage and overall coverage remains at least 75%.
```
