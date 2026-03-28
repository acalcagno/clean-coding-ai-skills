---
name: clean-code-intention-revealing-names
description: Use names that explain why, what, and how. Names must announce why they exist, what they do, and how they're used. If a name needs a comment, the name is wrong.
---

# Clean Code: Use Intention-Revealing Names

## When to use this skill

Use when writing or reviewing code that declares variables, functions, or parameters. Apply whenever you see single-letter names, cryptic abbreviations, or variables that require comments to explain their purpose.

## Core Principle

Names must announce:
- **Why** it exists
- **What** it does
- **How** it's used

**If you need to guess what a variable means, the code already failed the readability test.** A single cryptic letter forces every developer to read the entire code base to understand it. Your variable names should reveal intent.

The key: a good name eliminates the need for **any** comment.

---

## Anti-Pattern: Non-Meaningful Names

```js
let d;
d = getElapsedTimeInDays();

if (d > 30) {
  sendReminderEmail(d);
}

logActivity(d);
```

**Problems:**
- D for what? Days? Data? Distance?
- Requires tracing function calls to understand meaning
- Forces every developer to read the entire code base to understand it

## Good Pattern: Intention-Revealing Names

```js
let elapsedTimeInDays;
elapsedTimeInDays = getElapsedTimeInDays();

if (elapsedTimeInDays > 30) {
  sendReminderEmail(elapsedTimeInDays);
}

logActivity(elapsedTimeInDays);
```

The name clearly states what it is, what unit it uses, and why it exists — without a single comment.

---

## Bad Examples (Need Comments to Explain)

```js
// Max login attempts
const m = 5;

// Stores active user accounts
let list1;

// Number of unread messages
let count;
```

The name should answer why it exists, what it does, and how to use it. These names provide no usable context.

## Good Examples (No Comments Needed)

```js
const maxLoginAttempts = 5;

const activeUserAccounts = [];

let unreadMessageCount;
```

The meaning is obvious from the name alone.

---

## Example: Filtering Logic

**Bad:**

```js
const r = u.filter(
  x => x.s === 'a'
);
```

**Problems:**
- These variables force you to trace back through the code to understand what's happening
- Requires decoding `u`, `x`, `r`, and `s`
- High mental mapping cost

**Good:**

```js
const activeUsers = users.filter(
  user => user.status === 'active'
);
```

**Benefits:**
- With intention-revealing names, you instantly see we're filtering users by active status
- Reads like natural language
- No mental decoding required

---

## Example: Business Logic / Math

**Bad:**

```js
const p = b * (1 - d) + s;
```

**Problems:**
- This calculation uses single letters that hide their meaning
- You have to guess what each represents
- Looks like a puzzle

**Good:**

```js
const finalPrice = basePrice * (1 - discount) + shippingCost;
```

**Benefits:**
- The improved version turns a puzzle into a clear pricing formula
- Clearly expresses business intent
- Easier to review and maintain

---

## The 7 Rules of Meaningful Names

This rule is the first in a series of seven:

```js
let meaningfulNames = [
  "Use Intention-Revealing Names",
  "Avoid Disinformation",
  "Make Meaningful Distinctions",
  "Use Pronounceable Names",
  "Use Searchable Names",
  "Avoid Encodings",
  "Avoid Mental Mapping"
];
```

---

## Key Takeaways

- You write a variable name **once**, but you and your team will read it **hundreds or thousands of times**
- Make those reads effortless
- Prefer clarity over brevity
- Avoid single-letter names outside very small scopes
- If a name needs a comment, the name is wrong
- Good names eliminate unnecessary comments and reduce bugs

## Source

Extracted from @s4.codes Instagram Reel on Clean Code principles (Intention-Revealing Names), based on Robert C. Martin's "Clean Code" Chapter 2.
