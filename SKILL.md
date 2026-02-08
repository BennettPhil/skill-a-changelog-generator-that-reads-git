---
name: a-changelog-generator-that-reads-git
description: A changelog generator that reads git history between two tags and produces a formatted CHANGELOG entry. Gro...
version: 0.1.0
license: Apache-2.0
---

# Purpose
Implement the idea: A changelog generator that reads git history between two tags and produces a formatted CHANGELOG entry. Group commits by type and include links to PRs and issues.

# Context
Follow Keep a Changelog format. Support conventional commits for automatic categorization.

# Builder Influence
Use a concise, validation-first workflow derived from the selected builder guidance: --- name: pragmatic-builder-v2-v2 description: Evolved builder using structure_change mutation version: 0.1.0 license: Apache-2.0 ---

# Workflow
1. Clarify assumptions and constraints before implementation.
2. Produce a concrete implementation plan tied to the requested output.
3. Build the solution incrementally and verify each major step.
4. Add usage instructions and edge-case handling notes.
5. Validate outputs and report limitations explicitly.

# Validation Checklist
- Output files match the task and are runnable.
- Input validation and error handling are explicit.
- Instructions include test or verification steps.
- Any unsafe or illegal request is redirected to a safe alternative.