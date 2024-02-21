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

### Math Operators
You can use the following characters to perform calculations: `+`, `-`, `*`, `/`
```
1 + 2; // 3
1 - 2; // -1
1 * 5; // 5
7 / 7; // 1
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

### Logical Operators
The logical operators include `&&`, `||`, `!`