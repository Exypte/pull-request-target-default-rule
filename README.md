# pull_request_target default rule

## Question

From 2026-12-02, GitHub blocks `pull_request_target` by default on public repositories that have no applicable
Actions event policy. Which Actions policies lift that block, and for which workflow files?

## Setup

Three workflows on `main`, all with the same job: check out the pull request head into `pr/` and print `case.txt`.
No step runs code from the pull request and no secret is read.

- `prt-covered.yml`: `pull_request_target`. The policies of the test target this file.
- `prt-uncovered.yml`: `pull_request_target`. No policy targets it.
- `pr-control.yml`: `pull_request`. The default rule never blocks it, so it proves the event arrived.

A fork (`getplumber-examples/pull-request-target-default-rule`) opens one pull request that sets `case.txt` to `fork`.
Each scenario changes the repository's Actions policies, then pushes an empty commit to the fork branch.

## Expected

A blocked workflow fails at startup (`startup_failure`) with no job. A workflow that runs prints `case.txt=fork`.

## Result

Filled in after the runs.
