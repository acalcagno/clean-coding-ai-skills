---
name: clean-code-meaningful-distinctions
description: Different names must mean different things. Avoid noise words like Manager, Handler, Info, Data. Use role-based names that reveal actual responsibility.
---

# Clean Code: Make Meaningful Distinctions

## When to use this skill

Use when naming functions, parameters, or classes that share a common domain. Apply whenever you find yourself adding number suffixes (data1, data2) or generic words (Info, Data, Manager, Handler) to distinguish between similar names.

## Core Principle

If two things have different names, they must do different things. Your names must make meaningful distinctions. Meaningful distinctions eliminate ambiguity by ensuring names reflect actual differences in behavior or purpose.

---

## Anti-Pattern / Bad Examples

### Indistinguishable function names

```js
function getUser() {...}
function getUserInfo() {...}
function getUserData() {...}
```

**Problem:** Without reading the code inside, what's the difference between these three functions? You can't tell, and that's the problem. Every developer on your team stops, reads the implementation, and wastes five minutes just to make a choice.

### Number-series names (meaningless distinctions)

```js
function filterAndMap(data1, data2, data3) {
  const result = data1.filter(data2).map(data3);
  return result;
}
```

**Problem:** These numbers make every parameter look identical, even when they do completely different things. That's the definition of a meaningless distinction.

### Generic class suffixes

```js
class OrderManager {...}
class OrderHandler {...}
class OrderController {...}
class OrderProcessor {...}
```

**Problem:** If every class is a Manager or Handler, none of them are meaningfully distinct. These suffixes are just noise that developers add when they can't think of better names.

---

## Good Pattern / Good Examples

### Descriptive parameter names

```js
function filterAndMap(array, condition, transformation) {
  const result = array.filter(condition).map(transformation);
  return result;
}
```

**Benefit:** Clear descriptive names solve this instantly by revealing each parameter's actual role.

### Role-based class names

```js
class OrderValidator {...}
class OrderRepository {...}
class OrderNotifier {...}
class OrderCalculator {...}
```

**Benefit:** Specific role-based names instantly clarify what each class is responsible for.

---

## Key Takeaways

- If two things have different names, they must do different things
- Number suffixes (data1, data2, data3) are meaningless distinctions -- use descriptive names
- Generic suffixes (Manager, Handler, Controller, Processor) are noise -- use role-based names (Validator, Repository, Notifier, Calculator)
- Clear descriptive names reveal each parameter's actual role
- Meaningful distinctions make code easier to read, understand, and safely modify without confusion

## Source

Extracted from @s4.codes Instagram Reel on Clean Code principles (Make Meaningful Distinctions), based on Robert C. Martin's "Clean Code" Chapter 2.
