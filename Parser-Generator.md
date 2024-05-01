The parser generator used for this language is jison, which is also used for the lexer. The parser will take in the tokens and convert it into an abstract syntax tree to be used by the interpreter. See the grammar below.

```
<program> ::= <statement_list> 
            | <statement_list> EOF

<statement_list> ::= <statement> 
                   | <statement_list> <statement>

<statement> ::= <variable_declaration>
              | <assignment_statement>
              | <operator_assign_expression> SEMI
              | <if_statement>
              | <while_loop>
              | <for_loop>
              | <function_definition>
              | <return_statement>
              | <expression_statement>
              | <continue_statement>
              | <break_statement>

<array_elements> ::= <expression_list> 
                   | ε

<expression_list> ::= <expression>
                    | <expression_list> COMMA <expression>

<continue_statement> ::= CONTINUE SEMI

<break_statement> ::= BREAK SEMI

<variable_declaration> ::= VAR IDENTIFIER ASSIGN <expression> SEMI

<assignment_statement> ::= IDENTIFIER ASSIGN <expression> SEMI

<operator_assign_expression> ::= <add_assignment_statement>
                               | <subtract_assignment_statement>
                               | <multiply_assignment_statement>
                               | <divide_assignment_statement>
                               | <modassign_expression>

<return_statement> ::= RETURN <expression> SEMI

<expression_statement> ::= <expression> SEMI

<if_statement> ::= IF LPAREN <expression> RPAREN <block>
                 | IF LPAREN <expression> RPAREN <block> ELSE <block>
                 | IF LPAREN <expression> RPAREN <block> ELSE <if_statement>

<while_loop> ::= WHILE LPAREN <expression> RPAREN <block>

<for_loop> ::= FOR LPAREN <expression_statement> <expression_statement> <for_loop_update> RPAREN <block>
             | FOR LPAREN <variable_declaration> <expression_statement> <for_loop_update> RPAREN <block>

<for_loop_update> ::= <expression> 
                    | <operator_assign_expression>

<function_definition> ::= FUNCTION IDENTIFIER LPAREN <parameters> RPAREN <block>
                        | FUNCTION IDENTIFIER LPAREN RPAREN <block>

<parameters> ::= IDENTIFIER 
               | <parameters> COMMA IDENTIFIER

<block> ::= LBRACE <statement_list> RBRACE

<expression> ::= <logical_expression> 
               | <array_expression>

<array_expression> ::= LBRACKET <array_elements> RBRACKET

<logical_expression> ::= <logical_expression> AND <equality_expression>
                       | <logical_expression> OR <equality_expression>
                       | <equality_expression>

<equality_expression> ::= <equality_expression> EQUAL <relational_expression>
                        | <equality_expression> NOTEQUAL <relational_expression>
                        | <equality_expression> APPROXEQUAL <relational_expression>
                        | <relational_expression>

<relational_expression> ::= <relational_expression> LESSTHAN <additive_expression>
                          | <relational_expression> LESSTHANEQUAL <additive_expression>
                          | <relational_expression> GREATERTHAN <additive_expression>
                          | <relational_expression> GREATERTHANEQUAL <additive_expression>
                          | <additive_expression>

<additive_expression> ::= <additive_expression> ADD <term>
                        | <additive_expression> SUBTRACT <term>
                        | <term>

<term> ::= <term> MULT <factor>
         | <term> DIV <factor>
         | <term> MOD <factor>
         | <factor>

<factor> ::= LPAREN <expression> RPAREN
           | NUMBER
           | STRING_LITERAL
           | TRUE
           | FALSE
           | NULL
           | UNDEFINED
           | NOT <factor>
           | SUBTRACT <factor>
           | <function_call>
           | IDENTIFIER
           | <array_access>
           | <increment_expression>
           | <decrement_expression>

<increment_expression> ::= IDENTIFIER INCREMENT

<decrement_expression> ::= IDENTIFIER DECREMENT

<add_assignment_statement> ::= IDENTIFIER ADDASSIGN <expression>

<subtract_assignment_statement> ::= IDENTIFIER SUBTRACTASSIGN <expression>

<multiply_assignment_statement> ::= IDENTIFIER MULTASSIGN <expression>

<divide_assignment_statement> ::= IDENTIFIER DIVASSIGN <expression>

<modassign_expression> ::= IDENTIFIER MODASSIGN <expression>

<function_call> ::= IDENTIFIER LPAREN <arguments> RPAREN 
                  | IDENTIFIER LPAREN RPAREN

<arguments> ::= <expression> 
              | <arguments> COMMA <expression>

<array_access> ::= IDENTIFIER LBRACKET <expression> RBRACKET
                 | <array_access> LBRACKET <expression> RBRACKET
```