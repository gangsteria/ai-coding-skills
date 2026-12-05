---
name: e2e-test
description: Browser end-to-end (e2e) test conventions. Use when choosing browser coverage, changing browser specs or their setup, or diagnosing suite failures or slowdowns.
---

# E2E Test

Browser tests are the slowest and least stable layer. Every step keeps the suite **fast** (the browser drives each path through the page once; lower layers test the rules, faster seams prepare the rest) and **stable** (a scenario passes or fails the same way in any order, at any concurrency).

1. **Read the project's conventions.** Read the shared fixtures, nearby specs, and any guide beside the specs. Resolve conflicts in this order: documented project rules, then these steps, then agent-wide defaults. Surface a conflict with a mandatory instruction to the user. Done when you can name how to prepare prerequisites, the narrowest supported test command, and the layers below the browser that the project tests at. Use browser setup when the project lacks a setup seam. Use the full suite when the runner offers no narrower command.
2. **Choose the test layer.** Choose it for each outcome when its test is written, however fast the suite is now. Name the observable outcome, then split it into the rules that decide it and the page's **wiring** of them, and cover each at the lowest layer of the project that exercises it:
   - **Unit:** a rule a function returns, such as a wording, a filter, a count or an order. Unit tests belong to `unit-test`.
   - **HTTP-level:** a rule the server enforces in what it answers and stores, such as authorization, validation, a conflict or a time limit.
   - **Browser:** the wiring: from this state of the page, this action leads to this result on screen. It includes what only a browser does, such as navigation and history, focus, a request held in flight, the page clock, layout at a width, cookies or a second tab.

   A lower-layer test covers a rule and never loads the page. A browser scenario covers one **path**, a state and an action, and not each value a rule takes along it. Drive each path once:
   - Before adding a scenario, search the specs for one that takes the page through the same state and action. Add the new assertion to it as steps, and cover the values that differ along the path in a table-driven test at a lower layer.
   - Run a scenario at a second viewport width only for what differs there: a layout, or a control that exists at one width.
   - End a layout scenario at its layout assertions; the flow through the same screen belongs to one scenario at one width.

   Done when every rule is assigned to its layer, and each new browser scenario names, in its title or the change description, the state and action that no existing scenario takes the page through.
3. **Keep the coverage of a scenario that goes.** Run this step when a change removes or merges a browser scenario, drops one of its widths, or moves one of its rules to a lower layer, as an audit of a suite does. Follow [`removing-scenarios.md`](removing-scenarios.md). Done when, for every such scenario, you have named the one remaining browser scenario that makes each of its assertions on the same path and read them there, each test that takes a rule over was seen failing for that rule alone, and the change description lists every scenario in scope with its verdict.
4. **Prepare and isolate.** Prepare prerequisites through the setup seam, including sign-in when signing in is not the action under test. Fixture navigation and readiness checks may use the browser; drive the action under test through it. Give each scenario its own mutable data and identities. Scope mutable infrastructure to the scenario or worker, or serialize access when isolation is unavailable, and restore shared state between scenarios. Release fixture-owned resources at the end of their scope, including when the scenario fails, and have fixture teardown discard in-flight work (request interceptors, polling, timers) before closing what that work runs against. Wait for observable transitions such as a visible element, a URL, or a response, instead of fixed delays. Done when each scenario uses the setup seam for its prerequisites where one exists, its data and results do not depend on other scenarios, and every resource it acquires is released whether it passes or fails, and fixture teardown discards in-flight work before closing what that work runs against.
5. **Diagnose observed failures and slowdowns.** Run this step when a scenario fails or runs slower than before, or when the suite's run nears the time limit the project sets for it.
   - **A scenario:** locate the failing or slow phase among setup, action, assertion, and cleanup. Compare a focused run of the scenario with a full-suite run and vary one condition at a time, such as order, concurrency, or environment.
   - **The suite:** read the scenario count, the wall time, the spread of scenario durations and the share of a scenario spent in setup from a run where the limit applies, such as a CI log; a faster developer machine hides the cost. A few slow scenarios, or a large share spent in setup, is slow **per scenario**: fix it in step 4. Time spread evenly over scenarios that spend little of it in setup is slow **by count**: move coverage with steps 2 and 3.

   Done when you have recorded the phase, the conditions that reproduce the problem, and the conditions that remain uncertain; for the suite, the count, the wall time and which kind of slow it is.
6. **Verify.** Run each changed scenario with the narrowest command, then the project's full check. When changing shared setup or parallelism or fixing an intermittent failure, also:
   - Record full-suite durations before and after under comparable conditions.
   - Plan repeated full-suite runs before verification and run them with retries disabled. Use the observed failure rate to choose the run count when available. Include known triggering conditions even when the failure rate is unknown.

   Done when every planned run passes and you have reported the run count, results, and durations. Report any remaining failure as unresolved.
