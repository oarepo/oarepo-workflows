# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

oarepo-workflows is a Python package that adds state-based workflow management to Invenio RDM records. It provides workflow definitions with state-based permissions, request-based state transitions (with approval/auto-approval/escalation), and model presets for automatic integration with oarepo-model.

Built on top of Invenio framework, Flask, and SQLAlchemy. Requires Python 3.13+.

## Commands

All commands go through `./run.sh` which downloads a shared runner script on first use.

```bash
./run.sh venv              # Create/recreate virtual environment
./run.sh test              # Run all tests (starts Docker services: DB, search, cache)
./run.sh test --skip-services  # Run tests without starting Docker services
./run.sh lint              # Run all linters (ruff check, ruff format --check, mypy, pyright, license headers)
./run.sh format            # Auto-format code (ruff format + ruff check --fix --unsafe-fixes)
./run.sh clean             # Stop services and remove venv
./run.sh shell             # Open bash inside the venv with services running
```

To run a single test after venv and services are up:
```bash
source .venv/bin/activate && source .env-services && pytest tests/test_workflow.py::test_name -v
```

## Code Style

- Linter: ruff with `select = ["ALL"]` (strict), line length 120, Python 3.13 target
- Type checking: mypy (strict) + pyright
- All source files must have `from __future__ import annotations` and MIT license headers
- Tests are exempt from annotation, docstring, and complexity rules

## Architecture

### Core Abstraction: Workflow

A `Workflow` (in `base.py`) is a dataclass binding together a permission policy and a request policy. Workflows are registered by code name in the Flask extension (`ext.py`) and looked up from records at runtime via `current_oarepo_workflows`.

Configuration is done via `WORKFLOWS` dict in Invenio config (code -> Workflow instance). A `WORKFLOWS_DEFAULT_WORKFLOW` fallback is used when a record has no workflow set.

### Permission System (`services/permissions/`)

Layered delegation pattern:
1. **WorkflowRecordPermissionPolicy** - top-level Invenio permission policy for record services
2. **FromRecordWorkflow** - generator that reads the workflow from the record, then delegates to the workflow's permission policy
3. **DefaultWorkflowPermissions** - base permission policy class with state-aware permission definitions
4. **IfInState** - conditional generator that checks `record.state` before granting access; also usable as a recipient generator for requests

### Request System (`requests/`)

- **WorkflowRequest** - dataclass defining a request type with requesters, recipients, events, transitions (submitted/accepted/declined/cancelled states), and escalations
- **WorkflowRequestPolicy** - base class whose properties are `WorkflowRequest` instances; provides `applicable_workflow_requests()` filtering
- **AutoApprove** - special recipient generator that triggers immediate approval
- **AutoRequest** - generator that automatically creates requests
- **RecipientGeneratorMixin** - mixin adding `reference_receivers()` to permission generators so they double as recipient resolvers

### Record System Fields (`records/systemfields/`)

- **RecordStateField** - tracks current state string (default: "draft") on draft/published records
- **RecordStateTimestampField** - auto-updated timestamp on state changes
- **WorkflowField** - links parent record to a workflow code name

### State Transitions (`services/uow.py`)

**StateChangeOperation** integrates with Invenio's Unit of Work pattern to change `record.state`, commit, reindex, and fire `StateChangedNotifier` hooks (loaded via entry points).

### Model Presets (`model/presets/`)

Presets for oarepo-model code generation that automatically add workflow fields, state fields, OpenSearch mappings, service components, permission policies, and marshmallow schema fields to generated record models.

### Entry Points

The package registers itself via Invenio entry points for: app extensions, entity resolvers (auto_approve, multiple_entities), app finalization, and config module.

### Public API

All key classes are re-exported from `oarepo_workflows/__init__.py`: `Workflow`, `WorkflowRequest`, `WorkflowRequestPolicy`, `WorkflowTransitions`, `AutoApprove`, `AutoRequest`, `FromRecordWorkflow`, `IfInState`, `WorkflowPermission`, `WorkflowRecordPermissionPolicy`, `current_oarepo_workflows`.