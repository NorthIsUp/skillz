---
name: new-project
version: 0.1.0
description: When asked to scaffold a Python, Rust or Apple repository from a template.
triggers:
  - new python project
  - new rust project
  - new ios app
  - new mac app
  - scaffold a repo
  - bootstrap a project
  - start a new repo
---

# new-project

Use these templates for new repositories only. Respect an explicit stack
or template first. For Python choices still open after selecting the scaffold,
consult [ruthless-project-defaults](../ruthless-project-defaults/SKILL.md).
For example, an explicit Django request uses its own scaffold and ORM.

## Templates

| Language | Template repo               | What it includes                                                                                                                   |
| -------- | --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Python   | `NorthIsUp/template-python` | mise · uv · ruff (we-love rules) · pyright · pytest · hk · single-pipeline release CI → PyPI (OIDC trusted publishing)             |
| Rust     | `NorthIsUp/template-rust`   | mise · cargo · clippy (pedantic+nursery) · rustfmt · hk · single-pipeline release CI → crates.io (`CARGO_REGISTRY_TOKEN` secret)   |
| Apple    | `NorthIsUp/template-apple`  | mise · XcodeGen · one iOS + macOS target · `Core/` SwiftPM package · swift format · hk · CI → TestFlight from Linux (private repo) |

Python and Rust share the same release model: one CI workflow runs tests on every push;
on `main` it diffs the version field vs `HEAD~1` and, if bumped, tags
`v<version>`, builds, publishes, and creates a GitHub release. GitHub Actions
can't trigger workflows from `GITHUB_TOKEN`-pushed tags, so it's intentionally
one pipeline.

Apple differs: with signing secrets set, every push to `main` uploads a
TestFlight build, and a `MARKETING_VERSION` bump in `project.yml` also tags
`v<version>` and creates a release.

Bump versions with `mise run bump-{patch,minor,major}` — then commit and push.

## How to scaffold

1. Confirm the language and the new repo name with the user.
2. Pick the owner: default to `NorthIsUp` for personal projects; confirm the
   organization for team projects.
3. Run:

   ```sh
   gh repo create <owner>/<name> \
       --template NorthIsUp/template-python \   # or template-rust, template-apple
       --public \                                # or --private (always for Apple)
       --clone
   ```

4. `cd <name>` and rename the package:
   - **Python**: edit `pyproject.toml` `name` + `[project.scripts]` entry,
     rename `src/my_package/` to `src/<new_name>/`, update `tests/`.
   - **Rust**: edit `Cargo.toml` `name` + `repository` URL. Binaries and
     CHANGELOG release notes: the `rust-project` skill.
   - **Apple**: stop here and work through the template's `SETUP.md`
     checklist (rename in `mise.toml` `[env]`, signing, first TestFlight
     build). `ruthless-appstore` covers each step; `ruthless-swift` covers the code.
5. Update README title/description.
6. Run `mise install && mise run sync` (Python) or `mise install` (Rust).
7. For Python publishing, follow [ruthless-pypi](../ruthless-pypi/SKILL.md).
8. For Rust publishing: remind the user to add `CARGO_REGISTRY_TOKEN` as
   a repo secret.

## When NOT to use

- Project needs a framework-specific scaffold (Django, Next.js, Tauri, etc.)
  — use that framework's `create-*` tool instead.
- Working inside an existing repo — these are repo-level templates only.
- User explicitly wants to hand-roll config.
