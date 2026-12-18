# Testing

## Choosing a case

Start with the product's test contract. Each row describes behaviour someone relies on or a failure that
would be costly to miss. A new area needs a contract in the spec and in the product's testing guide when
its first slice lands. Commit a test only when it covers a gap in that contract.

1. Reproduce the problem or exercise the changed path. If an existing case catches the failure, cite it.
   A refactor that preserves covered behaviour needs no new test.
2. For a missed failure, choose the cheapest layer that can observe it. A regression case should fail on the
   broken version and pass with the fix. Prefer a row in an existing table or a small fixture.
3. Exercise real code and supply independent expectations. Never mock the unit under test or compute its
   expected output with the production code. Repeat coverage only for independent failure modes.

Avoid tests of implementation details, copy, constant lists or configuration alone. Keep a configuration
test only when it protects against a specific failure other checks miss and the repository allows it.
Temporary probes can help diagnose a problem without becoming permanent tests.

## Review and evidence

Use the repository's commands, test budget and risk categories. A PR that adds more test lines than
implementation lines gives a short reason. Under _Testing_ in the [PR template](../PULL_REQUEST_TEMPLATE.md),
list added cases by title and explain each removal. Omit inapplicable checklist items.

- `Review: deep` requires a session that did not write the change to check it before maintainer review.
  Record its conclusion, any fixes and remaining gaps under _Review_.
- `Review: evidence` follows the repository's rule for a self-review or a short independent review.

Under _Testing_, give the commands run, counts of passed, failed and skipped cases, and gaps.
When a mutation probe is required, deliberately break the guarded property, confirm the expected failure,
restore the code and rerun. Record both results. Never commit the mutation.

For local layers and examples see [API](https://github.com/knotum/api/blob/main/docs/testing.md),
[Site](https://github.com/knotum/site/blob/main/docs/testing.md) and
[Sheetsmith](https://github.com/knotum/sheetsmith/blob/main/docs/testing.md).
