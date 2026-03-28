---
name: clean-code-avoid-mental-mapping
description: No abbreviations that require decoding. Don't make readers translate your names. Clarity is king -- use explicit names that read like prose.
---

# Clean Code: Avoid Mental Mapping

## When to use this skill

Use when naming variables, parameters, or loop variables. Apply whenever you see single-letter variables, cryptic abbreviations, or names that force readers to maintain a mental lookup table to understand the code.

## Core Principle

No one should have to remember what your abbreviations stand for. Every cryptic name adds another entry to your mental stack. As clean code puts it, "the professional understands that clarity is king."

---

## Anti-Pattern / Bad Examples

### Single-letter variables forcing mental translation

```js
const r = 'https://api.example.com';
const u = fetchUser(r);
const p = u.permissions;
const a = p.includes('admin');
```

**Problem:** That's four lines, four translations. Your brain becomes a lookup table instead of focusing on the logic: r = URL, u = user, p = permissions, a = admin status.

### Cryptic abbreviation hiding meaning

```js
const hp = Math.sqrt(a*a + b*b);
```

**Problem:** This variable stores the hypotenuse, but you'd never know that just by looking at it.

### Ambiguous loop variables

```js
for (let i = 0; i < t.length; i++) {
  const tx = t[i];
  validate(tx);
}
```

**Problem:** What is it validating? You see a `t` and a `tx`. But what do they mean? Time, tax, text? You actually have to hunt through the code to find out.

### Single-letter function parameters

```js
function calculateTotal(p, t, q) {
  return (p + t) * q;
}
```

**Problem:** P, T, Q -- these could mean anything. You'd have to trace every call site to understand it.

---

## Good Pattern / Good Examples

### Explicit loop with real names

```js
for (let i = 0; i < transactions.length; i++) {
  const transaction = transactions[i];
  validate(transaction);
}
```

**Benefit:** With real names, there's no mystery. The code tells you exactly what it does -- validating transactions.

### Descriptive function parameters

```js
function calculateTotal(price, tax, quantity) {
  return (price + tax) * quantity;
}
```

**Benefit:** Rename them and suddenly it's obvious. Price plus tax times quantity. The formula makes sense because the names make sense.

---

## Key Takeaways

- Every cryptic name adds another entry to your mental stack
- No one should have to remember what your abbreviations stand for
- Single-letter names force readers to become lookup tables instead of focusing on logic
- With real names, there's no mystery -- the code tells you exactly what it does
- The formula makes sense because the names make sense
- The professional understands that clarity is king
- Stop making readers decode your names -- just be clear

## Source

Extracted from @s4.codes Instagram Reel on Clean Code principles (Avoid Mental Mapping), based on Robert C. Martin's "Clean Code" Chapter 2.
