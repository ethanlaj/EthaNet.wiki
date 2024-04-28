The lexer generator used for this language is jison, which is also used for the parser. The lexer will take in code and convert it into a list of tokens. See the list of possible tokens below: 

### General Syntax
- STRING_LITERAL - "string" or 'string'
- VAR - `ethan`
- IDENTIFIER - Variable names
- ASSIGN - `=`
- NUMBER - 1, 2, 3.5, 400, 5, 6500, 7, 8, 900, etc.
- LBRACE - `{`
- RBRACE - `}`
- LPAREN - `(`
- RPAREN - `)`
- LBRACKET - `[`
- RBRACKET - `]`
- COMMA - `,`
- SEMI - `;`
- RETURN - `return`
- NULL - `null` - Deliberately empty
- UNDEFINED - `undefined` - Denotes an undefined value
- EOF - Denotes the end of the file
- INVALID - Denotes an invalid token

### Booleans
- TRUE - `yes`
- FALSE - `no`

### Conditional Statements
- IF - `if`
- ELSE - `else`

### Math Operators
- ADD - `+`
- ADDASSIGN - `+=`
- SUBTRACT - `-`
- SUBTRACTASSIGN - `-=`
- MULT - `*`
- MULTASSIGN - `*=`
- DIV - `/`
- DIVASSIGN - `/=`
- MOD - `%`
- MODASSIGN - `%=`
- INCREMENT - `++`
- DECREMENT - `--`

### Comparison Operators
- EQUAL - `==`
- NOTEQUAL - `!=`
- APPROXEQUAL - `~=`
- LESSTHAN - `<`
- LESSTHANEQUAL - `<=`
- GREATERTHAN - `>`
- GREATERTHANEQUAL - `>=`

### Logical Operators
- AND - `&&`
- OR - `||`
- NOT - `!`

### Loops
- FOR - `for`
- WHILE - `while`
- BREAK - `break`
- CONTINUE - `continue`

### Functions
- FUNCTION - `laj`