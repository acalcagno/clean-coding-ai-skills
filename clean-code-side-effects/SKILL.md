---
name: clean-code-side-effects
description: Functions should do what their name promises, nothing more. Side effects make functions lie.
---

# Clean Code: Side Effects

## When to use this skill

When writing or reviewing functions that do more than their name implies. Apply when a function named "check" also modifies state, when a "get" function also sets properties, or when calling a function produces unexpected changes elsewhere in the system.

## Core Principle

When code does more than its name promises, that is when bugs find their way in. Side effects make functions lie, and lies become bugs. Let functions do one thing. Keep them honest.

## Anti-Pattern / Bad Examples

**checkPassword that secretly initializes a session:**

```javascript
function checkPassword(password) {
  if (password === storedPassword) {
    Session.initialize();
    return true;
  }
  return false;
}
```

"On the surface, this makes complete sense. If the password matches, starting the session feels like the obvious thing to do. But the function's name tells a different story. It promises to check, nothing more."

The real-world consequence: "What if your user is mid-session with items in their cart, and they decide to change their password? You confirm the current password by calling this function. It works. But it also re-initialises the session. Suddenly their cart is empty, their preference is reset. You just wanted to check something. Instead, you changed everything."

**Renaming is honest but still ugly:**

```javascript
function checkPasswordAndInitializeSession(password) {
  if (password === storedPassword) {
    Session.initialize();
    return true;
  }
  return false;
}
```

"Now the name is honest. But it's also ugly, and it still does two things."

## Good Pattern / Good Examples

**The better approach -- move the side effect out:**

```javascript
function checkPassword(password) {
  return password === storedPassword;
}

// Handle the session separately
if (checkPassword(currentPassword)) {
  Session.initialize();
}
```

"Let the function do one thing. Check the password. Then handle the session separately. Clear name, clear responsibility."

## Key Takeaways

- Side effects are hidden actions that a function performs beyond what its name promises
- When code does more than its name promises, that is when bugs find their way in
- Side effects can be subtle: initializing sessions, setting properties on classes, modifying global state
- Renaming to include the side effect makes the name honest but ugly, and the function still does two things
- The better approach: move the side effect out and let each function do one thing
- Side effects make functions lie, and lies become bugs -- keep it honest

## Source
Extracted from @s4.codes Instagram Reel on Clean Code principles, based on Robert C. Martin's "Clean Code".
