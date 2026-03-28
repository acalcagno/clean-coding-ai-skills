---
name: clean-code-functions-side-effects
description: Functions should do what their name promises, nothing more. Side effects make functions lie, and lies become bugs. Separate checking from changing. Keep functions honest.
---

# Clean Code Functions: Side Effects

## Core Principle

**When code does more than its name promises, that's when bugs find their way in.**

Side effects make functions lie, and **lies become bugs**.

---

## The Deceptive Function

On the surface, this makes complete sense:

```js
function checkPassword(password) {
  if (password === storedPassword) {
    Session.initialize();
    return true;
  }
  return false;
}
```

**If the password matches, starting the session feels like the obvious thing to do.**

But the function's name (`checkPassword`) tells a different story. **It promises to check. Nothing more.**

---

## The Hidden Disaster

**What if the user is amid session and added items to the cart, and they decide to change their password?**

You confirm the current password by calling this function:

```js
if (checkPassword(currentPassword)) {
  // Allow password change
  updatePassword(newPassword);
}
```

**It works.** But it also reinitializes the session.

**Suddenly:**
- Their cart is empty
- Their preferences reset
- Their browsing history cleared
- Any temporary state lost

**You just wanted to check something. Instead, you changed everything.**

---

## The Problem: Side Effects

A **side effect** is any observable change beyond returning a value:

### Common Side Effects:
- Modifying global variables
- Modifying object state
- Writing to files
- Writing to databases
- Calling APIs
- Logging
- Initializing sessions
- Sending emails
- Clearing caches

**The problem isn't that side effects exist—the problem is when they're hidden or unexpected.**

---

## Subtle Side Effects

Side effects can be even more subtle:

```js
function checkPassword(password) {
  if (password === this.storedPassword) {
    this.userState = 'authenticated';  // ← Side effect!
    return true;
  }
  return false;
}
```

Here, the function sets a property on the class. **That's still a hidden change.**

**Problems:**
- Name doesn't indicate state modification
- Caller doesn't expect state change
- Testing becomes difficult
- Reusability is compromised
- Ordering becomes important

---

## How to Fix This

### Option 1: Rename to Match Behavior

**Original:**

```js
function checkPassword(password) {
  if (password === storedPassword) {
    Session.initialize();
    return true;
  }
  return false;
}
```

**Renamed:**

```js
function checkPasswordAndInitializeSession(password) {
  if (password === storedPassword) {
    Session.initialize();
    return true;
  }
  return false;
}
```

**Now the name is honest. But:**
- It's ugly
- It still does two things
- It violates Single Responsibility Principle

**This is rarely the right answer.**

---

### Option 2: Separate the Side Effect (Better)

**Move the side effect out:**

```js
function checkPassword(password) {
  return password === storedPassword;
}
```

**Let the function do one thing: Check the password.**

Then handle the session separately:

```js
if (checkPassword(password)) {
  initializeSession();
}
```

**Benefits:**
- Clear name
- Clear responsibility
- Testable in isolation
- Reusable in different contexts
- No hidden surprises

---

## The Principle: Separate Checking from Changing

**Questions (queries) should not cause changes (commands).**

### Bad (Query with Side Effect):

```js
// Claims to check, but also changes
function checkPassword(password) {
  if (password === storedPassword) {
    Session.initialize();  // Side effect!
    return true;
  }
  return false;
}
```

### Good (Separated):

```js
// Pure query - no side effects
function checkPassword(password) {
  return password === storedPassword;
}

// Pure command - explicit side effect
function initializeSession() {
  Session.initialize();
}

// Caller decides the sequence
if (checkPassword(password)) {
  initializeSession();
}
```

---

## Command-Query Separation (CQS)

A function should either:
- **Query**: Answer a question (no side effects)
- **Command**: Perform an action (side effects expected)

**Never both.**

### Queries (No Side Effects):

```js
// Returns information without changing state
function isUserLoggedIn() {
  return session.active;
}

function getBalance() {
  return account.balance;
}

function hasPermission(user, resource) {
  return permissions.check(user, resource);
}
```

**Characteristics:**
- Can be called multiple times safely
- Order doesn't matter
- Idempotent (same result every time)
- Testable without setup/teardown

---

### Commands (Side Effects Expected):

```js
// Explicitly changes state
function initializeSession() {
  Session.initialize();
}

function clearCart() {
  cart.items = [];
}

function sendEmail(to, message) {
  mailer.send(to, message);
}
```

**Characteristics:**
- Name indicates action (verb)
- Expected to change state
- Order matters
- May not be idempotent
- May require cleanup in tests

---

## Real-World Examples

### Bad: Hidden Side Effects

**Example 1: Getter with Side Effect**

```js
// Bad: Looks like a getter, but modifies state
function getNextId() {
  return ++this.counter;  // Side effect!
}
```

