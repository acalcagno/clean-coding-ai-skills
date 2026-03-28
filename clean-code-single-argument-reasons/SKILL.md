---
name: clean-code-single-argument-reasons
description: Avoid flag arguments and output arguments; single arguments should ask, transform, or handle events.
---

# Clean Code: Single Argument Reasons

## When to use this skill

When designing function signatures with boolean parameters, output arguments, or when deciding the purpose of a single-argument function. Apply when you see `createUser(true)` and cannot tell what `true` means without reading the implementation.

## Core Principle

Single arguments serve three clear purposes: asking a question (returning an answer), transforming something (returning something new), or handling an event (reacting to something that happened). Boolean flags and output arguments violate these patterns and make code harder to understand.

## Anti-Pattern / Bad Examples

**Flag arguments -- boolean controlling code path:**

```javascript
createUser(true)
```

"What does this Boolean mean? True for what? False for what? Looking at this call gives us nothing. We have to dig through the implementation to understand what's happening."

The implementation reveals the problem -- one function doing two jobs:

```javascript
function createUser(isAdmin) {
  if (isAdmin) {
    setupAdminAccount()
  } else {
    setupMemberAccount()
  }
}
```

"When it controls which code path runs, that's a flag. And flags are a problem because they force one function to do two completely different jobs."

**Output arguments -- modifying inputs instead of returning results:**

```javascript
findMax(numbers, result)
```

"Output arguments break expectations too. Output arguments modify their inputs instead of returning results. But we expect data to flow in through arguments and out through return values."

## Good Pattern / Good Examples

Single arguments should follow one of three clear patterns:

**1. Asking a question -- you pass something in and get an answer back:**

```javascript
fileExists(path)

function fileExists(path) {
  return fs.existsSync(path)
}
```

**2. Transforming something -- you pass in an input and it returns something new:**

```javascript
formatCurrency(amount)
```

**3. Handling an event -- something happened and the function reacts:**

```javascript
function userLoggedIn(user) {
  updateLastSeen(user)
}
```

"When your arguments follow these patterns, your code has nothing to hide."

## Key Takeaways

- Boolean flags force one function to do two completely different jobs -- split into two functions instead
- Booleans as data (e.g., `setVisible(true)`) are fine; booleans as flags controlling code paths are not
- Output arguments break expectations -- data should flow in through arguments and out through return values
- Single arguments serve three purposes: asking a question, transforming something, or handling an event
- If you cannot tell what an argument means from the call site alone, the design needs to change

## Source
Extracted from @s4.codes Instagram Reel on Clean Code principles, based on Robert C. Martin's "Clean Code".
