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
