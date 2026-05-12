# Clean Code Functions: Argument Pairing and Ordering

## Part 3: Argument Pairing and Ordering

### Natural Pairs

Two arguments in a function aren't always a problem. Some pairs act as **two halves of an idea**:

```js
moveTo(x, y)
drawLine(startX, endX)
setPosition(x, y)
```

**They just belong together.** These are natural pairs that form a single concept.

---

### Unrelated Pairs: The Problem

But usually, pairs aren't created equal:

```js
sendEmail(message, smtp)
```

**Problems:**
- Two unrelated concepts forced into the same call
- Which one is first? User has to check every time (that's bad)
- No clear relationship between arguments
- Easy to swap by accident

#### The Fix: Make One the Owner

**Don't pass them as peers. Make one of them the owner:**

```js
smtp.sendEmail(message)
```

**Now the relationship is clear:**
- `smtp` is the context/owner
- `message` is what gets sent
- Order makes sense
- Hard to mess up

**Benefits:**
- Object-oriented relationship
- Self-documenting code
- Clear ownership hierarchy
- Natural ordering

---

### Three Arguments: The Confusion

**Things get much messier with three:**

```js
assertEquals(
  "should be active",
  "active",
  "pending"
)
```

**Which one is the expected value?** They all look valid.

Now look at the actual parameter names:

```js
assertEquals(
  message,
  expected,
  actual
)
```

**The message comes first.** This specific trap catches developers off guard constantly.

**Problems with Triads:**
- No natural ordering
- Easy to swap arguments
- Requires memorization
- Constant trips to documentation
- Common source of bugs

#### Triads: Use with Caution

**Avoid them where you can.** But when you can't, ensure the arguments have a **rigid natural order** that readers already expect:

```js
setRGB(red, green, blue)
```

**This works because:**
- RGB is a well-known standard
- Order is universal (always red, green, blue)
- No memorization needed
- Clear, expected pattern

**Other natural triads:**
```js
createDate(year, month, day)
setCoordinates(x, y, z)
drawRectangle(x, y, width, height)  // Actually 4, but follows convention
```

---

### Function Names as Documentation

Sometimes the clarity isn't about the count—**it's about the name.**

**What does this function parse?**

```js
parse(data)
```

**You can't tell from the call.**

Add the noun and now it reads like a sentence:

```js
parseJson(data)
parseXml(data)
parseCsv(data)
```

**The function is the action, the argument is the thing it acts on.**

**Benefits:**
- Self-documenting
- Reads like natural language
- No ambiguity
- Clear purpose

---

### Encoding Order in Names

**You can even use the name to solve ordering problems:**

```js
setMarginTRBL(16, 8, 16, 8)
```

**TRBL = Top, Right, Bottom, Left**

**Encoding the order into the name, and it becomes its own documentation.**

**Other examples:**

```js
setPaddingTRBL(top, right, bottom, left)
setRGBA(red, green, blue, alpha)
convertXYZ(x, y, z)
```

**Benefits:**
- Order is encoded in the name
- No memorization needed
- Self-documenting
- Hard to mess up

**Warning:** Only use this pattern when:
- The abbreviation is well-known (RGB, TRBL)
- Order is fixed and standard
- No better alternative exists

---

## Argument Ordering Guidelines

### 1. Natural Pairs Stay Together
```js
✅ moveTo(x, y)
✅ setSize(width, height)
```

### 2. Make One Argument the Owner
```js
❌ sendEmail(message, smtp)
✅ smtp.sendEmail(message)

❌ validateUser(validator, user)
✅ validator.validateUser(user)
```

### 3. Avoid Triads Unless Natural Order Exists
```js
✅ setRGB(red, green, blue)  // Natural order
❌ assertEquals(message, expected, actual)  // Confusing order
```

### 4. Use Descriptive Function Names
```js
❌ parse(data)
✅ parseJson(data)

❌ format(value)
✅ formatCurrency(value)
```

### 5. Encode Order in Names When Needed
```js
✅ setMarginTRBL(top, right, bottom, left)
✅ setRGBA(red, green, blue, alpha)
```

---

## The Mental Model Test

Ask yourself:
1. **Can I call this without checking the docs?**
   - If no → Improve naming or reduce arguments

2. **Is the order obvious?**
   - If no → Consider object ownership or name encoding

3. **Are the arguments related?**
   - If no → Consider making one the owner

4. **Would I remember this order tomorrow?**
   - If no → Refactor or encode order in name

---

## Key Principles (Complete)

- **Zero is ideal**: Nothing to remember, nothing to mess up
- **One is clear**: Single, obvious purpose (question, transform, or event)
- **Two is acceptable**: Natural pairs or owner/data relationships
- **Three is your signal**: Time to create an object (unless natural order exists)
- **More than three**: Definitely refactor
- **No flag arguments**: Split into separate functions
- **No output arguments**: Return values instead
- **Follow natural patterns**: Question, transform, or event
- **Make ownership clear**: Use object methods instead of peers
- **Use descriptive names**: Function name + argument should read like a sentence
- **Encode order when helpful**: setRGBA, setMarginTRBL for well-known patterns

---

---

## Summary

Two arguments are acceptable when they form natural pairs or owner/data relationships.
Three demands caution — avoid unless there's a rigid natural order (RGB, TRBL).
When arguments aren't equal, make one the owner: `smtp.sendEmail(message)` instead of `sendEmail(message, smtp)`.
Use function names as documentation: `parseJson(data)` instead of `parse(data)`.
Encode order in names when it helps: `setMarginTRBL(top, right, bottom, left)`.
