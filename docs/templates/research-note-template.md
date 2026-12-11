# Research Note Template

Use this template for Harbor benchmark comparisons and assurance-adapter
studies. Keep benchmark correctness separate from execution completion and
assurance evidence; a task pass does not prove that the run was fully
observable or reproducible.

## Question

What benchmark or execution question are we trying to answer, and what decision
could the evidence support?

## Hypothesis

What do we expect to observe about the runner, agent, task, evaluator, or
evidence path?

## Baseline

What comparison condition gives us a fair reference point?

Examples: a matched task cohort, a common agent, a prior adapter revision, a
dry-run receipt, or a deliberately degraded evidence path.

## Method

Record the Harbor release, benchmark and task-set revision, agent and model,
adapter revision, sandbox provider, container image and dependency versions,
attempt budget, timeout, resource limits, and receipt fields.

Record the rule for including or excluding runs before interpreting the result.
Keep raw trajectories and process logs local; publish only approved
metadata-only receipts.

## Controls

Which checks expose missing trajectory artifacts, mixed failures, provider
failures, environment drift, credential exposure, incomplete receipts, or
benchmark/evidence confusion?

Include a positive path and a deliberately degraded path when possible.

## Result

What happened?

Report execution completion, benchmark correctness, conditional pass rate,
observation rate, assurance status, cost, and latency separately. Include the
denominator, task cohort, attempt budget, and any exclusions.

## Failure Cases

What failed, behaved unexpectedly, or remained ambiguous?

Classify the cause as task, model, agent, tool, Harbor, adapter, evaluator,
sandbox, infrastructure, or evidence-pipeline failure. Record whether the
failure was recoverable and whether it changed the receipt or decision.

## What This Result Does Not Establish

What claims would be unsupported?

For example, a matched public cohort does not establish broad coding-agent
capability, production reliability, or generalization to unseen tasks. A
successful benchmark score does not by itself establish complete trajectory
evidence or assurance validity.

## Next Experiment

What is the smallest follow-up run that addresses the most important
uncertainty?

## Review checklist

- [ ] Benchmark status and assurance status are separate.
- [ ] The task cohort, denominator, and attempt budget are explicit.
- [ ] Sandbox, image, dependency, and adapter versions are recorded.
- [ ] A degraded or missing-evidence control is included where appropriate.
- [ ] Raw trajectories and credentials stay outside the public receipt.
- [ ] Failure categories distinguish runner, environment, evaluator, and task causes.
- [ ] The result states what it proves and does not prove.
