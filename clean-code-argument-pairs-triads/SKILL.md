---
name: clean-code-argument-pairs-triads
description: Pairs work when naturally cohesive; triads demand caution. Use names to encode argument order.
---

# Clean Code: Argument Pairs and Triads

## When to use this skill

When designing functions with two or three arguments. Apply when argument ordering is ambiguous, when two unrelated concepts are forced into the same call, or when function names do not clarify what the arguments represent.

## Core Principle

Some pairs belong together naturally (like coordinates). But unrelated arguments forced into the same call create ordering confusion. Triads demand extra caution -- avoid them where you can. When you cannot, ensure the arguments have a rigid, natural ordering that readers already expect. Use function names to encode argument meaning and order.

## Anti-Pattern / Bad Examples

**Unrelated pair -- which one is first?**

```javascript
sendEmail(message, smtp)
```

"Here, we have two unrelated concepts forced into the same call. Which one is first? You have to check every time."

**Confusing triad -- which is the expected value?**

```javascript
assertEquals(
  "should be active",
  "active",
  "pending"
)
```

"Which one is the expected value? They all look valid. Now look at the parameters. The message comes first. This specific trap catches developers off guard constantly."

**Unclear function name:**

```javascript
parse(data)
```

"What does this function pass? You can't tell from the call."

## Good Pattern / Good Examples

**Fix unrelated pairs: make one of them the owner.**

```javascript
smtp.sendEmail(message)
```

"Don't pass them as peers. Make one of them the owner. Now the relationship is clear."

**Use the noun in the name -- now it reads like a sentence:**

```javascript
parseJson(data)
```

"The function is the action. The argument is the thing it acts on."

**Encode the order into the name:**

```javascript
setMarginTRBL(16, 8, 16, 8)
```

"Top, right, bottom, left. Encode the order into the name, and it becomes its own documentation."

## Key Takeaways

- Some pairs, like coordinates, act as two halves of one idea -- they belong together
- Unrelated pairs create ordering confusion; make one argument the owner (use method calls)
- Triads demand extra caution -- avoid them where you can
- When triads are necessary, ensure arguments have a rigid, natural ordering readers expect
- Clarity is not just about the count -- it is about the name
- Add the noun to make calls read like sentences: `parseJson(data)` instead of `parse(data)`
- Encode argument order into function names: `setMarginTRBL(16, 8, 16, 8)`
- Arguments should guide readers, not confuse them -- make them clear, obvious, and readable

## Source
Extracted from @s4.codes Instagram Reel on Clean Code principles, based on Robert C. Martin's "Clean Code".
