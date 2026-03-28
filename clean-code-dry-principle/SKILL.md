---
name: clean-code-dry-principle
description: Don't Repeat Yourself. Every piece of knowledge must have a single, unambiguous, authoritative representation within a system.
---

# Clean Code: The DRY Principle

## When to use this skill

Apply when you notice duplicated logic across functions, classes, or modules. Use during code reviews when the same pattern (fetch, validate, transform) appears in multiple places with only minor variations like a URL or config value.

## Core Principle

**"Duplication may be the root of all evil in software."** Every innovation since the subroutine has fought the same battle: write once, not twice.

The DRY principle states: **every piece of knowledge must have a single, unambiguous, authoritative representation within a system.** One truth. One place.

We normalize databases to eliminate redundant data. We use inheritance to concentrate shared logic in base classes. We build components so we can reuse them everywhere.

---

## Anti-Pattern: Duplicated API Functions

```js
async function getUsers() {
    const res = await fetch('/api/users');
    if (!res.ok) throw new Error();
    return res.json();
}

async function getPosts() {
    const res = await fetch('/api/posts');
    if (!res.ok) throw new Error();
    return res.json();
}
```

These two functions look solid, right? Now imagine adding a timeout to 20 of them. Updating them all is hectic, but even worse -- if you miss just one, you're left with a silent bug waiting to crash your app.

```js
async function getUsers() {
    const res = await fetch('/api/users', {
        timeout: 5000
    });
    if (!res.ok) throw new Error();
    return res.json();
}

async function getPosts() {
    // Oops — timeout missing here!
    const res = await fetch('/api/posts');
    if (!res.ok) throw new Error();
    return res.json();
}
```

**Problems:**
- Every change must be applied N times
- Missing one update creates a silent, hard-to-find bug
- Maintenance cost grows linearly with duplication

---

## Good Pattern: Extract Shared Logic

Instead of repeating yourself, extract it. One function handles fetching, error checking, and yes, the timeout.

```js
async function fetchData(endpoint, timeout = 5000) {
    const res = await fetch(endpoint, {
        timeout
    });
    if (!res.ok) throw new Error('Failed');
    return res.json();
}

// Usage
async function getUsers() {
    return fetchData('/api/users');
}

async function getPosts() {
    return fetchData('/api/posts');
}
```

Now `getUsers` and `getPosts` just call it with their endpoint. Need to change the timeout? One place. Done.

---

## Example: Inheritance Eliminates Duplication

**Bad -- duplicated shared methods:**

```js
class Dog {
    eat() { }
    poop() { }
    bark() { }
}

class Cat {
    eat() { }
    poop() { }
    meow() { }
}
```

**Good -- shared logic in base class:**

```js
class Animal {
    eat() { }
    poop() { }
}

class Dog extends Animal {
    bark() { }
}

class Cat extends Animal {
    meow() { }
}
```

---

## Key Takeaways

- Duplication is the root of all evil in software
- If you copy-paste logic, you are creating a future bug
- Extract shared behavior into a single function, class, or module
- One change should require editing one place, not twenty
- Every piece of knowledge must have a single, unambiguous, authoritative representation within a system
- DRY applies to logic, data (database normalization), and UI (components)

## Source

Extracted from @s4.codes Instagram Reel on Clean Code principles, based on Robert C. Martin's "Clean Code".
