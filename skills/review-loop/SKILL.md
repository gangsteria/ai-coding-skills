---
name: review-loop
description: Review and fix a finished implementation with code-review. Use when implementation in the current task is complete, before handoff.
---

# Review Loop

Run a finished change through rounds of review and fixes. Complete verified improvements, then use
the risk of the actual fixes to decide whether another review round is needed.

Review is split into two axes: **Standards** (does the change follow the repo's documented coding
standards?) and **Spec** (does it do what was asked?). `code-review` runs those axes in each round.
This skill supplies the current change and context, fixes grounded findings and decides when to stop.

## 0. Decide whether to run

The project's documented rules on when to review come first; these defaults apply where it is
silent. Skip the loop when:

- the user asked for no review;
- the change touches only documentation or comments;
- the change is a throwaway prototype;
- the change touches only generated files;
- there is no change;
- the loop already reviewed this exact change and nothing has changed since.

Skip it too when you are a subagent: the reviewers would sit a second level below the task, and
review allows one. Hand back to the agent that delegated to you the spec, every decision you made
beyond it, and the list of changed files, so it can run the loop on your change.

When you skip, say so in one line in your handoff: `Review skipped: <reason>.`

Done when: the loop runs, or the handoff names why it was skipped.

## 1. Pin the change and its spec

- **Fixed point.** Save one commit SHA for the whole loop. For uncommitted work, use
  `git rev-parse HEAD`. To review the branch's commits too, use `git merge-base <base-branch> HEAD`,
  or resolve the supplied base commit to a SHA. Keep this SHA through every round.
- **Checks.** Before any reviewer starts, run the checks the project documents for a change handed
  to review; where it names none, the narrowest checks that cover the changed files (format check,
  lint, type-check, tests). Fix each failure you can trace to a line of the change: a review round
  is not spent on what a command finds. These fixes are part of the change the first round reviews.
  Any other failure, or one that survives three attempts to fix it, is a blocker: go to step 6 with
  it.
- **Change.** In each round, run `git diff <base-sha>` for committed, staged and unstaged changes to
  tracked files. Run `git ls-files --others --exclude-standard` and read each listed file as a new
  file; Git diff does not include untracked files.
- **Spec.** Find what the change was meant to do, in this order:
  1. the maintainer's request and the decisions agreed in this session, quoted verbatim;
  2. the originating issue;
  3. the PR description.

  Quote any agreed product text exactly. When none of these exists, mark the spec as unavailable
  rather than reconstructing it from the diff: the Spec axis then reports `no spec available`, and
  the report says so.

- **Repo-specific evidence.** When the project's documented rules require extra evidence for the
  kind of change in the diff (screenshots, a journey run, a generated artifact), produce it now and
  hand it to every review round.

Done when: the base SHA is saved, the checks pass, the tracked diff or untracked-file list is
non-empty, the spec is written out in full for the reviewers or marked unavailable, and any
evidence the project requires is fresh; or a failing check goes to step 6 as a blocker.

## 2. Review round

Invoke `code-review` yourself for this round, not through a subagent: review allows one level of
subagents, and those are its Standards and Spec reviewers. Use as its review target the saved base
SHA, the output of `git log <base-sha>..HEAD --oneline`, the full output of `git diff <base-sha>`,
the path of every untracked file with an instruction to read each one in full as a new file, the
full spec or its unavailable status, required evidence, and any earlier fixes or decisions,
including those from an earlier run of this loop on the same change. Use this target in place of
`code-review`'s own diff and spec discovery: it covers uncommitted work and the decisions made in
this task.

Pass that whole brief to both fresh reviewers, and tell them not to start subagents of their own.
Run them in parallel where the agent supports it, sequentially otherwise, and wait for both
reports; never leave a reviewer running in the background. A round without both reviewers'
reports, or with a review you wrote in their place, does not count: rerun it once, without counting
the rerun as a round. If the rerun also lacks a report, or `code-review` is unavailable or cannot
review the supplied change and spec, go to step 6 with the blocker. Keep the two reports separate,
then label each in-scope finding using [Labels](labels.md) and record its ground; list out-of-scope
findings separately.

Pass every finding to step 3, including when all findings are trivial or this was the third round.

Done when: both reports came from the fresh reviewers, every finding is labelled or listed as out
of scope, and every non-trivial finding states its ground; or a blocker goes to step 6.

## 3. Fix

