---
name: clean-code-comments-tell-why
description: Good comments explain why, not what. Use them for business decisions, regex translation, and decoding non-intuitive logic.
---

# Clean Code: Comments That Tell Why

## When to use this skill

Apply when code contains business rules that would be lost without explanation, when regex or complex math needs a human-readable translation, or when non-intuitive return values need clarification. The best code needs no comments -- but sometimes there are things your code will never be able to tell you.

## Core Principle

**"The best code needs no comments. But sometimes there are things your code will never be able to tell you."** Good comments explain the **why** behind decisions, translate cryptic symbols into plain English, and decode non-intuitive logic. But accuracy is everything -- if you write them, you must maintain them.

---

## Good Pattern 1: Explain Business Decisions

```js
// Free-tier users are limited to 5 requests
// per minute. This is a strict business
// decision to keep the free tier viable.
if (requestCount > 5)
    return rateLimitError();
```

A new developer might see this limit as a bottleneck and try to optimize it away. The comment prevents that, explaining it is actually a strict business decision that keeps the free tier viable.

Without the comment, a well-meaning developer might change `5` to `50` and break the business model.

---

## Good Pattern 2: Translate Cryptic Patterns

```js
// Alphanumeric only, 3-20 characters
const usernameRegex =
    /^[a-zA-Z0-9]{3,20}$/;
```

Instead of forcing us to decipher the symbols, the comment acts as a translator, giving us the rules in plain English. Sometimes comments save mental energy.

---

## Good Pattern 3: Decode Non-Intuitive Return Values

```js
// a < b
expect(a.compareTo(b)).toBe(-1);
// a == a
expect(a.compareTo(a)).toBe(0);
// b > a
expect(b.compareTo(a)).toBe(1);
```

`compareTo` returns are non-intuitive -- we often forget what the numbers actually represent. The comment fixes this by simply translating the math into a readable statement.

---

## Anti-Pattern: Inaccurate Comments

```js
// a < b
expect(a.compareTo(a)).toBe(0);
```

If your comment claims A is less than B, but the logic proves they are equal, you are not helping the reader -- you are setting a trap. A misleading comment is worse than no comment at all.

---

## Key Takeaways

- The best code needs no comments, but some things code cannot express
- Use comments to explain **why** (business decisions, constraints)
- Use comments to **translate** cryptic patterns (regex, math) into plain English
- Use comments to **decode** non-intuitive APIs (compareTo, bitwise operations)
- Accuracy is everything -- an inaccurate comment sets a trap
- If you write comments, you must maintain them as the code evolves

## Source

Extracted from @s4.codes Instagram Reel on Clean Code principles, based on Robert C. Martin's "Clean Code".
