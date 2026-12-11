---
name: review-loop
description: When asked to apply the same checklist to every item in a scope.
---

# Review Loop

Use for exhaustive per-function, per-file, per-task, or per-record checks.
For existing PR feedback, use [respond-to-review](../respond-to-review/SKILL.md).

1. Establish the scope and checklist from the request and applicable skills. Build an inventory with stable identifiers, such as a path and qualified symbol name. Reuse existing evidence for matching items and checks at the same revision.
2. Select an available lightweight model from the parent agent's provider. Check the runtime's supported model choices and explicitly set the model in the delegation call. Use another provider only when the user requests or authorizes it. If the runtime cannot select a lightweight model, report that the lightweight pass is unavailable. Inheriting a general-purpose or premium default does not satisfy this step. Record the provider and effective model when known, and report any mismatch or missing delegated coverage.
3. Give each reviewer its assigned items, context, and checklist. Batch entries when useful. Require an individual result for every applicable check on every item, with evidence and a concrete fix for findings. Record why any check is inapplicable.
4. Compare the results to the inventory and retry missing coverage. Validate findings against the source and report any remaining gaps.
