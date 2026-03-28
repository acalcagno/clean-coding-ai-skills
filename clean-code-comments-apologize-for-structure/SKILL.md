---
name: clean-code-comments-apologize-for-structure
description: Comments that apologize for poor structure are symptoms, not solutions. Fix the code, not the comments.
---

# Clean Code: Comments That Apologize for Structure

## When to use this skill

Use when reviewing code that has closing brace comments (`// end for`, `// end if`) or position marker separators (`// ======== SECTION ========`). Apply when you notice comments compensating for overly long functions or files doing too much.

## Core Principle

Some comments are apologies for poor code structure. They attempt to compensate for code that has become too large, too complex, or lacks proper modularity. "If your comments are apologising for the code, the code needs to change, not the comments." Clean structure speaks for itself.

---

## Anti-Pattern / Bad Examples

### Closing Brace Comments

When a function gets so long or deeply nested that you can no longer see where a block ends, closing brace comments appear:

```js
function generateReport(data) {
  if (data.length > 0) {
    for (let i = 0; i < data.length; i++) {
      try {
        if (data[i].isValid) {
          while (data[i].hasNext()) {
            // ... processing ...
          } // end while hasNext
        } // end if isValid
      } // end try
      catch (e) {
        // ... error handling ...
      } // end catch
    } // end for
  } // end if data
} // end generateReport
```

**Problem:** These comments are "symptoms of the problem, not the solution." They help you track which brace closes which block, but they reveal that the function is too long and deeply nested.

### Position Markers

```js
// Authentication /////////////////////////////
function login(email, password) { ... }
function logout() { ... }
function resetPassword(email) { ... }
// Database Queries ///////////////////////////
function getUsers() { ... }
function getOrders() { ... }
function getPayments() { ... }
// File Handling //////////////////////////////
function uploadFile(file, path) { ... }
function deleteFile(fileId) { ... }
function compressImage(image, quality) { ... }
```

**Problem:** These separators try to organise a file that's doing too much. "Authentication here, database queries there, file handling below." But drawing lines between sections doesn't reduce complexity. It just makes the mess look tidy.

---

## Good Pattern / Good Examples

### The solution: write clean functions that do one thing

Instead of closing brace comments, extract the nested logic into focused functions:

```js
function generateReport(data) {
  const validItems = filterValid(data);
  const results = processItems(validItems);
  return buildReport(results);
}
```

Do that, and you'll never need a comment to tell you where a block ends.

### Acceptable rare case: framework boilerplate markers

There are rare cases where a position marker might be acceptable. For example, if a framework requires boilerplate that naturally splits into distinct groups, a marker can help:

```swift
// MARK: Lifecycle
viewDidLoad() { ... }
viewWillAppear() { ... }

// MARK: UI Setup
setupConstraints() { ... }
addSubviews() { ... }

// MARK: User Interaction
onTapSubmit() { ... }
onSwipeDelete() { ... }
```

But only when the benefit is clear. Overuse them, and they become the very noise you're trying to fix.

---

## Key Takeaways

- **Closing brace comments** (`// end for`, `// end if`) are symptoms that functions are too long or deeply nested -- the fix is to write shorter, focused functions
- **Position markers** try to organize files doing too much -- the fix is to split the file into proper modules
- If your comments are apologizing for the code, **the code needs to change, not the comments**
- Rare exception: framework boilerplate markers (like `// MARK:`) can help, but only when the benefit is clear
- Clean structure speaks for itself

## Source

Extracted from @s4.codes Instagram Reel on Clean Code principles, based on Robert C. Martin's "Clean Code".
