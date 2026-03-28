---
name: clean-code-bury-the-switch
description: Bury switch statements in factories and use polymorphism to handle dispatch cleanly.
---

# Clean Code: Bury the Switch

## When to use this skill

When you find switch statements on a type field repeated across multiple functions (calculatePay, getBenefits, getSchedule, generateReport). Apply when adding a new case requires hunting through every function to update every switch.

## Core Principle

By their very nature, switch statements do N things. Clean functions should do one thing. The solution is to use polymorphism: bury the switch in a factory that creates the right object, then let polymorphism handle the dispatch.

## Anti-Pattern / Bad Examples

Switching on employee type to calculate pay -- and then duplicating the same switch for every other operation:

```javascript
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

function generateReport(employee) {
  switch (employee.type) {
    case 'fullTime': ...
    case 'partTime': ...
    case 'contractor': ...
  }
}

function getBenefits(employee) {
  switch (employee.type) {
    case 'fullTime': ...
    case 'partTime': ...
    case 'contractor': ...
  }
}
```

"The same switch copied everywhere. Now imagine adding a new employee type. You'd have to hunt through every function, find every switch, and add a new case to each one."

## Good Pattern / Good Examples

**Step 1: Create an interface that each employee type implements.**

**Step 2: Bury the switch in a factory.**

```javascript
class EmployeeFactory {
  // The switch lives here--and ONLY here
  create(type: string, data): Employee {
    switch (type) {
      case 'fullTime':
        return new FullTimeEmployee(data);
      case 'partTime':
        return new PartTimeEmployee(data);
      case 'contractor':
        return new Contractor(data);
    }
  }
}
```

**Step 3: Each class implements its own logic.**

```javascript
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
}
```

**Step 4: After creation, switches disappear.**

```javascript
const contractor = factory.create('contractor', data);

// No switch needed anymore
contractor.calculatePay();
contractor.getBenefits();
contractor.getSchedule();
```

**Clean caller function:**

```javascript
function processPayroll(e: Employee) {
  const pay = e.calculatePay();
  deposit(pay);
}
```

"One call, one responsibility. The way functions should be."

## Key Takeaways

- Switch statements do N things by nature, violating the "do one thing" principle
- The same switch copied everywhere creates a maintenance nightmare when adding new types
- Use polymorphism: create an interface that each type implements
- Bury the switch in a factory -- it creates the object, nothing more
- After creation, switches disappear; polymorphism handles the dispatch
- Each object already knows what to do -- one call, one responsibility

## Source
Extracted from @s4.codes Instagram Reel on Clean Code principles, based on Robert C. Martin's "Clean Code".
