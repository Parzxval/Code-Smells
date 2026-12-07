# Code-Smells

CMPM-121 Assignment on code smells

## Authors

- Kajol Prasad

## Chosen Code Smells

a. Data Clumps
b. Global Data

## a. Data Clumps

### a. Introduction

- What it is: A Data Clump is a group of data items that keep showing up together in multiple places, such as fields in several classes, grouped parameters, or declared variables. A simple test of deleting one of the values to see if the others make sense on their own can be used to identify a Data Clump.

- How it arises:
  - Incremental growth of parameters can create a need for a parameter object, but this need goes unnoticed with each small addition. Check if parameter lists should be converted into an object with each addition.
  - Programmers use primitive data types (strings, ints, etc) instead of small domain types. These primitive data types should be grouped together if they are related.

- Why is it a problem?:
  - Methods that take a long list of parameters can be confusing to understand and be easy to break, with even one call with a swapped parameter list resulting in an error, or the logic error going unnoticed.
  - This can result in another smell--Shotgun Surgery; for example, adding one field means editing every signature/constructor/call that carries the clump.
  - Data Clumps fumble the opportunity for code to mirror a real concept/object, making it less understandable. Grouping data within an object also gives space to behavior that belongs to that idea, which can otherwise end up within other unrelated classes (Feature Envy).

### a. Prevention and Refactoring

- Prevention:
  - When the same two to three parameters appear together in a second signature, stop and group them together.
  - Pay attention to lint flags, which often call out long parameter lists.
  - Model code conceptually before anything else. Planning can show a programmer what objects/classes are needed in the grander scheme.

- Refactoring Techniques (in reference to Martin Fowler):
  1. Extract Class: When the clump lives as fields inside one or more classes, move the fields into a new class and replace them with one field of that type.
  2. Introduce Parameter Object: When a clump travels as parameters, replace the parameter group with a single object.
  3. Preserve Whole Object: When callers pull values out of an object only to pass them on, pass the whole object instead of it's parts.
  4. Move Function: When logic that uses the clump sits in other classes, move that behavior into the new type where it belongs.
  5. Combine Functions into Class: When several free functions all take the same clump, group the functions with the data they share.

### a. Code Examples Across Languages

#### C++

```cpp
// Before: x, y, w, h have to be repeated everywhere together
void drawRect(int x, int y, int w, int h);
bool contains(int x, int y, int w, int h, int px, int py);

// After: behavior moved onto one type
// Refactoring: Introduce Parameter Object + Move Function
struct Rect {
    int x, y, w, h;
    bool contains(int px, int py) const {
        return px >= x && px < x + w && py >= y && py < y + h;
    }
};
void drawRect(const Rect& r);
```

#### JavaScript

```javascript
// Before: amount and currency are always passed as a pair
function addPrices(a, aCur, b, bCur) {
  if (aCur !== bCur) {
    throw new Error("currency mismatch");
  }
  return a + b;
}

// After: Creating a money class enforces the rule itself
// Refactoring: Extract Class + Move Function
// This also prevents enforcement logic having to be repeated for every use
class Money {
  constructor(amount, currency) { Object.assign(this, { amount, currency }); Object.freeze(this); }
  add(other) {
    if (other.currency !== this.currency) {
        throw new Error("currency mismatch");
    }
    return new Money(this.amount + other.amount, this.currency);
  }
}
```

## b. Global Data

### b. Introduction

- What it is: Global data is a state of data that can be changed from anywhere in the codebase. In addition to global variables, it covers (not limited to) module-level variables in Python, top-level let in JS/TS modules, public static mutable fields and static classes in C# and Java, and process-wide states such as passed-around environment variables.

- How it arises:
  - Having to encapsulate data and create calls can result in a one-line global declaration and initialization taking precedence due to convenience.
  - Certain behaviors, such as counters, utilize a global state as the quickest way to share state between calls.
  - Code that began as a script can keep it's top-level state even after it grows into an application.

- Why is it a problem?:
  - A change in one module can cause breaks in another one. The bug report may not be as accurate when dealing with global data.
  - A function's dependencies are best understood through it's parameter list, and any unlisted dependencies on global data can result in errors and misunderstandings.
  - Finding every reader and writer of a global can mean searching the whole codebase, which is another code smell itself (Shotgun Surgery).

### b. Prevention and Refactoring

- Prevention:
  - Load configuration once into a frozen object or state, since read-only global data is far less harmful.
  - Plan your code; this can often times show how a lone variable can be housed within a class/function due to it's relation at a later time.
  - Set strict linter rules to flag and prevent pushes when non-read-only global data is detected.

- Refactoring Techniques (in reference to Martin Fowler):
  1. Encapsulate Variable: Wrap the global data in getter/setter functions so every access goes through one place, making it easier for the programmer to log, validate, and change (without needing Shotgun Surgery).
  2. Encapsulate Record: Replace a global mutable dict/record with an object that controls it's own updates.
  3. Change Reference To Value: Turn shared mutable data into immutable values and give callers their own copies.
  4. Move Function: Pull the behavior that reads or writes  the data next to it, shrinking it's reach.
  5. Change Function Declaration: Add the global data as as an explicit parameter within a function that would originally have it as a hidden dependency.
  6. Split Variable: Separate one global variable used into distinct, narrower variables.

### b. Code Examples Across Languages

#### C\#

```csharp
// Before: mutable static state that can be changed by any class
public static class AppConfig
{
    public static decimal TaxRate = 0.08m;
}

public class Invoice
{
    public decimal Total(decimal subtotal) => subtotal * (1 + AppConfig.TaxRate);
}

// After
// Refactoring: Encapsulate Variable + Change Function Declaration (Add Parameter)
// TaxRate is now an immutable value, and Invoice receives it through its constructor.
public sealed record TaxPolicy(decimal Rate);

public class Invoice
{
    private readonly TaxPolicy _tax;
    public Invoice(TaxPolicy tax) =>_tax = tax;

    public decimal Total(decimal subtotal) => subtotal * (1 + _tax.Rate);
}
```

#### TypeScript

```typescript
// Before: an exported mutable counter that can be altered by any module
export let requestCount = 0;
export function handleRequest() { requestCount++; }

// After
// Refactoring: Encapsulate Variable
// The count is private to a class; changes go through one method and readers get a read-only value.
export class RequestCounter {
  private count = 0;
  increment(): void { this.count++; }
  get value(): number { return this.count; }
}

export function handleRequest(counter: RequestCounter) {
  counter.increment();
}
```
