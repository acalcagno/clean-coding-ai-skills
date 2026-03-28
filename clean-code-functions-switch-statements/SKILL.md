---
name: clean-code-functions-switch-statements
description: Switch statements do N things, violating clean function principles. Bury them in factories and use polymorphism. The switch creates objects once; after that, polymorphism handles dispatch.
---

# Clean Code Functions: Switch Statements

## Core Principle

By their very nature, **switch statements do "N" things**.

That's a problem because **clean functions should do one thing**.

---

## The Problem: Repeated Switches

### The Initial Switch

```js
function calculatePay(employee) {
  switch (employee.type) {
    case 'fullTime':
      return employee.salary / 12;
    case 'partTime':
      return employee.hours * employee.rate;
    case 'contractor':
      return employee.hours * employee.contractRate;
  }
}
```

**Problems:**
- Function does N things (one per case)
- Violates Single Responsibility Principle
- But this is just the beginning...

---

### The Real Problem: Switch Duplication

We're switching on employee type to calculate pay, but we also have to switch on type for:

**Benefits:**

```js
function getBenefits(employee) {
  switch (employee.type) {
    case 'fullTime':
      return fullTimeBenefits;
    case 'partTime':
      return partTimeBenefits;
    case 'contractor':
      return contractorBenefits;
  }
}
```

**Scheduling:**

```js
function getSchedule(employee) {
  switch (employee.type) {
    case 'fullTime':
      return fullTimeSchedule;
    case 'partTime':
      return partTimeSchedule;
    case 'contractor':
      return contractorSchedule;
  }
}
```

**Reporting:**

```js
function generateReport(employee) {
  switch (employee.type) {
    case 'fullTime':
      return fullTimeReport;
    case 'partTime':
      return partTimeReport;
    case 'contractor':
      return contractorReport;
  }
}
```

**The same switch copied everywhere.**

---

### The Maintenance Nightmare

**Now imagine a new employee type.**

You'd have to:
1. Hunt through every function
2. Find every switch
3. Add a new case to each one

This is:
- Error-prone (easy to miss one)
- Tedious and repetitive
- Violates DRY (Don't Repeat Yourself)
- Hard to maintain

---

## The Solution: Polymorphism

### Step 1: Create an Interface

Each employee type implements the same interface:

```typescript
interface Employee {
  calculatePay(): number;
  getBenefits(): Benefits;
  getSchedule(): Schedule;
  generateReport(): Report;
}
```

---

### Step 2: Bury the Switch in a Factory

**The switch lives here—and ONLY here:**

```typescript
class EmployeeFactory {
  // The switch creates the object. Nothing more.
  create(type: string, data): Employee {
    switch (type) {
      case 'fullTime':
        return new FullTimeEmployee(data);
      case 'partTime':
        return new PartTimeEmployee(data);
      case 'contractor':
        return new Contractor(data);
      default:
        throw new Error(`Unknown employee type: ${type}`);
    }
  }
}
```

**Key Points:**
- Switch appears exactly once
- Only responsible for object creation
- All type-specific behavior is in the classes

---

### Step 3: Implement Classes with Polymorphism

**Full-Time Employee:**

```typescript
class FullTimeEmployee implements Employee {
  calculatePay() {
    return this.salary / 12;
  }

  getBenefits() {
    return this.benefits;
  }

  getSchedule() {
    return this.fullTimeSchedule;
  }

  generateReport() {
    return this.fullTimeReport;
  }
}
```

**Contractor:**

```typescript
class Contractor implements Employee {
  calculatePay() {
    return this.hours * this.rate;
  }

  getBenefits() {
    return this.contractBenefits;
  }

  getSchedule() {
    return this.contractSchedule;
  }

  generateReport() {
    return this.contractReport;
  }
}
```

**Part-Time Employee:**

```typescript
class PartTimeEmployee implements Employee {
  calculatePay() {
    return this.hours * this.rate;
  }

  getBenefits() {
    return this.partTimeBenefits;
  }

  getSchedule() {
    return this.partTimeSchedule;
  }

  generateReport() {
    return this.partTimeReport;
  }
}
```

**Each object already knows what to do.**

---

### Step 4: Use Polymorphism, Not Switches

**After creation, switches disappear:**

```typescript
const contractor = factory.create('contractor', data);

// No switch needed anymore
contractor.calculatePay();
contractor.getBenefits();
contractor.getSchedule();
```

Polymorphism handles the dispatch automatically.

---

## Clean Functions Result

**This keeps functions clean:**

```typescript
function processPayroll(employee: Employee) {
  const pay = employee.calculatePay();
  deposit(pay);
}
```

**Benefits:**
- One call, one responsibility
- The way functions should be
- No switch statements in sight
- Easy to add new employee types

---

## Adding New Types

**Before (with switches everywhere):**
1. Find all switch statements
2. Add new case to each one
3. Hope you didn't miss any
4. Test everything again

**After (with polymorphism):**
1. Add one line to factory
2. Create new class implementing interface
3. Done—all functions work automatically

```typescript
class EmployeeFactory {
  create(type: string, data): Employee {
    switch (type) {
      case 'fullTime':
        return new FullTimeEmployee(data);
      case 'partTime':
        return new PartTimeEmployee(data);
      case 'contractor':
        return new Contractor(data);
      case 'intern':  // ← Only change needed
        return new Intern(data);
    }
  }
}

class Intern implements Employee {
  calculatePay() { return 0; }
  getBenefits() { return this.internBenefits; }
  getSchedule() { return this.internSchedule; }
  generateReport() { return this.internReport; }
}
```

---

## Rules for Switch Statements

1. **Bury in factories**: Switch statements should appear in factory classes
2. **Create objects only**: Factory's job is creation, nothing more
3. **Use polymorphism**: After creation, let objects handle their own behavior
4. **Appear once**: The switch should exist in exactly one place
5. **Interface compliance**: All created objects must implement the same interface

---

## When This Pattern Applies

Use this pattern when:
- You have a type field that determines behavior
- The same switch appears in multiple places
- You need to perform different operations based on type
- New types will be added over time

Don't overcomplicate simple cases:
- One-off switch that won't repeat
- Simple configuration switches
- Truly trivial type checking

---

## Benefits

- **Single Responsibility**: Each class handles one employee type
- **Open/Closed Principle**: Open for extension (add types), closed for modification
- **DRY**: Switch logic exists in exactly one place
- **Easy to extend**: Adding types is simple and safe
- **Clean functions**: Functions call methods, not switch on types
- **Type safety**: Interface ensures all types implement required methods

---

## Summary

Switch statements inherently do N things. Bury them in factories that create polymorphic objects. The switch appears once, creates the right object, then disappears. After that, polymorphism handles dispatch. Functions stay clean: one call, one responsibility.
