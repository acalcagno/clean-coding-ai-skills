---
name: clean-code-git-handles-comments
description: Delete commented-out code, attributions, and journal comments. Version control already tracks your history.
---

# Clean Code: Let Git Handle History, Not Code Comments

## When to use this skill

Use when reviewing or writing code that contains commented-out code blocks, author attribution comments at the top of files, or dated changelog entries within source files. Apply whenever you feel tempted to comment out code "just in case" instead of deleting it.

## Core Principle

Your code should only contain what runs today. Everything else is already in your version control history. "Leave the history to git."

Commented-out code, author attributions, and journal comments are all forms of information that version control handles better than any comment ever could.

---

## Anti-Pattern / Bad Examples

### Commented-Out Code

Code that is commented out rather than deleted accumulates over time. It starts with one function here, a few lines there, maybe an entire block somewhere else. But now your file is "half alive, half dead, like artifacts in a museum."

```js
function processOrder(order) {
  validate(order);
  // calculateDiscount(order);
  // applyLoyaltyPoints(order);
  chargePayment(order);
  // sendConfirmationEmail(order);
  // logAnalytics(order);
  shipOrder(order);
}
```

**Problem:** No one knows if the commented code is outdated, broken, or intentionally disabled. It creates noise and confusion.

### Author Attribution Comments

```js
// Created by John Doe — March 2019
function getAccount(userId) {
  // ...
}
```

**Problem:** Having the author's name at the top seems useful -- if you have a question, you know who to talk to. But over time, other people make changes. The file evolves, and that name at the top stays there forever, long after it's stopped being relevant.

### Journal Comments

```js
// Created by John Doe — March 2019
// * Changes (from 11-Oct-2001)
// * 11-Oct-2001: Renamed getUserInfo to getAccount
// * 13-Jan-2002: Added session timeout handling
// * 28-Apr-2002: Removed deprecated auth method
// * ----------------------------
```

**Problem:** Those dated logs of every edit are a manual changelog that quickly falls out of date. Your version control already does that too -- better than any comment ever could.

---

## Good Pattern / Good Examples

### Delete the commented code -- all of it

```js
function processOrder(order) {
  validate(order);
  chargePayment(order);
  shipOrder(order);
}
```

If you need it back, your version control has every line you've ever written.

### Use git log instead of journal comments

```
> git log --all
* John Doe    feat: add user authentication flow
* Jane Smith  fix: resolve null check on profile screen
* John Doe    Merge branch 'feature/settings'
|\
| * Alice Chen  feat: implement dark mode toggle
| * Alice Chen  feat: add notification preferences
| * Alice Chen  refactor: extract settings repository
|/
* Bob Martinez chore: update dependencies to latest
* Jane Smith   fix: handle edge case in form validation
* John Doe     feat: setup project structure
* John Doe     initial commit
```

Git tracks who made changes, when, and why -- with full diffs, branches, and blame history. No manual comment can match that.

---

## Key Takeaways

- **Delete commented-out code.** All of it. If you need it back, your version control has every line you've ever written
- **Remove author attributions.** Git blame shows who wrote every line far more accurately than a static comment
- **Remove journal comments.** Git log already tracks dated changes with full context, better than any comment ever could
- **Your code should only contain what runs today.** Everything else is already in your history
- Stop keeping dead code around -- it makes files "half alive, half dead, like artifacts in a museum"

## Source

Extracted from @s4.codes Instagram Reel on Clean Code principles, based on Robert C. Martin's "Clean Code".
