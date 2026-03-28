---
name: clean-code-avoid-encodings
description: No Hungarian notation or type prefixes. Modern IDEs show types automatically. Let names describe intent, not implementation.
---

# Clean Code: Avoid Encodings

## When to use this skill

Use when naming variables, parameters, or class members. Apply whenever you see type prefixes (str, i, b, f), Hungarian notation, interface prefixes (I), or member prefixes (m_) in modern code.

## Core Principle

Your IDE already knows the type. So really, why encode it twice? The encoding solved a problem that no longer exists. Let your tools handle the types and let your names describe the intent.

---

## Anti-Pattern / Bad Examples

### Hungarian notation (type-encoded names)

```typescript
let strFirstName: string;
let iAge: number;
let bIsLoggedIn: boolean;
let fAccountBalance: number;
```

**Problem:** In 1999, this was considered best practice because editors couldn't tell you the type. You actually had to remember it yourself. But today, it's a code smell.

### Encoded concatenation

```typescript
// user.ts
let strFullName = strFirstName + strLastName;
```

**Problem:** The `str` prefix adds no information -- modern IDEs and compilers already know these are strings.

---

## Good Pattern / Good Examples

### Intent-describing names (no encodings)

```typescript
let firstName: string;
let age: number;
let isLoggedIn: boolean;
let accountBalance: number;
```

### Clean concatenation

```typescript
// user.ts
let fullName = firstName + lastName;
```

**Benefits:**
- Modern IDEs show you the type on hover
- Compilers catch type errors instantly
- Names describe intent, not implementation details
- Code is shorter and cleaner

---

## Key Takeaways

- Hungarian notation is a code smell in modern development
- Your IDE already knows the type -- don't encode it twice
- Modern IDEs show types on hover and compilers catch type errors instantly
- The encoding solved a problem that no longer exists
- Strip type prefixes away and let your names describe the intent
- Let your tools handle the types

## Source

Extracted from @s4.codes Instagram Reel on Clean Code principles (Avoid Encodings), based on Robert C. Martin's "Clean Code" Chapter 2.
