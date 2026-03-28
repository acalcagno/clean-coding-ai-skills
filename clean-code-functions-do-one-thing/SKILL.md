---
name: clean-code-functions-do-one-thing
description: Functions should do one thing and do it well. Test with two methods - cannot divide into labeled sections, cannot extract with a meaningful non-restatement name. One responsibility = one reason to change.
---

# Clean Code Functions: Do One Thing

## Core Principle

A function doing multiple things has:
- Multiple reasons to change
- Multiple reasons to break
- Multiple types of tests to write
- Multiple ways to confuse the next developer

**But a function that does one thing:**
- Has one reason to change
- One focused test
- One clear purpose
- Becomes a building block you can trust

---

## The Problem: Multiple Responsibilities

**Bad Example (Doing Too Much):**

```js
function processOrder(order) {
  // Validation
  if (!order.items || order.items.length === 0) {
    throw new Error("Empty order");
  }

  // Calculation
  let total = 0;
  for (const item of order.items) {
    total += item.price * item.quantity;
  }

  // Storage
  Database.save({
    orderId: order.id,
    total: total,
    status: "completed"
  });

  // Notification
  Mailer.send({
    to: order.customerEmail,
    subject: "Order Complete",
    body: `Total: $${total}`
  });
}
```

**Problems:**
- Mixes validation, calculation, storage, and notification
- Changes to any one concern force changes to this function
- Hard to test each concern in isolation
- Confusing to understand what the function's primary purpose is

---

## How to Know If a Function Does One Thing

### Test #1: Cannot Divide Into Sections

**If you can label your chunks with different names, each chunk is a separate responsibility.**

**Bad (Can Be Divided):**

```js
function processOrder(order) {
  // Validation
  ...
  ...
  ...
  // Calculation
  ...
  ...
  ...
  // Storage
  ...
  ...
  ...
  // Notification
  ...
  ...
  ...
}
```

The function clearly has four sections. These should be four different functions:

**Good (Cannot Be Divided Further):**

```js
function processOrder(order) {
  validateOrder(order);
  const total = calculateOrderTotal(order);
  saveOrder(order, total);
  notifyCustomer(order, total);
}
```

Now each helper function does one thing and cannot be meaningfully divided.

---

### Test #2: Cannot Extract With Meaningful Name

**A function doing more than one thing allows you to extract another function with a name that is NOT merely a restatement of its implementation.**

#### Example: File Upload

**Starting Point:**

```js
async function uploadFile(file, userId) {
  const filePath = buildFilePath(file, userId);

  if (file.size > MAX_SINGLE_UPLOAD_SIZE) {
    const uploadId =
      await Storage.initMultipartUpload(filePath);

    await uploadAllParts(file, uploadId);
    await Storage.completeMultipartUpload(uploadId);

    return {
      path: filePath,
      method: "multipart"
    };
  }

  await Storage.upload(filePath, file.buffer);
  return { path: filePath, method: "single" };
}
```

**Analysis:**
It decides whether to upload in multiple parts or as a single upload based on size.

Look at this part:

```js
const uploadId = await Storage.initMultipartUpload(filePath);
await uploadAllParts(file, uploadId);
await Storage.completeMultipartUpload(uploadId);
```

These lines are low-level details for multi-part uploading. That's a **separate concept** we can extract and name meaningfully.

---

#### First Extraction: Meaningful Names

```js
function uploadFile(file, userId) {
  const filePath = buildFilePath(file, userId);

  if (file.size > MAX_SINGLE_UPLOAD_SIZE) {
    return uploadFileInParts(file, filePath);
  }

  return uploadFileAsSinglePart(file, filePath);
}
```

Now the function reads more clearly. It makes a decision and delegates the details.

---

#### Testing Further: Can We Extract More?

**If we pull out the remaining logic:**

```js
function uploadFile(file, userId) {
  const filePath = buildFilePath(file, userId);

  return uploadBasedOnSize(file, filePath);
}
```

**What would we call it?** `uploadBasedOnSize`

**Problem:** That's just restating what the code already does. The extraction test fails.

**Conclusion:** This function is doing exactly one thing:

```js
function uploadFile(file, userId) {
  const filePath = buildFilePath(file, userId);

  if (file.size > MAX_SINGLE_UPLOAD_SIZE) {
    return uploadFileInParts(file, filePath);
  }

  return uploadFileAsSinglePart(file, filePath);
}
```

It decides the upload strategy based on file size. That's one responsibility.

---

## Two Tests for "Do One Thing"

### Test #1: Section Labels
- Can you divide the function into labeled sections?
- If yes → It's doing multiple things
- If no → Good sign it's doing one thing

### Test #2: Meaningful Extraction
- Can you extract code with a name that's NOT a restatement?
- If yes → It's doing multiple things
- If no → It's doing one thing

---

## Benefits of Single-Responsibility Functions

1. **One reason to change**: Only changes when that one responsibility changes
2. **Easier to test**: Test one behavior, not multiple concerns
3. **Easier to understand**: Clear, focused purpose
4. **Easier to reuse**: Building blocks with single, well-defined purposes
5. **Easier to maintain**: Changes are localized and predictable

---

## Key Principles

- **One thing = one level of abstraction**: Stay at the same conceptual level
- **Delegation, not implementation**: Orchestrate by calling other functions
- **Meaningful names emerge**: When you extract correctly, names become obvious
- **Trust your instincts**: If it feels like it's doing too much, it probably is

---

## Summary

Functions should do one thing and do it well. Use two tests to verify:
1. Can it be divided into labeled sections?
2. Can you extract with a meaningful (non-restatement) name?

If either test reveals multiple concerns, extract until each function has a single, clear responsibility. One responsibility means one reason to change, one focused test, and one clear purpose.