When a subagent wrote the change and can still be messaged, send it the findings with their
grounds and the decisions so far, and let it check and fix them: it knows why it built the change
as it did. Otherwise, check and fix them yourself.

Check every in-scope finding against the current change. When both axes report the same problem
and only one labels it non-trivial, treat it as non-trivial. A trivial finding with a ground the
reviewer missed becomes non-trivial: record the ground. Each non-trivial finding ends one of four
ways:

- **Fixed**, when its ground holds, however small or invisible the effect.
- **Rejected**, when its ground rests on a misreading or a scenario that cannot happen. Record the
  proof: the code line, or a test that shows it.
- **Escalated**, when the fix would change an agreed decision. Leave it unfixed and put the decision
  back to the maintainer. An escalation ends this run of the loop until the maintainer decides.
- **Handed over**, when found in the third round and its fix requires another review under
  [Fix risk](labels.md#fix-risk). Leave it unfixed and record the proposed fix as text.

For a trivial finding, name the concrete improvement its proposed fix would make. Apply it when
that benefit can be verified against the current change and the scope is proportionate; leave
unsupported preferences and speculative suggestions unchanged, with a reason. Leave out-of-scope
findings unchanged.

Before applying each fix, classify its risk using [Fix risk](labels.md#fix-risk). In the third
round, apply only minor fixes; hand over any other accepted fix with its proposed change as text.
After applying a fix, check its actual diff against that classification. If an actual fix requires
another review in the third round, revert only that fix, preserve other work, and hand it over as a
proposed change. If it cannot be safely separated, stop and report a blocker. Keep the round count
unchanged.

When a fix changes product text the maintainer approved, keep the approved meaning, and list the old
and new wording in the final report.

Checks wait for step 5, where they run once on the final diff.

Done when: every in-scope finding is fixed, rejected with proof, left unchanged with a reason,
escalated, or handed over, and every applied fix has its risk recorded.

## 4. Re-review

Choose the next step after fixes:

- a blocker remains: go to step 6 with it;
- an escalation is pending, or no applied fix requires another review: the review rounds are over;
  go to step 5, carrying any escalation or handed-over finding with you;
- otherwise: invoke `code-review` again with a fresh brief (step 2).

Include in that brief:

- what earlier rounds fixed, so they can check that each fix was done correctly;
- what the maintainer chose to keep and why, plus every rejected finding with its recorded proof, so
  neither comes back; carry these over from an earlier run of this loop on the same change too, such
  as the run that escalated or handed over findings the maintainer has since decided;
- to report only **new** findings, plus any earlier fix that went wrong.

Each new round goes through step 3 again. Run at most three review rounds.

Done when: the fixes require no further review, or a blocker is ready to hand over.

## 5. Final checks

Run the step 1 checks again, on the final diff: every file in it, tracked and untracked.

Repair each failing check, classifying the repair with [Fix risk](labels.md#fix-risk) like any fix:

- **minor**: apply it and re-run every check that covers the files it touched;
- **requires another review**, with fewer than three rounds run and no escalation pending: apply it
  and go to step 2 with the repair in the brief; this step runs again after that round;
- **requires another review** otherwise: leave the check failing and report it as a blocker, with
  the proposed repair as text.

A check that still fails after three repair attempts, counted across every run of this step, is a
blocker: report it.

Done when: every check passes on the final diff, or each failing check is reported as a blocker.

## 6. Report and hand off

Open the report with the **tally**: how many rounds actually ran, and whether the loop completed
or was handed over with unresolved findings or a blocker. Then list:

- per round, each non-trivial finding, its ground, and how it ended: fixed, rejected with its proof,
  escalated, or handed over (found in the third round and left unfixed, with the proposed fix as
  text); mark the ones you raised from trivial;
- the trivial findings, each with its verified improvement and fix, or the reason it was left
  unchanged; include the proposed fix for any handed over;
- the final checks run and their result, and any minor fixes or check repairs made after the last
  review; state that these received no further review;
- the out-of-scope findings, as candidates for an issue the maintainer may file;
- any product text changed, with the old and new wording;
- when the spec was unavailable, say so;
- any evidence produced in step 1.

After completion, return the diff to the surrounding task. When a decision is pending or a blocker
remains, report it and wait for the maintainer before delivery.

Done when: the maintainer has the tally, every finding from every round is accounted for, and the
surrounding task has either the completed diff or an unresolved finding or blocker to resolve.
