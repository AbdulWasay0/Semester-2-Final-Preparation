# Semester 2 · C++ Object-Oriented Programming

Revision examples covering class design, operator overloading, inheritance and templates. The active example implements a fixed-capacity stack and demonstrates last-in, first-out order.

[Open Final.cpp](Sem%202%20Final/Final.cpp) · [Visual Studio solution](Sem%202%20Final/Final.sln)

## Run the stack example

Open the solution in Visual Studio with C++ support, then press **Ctrl + F5**. The active `main` creates a `Stacks<int>` object and pushes `11`, `22` and `33`.

```text
1: 33
2: 22
3: 11
```

The constructor starts `top` at −1. Each push increments the index before storing a value. Each pop returns the current element and then decrements the index. Both operations take constant time.

## Explore the other exercises

Earlier blocks in the source are commented out. Search for `operator++` to compare prefix and postfix operators, `Shape` to explore derived classes, or `Base1` and `Base2` to study multiple inheritance. Copy one complete example into a separate translation unit to avoid duplicate `main` definitions.

## Boundary conditions

The demonstration uses exactly three pushes and three pops. The current push guard permits an extra write when the stack is full, and an empty pop has no return value. Keep the provided sequence for the demo. A useful extension is to handle both conditions explicitly and test them with a fourth push and a fourth pop.
