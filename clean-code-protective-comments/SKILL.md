---
name: clean-code-protective-comments
description: Some comments protect future developers through warnings, amplification of subtle details, and valid TODOs with tracked reasons.
---

# Clean Code: Protective Comments

## When to use this skill

Apply when your code contains performance traps, thread-safety issues, subtle but critical details, or temporary workarounds. These are comments that protect the people who come after you -- not by explaining what the code does, but by preventing dangerous changes.

## Core Principle

**"Some comments aren't just about explaining code. They're about protecting the people who come after you."** Good code works today. Good comments ensure it works tomorrow. Protective comments come in three forms: **warnings**, **amplification**, and **TODOs**.

---

## Good Pattern 1: Warning Comments

### Warn about slow operations:

```js
// WARNING: Takes too long to run.
// Skip during quick test cycles.
function testWithReallyBigFile() {
    writeLinesToFile(10_000_000);
}
```

The name is generic, but the comment makes it clear that this is slow. It warns you to skip it during quick cycles.

### Warn about concurrency dangers:

```js
// WARNING: Not thread safe.
// Don't share instances.
function getDateFormatter() {
    return new DateFormatter("YYYY-MM-DD");
}
```

A developer might look at this and think, why not optimize this into a shared instance? The comment stops them, explaining that optimization causes concurrency bugs. It prevents a cleanup from breaking production.

---

## Good Pattern 2: Amplification Comments

Comments that say "this matters more than it looks":

```js
// The +1 prevents early token
// expiry for users west of UTC.
const expiry = Date.now()
    + (days + 1) * 86400000;
```

The code sets an expiry date. That `+ 1` looks random. But the comment clarifies the why immediately -- the extra day is needed for users west of UTC to prevent early expiry.

---

## Good Pattern 3: Valid TODOs

TODOs are for work that should be done but cannot happen yet:

```js
// TODO: Remove workaround when
// Chrome fixes bug #114883.
element.style.transform =
    'translateZ(0)';
```

The fix is out of your hands for now. That is a valid TODO. Just make sure you are tracking a reason, not just delaying clean code.

---

## Anti-Pattern: TODOs Without Reasons

```js
// TODO: clean this up later
```

A TODO without a specific reason or tracked issue is just a polite way of saying "I know this is bad but I do not want to fix it." These accumulate and become permanent technical debt.

---

## Key Takeaways

- Protective comments exist to prevent dangerous changes, not to restate code
- **Warnings** prevent performance traps and concurrency bugs
- **Amplification** highlights details that matter more than they look (e.g., `+1` for timezone safety)
- **TODOs** mark work that should be done but cannot happen yet -- always track a reason
- Good code works today; good comments ensure it works tomorrow
- Make sure TODOs track a reason, not just delay clean code

## Source

Extracted from @s4.codes Instagram Reel on Clean Code principles, based on Robert C. Martin's "Clean Code".
