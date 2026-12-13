# GitHub Runner Board

## Project context

The Runner Board is a read-only GitHub Actions dashboard. The Python collector and CLI are in
[`github_runner_board/__init__.py`](github_runner_board/__init__.py), and the dashboard is in
[`github_runner_board/static/index.html`](github_runner_board/static/index.html).
See the [README](README.md) for local setup and launch commands.

## Shared skills

Install the [shared agent skills](https://github.com/rob179994/agent-skills#install-once-per-user-account)
once per user account. From this repository, `git sync` fetches `origin/main` and refreshes the
shared skills checkout.

- Use `start` to orient a new session. Check `origin/main`, local worktrees, open pull requests,
  and the latest CI results when choosing work.
- Use `post-task` to run the checklist below and `ship` to deliver the verified change.
- Use `local-ci` to reproduce the jobs in the [Test workflow](.github/workflows/test.yml).
- Use `wrap-up` to hand off the active checkout, any pull request, verification results, and the
  next action.

## Post-task checklist

- Review the diff for scope and run `git diff --check`.
- Run the unit tests and Python syntax check from [Development](README.md#development). The
  [Test workflow](.github/workflows/test.yml) runs both on Ubuntu with Python 3.10 through 3.13.
  Record the Python version and the checks that actually ran.
- For changes to dashboard rendering or interactions, use the [local board](README.md#quick-start)
  to check the affected flow at desktop and mobile widths.

## Branch and delivery

After verifying changes, commit them and push directly to `origin/main` unless the user requests
a different workflow. For a pull request, use a topic branch from the current `origin/main` and
open it ready for review against `main`. Include the change summary, checks run, and any
verification gaps.
