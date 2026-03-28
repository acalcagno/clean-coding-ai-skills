---
name: clean-code-variable-names
description: Overview of Clean Code naming principles. This skill references 7 focused skills covering each naming rule. Use the individual skills for detailed guidance on specific aspects.
---

# Clean Code: Meaningful Names (Overview)

## Purpose

Enforce **intention-revealing names** to maximize code readability and reduce cognitive load.
Readable code should explain itself **without comments**.

You write a variable name once, but it will be read **hundreds or thousands of times**.
Make those reads effortless.

---

## Core Principle

> If you need to *guess* what a variable means, the code already failed the readability test.

Single-letter or vague names force developers to scan the entire codebase to understand intent.

---

## The Seven Rules of Meaningful Names

This overview references **7 focused skills**, each covering one naming principle in depth:

### 1. Use Intention-Revealing Names
**Skill:** `clean-code-intention-revealing-names`

Names must announce why they exist, what they do, and how they're used. If a name needs a comment, the name is wrong.

### 2. Avoid Disinformation
**Skill:** `clean-code-avoid-disinformation`

Names must accurately reflect their contents. Don't use 'List' for non-arrays, 'is' prefix for non-booleans, or similar names for different things.

### 3. Make Meaningful Distinctions
**Skill:** `clean-code-meaningful-distinctions`

Different names must mean different things. Avoid noise words like Manager, Handler, Info, Data. Use role-based names.

### 4. Use Pronounceable Names
**Skill:** `clean-code-pronounceable-names`

Use names you can say out loud. If you can't pronounce it in conversation, rename it. Programming is a social activity.

### 5. Use Searchable Names
**Skill:** `clean-code-searchable-names`

Make names greppable. Single letters and magic numbers are impossible to find. Name length should match scope size.

### 6. Avoid Encodings
**Skill:** `clean-code-avoid-encodings`

No Hungarian notation or type prefixes. Modern IDEs show types automatically. Let names describe intent, not implementation.

### 7. Avoid Mental Mapping
**Skill:** `clean-code-avoid-mental-mapping`

No abbreviations that require decoding. Don't make readers translate your names. Clarity is king.

---

## Quick Reference

**Bad Example:**

```js
let d;
d = getElapsedTimeInDays();

if (d > 30) {
  sendReminderEmail(d);
}
```

**Good Example:**

```js
let elapsedTimeInDays;
elapsedTimeInDays = getElapsedTimeInDays();

if (elapsedTimeInDays > 30) {
  sendReminderEmail(elapsedTimeInDays);
}
```

---

## Rule of Thumb

- Prefer clarity over brevity
- Avoid single-letter names outside very small scopes
- If a name needs a comment, the name is wrong
- Code should explain what and why without external context

---

## Summary

✅ Good names reduce bugs
✅ Good names speed up onboarding
✅ Good names eliminate unnecessary comments
❌ Short names save keystrokes, not time

**Readable code is professional code.**

---

## Using Individual Skills

For detailed guidance on a specific naming principle, use the corresponding individual skill:
- `/clean-code-intention-revealing-names`
- `/clean-code-avoid-disinformation`
- `/clean-code-meaningful-distinctions`
- `/clean-code-pronounceable-names`
- `/clean-code-searchable-names`
- `/clean-code-avoid-encodings`
- `/clean-code-avoid-mental-mapping`
