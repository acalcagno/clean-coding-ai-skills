---
name: clean-code-dont-comment-rename-extract
description: Don't comment bad code -- refactor it. Extract variables, rename, and use constants instead of comments.
---

# Clean Code: Don't Comment, Rename and Extract

## When to use this skill

Use when you are tempted to write a comment to explain complex logic, unclear variable names, or magic numbers. Apply whenever a comment is acting as a crutch for code that could be clearer through renaming or extraction.

## Core Principle

Every comment you write is a second thing to maintain. Your code changes and if you forget to update the comment, it becomes misinformation. The better approach: write code that doesn't need explaining. "The next time you're tempted to write a comment, take a pause and see if you can refactor instead."

---

## Anti-Pattern / Bad Examples

### Complex Condition with Comment

```js
// Show banner if the store is
// currently open
if (currentHour >= OPENING_HOUR
    && currentHour < CLOSING_HOUR
    && currentDay !== SATURDAY
    && currentDay !== SUNDAY
    && !isHoliday) {
  showOpenBanner();
}
```

**Problem:** The condition is complicated, so a comment seems necessary. But the comment can drift out of sync with the logic.

### Cryptic Variable Names

```js
let d; // elapsed time in days
```

**Problem:** This name tells you nothing, leaving the comment to fill the gap. If the comment gets deleted or becomes stale, the code is unreadable.

### Magic Numbers

```js
// Set timeout for one day
setTimeout(logoutUser, 86400000);
```

**Problem:** A raw number in your code rarely explains its purpose. So naturally you add a comment. But comments can become outdated if the value changes.

---

## Good Pattern / Good Examples

### Extract Variables That Explain Each Piece

Instead of describing the logic with a comment, name it:

```js
const isBusinessHour = currentHour >= OPENING_HOUR
    && currentHour < CLOSING_HOUR;

const isBusinessDay = currentDay !== SATURDAY
    && currentDay !== SUNDAY
    && !isHoliday;

const isStoreOpen = isBusinessHour && isBusinessDay;

if (isStoreOpen) {
  showOpenBanner();
}
```

Now the logic reads like plain English, no comment needed. You can go further and extract the entire block into a function -- now the code reads like a sentence.

### Well-Chosen Variable Names

```js
let elapsedTimeInDays;
```

A well-chosen name eliminates that gap entirely. No comment required.

### Named Constants Instead of Magic Numbers

```js
const ONE_DAY_IN_MS = 86400000;
setTimeout(logoutUser, ONE_DAY_IN_MS);
```

A well-named constant does a better job than a comment. It ties the meaning directly to the value permanently.

---

## Key Takeaways

- Every comment is **a second thing to maintain** -- if you forget to update it, it becomes misinformation
- Instead of commenting complex conditions, **extract variables** that explain each piece
- Instead of commenting above logic blocks, **extract into well-named functions** -- the code reads like a sentence
- Instead of commenting cryptic names, **use intention-revealing names** that eliminate the gap
- Instead of commenting magic numbers, **use named constants** that tie meaning directly to the value
- Clean code should always speak for itself

## Source

Extracted from @s4.codes Instagram Reel on Clean Code principles, based on Robert C. Martin's "Clean Code".
