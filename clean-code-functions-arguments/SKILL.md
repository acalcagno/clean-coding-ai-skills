---
name: clean-code-functions-arguments
description: Zero arguments is ideal. One is clear. Two is acceptable. Three is your signal to wrap them up. Arguments carry mental weight - more arguments mean more confusion, bugs, and trips to documentation.
---

# Clean Code Functions: Arguments

## Core Principle

**Arguments carry mental weight.**

More arguments lead to:
- More confusion
- More bugs
- More trips back to the documentation

---

## The Ideal: Zero Arguments

Look at this:

```js
saveUser()
```

**Zero arguments.** There is nothing to remember. Nothing to mess up.

These right here are the ideal function calls:

```js
resetForm()
fetchData()
saveUser()
```

**Benefits:**
- Crystal clear what they do
- No order to remember
- No combinations to test
- Impossible to mess up
- Self-documenting

---

## One Argument: Still Clear

```js
saveUser(user)
fetchData(url)
deleteRecord(id)
```

**Benefits:**
- Clear purpose
- Easy to understand
- Simple to test
- Obvious what goes in

---

## Two Arguments: Order Matters

Add two arguments and things change:

```js
saveUser(name, email)
moveTo(x, y)
createUser(username, password)
```

**Problems:**
- **Order starts to matter** (which is bad)
- Is it `moveTo(x, y)` or `moveTo(y, x)`?
- Is it `saveUser(name, email)` or `saveUser(email, name)`?
- More cognitive load on the caller

---

## The Testing Problem

**Test cases multiply to cover the combinations:**

For `moveTo(x, y)` with three possible values each:

| Tests  | x = -1        | x = 0         | x = 1         |
|--------|---------------|---------------|---------------|
| y = -1 | moveTo(-1,-1) | moveTo(0,-1)  | moveTo(1,-1)  |
| y = 0  | moveTo(-1,0)  | moveTo(0,0)   | moveTo(1,0)   |
| y = 1  | moveTo(-1,1)  | moveTo(0,1)   | moveTo(1,1)   |

**9 test cases for just 2 arguments.**

---

## Five Arguments: Chaos

Add 5 arguments:

```js
saveUser(name, email, age, city, isPremium);
```

**And you've entered chaos (which is VERY bad):**

- Test cases explode with every addition
- Each new parameter is one more thing programmers need to remember
- Order becomes impossible to remember
- Easy to swap arguments by accident
- Refactoring becomes a nightmare

**Example problems:**

```js
// Which is correct?
saveUser('John', 'john@email.com', 25, 'NYC', true);
saveUser('John', 25, 'john@email.com', 'NYC', true);  // Oops!

// What are these values?
saveUser('John', 'john@email.com', 25, 'NYC', true);
// What's 25? What's 'NYC'? What's true?
```

---

## Why This Matters

Arguments carry mental weight:
- Need to remember order
- Need to remember meaning
- Need to check documentation
- Easy to make mistakes
- Hard to refactor

**Every argument added is:**
- One more thing to remember
- One more source of bugs
- One more test combination
- One more maintenance burden

---

## The Solution: Wrap Them Up

**When arguments pile up, they're telling you something:**

**They want to become an object.**

### Before (5 Arguments):

```js
saveUser(name, email, age, city, isPremium);
```

### After (1 Object):

```js
saveUser(user)
```

**Group related arguments together. Give that grouping a name.**

---

## The Transformation

**Instead of passing pieces:**

```js
function saveUser(name, email, age, city, isPremium) {
  Database.save({
    name: name,
    email: email,
    age: age,
    city: city,
    isPremium: isPremium
  });
}

// Calling it
saveUser('John', 'john@email.com', 25, 'NYC', true);
```

**Pass the idea:**

```js
function saveUser(user) {
  Database.save(user);
}

// Calling it
saveUser({
  name: 'John',
  email: 'john@email.com',
  age: 25,
  city: 'NYC',
  isPremium: true
});
```

---

## Benefits of Objects Over Multiple Arguments

1. **No order to remember**
   ```js
   // All of these work:
   saveUser({ name: 'John', email: 'john@email.com' });
   saveUser({ email: 'john@email.com', name: 'John' });
   ```

2. **Self-documenting**
   ```js
   // Clear what each value means
   saveUser({ name: 'John', age: 25, city: 'NYC' });
   ```

3. **Easy to extend**
   ```js
   // Add new properties without breaking existing code
   saveUser({ name: 'John', email: 'john@email.com', phone: '555-1234' });
   ```

4. **Optional parameters are obvious**
   ```js
   // Only pass what you need
   saveUser({ name: 'John', email: 'john@email.com' });
   ```

5. **Type safety (in TypeScript)**
   ```ts
   interface User {
     name: string;
     email: string;
     age?: number;
     city?: string;
     isPremium?: boolean;
   }

   function saveUser(user: User) {
     // Compiler ensures correct structure
   }
   ```

---

## The Argument Count Rules

### Zero Arguments: Ideal
```js
resetForm()
fetchData()
```
- Nothing to remember
- Nothing to mess up
- Perfect clarity

### One Argument: Clear
```js
saveUser(user)
deleteRecord(id)
```
- Clear purpose
- Easy to understand

### Two Arguments: Acceptable
```js
moveTo(x, y)
createRange(start, end)
```
- Order matters
- Still manageable
- Consider if they form a concept together

### Three Arguments: Warning Signal
```js
drawCircle(x, y, radius)
```
- **This is your signal to wrap them up**
- Consider creating an object
- Think about whether these belong together

### Four or More: Refactor
```js
❌ saveUser(name, email, age, city, isPremium)
✅ saveUser(user)
```
- Too many to remember
- Create an object
- Group related data

---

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

