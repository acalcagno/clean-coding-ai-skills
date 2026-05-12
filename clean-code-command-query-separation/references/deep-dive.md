# Clean Code: Command-Query Separation (CQS) — Deep Dive

*This is the CQS framework, extracted from the broader "functions side effects" treatment. See the deep-dive in clean-code-side-effects/references/ for context.*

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

