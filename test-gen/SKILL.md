---
name: test-gen
description: Use when generating test cases for existing functions - reads function signature and behavior, proposes happy path, edge cases, and error cases, follows existing test framework patterns
---

# Test Generator

## Overview

Generate test cases for existing functions. Cover happy path, edge cases,
and error cases. Follow the project's existing test framework, naming
conventions, and assertion style.

## When to Use

- Adding tests for legacy code without coverage
- After implementing a new function (write tests after if not TDD)
- Boosting coverage for specific files
- Documenting expected behavior via tests

## Workflow

### Step 1: Detect Test Framework

Read project to identify:
- Test runner: Jest, Vitest, Mocha, Pytest, Go test, etc.
- Assertion library: chai, jest, native, etc.
- Naming convention: `*.test.ts`, `*.spec.ts`, `test_*.py`
- Location: `__tests__/`, `tests/`, alongside source

### Step 2: Analyze Function

For the target function, identify:
- **Signature** — params, types, return value
- **Branches** — conditionals, loops, early returns
- **Side effects** — mutations, I/O, async
- **Dependencies** — what it calls

### Step 3: Plan Test Cases

Cover at minimum:

**Happy path (1-2 cases):**
- Typical inputs, expected output

**Edge cases (3-5 cases):**
- Empty input (`""`, `[]`, `{}`, `null`)
- Boundary values (0, -1, MAX_INT, single element)
- Unicode / special characters
- Very large input

**Error cases (1-3 cases):**
- Invalid types (when applicable)
- Missing required params
- Conditions that throw

**Async-specific (if async):**
- Resolve case
- Reject case
- Timeout case (if applicable)

### Step 4: Match Project Style

Read 2-3 existing test files to match:
- Describe/it nesting style
- Mock setup patterns
- beforeEach/afterEach usage
- Custom helpers

### Step 5: Write Tests

Generate the test file. For each case:
- Descriptive name (BDD style: "should X when Y")
- Arrange-Act-Assert structure
- One assertion per behavior (not per test, but focused)

### Step 6: Run and Verify

```bash
npm test -- <new-test-file>
```

All tests must pass on first run. If not, the test is wrong (or finds a bug).

## Test Case Template

```typescript
describe('functionName', () => {
  describe('happy path', () => {
    it('should return X when given typical input Y', () => {
      // Arrange
      const input = ...;
      // Act
      const result = functionName(input);
      // Assert
      expect(result).toBe(...);
    });
  });

  describe('edge cases', () => {
    it('should handle empty input', () => { ... });
    it('should handle null', () => { ... });
    it('should handle very large input', () => { ... });
  });

  describe('error cases', () => {
    it('should throw when invalid type', () => {
      expect(() => functionName(invalidInput)).toThrow();
    });
  });
});
```

## Rules

1. ALWAYS detect test framework before generating
2. ALWAYS cover happy + edge + error categories
3. ALWAYS match existing project conventions
4. ALWAYS run tests after generating to verify green
5. NEVER generate tests that don't compile or run
6. NEVER mock more than necessary (real > mock when possible)

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Generating only happy path | Always include edge + error cases |
| Wrong assertion library | Read existing tests first |
| Over-mocking | Use real values for primitives |
| Generic test names | Use BDD descriptive names |
| Skipping the verify run | Run tests, confirm green |

## Red Flags — STOP

- "I'll just test the happy path" → edge cases reveal bugs
- "Mocking is easier than setting up real data" → real values catch more
- "Generic names like 'works correctly' are fine" → be specific
- "Tests look right, no need to run" → always verify they pass