## Part 3: Argument Pairing and Ordering

### Natural Pairs

Two arguments in a function aren't always a problem. Some pairs act as **two halves of an idea**:

```js
moveTo(x, y)
drawLine(startX, endX)
setPosition(x, y)
```

**They just belong together.** These are natural pairs that form a single concept.

---

### Unrelated Pairs: The Problem

But usually, pairs aren't created equal:

```js
sendEmail(message, smtp)
```

**Problems:**
- Two unrelated concepts forced into the same call
- Which one is first? User has to check every time (that's bad)
- No clear relationship between arguments
- Easy to swap by accident

#### The Fix: Make One the Owner

**Don't pass them as peers. Make one of them the owner:**

```js
smtp.sendEmail(message)
```

**Now the relationship is clear:**
- `smtp` is the context/owner
- `message` is what gets sent
- Order makes sense
- Hard to mess up

**Benefits:**
- Object-oriented relationship
- Self-documenting code
- Clear ownership hierarchy
- Natural ordering

---

### Three Arguments: The Confusion

**Things get much messier with three:**

```js
assertEquals(
  "should be active",
  "active",
  "pending"
)
```

**Which one is the expected value?** They all look valid.

Now look at the actual parameter names:

```js
assertEquals(
  message,
  expected,
  actual
)
```

**The message comes first.** This specific trap catches developers off guard constantly.

**Problems with Triads:**
- No natural ordering
- Easy to swap arguments
- Requires memorization
- Constant trips to documentation
- Common source of bugs

#### Triads: Use with Caution

**Avoid them where you can.** But when you can't, ensure the arguments have a **rigid natural order** that readers already expect:

```js
setRGB(red, green, blue)
```

**This works because:**
- RGB is a well-known standard
- Order is universal (always red, green, blue)
- No memorization needed
- Clear, expected pattern

**Other natural triads:**
```js
createDate(year, month, day)
setCoordinates(x, y, z)
drawRectangle(x, y, width, height)  // Actually 4, but follows convention
```

---

### Function Names as Documentation

Sometimes the clarity isn't about the count—**it's about the name.**

**What does this function parse?**

```js
parse(data)
```

**You can't tell from the call.**

Add the noun and now it reads like a sentence:

```js
parseJson(data)
parseXml(data)
parseCsv(data)
```

**The function is the action, the argument is the thing it acts on.**

**Benefits:**
- Self-documenting
- Reads like natural language
- No ambiguity
- Clear purpose

---

### Encoding Order in Names

**You can even use the name to solve ordering problems:**

```js
setMarginTRBL(16, 8, 16, 8)
```

**TRBL = Top, Right, Bottom, Left**

**Encoding the order into the name, and it becomes its own documentation.**

**Other examples:**

```js
setPaddingTRBL(top, right, bottom, left)
setRGBA(red, green, blue, alpha)
convertXYZ(x, y, z)
```

**Benefits:**
- Order is encoded in the name
- No memorization needed
- Self-documenting
- Hard to mess up

**Warning:** Only use this pattern when:
- The abbreviation is well-known (RGB, TRBL)
- Order is fixed and standard
- No better alternative exists

---

## Argument Ordering Guidelines

### 1. Natural Pairs Stay Together
```js
✅ moveTo(x, y)
✅ setSize(width, height)
```

### 2. Make One Argument the Owner
```js
❌ sendEmail(message, smtp)
✅ smtp.sendEmail(message)

❌ validateUser(validator, user)
✅ validator.validateUser(user)
```

### 3. Avoid Triads Unless Natural Order Exists
```js
✅ setRGB(red, green, blue)  // Natural order
❌ assertEquals(message, expected, actual)  // Confusing order
```

### 4. Use Descriptive Function Names
```js
❌ parse(data)
✅ parseJson(data)

❌ format(value)
✅ formatCurrency(value)
```

### 5. Encode Order in Names When Needed
```js
✅ setMarginTRBL(top, right, bottom, left)
✅ setRGBA(red, green, blue, alpha)
```

---

## The Mental Model Test

Ask yourself:
1. **Can I call this without checking the docs?**
   - If no → Improve naming or reduce arguments

2. **Is the order obvious?**
   - If no → Consider object ownership or name encoding

3. **Are the arguments related?**
   - If no → Consider making one the owner

4. **Would I remember this order tomorrow?**
   - If no → Refactor or encode order in name

---

## Key Principles (Complete)

- **Zero is ideal**: Nothing to remember, nothing to mess up
- **One is clear**: Single, obvious purpose (question, transform, or event)
- **Two is acceptable**: Natural pairs or owner/data relationships
- **Three is your signal**: Time to create an object (unless natural order exists)
- **More than three**: Definitely refactor
- **No flag arguments**: Split into separate functions
- **No output arguments**: Return values instead
- **Follow natural patterns**: Question, transform, or event
- **Make ownership clear**: Use object methods instead of peers
- **Use descriptive names**: Function name + argument should read like a sentence
- **Encode order when helpful**: setRGBA, setMarginTRBL for well-known patterns

---

## Summary

Zero arguments is ideal. One is clear. Two is acceptable when they form natural pairs or owner/data relationships. Three demands caution—avoid unless there's a rigid natural order.

Avoid flag arguments that control code paths—split into separate functions instead. Avoid output arguments that modify inputs—return values instead.

When arguments aren't equal, make one the owner: `smtp.sendEmail(message)` instead of `sendEmail(message, smtp)`.

Use function names as documentation: `parseJson(data)` instead of `parse(data)`. Encode order in names when it helps: `setMarginTRBL(top, right, bottom, left)`.

**Your arguments should guide readers, not confuse them. Make them clear. Make them obvious. Make them readable.**

Remember: Arguments carry mental weight. The fewer, the better.
