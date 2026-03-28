---
name: clean-code-functions-short
description: Functions should be small - ideally 5-10 lines. Extract logic into well-named helper functions. Blocks inside if/else/while should be one line. Short functions tell a story without demanding mental effort.
---

# Clean Code Functions: Short

## Core Principle

Reading functions should not feel like a mental workout.

**The problem:** Long functions bury your logic under layers of noise.

---

## The Problem: Long Functions

**Bad Example (Long Function):**

```js
function processOrder(order) {
  const inventory =
    Database.getItems(order.itemIds);

  for (const item of inventory) {
    if (item.stock < order.reqQty)
      throw new Error("Out of stock");
  }

  let subtotal = 0;
  for (const item of order.items)
    subtotal += item.price;

  const discount = (subtotal > 100) ? 20 : 0;
  const tax = (subtotal - discount) * 0.08;
  const finalBill = subtotal - discount + tax;

  try {
    Stripe.charges.create({
      amount: finalBill * 100,
      source: order.paymentToken
    });
  } catch (e) {
    throw new Error("Payment Failed");
  }

  Mailer.send({
    to: order.customerEmail,
    subject: "Order Confirmed",
    body: "Your total: " + finalBill
  });
}
```

**Problems:**
- Mixes multiple concerns: validation, calculation, payment, email
- Requires reading implementation details to understand flow
- Hard to test individual pieces
- The more a function tries to do, the harder it is to see what's actually happening

---

## Rule #1: Functions Should Be Small

**Better Example (Extracted Functions):**

```js
function processOrder(order) {
  validateStockAvailability(order);

  const subtotal = calculateSubtotal(order.items);
  const discount = calculateDiscount(subtotal);
  const tax = calculateTax(subtotal, discount);
  const finalBill = subtotal - discount + tax;

  executeStripeCharge(order.token, finalBill);
  sendConfirmationEmail(order.customerEmail, finalBill);
}
```

**Benefits:**
- Each step is clearly named
- Reader understands the flow without reading implementation
- Each extracted function can be tested independently

---

## Rule #2: They Should Be Smaller Than That

**Best Example (Maximum Abstraction):**

```js
function processOrder(order) {
  validateStockAvailability(order);
  const finalBill = calculateTotalBill(order);
  executeStripeCharge(order.token, finalBill);
  sendConfirmationEmail(order.customerEmail, finalBill);
}
```

**Benefits:**
- Reads like natural language
- High-level story without implementation details
- Extremely easy to understand and maintain

---

## Example: File Upload

### Original (Too Long)

```js
function uploadFile(file, userId) {
  const filePath =
    "uploads/" + userId + "/" + file.name;

  if (file.size > MAX_SINGLE_UPLOAD_SIZE) {
    const totalChunks =
      Math.ceil(file.size / CHUNK_SIZE);
    const uploadId =
      Storage.initMultipartUpload(filePath);

    for (let i = 0; i < totalChunks; i++) {
      const start = i * CHUNK_SIZE;
      const end =
        Math.min(start + CHUNK_SIZE, file.size);
      const chunk = file.buffer.slice(start, end);
      Storage.uploadPart(uploadId, i, chunk);
    }

    Storage.completeMultipartUpload(uploadId);
    return { path: filePath, method: "multipart" };
  } else {
    Storage.upload(filePath, file.buffer);
    return { path: filePath, method: "single" };
  }
}
```

**Problems:**
- Mixes high-level logic with low-level details
- Need explanation to understand what it does
- Heavy loop logic buried inside
- Multiple levels of abstraction mixed together

### Step 1: Extract Low-Level Details

Hide implementation details behind clear function names:

```js
function uploadFile(file, userId) {
  const filePath = buildFilePath(file, userId);

  if (file.size > MAX_SINGLE_UPLOAD_SIZE) {
    const totalChunks = calculateTotalChunks(file.size);
    const uploadId = Storage.initMultipartUpload(filePath);

    // Still has the heavy loop...
    for (let i = 0; i < totalChunks; i++) {
      const start = i * CHUNK_SIZE;
      const end = Math.min(start + CHUNK_SIZE, file.size);
      const chunk = file.buffer.slice(start, end);
      Storage.uploadPart(uploadId, i, chunk);
    }

    Storage.completeMultipartUpload(uploadId);
    return { path: filePath, method: "multipart" };
  } else {
    Storage.upload(filePath, file.buffer);
    return { path: filePath, method: "single" };
  }
}
```

### Step 2: Extract the Heavy Loop

Move the complex loop into `uploadAllParts()`:

```js
function uploadFile(file, userId) {
  const filePath = buildFilePath(file, userId);

  if (file.size > MAX_SINGLE_UPLOAD_SIZE) {
    const uploadId = Storage.initMultipartUpload(filePath);

    uploadAllParts(file, uploadId);
    Storage.completeMultipartUpload(uploadId);

    return { path: filePath, method: "multipart" };
  } else {
    Storage.upload(filePath, file.buffer);
    return { path: filePath, method: "single" };
  }
}
```

### Step 3: One Line Per Block

**Blocks inside if/else/while/for should be one line long** (typically a function call).

This achieves two things:
1. The function stays short
2. The extracted code gets a descriptive name

```js
function uploadFile(file, userId) {
  const filePath = buildFilePath(file, userId);

  if (file.size > MAX_SINGLE_UPLOAD_SIZE) {
    return uploadFileInParts(file, filePath);
  } else {
    return uploadFileAsSinglePart(file, filePath);
  }
}
```

**Benefits:**
- Your reader understands **what** the code does
- Without getting bogged down in **how** it does it
- The function no longer demands effort
- It simply tells a story

---

## Key Principles

1. **Functions should be small** - Ideally 5-10 lines
2. **They should be smaller than that** - Extract until it reads like prose
3. **One line per block** - If/else/while blocks should contain single function calls
4. **Hide implementation behind names** - Low-level details go into helper functions
5. **Tell a story** - Readers should understand without mental effort

---

## Guidelines

- **Maximum function length**: 5-10 lines (aim for even shorter)
- **One level of abstraction per function**: Don't mix high-level logic with low-level details
- **Descriptive names**: Extracted functions should clearly explain what they do
- **Easy to read top to bottom**: Like reading a newspaper article

---

## Summary

Short functions are easy to understand, test, and maintain. Extract logic into well-named helper functions that hide implementation details. Your code should tell a story that requires no mental effort to follow.

**Remember:** If a function requires explanation, it's too long. Make it smaller.
