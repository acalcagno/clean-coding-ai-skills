---
name: clean-code-reduce-argument-count
description: Zero arguments is ideal; three or more signals you should wrap them in an object.
---

# Clean Code: Reduce Argument Count

## When to use this skill

When writing functions with three or more parameters. Apply whenever arguments pile up and you notice developers need to check documentation to remember parameter order.

## Core Principle

Arguments carry mental weight. More arguments lead to more confusion, more bugs, and more trips back to the documentation. Zero arguments is ideal. One is clear. Two is acceptable. Three is your signal to wrap them up.

## Anti-Pattern / Bad Examples

**Five arguments -- chaos:**

```javascript
saveUser(
  name,
  email,
  age,
  city,
  isPremium
)
```

Test cases explode with every addition. With two arguments like `moveTo(x, y)`, you get a 3x3 test matrix. With five arguments, each parameter multiplies the combinations: 5 -> 20 -> 100 -> 500 test cases.

"Each parameter is one more thing developers need to remember when they use your function."

## Good Pattern / Good Examples

**Step 1: Recognize the signal.** When arguments pile up, they are actually telling you something -- they want to become an object.

**Step 2: Group the related ones together and give that grouping a name.**

```javascript
saveUser({
  name,
  email,
  age,
  city,
  isPremium
})
```

**Step 3: Pass the idea instead of the pieces.**

```javascript
saveUser(user)
```

## Key Takeaways

- Zero arguments: nothing to remember, nothing to mess up -- the ideal function call
- Two arguments: order starts to matter, test cases multiply to cover combinations
- Five arguments: chaos -- test cases explode with every addition
- Arguments carry mental weight; more arguments lead to more confusion and bugs
- When arguments pile up, they want to become an object
- Group related arguments, give the grouping a name, pass the idea instead of the pieces
- Zero is ideal, one is clear, two is acceptable, three is your signal to wrap them up

## Source
Extracted from @s4.codes Instagram Reel on Clean Code principles, based on Robert C. Martin's "Clean Code".
