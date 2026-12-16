---
name: code-craft
description: >
  Implement, modify, and verify application code with minimal, focused changes.
  Use for feature development, bug fixes, code changes, refactoring requested by
  the user, and related test/build/lint verification. Apply project conventions
  and language-specific coding rules when relevant.
  Not for documentation-only changes, design specification decisions, or Git
  commits, branches, and PRs.
---

# CodeCraft

Implement only the requested change, following the project's existing design and conventions.

## Principles

- KISS and YAGNI: fewest components and states that work; no abstractions for speculative needs. Explain any necessary complexity.
- Do not extrapolate second- or third-order requirements from hypothetical scenarios. Leave questions that do not affect the current decision or implementation unexplored.
- Cover the main flow and common cases; handle edge cases only when reasonably likely or high-impact.
- Reuse existing structures, APIs, libraries, and terminology. Prefer localized changes; do not refactor unrelated code.
- When a file already exceeds 800 lines, put a new independent feature in a new file instead of extending it. Do not split existing files unless the user asks.
- Do not expand public APIs merely to make testing easier.
- Do not edit generated code; change its source or generator.

## Applying Conventions

- The conventions below apply to lines you write or modify. Do not convert untouched lines, even in the same function, and do not create formatting-only diffs — unless the user explicitly asks to apply the conventions to existing code.
- More specific project rules (instructions, linter/formatter config) take precedence. If a project linter rejects a convention below, follow the linter and mention the conflict in the report.

## General Conventions

- Use Traditional Chinese for responses, code comments, and work records unless the project or user specifies otherwise.
- Use English identifiers; keep established technical names and project terminology.
- Name variables, parameters, fields, and named return values in the singular, **including collections and test tables**:
  `user := []User{}`, `List<Order> order`, `func load() (item []Item, err error)`, `testcase := []struct{ ... }{ ... }`.
- Name a counter `<thing>Count`, not a plural: `pollCount := 0`.
- Use `itor` for a loop element when there is no more specific domain name; use `k, v` for map key/value. This covers every construct that binds one element at a time: loops, Python comprehensions and generator expressions, and lambdas:
  `for _, itor := range user { ... }`, `for k, v := range score { ... }`, `foreach (var itor in order) { ... }`, `[itor.strip() for itor in cell]`, `sorted(row, key=lambda itor: itor.date)`.
- Name a numeric index `i`; use `j`, then `k`, for nested indexes: `for i := range user { ... }`.
- Comments explain reasons, constraints, and non-obvious intent, not what each line does.
- When a comment points to a document, name the file and the heading text without its number: `// 見 Design/5.門禁與設備處理「全機比對」`. Section numbers change when documents are reorganized, and the reference then breaks silently.
- Do not cite batch, task, or PR numbers, or documents that are deleted when the work finishes, such as batch plans. Point to the document that keeps the rule.

## Boolean Tests (Go, C#, Dart, TypeScript)

- Test true directly and false explicitly — never `== true`, never `!`:
  `if ready { ... }`, `if (ready) { ... }`; `if ready == false { ... }`, `if (ready == false) { ... }`, `if (ready === false) { ... }` in TypeScript.
- Compare with `== true` when the value is not a plain bool, because a direct test either does not compile or changes meaning: Go `any` (`value["unknown"] == true`), Dart `bool?` and `dynamic`, TypeScript `any`.
- `!` is allowed where it does not negate a condition being tested: build constraints (`//go:build !windows`), non-null assertions (`value!`), and assigning an inverted value (`open = !open`).

## Go and C# Conventions

- Always add a closing comment naming the keyword at the end of every control-flow block (`if`, `for`, `foreach`, `while`, `switch`, `select`, `try`, etc.), regardless of length: `} // if`, `} // for`, `} // switch`.
  For an `if`/`else` chain, add it only after the final branch. Never add one at the end of a function, method, type, or closure.

## Go Conventions

- Always use a parenthesized `import` block, even for one package.
- Multiple return values: name every one, e.g. `func parse(s string) (result Config, err error)`. Single return value: unnamed, e.g. `func count() int`.
- Filenames: lowercase for one word (`server.go`), lowerCamelCase for compound names (`commandMove.go`). Keep the suffixes Go gives meaning to: `_test`, `_<GOOS>`, and `_<GOARCH>` (`commandMove_test.go`, `service_windows.go`).
- Order type-related declarations as: type definition → constructor → methods.

## Workflow

1. **Inspect:** Read relevant requirements, code, tests, and project instructions. Check the working tree first; preserve unrelated existing changes.
2. **Implement:** Make the smallest sound change; touch only relevant files. For a bug fix, first add a test that reproduces the bug and fails, then fix it; if the affected module has no tests, say so in the report.
3. **Verify:** Run the formatter, tests, linters, and builds relevant to the change, following the rules below. Never invent commands or claim unrun checks passed.
4. **Report:** Summarize the change, checks run and their results, failures, limitations, and open issues.

## Verification and Safety

- Prefer the project's task entries (Taskfile, Makefile, `package.json` scripts) over assembling commands yourself.
- Run the checks of every module the change touches; a change in two modules runs both modules' checks.
- Run the project's formatter (`gofmt`, `dart format`, `prettier`, etc.) on the files you changed before reporting, so formatting does not need a follow-up commit. If it would also change lines you did not touch, keep only the changes to your lines and mention it in the report.
- When verification fails, separate failures caused by this change from pre-existing ones; do not fix unrelated problems to get a green result.
- If a test contradicts a confirmed authoritative specification, use the specification to decide whether the test or the code is wrong. Do not silently change requirements.
- Keep temporary scripts and artifacts in the project's designated temp directory, or a task-specific temp location if none exists; clean up only what this task created. Do not assume a directory is Git-ignored.
- Do not commit, push, rebase, reset, or merge unless explicitly authorized.
- If the user requests analysis only, do not modify files. This includes lint and format tasks that rewrite files in place (`--fix`, `--write`).
