---
name: clean-code-expose-behavior-not-data
description: Expose what users can do with data, not how it is stored. Abstraction hides structure and exposes behavior.
---

# Clean Code: Expose Behavior, Not Data

## When to use this skill

Use when designing class interfaces, APIs, or data structures. Apply whenever you find yourself adding getters and setters for every private field, or when an interface reveals the internal storage format of its data.

## Core Principle

"Hiding implementation isn't about adding a layer of functions, it's about abstraction." Most developers make their variables private, then immediately add getters and setters for every one of them, which effectively makes them public again. The whole reason to keep variables private is the freedom to change how they're stored without breaking dependents. That freedom disappears the moment you expose the shape of the data. "Expose what users can do with the data, not how the data is stored."

---

## Anti-Pattern / Bad Examples

### Blindly Adding Getters and Setters

```java
public class Rectangle {
  private double width;
  private double height;

  public double getWidth() { return width; }
  public double getHeight() { return height; }
  public void setWidth(double w) { this.width = w; }
  public void setHeight(double h) { this.height = h; }
}

double area = rect.getWidth() * rect.getHeight();
```

**Problem:** The private fields are effectively public again. The caller knows the shape of the data (width and height). You cannot change the internal representation without breaking all callers.

### Concrete Classes That Expose Implementation

```java
public class Point {
  public double x;
  public double y;
}
```

This class stores a point as x and y (rectangular coordinates). Another class might store the same point as radius and theta (polar coordinates). Same point on the same plane, completely different representations. But both classes expose the implementation, not the functionality.

### Interface That Describes Fields, Not Behavior

```java
public interface Vehicle {
  public double getFuelTankCapacityInGallons();
  public double getGallonsOfGasoline();
}
```

**Problem:** The fields are hidden, but the methods still describe just the fields. You know it uses gallons and gasoline -- the implementation leaks through the interface.

---

## Good Pattern / Good Examples

### Abstract Interface That Hides Implementation

```java
public interface Point {
  double getX();
  double getY();
  void setCartesian(double x, double y);
  double getR();
  double getTheta();
  void setPolar(double r, double theta);
}
```

Abstract the implementation away and you can still get x and y or radius and theta, set Cartesian or polar. The caller manipulates the data without ever knowing how it's stored.

The interface can also set an **access policy**: you can read coordinates independently, but you must set them together as an atomic operation. Public fields have no way to enforce that.

```java
double x = point.getX();
double angle = point.getTheta();
```

### Behavior-Only Interface

```java
public interface Vehicle {
  double getPercentFuelRemaining();
}
```

This interface only exposes behavior -- percent fuel remaining. "We have no clue about the form of the data. Is it in gallons, liters, is it diesel, electric? None of that matters. The implementation is genuinely gone."

---

## Key Takeaways

- **Don't blindly add getters and setters** for every private field -- that effectively makes them public again
- The whole reason for private fields is the **freedom to change how data is stored** without breaking dependents
- "Hiding implementation isn't about adding a layer of functions, it's about **abstraction**"
- Abstract interfaces can enforce **access policies** (read independently, set atomically) that public fields cannot
- "Abstraction is not just about hiding fields, it's about **exposing behavior rather than structure**"
- Serious thought needs to go into how you represent an object's data -- expose what users **can do**, not how data is stored

## Source

Extracted from @s4.codes Instagram Reel on Clean Code principles, based on Robert C. Martin's "Clean Code".
