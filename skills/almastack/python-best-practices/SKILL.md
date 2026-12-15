---
name: python-best-practices
description: Python best practices. Use when reading or editing any .py file.
paths: ["**/*.py"]
license: Apache-2.0
metadata:
  author: "AlessandroRLM"
  version: "0.1"
---

# Python best practices

| Rule                        | Summary                                                                                                                                                                                                                                                                |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Annotate everything         | Every function signature, private helpers included, and every module-level constant. Use the most precise type that holds: `list[tuple[str, str, Command]]`, not `list`. Name a repeated shape with a `type` alias.                                                    |
| Type checker before review  | Run ty or pyright on the changed files before asking for a review. Every error blocks it, including attribute access on a value that may be None. In a project you own, enforce it in pre-commit and CI, with ruff `ANN` for missing annotations.                      |
| Dictionary dispatch         | When an if-elif chain picks behavior by a key, map the key to a callable in a dictionary typed by the callable's signature. Raise or skip explicitly on a missing key. Two fixed branches stay an if-else, and decorator self-registration is for plugin systems only. |
| Docstrings on reusable code | Document a reusable function, class or module whose purpose its name and signature do not show, in the project's convention (Google style by default, PEP 257). A precisely named single-use private function needs none.                                              |
| Extract only for reuse      | Extract a function when it is reused or names a concept the caller would otherwise decode. Splitting single-use logic spreads one decision across the file.                                                                                                            |
| Simplest loop first         | Keep the plain loop until a measurement shows it is slow.                                                                                                                                                                                                              |

Examples: `references/patterns.md`.
