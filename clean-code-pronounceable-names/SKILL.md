---
name: clean-code-pronounceable-names
description: Use names you can say out loud. If you can't pronounce it in conversation, rename it. Programming is a social activity.
---

# Clean Code: Use Pronounceable Names

## When to use this skill

Use when naming variables, classes, or properties. Apply whenever you encounter abbreviated, compressed, or cryptic names that cannot be spoken aloud in a code review or team discussion.

## Core Principle

If you can't pronounce a variable name in normal conversation, rename it. Your variable names should sound like natural language. This is crucial because programming is a social activity.

---

## Anti-Pattern / Bad Examples

### Unpronounceable class and property names

```typescript
class DtaRcrd102 {
  private genymdhms: Date;
  private pszqint: string;
}
```

**Problems:**
- No one can say these names
- `DtaRcrd102` -- try saying "data record one-oh-two" in a meeting
- `genymdhms` -- "generation year month day hour minute second"? Impossible to discuss
- `pszqint` -- completely opaque abbreviation
- Creates a major onboarding bottleneck, forcing new hires to decode variables instead of learning the system

---

## Good Pattern / Good Examples

### Pronounceable class and property names

```typescript
class Customer {
  private generationTimestamp: Date;
  private productSerialNumber: string;
}
```

**Benefits:**
- Suddenly, the code is clear
- The names are memorable and your team can actually talk about it
- Words you can actually speak in conversation

### Pronounceable variable names

```js
let generationTimestamp = new Date();
let processor = new Processor();
let userRecords = [];
let dataRecord = fetchData();
```

---

## Key Takeaways

- If you can't say it, you can't discuss it with your team
- Programming is a social activity -- names should sound like human language
- Unpronounceable names create onboarding bottlenecks
- Pronounceable names are memorable and enable team communication
- Your code is read by humans, so make it sound like human language

## Source

Extracted from @s4.codes Instagram Reel on Clean Code principles (Use Pronounceable Names), based on Robert C. Martin's "Clean Code" Chapter 2.
