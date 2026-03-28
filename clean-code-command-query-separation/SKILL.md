---
name: clean-code-command-query-separation
description: Commands change state, queries return answers. A function should do one or the other, never both.
---

# Clean Code: Command Query Separation

## When to use this skill

When a function both changes state and returns a value used in a condition. Apply when you see patterns like `if (set("role", "admin"))` where it is unclear whether the return value indicates success, prior existence, or something else.

## Core Principle

Functions should either command an action (change state) or query information (return answers), never both. When you mix actions with questions, you cannot safely use the function -- calling it just to check something accidentally changes your data.

## Anti-Pattern / Bad Examples

**A function that sets and checks at the same time:**

```javascript
if (set("role", "admin")) {
}
```

"We know it sets the attribute value, but what is it actually checking? Is it checking if the update was successful or if the attribute already existed? You can't really tell without digging into the implementation."

The implementation reveals the dual responsibility:

```javascript
function set(attribute, value) {
  const existed =
    data[attribute] !== undefined;
  data[attribute] = value;
  return existed;
}
```

"This function is doing two jobs. It's commanding an action, setting the attribute, and it's querying the status, checking if it existed."

**Renaming reveals but does not solve the problem:**

```javascript
setAndCheckIfExists("role", "admin")
```

"Suddenly the name reveals the real issue."

## Good Pattern / Good Examples

**Split them up. attributeExists answers the question. setAttribute performs the action.**

```javascript
if (!attributeExists("role")) {
  setAttribute("role", "admin");
}
```

"Now, read the code. It flows like a conversation. Does it exist? No. Then set it."

## Key Takeaways

- Commands change state; queries return answers -- keep them separate
- A function that both changes state and returns a value creates ambiguity
- Calling a mixed function just to check something accidentally changes your data
- Split combined functions into a query (to ask) and a command (to act)
- Separated code flows like a conversation: "Does it exist? No. Then set it."
- This is a major code smell when you see a setter used inside an `if` condition

## Source
Extracted from @s4.codes Instagram Reel on Clean Code principles, based on Robert C. Martin's "Clean Code".
