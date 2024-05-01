# Ethanet System Functions

This module provides a set of functions that are widely applicable across various programming tasks in Ethanet. These functions cover printing, string manipulation, mathematical operations, and array handling.

## Available Functions

### `print(...args)`
Prints the given arguments to the console. It uses a custom format for boolean values and strings containing the word "ethan."

### `ethanify(str, delimiter = " ")`
Transforms each word in a string into "ethan", using the specified delimiter to split and join the string. Throws an error if the input is not a string.

### `isFizz(num)`
Returns `true` if the number is divisible by 3, otherwise `false`. Returns `false` if the input is not a number.

### `isBuzz(num)`
Returns `true` if the number is divisible by 5, otherwise `false`. Returns `false` if the input is not a number.

### `isFizzBuzz(num)`
Combines `isFizz` and `isBuzz` to check divisibility by both 3 and 5.

### `gcd(a, b)`
Calculates the greatest common divisor of two numbers using the Euclidean algorithm.

### `pow(base, exp)`
Returns the result of raising `base` to the power of `exp`. Throws an error if inputs are not numbers.

### `contains(arr, value)`
Checks if an array contains a specified value or array (deep comparison).

### `sum(arr)`
Calculates the sum of an array of numbers. Throws an error if any element is not a number.

### `average(arr)`
Calculates the average of an array of numbers. Throws an error if any element is not a number.

### `push(arr, value)`
Adds a value to the end of the array. Throws an error if the first argument is not an array.

### `remove(arr, value)`
Removes an element from an array based on deep equality comparison. Throws an error if the first argument is not an array.

### `findIndex(arr, value)`
Finds the index of a value in the array using deep equality comparison.

### `removeAtIndex(arr, index)`
Removes the element at the specified index from an array. Throws an error if the input is not an array or the index is not a number.

### `length(value)`
Returns the length of a string or an array. Throws an error if the input is neither.

### `reverse(value)`
Reverses a string or an array. Throws an error if the input is neither a string nor an array.

