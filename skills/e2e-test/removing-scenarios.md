# Removing, merging and moving browser scenarios

A scenario that goes takes its assertions with it, and no test fails when one is lost. So a scenario goes only when another test would **fail in its place**.

## The gate

A scenario goes only when **one remaining browser scenario makes every one of its assertions on the same path**: the same state and the same action. Ask of that scenario: if the page stopped doing this, from this state, on this action, would it fail?

- **A lower-layer test is never that scenario.** It tests a rule and does not load the page, so it cannot see the page stop sending a request, block an action or ignore an answer.
- **A difference between the two scenarios counts as none in two cases only:**
  - It never reaches the code that decides the outcome. Name that code, such as the one guard or effect both scenarios pass through.
  - It is a value of a rule: what is typed, chosen, sent or answered along the path, and a lower-layer test asserts the rule for that value on the code as it stands. Name the test and read its assertion: a matching title, endpoint or path is not an assertion. A rule only the page's own code can reach, such as one inside a component or hook, is wiring until a separate change extracts it.
- **A decision made in a state is not a value.** Where the page or the server receives a difference in state and lets the action through all the same, by an exemption, a flag or a branch, only a scenario that starts in that state shows the page still does. A page that blocks some actions in a state and lets others through gives each action from that state a path of its own.
- **Keep the scenario otherwise.** Assertions spread over several scenarios, and an argument that a difference the code receives should not matter, are coverage you could not show.

## Verdicts

Give every scenario in scope one verdict:

- **keep**: no remaining scenario passes the gate for it. Say what only it drives, when it looks like a duplicate.
- **merge → _scenario_**: the named scenario is already on its path, and the assertions that scenario lacks become its steps.
- **covered by _scenario_**: removed; the named scenario passes the gate. Name the lower-layer tests of its rules beside it.
- **moved to _test_**: removed as covered by a named scenario, once the named new lower-layer test takes over a rule that had no test.

## Checks before a scenario goes

1. **Merge into the same state.** A moved assertion runs where it can still fail: on the same page, role, entry path and data as before. Write it in the target scenario; in a shared helper it runs in every caller. A layout scenario takes only layout assertions.
2. **Find what a width changes before dropping it.** Search the path for what branches on width: CSS breakpoints, code that reads the viewport width, helpers that pick a control by width. A control or layout that exists only at the dropped width keeps a scenario there.
3. **Recheck the citations on the finished diff.** Every cited scenario and test still exists, still runs, and still reaches the cited assertion after the other removals and merges of the change.

## A test that takes a rule over

Add it before the scenario goes, in the same change. It passes from its first run, so show that it can fail:

1. Break the one rule it names in the application code, and nothing else.
2. Run the test and see it fail at the assertion of the outcome. A failure in setup or in a precondition proves nothing.
3. Restore the code.

A test of a refusal sends a request that is valid in every other respect, so that the request succeeds once the rule is gone.

## Recording an audit

Audit one group of related specs per change, so a lost assertion is easy to spot in review. Put a table in the change description, one row per scenario, with scenarios and tests named by their titles:

| Scenario | Outcome | Needs the browser for | Verdict |
| --- | --- | --- | --- |
| the order form shows a refused coupon | the form shows the server's refusal | the form's only path through a refusal | keep; the rule: _refuses an expired coupon_ (HTTP-level) |
| a late answer leaves the next screen alone, with a dialog open | a late answer does not move a screen the person has left | a request held in flight | covered by _a late answer leaves the next screen alone_: one guard decides both and cannot see the dialog |

Under the table, list the verdicts you are least sure of and why, so review starts there. Record the scenario count and the suite's duration before and after with the same command, and say where it ran.
