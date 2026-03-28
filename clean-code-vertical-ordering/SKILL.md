---
name: clean-code-vertical-ordering
description: Order functions top-down like a newspaper. High-level first, callees below, utilities grouped by purpose.
---

# Clean Code: Vertical Ordering

## When to use this skill

Use when organizing functions within a source file. Apply whenever you are deciding where to place a new function or restructuring an existing file for readability.

## Core Principle

"Your source file should read like a newspaper." The headline (your highest-level function) goes at the top. Place every function just below its caller, so the code reads in a natural downward flow from high-level concepts down to low-level details. Functions that share a similar purpose should be grouped together -- Clean Code calls this "conceptual affinity."

---

## Anti-Pattern / Bad Examples

Placing low-level utility functions before the high-level orchestrator, or scattering related functions far apart in the file, forces readers to jump around to understand the flow. The reader loses trust -- they never know where to find the next definition.

---

## Good Pattern / Good Examples

### The Headline at the Top

In three lines, any developer knows what this code does: fetch data, build a report, save it.

```js
function processUserReport(userId) {
  let rawData = fetchUserData(userId);
  let report = buildReport(rawData);
  saveReport(report);
}
```

That's your headline. Place it at the top of your file.

### Functions Defined Below Their Callers

Just like a newspaper, the next detail sits right below where it's mentioned. Functions are defined in the same order they were called:

```js
function processUserReport(userId) {
  let rawData = fetchUserData(userId);
  let report = buildReport(rawData);
  saveReport(report);
}

function fetchUserData(userId) {
  // ... get data from the database
}

function buildReport(data) {
  let cleanDate = formatDate(data.date);
  let cleanScore = formatScore(data.score);
  return data.name + ': '
    + cleanScore + ', ' + cleanDate;
}

function saveReport(reportText) {
  // ... save to the database
}
```

"This builds trust with every reader. When they see a function call, they know its definition is coming right below."

### Conceptual Affinity -- Group by Purpose

There's another reason to keep functions close: not because one calls the other, but because they serve a similar purpose. `formatDate` and `formatScore` both format values and share a naming pattern:

```js
function formatDate(dateString) {
  return new Date(dateString)
    .toLocaleDateString();
}

function formatScore(number) {
  return number.toFixed(1);
}
```

Group them together and your file naturally organizes into layers:
1. **The big picture at the top** -- your high-level orchestrator
2. **Supporting functions flowing downward** in call order
3. **Shared utilities grouped by purpose** at the bottom

---

## Key Takeaways

- Your source file should **read like a newspaper** -- headline at the top, details flowing downward
- Place the **highest-level function at the top** of your file
- Define every function **just below its caller** for a natural downward flow
- Group functions with **conceptual affinity** (similar purpose, shared naming pattern) together
- The result: big picture at the top, supporting functions in call order, shared utilities grouped by purpose at the bottom
- This builds trust -- readers know a function's definition is always coming right below its call

## Source

Extracted from @s4.codes Instagram Reel on Clean Code principles, based on Robert C. Martin's "Clean Code".
