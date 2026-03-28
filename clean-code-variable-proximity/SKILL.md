---
name: clean-code-variable-proximity
description: Declare variables close to where they are used. Class properties go at the top, team rules apply consistently.
---

# Clean Code: Variable Proximity

## When to use this skill

Use when declaring local variables in functions or organizing class properties. Apply whenever you see variables declared at the top of a function but only used many lines later, or class properties scattered throughout the class.

## Core Principle

"Every variable declared too early is baggage your brain carries until it's finally used." Declare local variables as close to their usage as possible. But class properties are shared by design -- keep them in one designated place (usually the top of the class). Formatting consistency is a team decision.

---

## Anti-Pattern / Bad Examples

### Variables Declared Too Early

```js
let skippedLog;
let report;

// ... many lines of code ...

if (hasDuplicates(validated)) {
  skippedLog = buildDuplicateReport();
  notifyAdmin(skippedLog);
}

// ... more lines of code ...

report = buildImportReport(validated, rows);
archiveReport(report);
notifyTeam(report.summary);
return report;
```

**Problem:** `skippedLog` is only used inside a nested block, and `report` isn't needed until the last few lines. "When reading this code, we carry these variables in our mental stack throughout the function, just to use them in two small places."

### Class Property Placed Near One Function

```js
class UserDataService {
  validator = new SchemaValidator();

  importUsers(csvData) {
    // ... uses this.validator.validate(rows)
  }
}
```

**Problem:** Seems logical to place the property right above where it's used. But it's a class property for a reason -- most likely because other functions rely on it too. "Placing them near one function only makes them harder to find for the rest."

---

## Good Pattern / Good Examples

### Move Variables to Where They Are Used

```js
// ... code ...

if (hasDuplicates(validated)) {
  const skippedLog = buildDuplicateReport();
  notifyAdmin(skippedLog);
}

// ... code ...

const report = buildImportReport(validated, rows);
archiveReport(report);
notifyTeam(report.summary);
return report;
```

`skippedLog` moves inside its block, and `report` moves right where it's used. "Now you only encounter a variable when you need it."

### Class Properties in One Designated Place

```js
class UserDataService {
  logger = new AuditLogger();
  validator = new SchemaValidator();

  configureSource(source) {
    this.source = source;
    this.mapping.reload();
    this.emit('configured');
  }

  loadMapping(schema) { }

  exportUsers(query) { }

  purgeStaleRecords(cutoff) { }

  syncWithDirectory(users) { }

  importUsers(csvData) { }
}
```

"By design, class properties are shared." Keep them in one designated place. Some languages place them at the bottom, but most prefer the top of the class. What matters is which standard the team decides to follow.

---

## Key Takeaways

- Every variable declared too early is **baggage your brain carries** until it's finally used
- Declare local variables **as close to their usage as possible** -- you only encounter a variable when you need it
- Class properties are shared by design -- **keep them in one designated place**, usually the top of the class
- Formatting standards (braces, tabs vs spaces, quotes) are **team decisions** -- what matters is consistency
- The result is a code base where **formatting never gets in the way of understanding**

## Source

Extracted from @s4.codes Instagram Reel on Clean Code principles, based on Robert C. Martin's "Clean Code".
