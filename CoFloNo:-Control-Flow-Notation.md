**CoFloNo** is a generic pseudocode grammar intended to express the structure of a program in a relatively compact form, to be both human-readable and machine-readable, without imposing defined semantics. It can be thought of as a text-based data format in the vein of JSON, YAML and XML, but one designed specifically to describe program code.

## Core Syntax Elements

### Program

A program consists of zero, one or more expressions separated by semicolons `;`. If there is at least one expression, there may also be a final semicolon at the end.

### Expression

An expression is a literal, operation or scoop block.

### Literal

Literals are enclosed in `` ` ``backticks`` ` ``. A backtick character is escaped with a double backtick ``` `` ```.

### Operation

An operation consists of a literal followed by an open parenthesis `(` followed by zero, one or more expressions separated by commas `,` followed by a close parenthesis `)`.

### Scoop Block

A scoop block is a literal followed by one or more iterations of the following:
- An open brace `{` followed by zero, one or more expressions separated by semicolons `;`, followed by a close brace `}`

## Syntax Sugar Level 1

### Infix Operators

- Sugar: ``(expression) `operator` (expression)``
- Core Syntax: `` `operator`(expression, expression) ``
- ***Note:*** Both operands **must** be parenthesized.

### Scoop Clause

- Sugar:

        if { expression } {
          ...
        }
        else if { expression } {
          ...
        }
        else {
          ...
        }

- Core Syntax:

        if { expression } {
          ...
        } {
          else {
            if { expression } {
               ...
            } {
              else {
                ...
              }
            }
          }
        }

- Grammar: `<literal> ( <scoop> | <literal> )* <scoop>`

### Scoop Label

- Sugar: `label {one}: ...; label {two}: ...;`
- Core Syntax: `label {one} { ...; label {two} { ...; } }`
- **Note:** The implicit scoop following the `:` continues until either the end of the enclosing scoop, or the program.
