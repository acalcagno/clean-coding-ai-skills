---
name: clean-code-abstraction-levels
description: Functions should descend one abstraction layer at a time, reading like a top-down narrative.
---

# Clean Code: Abstraction Levels

## When to use this skill

When writing or reviewing functions that mix high-level intent with low-level implementation details. Apply when a function handles orchestration alongside raw API calls, database queries, or detailed computations.

## Core Principle

Code should read like a top-down narrative, descending one layer of abstraction at a time. Think of every function as a "TO paragraph" -- "To process an order, we validate stock, calculate the bill, charge the customer, and notify the warehouse." Each function describes its scope and points to the next.

## Anti-Pattern / Bad Examples

A function that is a "micro-manager" -- it handles everything at every level:

```javascript
function processOrder(order) {
  const inventory = Database.getItems(order.itemIds);
  for (const item of inventory) {
    if (item.stock < order.reqQty) throw new Error("Out of stock");
  }

  let subtotal = 0;
  for (const item of order.items) subtotal += item.price;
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

  fetch("https://warehouse.api/notify", {
    method: "POST",
    body: JSON.stringify({ orderId: order.id, items: order.items })
  });
}
```

"Should an order processor really know the raw syntax of Stripe's API?" This function validates stock, calculates the bill, handles payment, and notifies the warehouse -- all at different abstraction levels mixed together.

## Good Pattern / Good Examples

**High level -- pure intent (the CEO):**

```javascript
// TO process an order:
function processOrder(order) {
  validateStockAvailability(order);
  const finalBill = calculateTotalBill(order);
  executeStripeCharge(order.token, finalBill);
  notifyWarehouse(order);
}
```

"What remains is pure intent. The details are still there, just not here. Each one handled at its appropriate depth."

**One level deeper (the Manager):**

```javascript
// TO calculate the bill:
function calculateTotalBill(order) {
  const subtotal = sumItems(order.items);
  const discount = applyDiscount(subtotal);
  const tax = calculateTax(subtotal - discount);
  return subtotal - discount + tax;
}
```

"To calculate the bill, we sum the items, apply discounts, and add tax."

**The company analogy in code:**

```javascript
// CEO level - highest abstraction
function executeAnnualStrategy() {
  expandToEurope();
  optimizeSupplyChain();
}

// Manager level - breaks big goals into smaller ones
function expandToEurope() {
  hireRegionalTeam();
  secureOfficeSpace();
  establishLocalPartnerships();
}

// Specialist level - handles real execution
function filterQualifiedApplicants(applicants) {
  const qualified = [];
  for (const applicant of applicants) {
    if (applicant.experience >= 3) {
      qualified.push(applicant);
    }
  }
  return qualified;
}
```

## Key Takeaways

- Functions are the first line of organisation in any programme; they fail when roles get blurred
- Code should read like a top-down narrative, descending one layer of abstraction at a time
- Think of every function as a "TO paragraph" that describes its scope and points to the next
- Delegate details to lower-level functions -- what remains at each level is pure intent
- When you need the details, you dive deeper -- each function handled at its appropriate depth
- Keep every function at its level, and the whole system stays clear

## Source
Extracted from @s4.codes Instagram Reel on Clean Code principles, based on Robert C. Martin's "Clean Code".
