# Clean Code Functions: Problematic Argument Patterns

## Part 2: Problematic Argument Patterns

### Flag Arguments (Boolean Controls)

Let's interrogate this function:

```js
createUser(true)
```

**What does this boolean mean?** True for what? False for what?

Looking at its call gives us nothing. We have to dig through the implementation to understand what's happening:

```js
function createUser(isAdmin) {
  if (isAdmin) {
    setupAdminAccount();
  } else {
    setupMemberAccount();
  }
}
```

#### Not All Booleans Are Bad

Booleans aren't always the enemy. Passing `true` to `setVisible`:

```js
setVisible(true)
```

**That's data.** The `true` is the actual value you need.

But when a boolean **controls which code path runs** (like `createUser(isAdmin)`), that's a **flag**.

**Flags are a problem because they force one function to do two completely different jobs:**
- `setupAdminAccount()`
- `setupMemberAccount()`

#### The Problem with Flags

**Bad (Flag argument):**

```js
function createUser(isAdmin) {
  if (isAdmin) {
    setupAdminAccount();
  } else {
    setupMemberAccount();
  }
}

// Call site - what does true mean?
createUser(true)
```

**Problems:**
- Function does two different things
- Violates Single Responsibility Principle
- Call site is unclear without looking at implementation
- Forces reader to remember what the boolean means

**Better (Split functions):**

```js
function createAdminUser(data) {
  setupAdminAccount(data);
}

function createMemberUser(data) {
  setupMemberAccount(data);
}

// Call site - crystal clear
createAdminUser(userData)
createMemberUser(userData)
```

**Benefits:**
- Each function does one thing
- Call site is self-documenting
- Easier to test
- Easier to maintain

---

### Output Arguments

**Output arguments break expectations too.**

Look at this:

```js
findMax(numbers, result)
```

**Output arguments modify their inputs instead of returning results:**

```js
function findMax(numbers, result) {
  result["max"] = Math.max(...numbers);
}

// Usage - confusing!
const result = {};
findMax([1, 5, 3], result);
console.log(result.max);  // 5
```

**Problems:**
- Unexpected side effects
- Breaks natural data flow
- Hard to understand
- Requires reading implementation
- Cannot chain operations

#### The Expected Flow

**We expect data to flow IN through arguments:**

```js
function findMax(numbers) {
  return Math.max(...numbers);
}
```

**And OUT through return values:**

```js
const max = findMax([1, 5, 3]);
console.log(max);  // 5
```

**Benefits:**
- Natural, expected behavior
- No side effects
- Easy to understand
- Can chain operations
- Follows functional programming principles

---

## What Clean Arguments Look Like

Single arguments serve **three clear purposes**:

### 1. Asking a Question

```js
fileExists(path)
```

You pass something in:

```js
function fileExists(path) {
  return fs.existsSync(path);
}
```

And it gives you an answer back:

```js
if (fileExists('/data/users.json')) {
  // File exists
}
```

**Pattern:** Input → Boolean answer

---

### 2. Transforming Something

```js
formatCurrency(amount)
```

You pass an input, and it returns something new:

```js
function formatCurrency(amount) {
  return `$${amount.toFixed(2)}`;
}
```

Usage:

```js
const display = formatCurrency(42.5);
console.log(display);  // "$42.50"
```

**Pattern:** Input → Transformed output

---

### 3. Handling an Event

```js
userLoggedIn(user)
```

Something just happened in the system, and the function needs to react to it:

```js
function userLoggedIn(user) {
  updateLastSeen(user);
  logActivity(user.id, 'login');
  notifyConnectedDevices(user);
}
```

**Pattern:** Event data → Side effects (logging, updating, notifying)

**Note:** This is the one case where side effects are acceptable—the function's purpose IS to cause side effects in response to an event.

---

## When Arguments Follow These Patterns

**The code has nothing to hide:**

```js
// Question
const exists = fileExists('/config.json');

// Transform
const formatted = formatCurrency(price);

// Event
userLoggedIn(currentUser);
```

Each call is:
- Clear in purpose
- Predictable in behavior
- Easy to understand
- Self-documenting

---

## Red Flags for Arguments

### ❌ Flag Arguments (Boolean Controls)
```js
createUser(true)  // true for what?
```
**Solution:** Split into separate functions

### ❌ Output Arguments
```js
findMax(numbers, result)  // Modifies result
```
**Solution:** Return the value instead

### ❌ Too Many Arguments
```js
saveUser(name, email, age, city, isPremium)
```
**Solution:** Wrap in an object

### ❌ Unclear Purpose
```js
process(data, 42, true, "config")  // What are these?
```
**Solution:** Use descriptive objects or split functions

---

## Key Principles

- **Zero is ideal**: Nothing to remember, nothing to mess up
- **One is clear**: Single, obvious purpose (question, transform, or event)
- **Two is acceptable**: But watch for related concepts
- **Three is your signal**: Time to create an object
- **More than three**: Definitely refactor
- **No flag arguments**: Split into separate functions
- **No output arguments**: Return values instead
- **Follow natural patterns**: Question, transform, or event

---
