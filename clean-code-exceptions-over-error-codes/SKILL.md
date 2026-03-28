---
name: clean-code-exceptions-over-error-codes
description: Prefer exceptions to error codes. Extract try/catch bodies into separate functions for clean separation.
---

# Clean Code: Exceptions Over Error Codes

## When to use this skill

When handling errors in functions that perform multiple sequential operations. Apply when you see deeply nested if/else chains checking error codes, when callers are forced to handle errors immediately at every call site, or when a shared error enum ties your codebase together.

## Core Principle

Prefer exceptions to returning error codes. Error codes lead to deeply nested checks, force callers to handle errors immediately, and create shared enums that couple your entire codebase. Exceptions keep your code flat, focused, and free of clutter. Extract try/catch bodies into their own functions for clean separation between logic and error handling.

## Anti-Pattern / Bad Examples

**Error codes start simple -- one operation, one check:**

```javascript
if (createAccount(userData) === ErrorCode.OK) {
}
```

**But they quickly lead to deeply nested checks:**

```javascript
if (createAccount(userData) === ErrorCode.OK) {
  if (createProfile(userData) === ErrorCode.OK) {
    if (sendWelcomeEmail(userData.email) === ErrorCode.OK) {
      return ErrorCode.OK;
    } else {
      return ErrorCode.EMAIL_FAILED;
    }
  } else {
    return ErrorCode.PROFILE_FAILED;
  }
} else {
  return ErrorCode.ACCOUNT_FAILED;
}
```

**The caller faces the same problem -- another chain of checks at every call site:**

```javascript
const result = registerUser(userData);

if (result === ErrorCode.OK) {
  redirectToDashboard();
} else if (result === ErrorCode.EMAIL_FAILED) {
  showError("Welcome email failed");
} else if (result === ErrorCode.PROFILE_FAILED) {
  showError("Profile setup failed");
} else if (result === ErrorCode.ACCOUNT_FAILED) {
  showError("Could not create account");
}
```

**Error codes usually live in a shared enum that every file imports:**

```javascript
const ErrorCode = {
  OK: 0,
  MAIL_FAILED: 1,
  PROFILE_FAILED: 2,
  ACCOUNT_FAILED: 3,
};
import { ErrorCode } from './errors.js';
import { ErrorCode } from './errors.js';
import { ErrorCode } from './errors.js';
import { ErrorCode } from './errors.js';
```

"Change it once and you break half your code base."

## Good Pattern / Good Examples

**Step 1: Use try/catch instead. Your code now reads like a list of steps.**

```javascript
function registerUser(userData) {
  try {
    createAccount(userData);
    createProfile(userData);
    sendWelcomeEmail(userData.email);
    redirectToDashboard();
  } catch (error) {
    showError(error.message);
  }
}
```

"No more nesting. No more forcing the caller to handle errors immediately. And no shared enum tying your code base together."

**Step 2: Extract try/catch bodies into their own functions.**

"Try/catch blocks confuse the structure. Normal processing and error processing are sitting side by side."

```javascript
function registerUser(userData) {
  try {
    performRegistration(userData);
  } catch (error) {
    showError(error.message);
  }
}

function performRegistration(userData) {
  createAccount(userData);
  createProfile(userData);
  sendWelcomeEmail(userData.email);
  redirectToDashboard();
}
```

"Now we have clean separation between logic and error handling."

## Key Takeaways

- Error codes start simple but quickly lead to deeply nested if/else chains
- Callers cannot ignore error codes -- they must handle them immediately or the error disappears silently
- Error code enums create coupling: every file imports them, and changing the enum breaks half your codebase
- Use try/catch instead -- code reads like a list of steps with no nesting
- Try/catch blocks mix normal processing with error processing -- extract each into its own function
- Prefer exceptions to returning error codes: your code stays flat, focused, and free of clutter

## Source
Extracted from @s4.codes Instagram Reel on Clean Code principles, based on Robert C. Martin's "Clean Code".
