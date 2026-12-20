---
name: code-quality-review
description: Review and improve a project's source code for readability, modularity, single responsibility, and duplication; use when asked for a code quality review or structural refactoring.
---

# Code quality review

Review the requested scope of the current project and improve its structure when changes are authorized. Follow the project's instructions, conventions, and relevant documentation. Identify project-owned source and appropriate checks; respect the requested scope and avoid treating generated or third-party code as project code by default.

Inspect code in context, including callers and tests, for:

- Long or complex functions with distinct responsibilities that can be separated into cohesive, clearly named functions.
- Repeated definitions, constants, and inline computations that express the same concept and can be named or shared.
- Repeated implementations of the same functionality that can be extracted into functions or modules at an appropriate level of ownership.
- Mixed responsibilities, unclear dependencies, and module boundaries that make the code harder to understand or change.

Judge candidates by their meaning and use, not length or textual similarity alone. Extract shared code when the behavior and reasons for change are actually shared; retain useful local differences and avoid speculative abstractions, excessive indirection, and unnecessary public APIs. Prefer focused changes that make responsibilities and data flow clearer.

For an improvement or refactoring request, make the appropriate changes while preserving observable behavior, contracts, error handling, and project conventions unless the user requests a behavior change. Inspect affected callers and update relevant documentation when structure or architectural decisions change. Use existing tests and checks appropriate to the affected code; add focused tests where needed to protect behavior at risk, especially edge cases or shared functionality. Report changes, validation, and any material remaining issues or unverified behavior.

For a review-only request, do not edit code. Report actionable findings with file locations, their impact, and suitable improvements; identify any meaningful coverage or validation gaps. If no material issues are found, say so and note any limits to the review.
