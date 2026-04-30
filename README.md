# devin-acc-smoke-test

A throwaway sandbox repo used to verify the **Devin in Windsurf** loop end-to-end from the **Agent Command Center (ACC)**.

## What this repo is for

This repo exists to confirm that, from inside Windsurf 2.0:

1. A Devin cloud session can be launched against a target repo.
2. Devin can clone the repo, branch, edit, commit, and push.
3. A pull request opens and shows up in the ACC Kanban board.
4. CI status (if any) reports back into the ACC card.
5. The PR can be reviewed and merged without leaving the editor.

It deliberately contains no application code — just this README — so any change is trivially reviewable.

## Smoke-test checklist

- [ ] PR opens automatically against `main`
- [ ] PR card appears in the ACC Kanban view
- [ ] PR description follows the repo's PR template
- [ ] CI (none configured here) does not block merge

## References

- [Agent Command Center docs](https://docs.windsurf.com/windsurf/agent-command-center)
- [Windsurf 2.0 announcement](https://windsurf.com/blog/windsurf-2-0)
- [Devin docs](https://docs.devin.ai)
