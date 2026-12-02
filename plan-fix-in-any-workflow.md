# Fix InAnyWorkflow OR semantics for excludes

## Context

`InAnyWorkflow` unions needs and excludes from all registered workflows into flat sets. `flask_principal.Permission.allows()` then checks these flat sets: if the identity matches ANY exclude, access is denied. This means an exclude from workflow A prevents access even if workflow B independently allows the user.

Example with the two test workflows:
- **different_read_1**: needs={user1}, excludes={user3}
- **different_read_2**: needs={user3}, excludes={user4}

After union: needs={user1, user3}, excludes={user3, user4}. User3 is denied because they appear in the combined excludes, even though `different_read_2` independently allows them.

The correct `InAnyWorkflow` semantic is: **allow if ANY workflow would independently allow the identity**. This is a disjunction of conjunctions, which cannot be expressed as a single flat needs/excludes pair. The fix must happen at the `allows()` level.

## Approach

Override `allows()` on `WorkflowRecordPermissionPolicyMixin` to detect `InAnyWorkflow` generators and evaluate each workflow's permission policy independently. Zero Invenio code changes required.

## Changes

### 1. `oarepo_workflows/services/permissions/record_permission_policy.py`

Add `allows()` override to `WorkflowRecordPermissionPolicyMixin`:

- Add a `_find_in_any_workflow_generators()` helper that scans `self.generators` for `InAnyWorkflow` instances (also checks through `SameAs` delegation, needed for `can_view_deposit_page = (SameAs("can_create"),)`)
- Add `allows(self, identity)` override:
  - If no `InAnyWorkflow` generators found, delegate to `super().allows(identity)`
  - Otherwise, for each `InAnyWorkflow` generator, iterate all registered workflows, call `workflow.permissions(action, **self.over).allows(identity)` — return `True` if any passes
  - Also check non-`InAnyWorkflow` generators with standard flask_principal logic (for the case where other generators are mixed alongside `InAnyWorkflow`)
  - Return `False` if nothing matched

New imports: `override` from `typing`, `Identity` from `flask_principal` (TYPE_CHECKING)

### 2. `tests/test_workflow_permission.py`

Add test `test_in_any_workflow_allows_with_excludes` that verifies:
- user3 is allowed (allowed by `different_read_2`, excluded only by `different_read_1`)
- user4 is denied (excluded by `different_read_2`, no matching needs in `different_read_1`)
- user1 is allowed (allowed by `different_read_1`, not excluded by `different_read_2`)

## Why this works

- Each per-workflow `policy.allows(identity)` evaluates that workflow's needs/excludes independently
- `DefaultWorkflowPermissions.__init__` already adds `SystemProcess()` to per-workflow policies, so system identity is handled
- `query_filters` on `WorkflowRecordPermissionPolicyMixin` already evaluates per-workflow correctly (lines 124-143) — no changes needed there
- Existing `InAnyWorkflow.needs()`, `excludes()`, `query_filter()` remain unchanged for direct usage and query filter contexts

## Verification

```bash
./run.sh test --skip-services  # or full ./run.sh test
./run.sh lint
```