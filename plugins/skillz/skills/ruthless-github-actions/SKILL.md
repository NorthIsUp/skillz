---
name: ruthless-github-actions
description: When changing GitHub Actions workflows or the tasks they invoke.
---

# Ruthless GitHub Actions

- Use `jdx/mise-action` after checkout in each job that runs mise tasks.
- Set `MISE_ENV: ci` at workflow or job scope so the setup action and task invocations both load `mise.ci.toml`. Put CI-specific tools, settings, and non-secret environment values in that profile.
- Keep scripting out of workflow YAML, including inline shell and `actions/github-script` bodies. A `run:` step should contain only a single `mise run` invocation. Put commands, loops, and shell conditionals inside the task. Keep GitHub Actions wiring such as triggers, matrices, permissions, and `uses:` steps in YAML.
- Put every CI task in an executable file named `mise-tasks/ci/step-name-substepname`. For example, `mise-tasks/ci/test-unit` is called with `mise run ci:test-unit` in the workflow and `mise -E ci run ci:test-unit` locally.
