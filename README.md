# Code-Smells

CMPM-121 Assignment on code smells

## Authors

- Kajol Prasad

## Chosen Code Smells

1. Data Clumps
2. Global Data

## Data Clumps

### Introduction

- What it is: A Data Clump is a group of data items that keep showing up together in multiple places, such as fields in several classes, grouped parameters, or declared variables. A simple test of deleting one of the values to see if the others make sense on their own can be used to identify a Data Clump.

- How it arises:
  - Incremental growth of parameters can create a need for a parameter object, but this need goes unnoticed with each small addition. Check if parameter lists should be converted into an object with each addition.
  - Programmers use primitive data types (strings, ints, etc) instead of small domain types. These primitive data types should be grouped together if they are related.

- Why is it a problem?:
  - Methods that take a long list of parameters can be confusing to understand and be easy to break, with even one call with a swapped parameter list resulting in an error, or the logic error going unnoticed.
  - This can result in another smell--Shotgun Surgery; for example, adding one field means editing every signature/constructor/call that carries the clump.
  - Data Clumps fumble the opportunity for code to mirror a real concept/object, making it less understandable. Grouping data within an object also gives space to behavior that belongs to that idea, which can otherwise end up within other unrelated classes (Feature Envy).

### Prevention and Refactoring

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

### Code Examples Across Languages
