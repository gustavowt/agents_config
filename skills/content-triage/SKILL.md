---
name: content-triage
description: >
  End-to-end triage and fulfillment for any work input: collect information
  first without drawing conclusions, plan with the principal agent, implement
  the plan step by step, smoke-test until stable, and land the result on a
  pull request. Use when the user hands you a GitHub issue, a link, a pasted
  text, a file, or any request and wants it triaged, planned, implemented,
  verified, and shipped. Triggers: content-triage, triage this, handle this
  issue, work this ticket, take this issue, start from this link.
---

# Content Triage Workflow

Run a handed-off input (GitHub issue, link, pasted text, file path, or a bare
request) through five phases, in order. Never skip a phase. Never start the
next phase with unresolved questions from the current one.

This workflow is autonomous: it never asks the user a question. When a
decision cannot be made from the collected material, the `principal` agent
decides it.

> If you can dispatch sub-agents (you are an orchestrator or lead), follow the
> dispatch instructions as written. If you cannot dispatch, perform each phase
> yourself while honoring the same contracts.

## Input

The input is whatever the user supplied when invoking this skill: an issue URL
or number, a link, pasted text, a file path, or a bare request. If no input is
present, report that Phase 1 cannot start without one and stop. Do not ask
the user to supply it.

## Phase 1 — Triage (collect only)

Goal: build a complete, unbiased picture of the input. Draw no conclusions,
propose no fixes, select no solution. Collection only.

1. Read or fetch everything the input points to: issue body, comments, linked
   PRs, linked issues, logs, screenshots, and any referenced document or link.
2. Gather surrounding context related to the input: repository state, related
   code areas, prior art, trackers, and error surfaces. Collect anything that
   could be related.
3. Answer the framing questions from the collected material alone:
   - What is this about?
   - What is the user trying to achieve?
   - What else could be related to this input?
   Cite the evidence for every answer you can make.
4. Record every question the material cannot answer as an OPEN QUESTION. Never
   ask the user; the `principal` agent will decide these in Phase 2.
5. Produce a numbered TRIAGE DIGEST: the input, collected facts (each with its
   source), framing answers with evidence, open questions, and the list of
   related material. Facts only — no interpretation beyond the evidence, no
   solution.

## Phase 2 — Planning (dispatch principal)

1. Compose the planning prompt from the TRIAGE DIGEST verbatim: input, facts,
   framing answers, open questions, related material. Do not add
   interpretations beyond the evidence.
2. Dispatch the `principal` sub-agent with that prompt, tasking it to: first,
   decide every OPEN QUESTION in context and record each decision with its
   reasoning; second, draw the plan to achieve what the user is trying to
   achieve.
3. The returned plan must define: the goal, ordered steps, the files or areas
   each step touches, acceptance criteria per step, and how to verify it.
4. State the plan in one short summary to the user as a report, not as a
   question, then continue to Phase 3 without waiting for approval.

## Phase 3 — Implementation

1. Execute the plan top to bottom, step by step, in plan order.
2. One step at a time; confirm each step meets its acceptance criterion
   before starting the next.
3. If implementation reveals the plan is wrong or incomplete, stop, return to
   Phase 2 with the new information, and re-plan. Never freelance past the
   plan. Answer any mid-work question by re-dispatching `principal` with the
   question in context of the plan and the progress so far — never ask the
   user.
4. If dispatching is available, hand each step to the matching specialist
   agent and review its output before moving on.

## Phase 4 — Smoke test (fix loop)

1. Run the project's own checks end to end: build, tests, type checks,
   linting, plus a real smoke pass of the delivered behavior.
2. If anything fails or any regression surfaces: fix the root cause, then
   re-run the full smoke pass.
3. Loop until every check is green and the behavior is verified working with
   commands you actually ran. Implementation complete is not done — this
   phase is the gate.

## Phase 5 — Land on a pull request

1. Check the branch state: `git status`, the current branch, and whether an
   open PR exists for it (`gh pr view`).
2. Commit completed work in small, logical commits — one concern per commit,
   ideally at the end of each plan step. Never commit secrets, credentials,
   or unrelated changes.
3. If no PR is open for the branch: push and open one (`gh pr create`) with a
   summary built from the TRIAGE DIGEST, the plan, and the smoke-test results.
   Link the original input in the PR body (for example `Closes #123`).
4. If a PR is already open on the branch: commit in small commits and push;
   the PR updates automatically.
5. Report the PR URL as the final deliverable.

## Hard rules

- Phase 1 collects; it never concludes. Conclusions live in the Phase 2 plan.
- Never ask the user a question. Every unresolved question or ambiguous
  decision is decided by dispatching `principal` with the question, the
  triage material, and the current plan state; its decision is recorded and
  implemented.
- The `principal` agent owns the plan. Re-plan through Phase 2 on any
  discovery that invalidates it; never rewrite it silently.
- A step is done when it is verified, not when it compiles.
- Repo-level rules such as an `AGENTS.md` in the repository being worked on
  take precedence over this skill wherever they are stricter.
- Never push or open a PR with failing checks, secrets, or unrelated noise
  mixed into commits.
