---
name: clean-code-simplest-formatting-rules
description: Use vertical spacing to separate concepts, vertical density to group related lines, and indentation for hierarchy.
---

# Clean Code: The Simplest Formatting Rules

## When to use this skill

Use when writing or reviewing any code file. Apply when code feels hard to scan despite having good names and focused methods -- the problem is likely formatting: missing vertical spacing, inconsistent density, or poor indentation.

## Core Principle

Good formatting means your code speaks before it's read. Three rules work together:
1. **Vertical openness** (blank lines) separates distinct concepts
2. **Vertical density** (no blank lines) shows what belongs together
3. **Proper indentation** creates a visual hierarchy you can navigate at a glance

"Your brain processes groups far more easily than a wall of text."

---

## Anti-Pattern / Bad Examples

### No Vertical Spacing

Well-written code with good names and focused methods can still be hard to read when everything is compressed together:

```typescript
import { User } from '../models';
import { CacheConfig } from '../config';
class UserProfileService {
  private user: User;
  private cache: Map<string, string>;
  private isInitialized: boolean;
  constructor(user: User) {...}
  generateUserProfileBadge() {...}
  getDisplayName() {...}
  updateUsername(newUsername: string) {...}
  deleteProfile() {...}
}
```

**Problem:** The names reveal intent, the methods are focused, yet it's still hard to read -- "all because there's no vertical spacing."

### Spacing Everywhere (Over-Spaced)

Adding blank lines between every single line disconnects related code. Everything looks equally important and nothing groups naturally.

### Spacing Nowhere (Under-Spaced)

No blank lines at all makes everything look the same. Both extremes are equally hard to scan.

---

## Good Pattern / Good Examples

### Vertical Openness Between Concepts

```typescript
import { User } from '../models';
import { CacheConfig } from '../config';

class UserProfileService {

  private user: User;
  private cache: Map<string, string>;
  private isInitialized: boolean;

  constructor(user: User) {...}

  generateUserProfileBadge() {...}

  getDisplayName() {...}

  updateUsername(newUsername: string) {...}

  deleteProfile() {...}
}
```

"Every blank line tells you: new concept starts here. You scan instead of reading every line, navigate to any section in a glance."

### Vertical Density Within Concepts

Inside a function, let density show what belongs together. Group related lines into three distinct blocks:

```js
generateUserProfileBadge() {
  // Data extraction (dense group)
  const { firstName, lastName, role, joinDate } = this.user;
  const currentYear = new Date().getFullYear();

  // Business logic (dense group)
  const yearsActive = currentYear - joinDate.getFullYear();
  const titlePrefix = yearsActive > 5 ? "Veteran" : "Member";
  const fullName = `${firstName} ${lastName}`;

  // Result
  return `[${titlePrefix} ${role}] - ${fullName}`;
}
```

Data extraction at the top, business logic in the middle, and the result at the end. Three distinct groups, each with a single clear purpose.

### Proper Indentation

Each scope level gets its own indent, and your code becomes a visual hierarchy you can navigate at a glance:

```typescript
class UserProfileService {
  private user: User;

  getDisplayName() {
    if (!this.user.isInitialized) {
      return this.user.defaultName;
    }
    return this.user.displayName;
  }

  updateUsername(newUsername: string) {
    this.user.username = newUsername;
    this.user.validate(newUsername);
    this.user.lastModified = now;
  }
}
```

---

## Key Takeaways

- **Vertical openness** (blank lines) separates concepts -- every blank line says "new concept starts here"
- **Vertical density** groups related lines together -- spacing everywhere disconnects, spacing nowhere blurs
- **Proper indentation** creates a visual hierarchy you can navigate at a glance
- Your brain processes groups far more easily than a wall of text
- Good formatting means your code **speaks before it's read**

## Source

Extracted from @s4.codes Instagram Reel on Clean Code principles, based on Robert C. Martin's "Clean Code".
