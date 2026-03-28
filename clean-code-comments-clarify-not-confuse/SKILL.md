---
name: clean-code-comments-clarify-not-confuse
description: Comments must clarify, not confuse. Be specific, be obvious, and stay local. If a comment needs its own comment, it has failed.
---

# Clean Code: Comments Should Clarify, Not Confuse

## When to use this skill

Apply when writing or reviewing comments to ensure they are specific, obvious, and local. Use to identify comments that are misleading, ambiguous, or describe code in a different file. A comment does not have to be a lie to be dangerous.

## Core Principle

**"A comment doesn't have to be a lie to be dangerous. Sometimes the worst comments are the ones that are technically true, but practically useless."** The rules are simple: be specific, be obvious, and stay local. If a comment forces the reader to guess or go hunting, it is not helping -- it is hurting.

---

## Anti-Pattern 1: Misleading Comments

```js
// Returns the discount
// percentage for premium users
function getDiscount(user) {
    if (user.isPremium) return 20;
    return 5;
}
```

The comment tells us it returns the discount for premium users. And sure enough, premium users get 20%. But if you actually read the implementation, non-premium users get a discount too (5%).

The comment gives you false confidence to stop reading. **A misleading comment is worse than no comment at all.**

---

## Anti-Pattern 2: Ambiguous Comments

```js
// Allow room for the
// header and padding
const bufferSize =
    data.length * 4 + 12;
```

It says "allow room for the header and padding." Okay, but which part is the header? Is it the `* 4`? The `+ 12`? Both?

The whole purpose of a comment is to explain code that does not explain itself. If this code needs the help of a comment, but the comment needs its own comment to be understood -- that is a pity.

---

## Anti-Pattern 3: Non-Local Comments

```js
// Sets the request timeout.
// Defaults to 5000ms.
function setRequestTimeout(timeout) {
    this.timeout = timeout;
}
```

The comment claims a default of 5,000 milliseconds. But this function does not decide that default. The default is decided somewhere else entirely. When someone changes that default in the other file, they will never find this comment.

**Never write a comment about code you do not control.** If you write a comment, keep it about the code right next to it.

---

## Good Pattern: Specific, Obvious, and Local

A good comment is:

- **Specific** -- describes exactly what is happening, not a vague summary
- **Obvious** -- does not raise more questions than it answers
- **Local** -- only talks about the code immediately next to it

```js
// The +1 prevents early token
// expiry for users west of UTC.
const expiry = Date.now()
    + (days + 1) * 86400000;
```

This comment is specific (explains the `+1`), obvious (no further questions), and local (refers to the line right below it).

---

## Key Takeaways

- A comment does not have to be a lie to be dangerous -- technically true but practically useless is just as bad
- Misleading comments give false confidence to stop reading
- A misleading comment is worse than no comment at all
- If a comment needs its own comment to be understood, it has failed
- Never write a comment about code you do not control -- the default lives elsewhere
- The rules are simple: **be specific, be obvious, and stay local**
- If a comment forces the reader to guess or go hunting, it is not helping -- it is hurting

## Source

Extracted from @s4.codes Instagram Reel on Clean Code principles, based on Robert C. Martin's "Clean Code".
