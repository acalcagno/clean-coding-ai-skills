---
name: clean-code-redundant-comments
description: Redundant comments restate what the code already says. They add words, not understanding, and train developers to skip all comments.
---

# Clean Code: Redundant Comments

## When to use this skill

Apply when writing or reviewing comments to determine whether they add value beyond what the code already communicates. Use to identify and remove comments that restate the obvious, and to push back on team rules that mandate comments on every function.

## Core Principle

**A redundant comment restates what the code already says. It adds words, not understanding.** Respect your reader's time. They can read the code. Only interrupt them with a comment when you have something to say that the code cannot say for you.

---

## Anti-Pattern 1: Restating the Code

```js
// if there are no items in the cart,
// return early
if (cart.items.length === 0) {
    return;
}
```

The comment communicated nothing the code had not already. That is a redundant comment.

---

## Anti-Pattern 2: Noise Comments

```js
// Returns the total
function getTotal() {
    return this.total;
}
```

Noise comments restate the obvious, offer no new information, and exist as labels over your code that repeat what the names already tell you.

---

## Anti-Pattern 3: Mandated Doc Comments

```js
/**
 * Sets the username.
 * @param {string} username
 *     - The username
 * @returns {void}
 *     - Returns nothing
 */
function setUsername(username) {
    this.username = username;
}
```

Some teams have a rule that every function must have a doc comment. So developers write comments that exist only to satisfy that rule. This clutter adds nothing and serves only to obfuscate the code and create the potential for lies and misdirection.

---

## The Three Consequences of Redundant Comments

### 1. Clutter
You double the lines you have to scan without adding any understanding.

### 2. Maintenance
Every time you change the code, you have to update a useless comment or risk it becoming a lie.

### 3. Blindness
When comments say nothing new, developers learn to skip all of them. So when you finally write a comment that actually matters, **nobody reads it**.

---

## Good Pattern: Clean Code Without Redundant Comments

```js
constructor() {}

let name;
let version;
let dayOfMonth;

function getTotal() {
    return this.total;
}

let activeUsers = [];
```

The code speaks for itself. No comments needed.

---

## Key Takeaways

- A redundant comment restates what the code already says -- it adds words, not understanding
- Noise comments restate the obvious and offer no new information
- Mandated doc comments on trivial functions create clutter and potential lies
- Redundant comments cause three problems: clutter, maintenance burden, and comment blindness
- When developers learn to skip all comments, the important ones get missed too
- Respect your reader's time -- only comment when the code cannot say it for you

## Source

Extracted from @s4.codes Instagram Reel on Clean Code principles, based on Robert C. Martin's "Clean Code".
