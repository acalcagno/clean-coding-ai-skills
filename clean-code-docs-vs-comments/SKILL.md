---
name: clean-code-docs-vs-comments
description: Your code has two audiences. Internal teams read code; the world reads documentation. Know the difference.
---

# Clean Code: Documentation vs. Comments

## When to use this skill

Apply when building libraries, APIs, or any code consumed by external users. Use to distinguish between internal comments (for your team) and external documentation (for the world). Also apply when adding license or copyright headers to public code.

## Core Principle

**"Your code actually has two audiences. Your team who reads the code and the world who reads the documentation."** When internal code is written well, it rarely needs comments. But for external users, documentation lets them understand it without having to read the implementation.

---

## Good Pattern: Documentation for External Users

Good docs follow a simple pattern: what it does, what goes in, what comes out, what can go wrong, and a usage example.

### Before (no documentation):

```js
function fetchUser(id) {
    // ... implementation
}
```

External users must read the implementation to understand what this does.

### After (proper documentation):

```js
/// Fetches a user by their unique ID.
///
/// @param {string} id
///     The unique user identifier.
/// @returns {User}
///     The user object.
function fetchUser(id) {
    // ... implementation
}
```

This gives developers everything they need to use your code correctly the first time.

---

## Good Pattern: License Headers

Documentation is only one part of getting your library ready for the public. The other part is compliance. When copyrights and licenses are required, refer to a standard license instead of writing a full contract.

```js
// Copyright 2024 Acme Inc.
// Apache License, Version 2.0
```

Keep them at the top of the file where modern IDEs collapse them automatically, so they stay out of your way.

---

## Anti-Pattern: Comments as a Substitute for Documentation

```js
// fetches the user
function fetchUser(id) { ... }
```

This is not documentation -- it is a redundant comment. Real documentation describes the contract: parameters, return types, error conditions, and usage examples.

---

## The Documentation Pattern

For every public function or API, document:

1. **What it does** -- one-line summary
2. **What goes in** -- parameters with types and descriptions
3. **What comes out** -- return value with type
4. **What can go wrong** -- possible errors or exceptions
5. **Usage example** -- how to call it correctly

---

## Key Takeaways

- Internal code written well rarely needs comments; external code needs documentation
- Documentation lets users understand code without reading the implementation
- Good docs follow a pattern: what it does, what goes in, what comes out, what can go wrong, and a usage example
- For compliance, refer to a standard license instead of writing a full contract
- Keep license headers at the top where IDEs collapse them automatically
- With proper documentation and legal headers in place, your code is ready for the world

## Source

Extracted from @s4.codes Instagram Reel on Clean Code principles, based on Robert C. Martin's "Clean Code".
