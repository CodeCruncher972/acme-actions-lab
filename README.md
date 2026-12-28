# ACME Actions Lab

Fixture repository exercising every GitHub Actions trigger, permission permutation and workflow
feature. All workflows are benign (echo / env / small artifacts) and safe to run on any push.

## Workflows

| File | Triggers | Notes |
| --- | --- | --- |
| `ci.yml` | `push` (main, dev), `pull_request`, `workflow_dispatch` | matrix Node 18/20, composite action, cache, artifact, job outputs |
| `dispatch-demo.yml` | `workflow_dispatch` (string/choice/boolean/environment inputs), `repository_dispatch` (`probe`, `refresh`) | prints inputs only |
| `pull-request-target.yml` | `pull_request_target` (opened, synchronize) | read-all, never checks out PR code |
| `reusable.yml` | `workflow_call` | inputs, optional secret, job outputs |
| `caller.yml` | `workflow_dispatch` | calls `reusable.yml` with `secrets: inherit` |
| `followup.yml` | `workflow_run` (after CI completes) | echoes conclusion |
| `release.yml` | `release` (published, prereleased) | echoes tag |
| `issue-events.yml` | `issues` (opened, labeled, closed), `issue_comment` (created) | echoes issue number/title |
| `env-deploy.yml` | `workflow_dispatch` | staging + production environments; production needs approval; `id-token: write` |
| `permissions-lab.yml` | `workflow_dispatch` | one job per permission permutation |
| `schedule.yml` | `schedule` (yearly), `workflow_dispatch` | avoids cron spam |

## Composite action

`.github/actions/hello-composite/action.yml` — prints a greeting and writes a build marker file.
