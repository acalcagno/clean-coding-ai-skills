---
name: clean-code-avoid-disinformation
description: Names must accurately reflect their contents. Don't use 'List' for non-arrays, 'is' prefix for non-booleans, or similar names for different things.
---

# Clean Code: Avoid Disinformation

## When to use this skill

Use when naming variables, classes, or functions. Apply whenever a name could mislead a reader about the type, structure, or behavior of the underlying data. Watch for names that promise something they don't deliver.

## Core Principle

A variable name should never contain disinformation, nor should it promise something it doesn't deliver. Trusting code starts with honest naming -- no surprises, no confusion.

---

## Anti-Pattern / Bad Examples

### Using "List" for non-list types

```js
let accountList = {
  "user1": {name: "John", ...},
  "user2": {name: "Doe", ...},
};

let user1 = accountList[0];
// Error: cannot use 0 (int) as string in map index
```

**Problem:** The word "list" means something specific to programmers. We expect to raise with indexes, yet this is actually a map. The name lies about the data structure.

### Names that promise the wrong type

```js
let isComplete = "pending";
let userCount = {total: 42};
let settingsMap = true;
```

**Problems:**
- `isComplete` suggests a boolean, but it's a string
- `userCount` suggests a number, but it's an object
- `settingsMap` suggests a map/object, but it's a boolean

### Names varying in small ways

```js
class ABCManagerForEfficientProcessingOfUsers { }
class ABCManagerForEfficientPersistingOfUsers { }
```

**Problem:** Can you spot the difference instantly? You will autocomplete the wrong one half the time, guaranteed.

### Characters that look identical

```
l looks like 1
O looks like 0
```

```c
int a = l;
if (O == l) a = O1;
else l = 01;
```

**Problem:** Characters like lowercase L and the number one, or uppercase O and zero, are visually indistinguishable. This creates disinformation because the actual code may differ from what developers perceive, making the code lie.

---

## Good Pattern / Good Examples

### Honest data structure names

```js
let accountsMap = {
  "user1": {name: "John", ...},
  "user2": {name: "Doe", ...},
};
```

Or simply:

```js
let accounts = {
  "user1": {name: "John", ...},
  "user2": {name: "Doe", ...},
};
```

### Names that match their types

```js
let status = "pending";
let userStats = {total: 42};
let debugEnabled = true;
```

Each name honestly represents what it contains.

---

## Key Takeaways

- If it's not a list, don't call it a list
- If names are similar, make them distinct
- If characters look identical, use better names
- A variable name should never contain disinformation
- Names must not promise something they don't deliver
- Watch out for autocomplete traps with near-identical class names
- Avoid lowercase `l`, uppercase `O`, and other visually ambiguous characters in names

## Source

Extracted from @s4.codes Instagram Reel on Clean Code principles (Avoiding Disinformation), based on Robert C. Martin's "Clean Code" Chapter 2.
