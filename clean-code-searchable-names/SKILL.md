---
name: clean-code-searchable-names
description: Make names greppable. Single letters and magic numbers are impossible to find. Name length should match scope size.
---

# Clean Code: Use Searchable Names

## When to use this skill

Use when naming constants, variables, or loop counters. Apply whenever you see magic numbers, single-letter variables in broad scopes, or any name that would return hundreds of irrelevant results in a code search.

## Core Principle

The length of a name should match the size of its scope. Single letter names and numeric constants are impossible to locate in a code base. Use searchable names so your code is navigable.

---

## Anti-Pattern / Bad Examples

### Magic numbers

```js
for (let j = 0; j < 34; j++) {
  let taskDays = taskEstimate[j] * 4;
  let taskWeeks = taskDays / 5;
  sum += taskWeeks;
}
```

**Problem:** The numbers four and five could mean anything. You can't search for `5` and expect to find only "work days per week" -- it appears everywhere with different meanings.

### Single letter names in broad scope

```js
let e = calculateTotal();
let n = 7;
```

**Problem:** The letter `e` is the most common letter in English and shows up in every program, making searches totally useless. Searching for `e` returns 2,341 results.

### Unsearchable constant

Searching for the number `7` appears in file names, other constants, and everywhere with different meanings. But searching for `MAX_CLASSES_PER_STUDENT` finds it instantly.

---

## Good Pattern / Good Examples

### Named constants replacing magic numbers

```js
const DAYS_PER_IDEAL_DAY = 4;
const WORK_DAYS_PER_WEEK = 5;
const NUMBER_OF_TASKS = 34;

for (let j = 0; j < NUMBER_OF_TASKS; j++) {
  let taskDays = taskEstimate[j] * DAYS_PER_IDEAL_DAY;
  let taskWeeks = taskDays / WORK_DAYS_PER_WEEK;
  sum += taskWeeks;
}
```

**Benefits:**
- Suddenly, you can find `WORK_DAYS_PER_WEEK` in seconds
- The code is longer, yes, but it becomes infinitely easier to maintain

### Single letters only in tiny scopes

```js
// OK: tiny scope
for (let i = 0; i < 3; i++) {
  console.log(i);
}
```

Single letters are acceptable only for local variables in short methods. Everything else needs a searchable name.

### Searchable constant name

```js
const MAX_CLASSES_PER_STUDENT = 7;
```

---

## Key Takeaways

- Single letter names and numeric constants are impossible to locate in a code base
- The length of a name should match the size of its scope
- Use single letters only for local variables in short methods
- Replace magic numbers with named constants
- Searchable names make your code navigable
- The code may be longer, but it becomes infinitely easier to maintain

## Source

Extracted from @s4.codes Instagram Reel on Clean Code principles (Use Searchable Names), based on Robert C. Martin's "Clean Code" Chapter 2.
