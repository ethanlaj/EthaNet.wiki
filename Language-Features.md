### General Syntax
- Braces `{` and `}` are used to group multiple statements into a single code block. This is common in conditional statements, loops, and function definitions, where a specific action or series of actions need to be executed together. The opening brace `{` indicates the start of a block, and the closing brace `}` signifies its end.
- Semicolons `;` are used to mark the end of a statement. This allows the interpreter to understand where one statement ends and the next begins, which is crucial for correctly parsing and executing the code. All statements require a terminating semicolon.

### Defining Variables
To define a variable, you can use the keyword `ethan` followed by the identifier, an equal sign, and the value.
```
ethan x = 5;
```

### Modifying Variables
To modify a variable, simply use the identifier followed by an equal sign, then the new value.
```
ethan x = 5;
x = 10;
```

### Strings
Strings can be single quoted or double quoted.
```
ethan x = "Hello World";
ethan y = 'Hello World';
```

### Comments
To comment something in the code, use a double forward-slash at the beginning of the comment.
```
// This is a comment
```

### Booleans
In many programming languages, boolean values are represented by 1 and 0, where 1 stands for true and 0 stands for false. For EthaNet, this convention is slightly adapted: 1 signifies `yes`, and 0 denotes `no`.
```
if (yes) {
  // Do something
} else if (no) {
  // Do something else
}
```

### Handling `null` and `undefined`
- The `null` value indicates the absence of a value or a "nothing" value. It is used to represent a deliberate non-value and is assigned by the programmer to signify that a variable intentionally does not point to any object or value.
```
ethan noValue = null;
```
- `undefined`, on the other hand, signifies that a variable has been declared but has not yet been assigned a value. If you declare a variable without initializing it, its value is undefined.
```
ethan uninitialized;
// At this point, uninitialized is undefined
```
Comparing `null` and `undefined`
```
if (variable == null) {
  // variable is explicitly null
}

if (variable == undefined) {
  // variable is undefined
}
```

### Math Operators
You can use the following characters to perform calculations: `+`, `-`, `*`, `/`
```
1 + 2; // 3
1 - 2; // -1
1 * 5; // 5
7 / 7; // 1
```
There is also a modulus operator `%` to get the remainder of dividing a number by another:
```
7 % 7; // 0
9 % 7; // 2
```
You can use parentheses to alter the default order of operations and ensure that a specific set of operations is evaluated with higher priority.
```
8 * 5 + 4; // 44
8 * (5 + 4); // 72
```
Operations can be performed on variables and stored inside of them.
```
ethan x = 5;
ethan y = 2;
ethan z = x + y;

z = x + y;       // z is now 7
ethan w = z * 2; // z is now 14
```
To increment or decrement a variable, you can use the `++` or `--` operators.
```
ethan x = 10;
x++; // 11
x--; // 10
```
To confuse other developers, you can use the `+-` or `-+` operators.
```
ethan x = 10;
x+-; // 10
x-+; // 10
```

### Equality Operators
The equality operators include `==`, `!=`, `<`, `<=`, `>`, `>=`
- Equal or not equal:
```
ethan x = 10;
ethan y = 10;
ethan z = 12;

x == 10; // yes
x == y;  // yes
x == z;  // no
x != 10; // no
x != z;  // yes
```
- Less than, greater than:
```
ethan x = 10;
ethan y = 10;
ethan z = 12;

x > 9;   // yes
x < 9;   // no
x > y;   // no
x < y;   // no
x >= y;  // yes
x <= y;  // yes
x > z;   // no
x < z;   // yes
```

### Logical Operators
The logical operators include `&&`, `||`, `!`
- And (&&)
```
ethan x = 3;
ethan y = 4;

x == 3 && y == 4; // yes
x == 3 && y == 3; // no
x == 4 && y == 4; // no
```
- Or (||)
```
ethan x = 3;
ethan y = 4;

x == 3 || y == 4; // yes
x == 3 || y == 3; // yes
x == 4 || y == 4; // yes
x == 4 || y == 3; // no
```
- Not (!)
```
ethan x = no;
ethan y = !x; // y is yes
ethan z = !y; // z is no
```

### Conditionals
- These include `if`, `else if` and `else` statements.
```
ethan x = 10;
ethan y = 11;
ethan z = 12;

if (x == y) {
  // do something
} else if (x == z) {
  // do something else
} else {
  // do something else
}
```

### Loops
Loops allow you to execute a block of code multiple times, which is useful for tasks that require repetition. EthaNet supports two primary types of loops: for loops and while loops.

- For Loops
The `for` loop is used to iterate over a sequence of numbers or elements within a range. It is defined with a starting point, a condition for continuing the loop, and an increment/decrement expression.
```
for (ethan i = 0; i < 5; i++) {
  // Code to execute during each iteration
}
```

- While Loops
The while loop continues to execute a block of code as long as the specified condition remains true.
```
ethan x = 5;
while (x > 0) {
  // Code to execute as long as x is greater than 0
  x--;
}
```

- Break: Exits the loop immediately, moving control to the statement following the loop block.
```
for (ethan i = 0; i < 10; i++) {
  if (i == 5) {
    break; // Exits the loop when i is 5
  }
  // Other operations
}
```
- Continue: Skips the remaining code in the current iteration and proceeds with the next iteration of the loop.
```
for (ethan i = 0; i < 10; i++) {
  if (i == 5) {
    continue; // Skips the current iteration when i is 5
  }
  // Operations to execute if i is not 5
}
```

### Functions
A function is defined using the laj keyword, followed by the function name and parentheses, which may include parameters. Functions allow for code reuse, making your programs more modular and easier to understand and maintain.
- Defining Functions
```
laj greet() {
  // Function body
  ethan message = "Hello, World!";
  // Print the message or return it
}
```
- Function Parameters
```
laj add(x, y) {
  // Returns the sum of x and y
  return x + y;
}
```
- Calling Functions
```
ethan sum = add(5, 7); // Calls the add function with 5 and 7 as arguments
```
- Recursion
```
laj factorial(n) {
  if (n == 0) {
    return 1;
  } else {
    return n * factorial(n - 1);
  }
}
```

### Arrays
Arrays are a way to store multiple values in a single variable. They are useful for keeping a collection of related data together, where each item in the array can be accessed by its index. Arrays are ordered, meaning each element has a numerical position in the list.
- To define an array in EthaNet, you simply declare a variable and assign it a list of values enclosed in square brackets []. Each element in the array can be of any type, including numbers, strings, or even other arrays.
```
ethan numbers = [1, 2, 3, 4, 5];
ethan colors = ["red", "green", "blue"];
ethan mixed = [1, "two", 3.14, "four"];
```
- You can access an element of an array by referring to its index. Arrays in EthaNet, like in most programming languages, are zero-indexed, which means the first element's index is 0.
```
ethan firstNumber = numbers[0]; // Accesses the first element, 1
ethan secondColor = colors[1]; // Accesses the second element, "green"
```
- Modifying an element in an array is straightforward. You simply use the index to access the element and assign it a new value.
```
numbers[2] = 10; // Changes the third element from 3 to 10
```
- The length of an array can be determined by accessing its `length` property.
```
ethan lengthOfNumbers = numbers.length; // The length of the numbers array
```
- Looping through arrays can be done using for loops or while loops. A common pattern is to use a for loop to iterate over each element by index.
```
for (ethan i = 0; i < colors.length; i++) {
  // Access each element as colors[i]
}
```