**Better:**

```js
function peekNextId() {
  return this.counter + 1;  // No side effect
}

function incrementCounter() {
  return ++this.counter;  // Explicit side effect
}
```

---

**Example 2: Validation with Side Effect**

```js
// Bad: Validation shouldn't log
function validateEmail(email) {
  const isValid = email.includes('@');
  if (!isValid) {
    logger.error(`Invalid email: ${email}`);  // Side effect!
  }
  return isValid;
}
```

**Better:**

```js
function validateEmail(email) {
  return email.includes('@');  // Pure validation
}

function validateAndLogEmail(email) {
  const isValid = validateEmail(email);
  if (!isValid) {
    logger.error(`Invalid email: ${email}`);
  }
  return isValid;
}
```

---

**Example 3: Search with Side Effect**

```js
// Bad: Search shouldn't track analytics
function searchProducts(query) {
  analytics.track('search', query);  // Side effect!
  return database.search(query);
}
```

**Better:**

```js
function searchProducts(query) {
  return database.search(query);  // Pure search
}

// Explicit side effect
function trackSearch(query) {
  analytics.track('search', query);
}

// Caller controls both
trackSearch(query);
const results = searchProducts(query);
```

---

## When Side Effects Are Acceptable

Side effects aren't always bad. They're acceptable when:

### 1. The Function Name Indicates Action

```js
function sendWelcomeEmail(user) {
  mailer.send(user.email, 'Welcome!');  // Expected
}

function saveToDatabase(data) {
  db.insert(data);  // Expected
}

function clearCache() {
  cache.clear();  // Expected
}
```

**The name promises an action, and the function delivers.**

---

### 2. It's the Function's Primary Purpose

```js
function logError(error) {
  console.error(error);  // This IS the purpose
  errorReporter.send(error);
}

function initialize() {
  setupDatabase();
  loadConfig();
  startServer();
  // All side effects, all expected
}
```

---

### 3. It's an Event Handler

```js
function handleLogin(credentials) {
  if (authenticate(credentials)) {
    initializeSession();
    redirectToHome();
    trackLogin();
  }
  // Side effects are the point of event handlers
}
```

---

## Testing Side Effects

### Bad: Untestable Due to Hidden Side Effect

```js
function checkPassword(password) {
  if (password === storedPassword) {
    Session.initialize();  // Makes testing hard
    return true;
  }
  return false;
}

// Test has to mock Session
test('checkPassword', () => {
  const mockSession = jest.mock('Session');
  expect(checkPassword('secret')).toBe(true);
  expect(mockSession.initialize).toHaveBeenCalled();
});
```

---

### Good: Pure Function Easy to Test

```js
function checkPassword(password) {
  return password === storedPassword;
}

// Simple, fast test
test('checkPassword', () => {
  expect(checkPassword('secret')).toBe(true);
  expect(checkPassword('wrong')).toBe(false);
});
```

---

## Red Flags for Hidden Side Effects

### ❌ Queries That Modify State
```js
function getUser() {
  this.lastAccessed = Date.now();  // Hidden!
}
```

### ❌ Validation That Logs/Tracks
```js
function isValid(input) {
  analytics.track('validation');  // Hidden!
  return input.length > 0;
}
```

### ❌ Checks That Initialize
```js
function hasPermission(user) {
  if (!session.active) {
    session.start();  // Hidden!
  }
  return user.role === 'admin';
}
```

### ❌ Getters That Update
```js
function getNextItem() {
  return this.items.shift();  // Modifies array!
}
```

---

## Guidelines

1. **Separate queries from commands**
   - Queries answer questions (no side effects)
   - Commands perform actions (side effects expected)

2. **Make side effects explicit in names**
   - `checkPassword()` should not initialize sessions
   - Use `initializeSession()` explicitly

3. **Prefer pure functions**
   - Same input always produces same output
   - No side effects
   - Easier to test, understand, and reuse

4. **When side effects are needed, make them obvious**
   - Use action verbs: `save`, `send`, `clear`, `initialize`
   - Document in comments if complex
   - Keep them isolated

5. **Test side effects separately**
   - Pure functions: test logic
   - Commands: test effects occurred

---

## Key Principles

- **Functions should do what their name promises, nothing more**
- **Separate checking from changing**
- **Queries should not have side effects**
- **Commands should make side effects obvious**
- **Hidden side effects become bugs**
- **Keep functions honest**

---

## Summary

When code does more than its name promises, bugs find their way in. Functions named like `checkPassword` should only check—not initialize sessions, modify state, or trigger other changes.

Separate queries from commands. Pure functions that just check are testable and reusable. Side effects are fine when they're explicit and expected, but hidden side effects are poison.

**Side effects make functions lie, and lies become bugs. Keep it honest.**
