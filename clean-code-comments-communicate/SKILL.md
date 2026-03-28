---
name: clean-code-comments-communicate
description: Comments must be clear, relevant, and readable. Mumbling, info-dumping, and HTML tags are noise.
---

# Clean Code: Comments Should Communicate, Not Confuse

## When to use this skill

Use when writing or reviewing code comments. Apply when you notice vague mumbling comments, overly verbose history-lesson comments, or HTML-formatted comments in source code.

## Core Principle

"A good comment is clear, relevant, and readable, exactly where you write code. Anything else is noise." Comments that mumble, dump irrelevant details, or become unreadable in your editor completely fail at communicating.

---

## Anti-Pattern / Bad Examples

### Mumbling Comments

```js
// R.J. said this might cause a
// race condition if the server
// is slow.
// I tried to fix it but
// not sure if it works for the
// edge case.
// Load the user data
if (user.id) {
  loadData(user.id);
}
```

**Problem:** Who is RJ? Which edge case? And what does "not sure if it works" even mean? If you're unsure, don't mumble about it.

### Too-Verbose Comments (History Lessons)

```js
// This function uses the Base64
// encoding standard defined in
// RFC 4648. It was originally
// written by Dave in 2018 using
// a different library, but we
// switched to this native
// implementation on Aug 12th
// because the old library had a
// memory leak in version 2.1.4.
// This logic creates a string
// representation of binary data.
function encodeImage(data) {
  return Buffer.from(data)
    .toString('base64');
}
```

**Problem:** This comment is basically a novel for a one-line function. Dave from 2018, an RFC number, a library bug from a dead dependency -- this comment is a history lesson, and none of that helps you today. Just delete it. The code already tells you what it does.

### HTML Tags in Comments

```js
// <p>Calculates the <b>final
// price</b> for the cart
// items.</p>
// <p>This method performs the
// following steps:</p>
// <ul>
// <li>Iterates through
// <code>items</code> list.</li>
// <li>Applies <em>seasonal
// discounts</em> if
// applicable.</li>
// <li>Adds tax based on the
// <strong>region code</strong>.
// </li>
// </ul>
function calculateFinalPrice(items) {
  // ...
}
```

**Problem:** When rendered on a documentation site, these comments look beautiful. But in your editor, your eyes filter through tags just to read English. And if you need to change a word, you're editing around tags instead of text.

---

## Good Pattern / Good Examples

### Clear TODO Instead of Mumbling

```js
// TODO: Add a timeout check here.
// Currently, if the server
// response > 5s, the UI freezes.
if (user.id) {
  loadData(user.id);
}
```

Now the next developer knows exactly what's wrong and what to look for.

### Self-Documenting Code (No Comment Needed)

```js
function encodeImage(data) {
  return Buffer.from(data)
    .toString('base64');
}
```

The code already tells you what it does without any need for a comment.

### Plain Text Instead of HTML

Use plain text, which is readable everywhere -- in your editor, in diffs, in code reviews.

---

## Key Takeaways

- **Don't mumble.** If you're unsure about something, write a clear TODO that explains the actual constraint
- **Don't write history lessons.** If the code already tells you what it does, delete the comment
- **Don't use HTML tags in comments.** Use plain text, which is readable everywhere
- A good comment is **clear, relevant, and readable**, exactly where you write code
- Anything else is noise

## Source

Extracted from @s4.codes Instagram Reel on Clean Code principles, based on Robert C. Martin's "Clean Code".
