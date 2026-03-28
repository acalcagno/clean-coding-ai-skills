---
name: clean-code-comments-decay
description: Comments decay over time. Code evolves but comments get left behind, becoming lies that actively deceive readers.
---

# Clean Code: Comments Decay

## When to use this skill

Apply when writing, reviewing, or maintaining comments in any codebase. Use to evaluate whether existing comments are still accurate, and to decide whether a new comment is worth the maintenance cost.

## Core Principle

**"Comments lie. Not intentionally, but they do."** Code changes and evolves -- it moves, it splits, it merges. But comments get left behind, still telling the old story while the code writes a new one.

**An inaccurate comment is worse than no comment at all.** It does not just fail to help -- it actively deceives.

---

## Anti-Pattern: Comment Rot

### Example 1 -- Comment says 18, code says 21:

```js
// User must be 18 or older
if (user.age >= 21) {
    showContent();
}
```

The age requirement was changed from 18 to 21, but nobody updated the comment. A developer reading the comment trusts it and moves on -- never noticing the discrepancy.

### Example 2 -- Comment drifts as code is refactored:

```js
// User must be 18 or older
if (canAccess(user)) {
    showContentForTier(user.tier);
}
```

The code was completely refactored -- age check replaced with `canAccess()`, content now tier-based -- but the comment still tells the old story.

### Example 3 -- Inaccurate loop comment:

```js
// Retry up to 3 times
for (let i = 0; i <= 3; i++)
```

The loop actually runs **4 times** (0, 1, 2, 3), not 3. The comment actively deceives.

### Example 4 -- Wrong comparison description:

```js
// True if a is greater than b
a.compareTo(b) == -1
```

`compareTo` returning -1 means **a < b**, not a > b. The comment states the exact opposite of what the code does.

---

## Good Pattern: Know Which Comments Help vs. Hurt

Should you never write comments? **No.** But you need to know which ones help and which ones hurt:

- **Comments that explain WHY** (business decisions, workarounds) -- these help
- **Comments that restate WHAT** the code does -- these decay and become lies
- **Comments on code you do not control** -- these will drift out of sync

If you write a comment, you accept responsibility to maintain it as the code evolves.

---

## Key Takeaways

- Comments lie -- not intentionally, but they inevitably do as code evolves
- Code changes and evolves; comments get left behind telling the old story
- An inaccurate comment is worse than no comment at all
- It does not just fail to help -- it actively deceives
- Not all comments are bad, but you need to know which ones help and which ones hurt
- If you write comments, you must maintain them alongside the code

## Source

Extracted from @s4.codes Instagram Reel on Clean Code principles, based on Robert C. Martin's "Clean Code".
