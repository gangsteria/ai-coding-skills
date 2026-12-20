---
name: unit-test
description: Vitest unit-test conventions for pure-logic and service modules. Use when adding coverage for a module, updating an existing `*.test.ts` file, or setting up the project's Vitest script and dependencies.
---

# Unit Test

## Start Here

- Inspect nearby `src/**/__tests__/*.test.ts` files before editing.
- Prefer small pure-logic tests.
- Keep setup local and explicit.
- Use `beforeEach` only when it removes real duplication.

## Set Up Vitest

- Ensure `package.json` has a unit-test script before adding Vitest tests. Prefer `"test:unit": "vitest run"` unless the repo already uses another Vitest script name.
- If Vitest is not already installed, add the needed dev dependency and lockfile changes in the same unit-test setup change.

## Structure Tests

- Import `describe`, `it`, `expect`, `vi`, and `beforeEach` from `vitest` in each test file.
- Name the top-level `describe` after the file basename without the extension.
- Name each second-level `describe` after the function or method under test.
- Use `it(...)` for individual cases.
- Write concise natural statements with verbs like `returns`, `throws`, and `renders`.
- Avoid `should`.

## Format Cases

- Follow Arrange, Act, Assert with blank lines between phases.
- Every test case must include an explicit Arrange phase.
- If a case only has primitive inputs, assign them to named local variables in Arrange before the Act step.
- Do not pass raw input literals directly into the subject call when those values can be named in Arrange.
- Do not add Arrange, Act, Assert section comments.
- Assert on returned values and observable behavior, not internal implementation calls — unless the call itself is the contract (e.g. verifying a collaborator was invoked once).
- Normalize touched legacy unit tests toward these rules only when already editing that file.

Example:

```ts
import { beforeEach, describe, expect, it, vi } from "vitest";
import { createOrderReference } from "../OrderReferenceService";

describe("OrderReferenceService", () => {
    let getCurrentDate: ReturnType<typeof vi.fn<() => Date>>;

    beforeEach(() => {
        getCurrentDate = vi.fn(() => new Date("2026-05-10T09:30:00.000Z"));
    });

    describe("createOrderReference", () => {
        it("returns a date-prefixed customer reference", () => {
            const customerCode = "KANAPS";
            const sequence = 7;

            const reference = createOrderReference(customerCode, sequence, getCurrentDate);

            expect(reference).toBe("20260510-KANAPS-007");
        });

        it("returns a stable reference for the same inputs", () => {
            const customerCode = "KANAPS";
            const sequence = 12;

            const reference = createOrderReference(customerCode, sequence, getCurrentDate);

            expect(reference).toBe("20260510-KANAPS-012");
            expect(getCurrentDate).toHaveBeenCalledOnce();
        });
    });
});
```

## Property Tests

- In a project with a property-testing library, write a property test, beside the example cases, for every rule the requirement states as always, never or every. Look for such rules in money and totals, permissions, parsing, dates and ordering.
- In a project without one, cover the rule with example cases and name it in your report as a candidate for a property test.
- Take each property from the requirement, not from what the code returns today. When the requirement does not settle it, ask.
- Choose from these shapes:
    - round trip: reading what was written returns the original;
    - bound: stock never drops below zero;
    - idempotence: applying the same event twice equals applying it once;
    - oracle: the result matches a slow, obviously correct version written in the test.
- One property alone passes a trivial implementation (a total that is always zero is never negative). Pair it with a second property or with example cases.
- Pin the seed in a named constant, so a failure repeats on the next run.
- Named generators (`anyPrice`) are the Arrange phase.
- When a property fails, add the shrunk counterexample as an example case before fixing the code.

Example:

```ts
import fc from "fast-check";
import { describe, expect, it } from "vitest";
import { calculateTotal } from "../OrderTotalService";

const PROPERTY_SEED = { seed: 20260510 };
const anyPrice = fc.integer({ min: 0, max: 100_000 });
const anyDiscount = fc.integer({ min: 0, max: 200_000 });

describe("OrderTotalService", () => {
    describe("calculateTotal", () => {
        it("never returns a negative total, however large the discount", () => {
            fc.assert(
                fc.property(anyPrice, anyDiscount, (price, discount) => {
                    const total = calculateTotal(price, discount);

                    expect(total).toBeGreaterThanOrEqual(0);
                }),
                PROPERTY_SEED,
            );
        });

        it("returns the price when there is no discount", () => {
            fc.assert(
                fc.property(anyPrice, (price) => {
                    const noDiscount = 0;

                    const total = calculateTotal(price, noDiscount);

                    expect(total).toBe(price);
                }),
                PROPERTY_SEED,
            );
        });
    });
});
```

## Verify

- Run the narrowest relevant test command, for example `npm run test:unit -- src/components/MenuCatalog/CatalogNavigation/__tests__/CatalogNavigationService.test.ts`.
- If touching shared test setup or adding the first Vitest script, also run `npm run lint`.
