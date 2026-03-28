---
name: clean-code-messy-first-draft
description: Clean code is not written on the first try. Write messy first, then refactor with tests as your safety net.
---

# Clean Code: The Messy First Draft

## When to use this skill

Apply every time you write new code. Accept that your first draft will be messy, but commit to refactoring it before calling it done. Use when you feel paralyzed trying to write "perfect" code from the start.

## Core Principle

**"Nobody writes clean code on the first try."** Writing code is like writing an essay -- we get our thoughts down first, messy and disorganized. And that is completely fine, as long as we have tests covering all of it so we can refactor with confidence.

**Clean code is not written. It is rewritten.**

---

## Anti-Pattern: The Messy First Draft (Before Refactoring)

```js
function updateA(id, title, description, author, duration) {
    // ... long messy implementation
    // nested loops, unclear logic
    // duplicated patterns
}

function updateC(id, title, description, instructor, duration) {
    // ... nearly identical messy implementation
    // same nested loops, same unclear logic
}
```

**Characteristics of the first draft:**
- Nested loops
- Names that mean nothing (e.g., `updateA`)
- Long argument lists
- Duplicated code everywhere

---

## Good Pattern: Iterative Refactoring

After writing tests that cover the messy code, refactor iteration by iteration:

**Step 1 -- Split functions and find better names:**

```js
function updateAudiobook(audiobook) {
    return updateContent('/audiobooks', audiobook);
}

function updateCourse(course) {
    return updateContent('/courses', course);
}
```

**Step 2 -- Extract shared logic and eliminate duplication:**

```js
function updateContent(path, content) {
    // Single place for shared update logic
    // validates, transforms, persists
}
```

Iteration by iteration, the code starts following every rule: small functions, one thing per function, meaningful names, no duplication.

---

## The Refactoring Process

1. **Write it messy** -- get your thoughts down, make it work
2. **Write tests** -- cover all the behavior so you can refactor with confidence
3. **Split functions** -- break large functions into smaller, focused ones
4. **Find better names** -- replace meaningless names with intention-revealing ones
5. **Eliminate duplication** -- extract shared logic into reusable functions
6. **Repeat** -- iteration by iteration until the code follows every rule

---

## Key Takeaways

- Nobody writes clean code on the first try -- and that is completely fine
- Writing code is like writing an essay: get your thoughts down first, then refine
- Tests are your safety net -- without them, refactoring is gambling
- Split functions, find better names, eliminate duplication
- Clean code is not written, it is rewritten
- The first draft is not the final product; the refactoring process is where quality emerges

## Source

Extracted from @s4.codes Instagram Reel on Clean Code principles, based on Robert C. Martin's "Clean Code".
