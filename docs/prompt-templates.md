# Prompt Templates

## Feature

```text
Goal: <one sentence>
Scope: <files or feature area>
Requirements:
1. <requirement>
2. <requirement>
Constraints: <style, data, performance, security>
Verification: run tests and show evidence in the walkthrough.
```

## Bug fix

```text
Bug: <observed behavior>
Expected: <correct behavior>
Reproduction: <steps>
Fix only the cause; do not refactor unrelated code. Add or update a test if practical.
```

## Review

```text
Review the current diff for correctness, security, and missing tests. List findings by severity with file references. Do not edit files yet.
```
