# Parallel review and synthesis

1. Pin the base and head. Build one shared inventory of changed files and symbols, mapped to their apps or domains and code-unit roles. Record existing lint, type-check, test, and per-callable review evidence against that revision. Assign each missing mechanical check once and share its results. Run missing callable checks through the [per-callable review](callable-review.md) with explicitly selected lightweight subagents. The axis agents cover structural analysis.
2. Launch independent review agents in parallel, one per axis. Give each the pinned diff, inventory, applicable Ruthless rules, and a separate writable scratch log. Keep logs outside the tracked changes.
3. Each agent loops through its assigned scope and logs coverage and findings as it goes. Record the affected file and line, symbol or boundary, evidence, violated rule, proposed fix, and remaining questions. Mark skipped scope with a reason. Review agents inspect and log findings.
4. After all axes finish, cross-reference logs by symbol, boundary, dependency, and proposed fix. Group findings that overlap, conflict, or share a cause. Re-examine each group as a second pass with the relevant axis perspectives together. Trace callers and affected tests, compare proposed fixes against all relevant rules, and record the combined conclusion. Report unresolved disagreements and coverage gaps alongside the consolidated findings.

| Axis              | Independent review scope                                                                                                                                                                                                           |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Files             | Review each changed file individually, including its size, cohesion, readability, and local control flow.                                                                                                                          |
| Apps and domains  | Review each affected app or domain and its neighbors for ownership, public APIs, dependencies, and misplaced logic.                                                                                                                |
| Code-unit roles   | Group changed models, API handlers, utilities, services, and other relevant roles across files. Check responsibility, contracts, consistency, duplication, and canonical reuse.                                                    |
| Reviewer-selected | Have an agent choose and justify one additional dimension based on the diff. Examples include failure and retry paths, a user journey, a data lifecycle, or concurrency and state transitions. Record the choice before reviewing. |

## Ruthless passes

Apply each relevant Ruthless skill with the same axis and logging workflow, scoped to its rules. In a combined review, map each rule to the axis agent best placed to evaluate it and share the common evidence. One agent can apply several skills within its axis. A standalone Ruthless review uses the applicable axes and records why any axis does not apply.

Reuse the diff, inventories, symbol and import searches, lint and type-check results, and the callable review pass. Run a check again only if the revision, scope, or rule differs enough to require new evidence. Keep independent judgment where axes intersect.

## PR stacks

Review each PR individually, starting with the bottom PR and working up to the tip in dependency order. For each PR, pin its head and the base that excludes changes from earlier PRs in the stack. Run the applicable parallel axes, Ruthless rules, callable checks, and synthesis for that PR. Record its findings and coverage separately.

Then review the full stack as one change, from the bottom PR's merge base through the tip. Run the parallel axes on the combined diff. Cross-reference their logs with every per-PR review and re-examine intersections together, especially contracts, ownership, and fixes that span PR boundaries. Keep findings attributed to the PR that should fix them and record the overall stack conclusion.

Share mechanical evidence across passes when it covers the same code and rule at the relevant revision. Recheck where later PRs change the code, its callers, or the assumptions behind earlier evidence.

### Fix stack findings

Fix every actionable finding in its assigned PR, starting at the bottom and working up in dependency order. Make fixes in one PR at a time. Parallel agents may analyze the stack, but never edit multiple layers concurrently.

After fixing and verifying a PR, restack its dependent PRs before editing the next one. Resolve any conflicts and recheck the next PR's updated diff and findings before applying fixes. After the tip is fixed, verify the combined stack and confirm that all findings are resolved.
