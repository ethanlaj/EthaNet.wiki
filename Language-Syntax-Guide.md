This document is an expanded guide on the syntax of Ethanet, designed to support a wide range of programming constructs, including arithmetic operations, variable assignments, comparison and logical operations, decision-making constructs, and looping mechanisms.

## Basic Constructs

### Variable Declaration and Assignment

Variables are declared using the `ethan` keyword, and assignments are made using the `=` operator.

- Declaration: `ethan variableName = expression;`
- Assignment: `variableName = expression;`

### Arithmetic Operations

The language supports the following arithmetic operators: `+` (addition), `-` (subtraction), `*` (multiplication), `/` (division), and `%` (modulus). These can be used in expressions like so:

- `ethan result = 10 + 5;`
- `result = result * 2;`

### Comparison Operations

Comparison operators include `==` (equal to), `!=` (not equal to), `<` (less than), `<=` (less than or equal), `>` (greater than), and `>=` (greater than or equal). These are primarily used in conditional statements:

- `if (a == b) {...}`
- `while (a > 10) {...}`

### Logical Operations

Logical operations involve `&&` (logical AND), `||` (logical OR), and `!` (logical NOT). These operators are used to combine or negate boolean expressions:

- `if (a > 10 && b < 5) {...}`
- `if (!(a == b)) {...}`

## Decision-Making Constructs

### If-Else Statements

The language uses `if` and `else` for basic conditional logic:

```
if (condition) {
    // block of code to be executed if the condition is true
} else {
    // block of code to be executed if the condition is false
}
```

## Looping Constructs

### For Loops

For loops are declared with the `for` keyword. They are useful for iterating over a sequence like so:

```
for (ethan i = 0; i < 10; i = i++) {
    // block of code to be executed repeatedly
}
```

### While Loops

While loops run as long as a specified condition is true:

```
while (condition) {
    // block of code to be executed repeatedly
}
```

## Functions

Functions are defined using the `laj` keyword, allowing for code to be organized and reused:

```
laj functionName(parameters) {
    // block of code to be executed when the function is called
}
```

Function calls are made using the function's name followed by parentheses, optionally including arguments.

## Arrays

Arrays are defined like this:
```
laj arr = [1, 2, 3, 4, 5];
laj arr = ["str", 1, [1, 2], "lol", 2];
```

And elements can be accessed like this:
```
arr[0]; // accesses the first element in the array (0 indexed)
```