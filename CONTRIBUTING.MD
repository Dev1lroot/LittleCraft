# Contributing

Thank you for your interest in contributing to this project! Pull requests are welcome as long as they follow the guidelines below.

## What We Accept

Changes should:

* **Fit the mod's theme** and respect its existing design direction.
* **Improve the mod without breaking existing mechanics** - realism and quality-of-life improvements are welcome when they integrate cleanly.
* **Stay focused and reviewable** - keep pull requests scoped to a single feature, fix, or improvement so they are easy to inspect.

### What Will Be Rejected

* Massive, unreviewable dumps (e.g., hundreds of newly generated files from AI tools like Claude or similar).
* Changes that drift outside the mod's theme or needlessly rewrite/break working systems.
* PRs missing required license headers or SPDX identifiers (see below).

> **Note:** If you have a large set of changes in a fork, please split them into smaller, focused pull requests. If you are planning a major architectural change (for example, turning an item into a fluid container), consider opening an issue first to discuss the approach.

## Pull Request Workflow

1. Fork the repository and create a branch from the default branch.
2. Keep your commits clear and focused on the task.
3. Make sure your code compiles and does not break existing gameplay mechanics.
4. Ensure all new and modified Java source files follow the **License Header** rules below.
5. Open a pull request with a clear description of what changed and why.

## Licensing & File Headers

This project uses dual licensing depending on the type of file, learn more here: [`LICENSE`](LICENSE)

### Java Source File Headers

All Java source files must carry a `GPL-3.0-only` header. The copyright lines reflect authorship - the license never changes.

#### New file created by a contributor

Put your name on top, as the primary author of that file.

```java
/*
- Copyright (c) 2026 Jane Doe <jane@example.com>
- SPDX-License-Identifier: GPL-3.0-only
 */
```

#### Existing file modified by a contributor

Add your name below the existing copyright line(s).

```java
/*
- Copyright (c) 2026 David Eichendorf <admin@dev1lroot.com>
- Copyright (c) 2026 Jane Doe <jane@example.com>
- SPDX-License-Identifier: GPL-3.0-only
 */
```

**Files missing a header or missing the `SPDX-License-Identifier` line will not be merged.**

## Credit Policy

Any contributor whose meaningful pull request is merged will be added to `CREDITS.md` with their name, role, and optional contact.

"Meaningful" means a code, asset, documentation, or translation change that is accepted and shipped - trivial fixes (typos, whitespace) may or may not be credited at the maintainer's discretion.

## Maintainer Availability

This project is maintained alongside several other projects in parallel, so response times may vary and formal team onboarding is not currently open. Thanks for your patience and for keeping PRs clean and easy to review!