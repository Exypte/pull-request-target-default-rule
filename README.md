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

2026-12-03, between 11:30 and 12:15 UTC, on [pull request #1](https://github.com/Exypte/pull-request-target-default-rule/pull/1).
"Policy" is the one repository policy of the scenario, targeting `prt-covered.yml` unless stated otherwise.
The `pr control` run succeeded with `case.txt=fork` in every scenario.

| # | Policy | `prt-covered.yml` | `prt-uncovered.yml` |
| - | ------ | ----------------- | ------------------- |
| 1 | none | blocked ([47095771699](https://github.com/Exypte/pull-request-target-default-rule/actions/runs/47095771699)) | blocked ([47095773891](https://github.com/Exypte/pull-request-target-default-rule/actions/runs/47095773891)) |
| 2 | active, no rules | blocked ([47095915851](https://github.com/Exypte/pull-request-target-default-rule/actions/runs/47095915851)) | blocked ([47095918106](https://github.com/Exypte/pull-request-target-default-rule/actions/runs/47095918106)) |
| 3 | active, Restrict events allows `pull_request_target` | ran ([47096058733](https://github.com/Exypte/pull-request-target-default-rule/actions/runs/47096058733)) | ran ([47096058765](https://github.com/Exypte/pull-request-target-default-rule/actions/runs/47096058765)) |
| 4 | active, Restrict events without `pull_request_target` | blocked ([47096175969](https://github.com/Exypte/pull-request-target-default-rule/actions/runs/47096175969)) | ran ([47096173793](https://github.com/Exypte/pull-request-target-default-rule/actions/runs/47096173793)) |
| 5 | as 4, but `~ALL` with every workflow excluded | ran ([47096288546](https://github.com/Exypte/pull-request-target-default-rule/actions/runs/47096288546)) | ran ([47096288518](https://github.com/Exypte/pull-request-target-default-rule/actions/runs/47096288518)) |
| 6 | as 4, disabled | ran ([47096407081](https://github.com/Exypte/pull-request-target-default-rule/actions/runs/47096407081)) | ran ([47096407389](https://github.com/Exypte/pull-request-target-default-rule/actions/runs/47096407389)) |
| 7 | as 4, evaluate | ran ([47096572170](https://github.com/Exypte/pull-request-target-default-rule/actions/runs/47096572170)) | ran ([47096572260](https://github.com/Exypte/pull-request-target-default-rule/actions/runs/47096572260)) |
| 8 | deleted | blocked ([47096746264](https://github.com/Exypte/pull-request-target-default-rule/actions/runs/47096746264)) | blocked ([47096748630](https://github.com/Exypte/pull-request-target-default-rule/actions/runs/47096748630)) |

"Blocked" is a `startup_failure` run with no job. "Ran" means the job checked out `case.txt=fork`.

## Conclusion

GitHub applies its default rule only when the repository has no policy with a Restrict events rule. Any such policy
lifts it for every workflow file, whatever its enforcement (active, evaluate, disabled) and whatever files it targets,
even none. A policy without a Restrict events rule doesn't lift it. Where an active Restrict events policy targets a
file, it decides for that file.
