Frames are Gogh's built-in functions.

### Types

Notation|Function|Note
--------|--------|----
`""`|A string literal.|All strings match the regular expression `"[^"]+"`.
`0-9`|Parts of an integer literal.
`.`|Part of a float.|A float will match the regular expression `(\d+)?\.([\d.]+)?`. A single decimal will evaluate to `0`, while `1...5` will evaluate to `1.005`.
`{}`|A code block.|Blocks match the regular expression `{[^}]+}`.
`“”`|A comment.|Comments match the regular expression `“[^”]+”`.

### I/O Operations
Symbol|Arity|Function|Note
------|-----|--------|----
`¡`|1|Output the TOS and exit the program.
`'`|1|Output the TOS.
`Ƥ`|1|Print the TOS.|Includes a trailing newline.

### Stack Operations

Symbol|Arity|Function|Note
------|-----|--------|----
` `|0|No-op
`¤`|0|Empty the stack.
`$`|0|Reverse the stack.
`¦`|2|Swap the TOS and STOS.
`©`|1|Copy the `n`th-from-top stack element.|Needs at least `n+1` elements on the stack. `n` defaults to `0` if the TOS is not an integer.
`¢`|1|Push the top `n` stack elements back to the stack.|Needs at least `n` elements on the stack. `n` defaults to `1` if the TOS is not an integer.
`®`|3|Rotate the top 3 stack elements leftward.
`×`|1|Discard the TOS.
`÷`|1|Duplicate the TOS.
`«`|1|Rotate the stack `n` elements leftward.|`n` defaults to 1 if the TOS is not an integer.
`»`|1|Rotate the stack `n` elements rightward.|`n` defaults to 1 if the TOS is not an integer.
`þ`|0|Wrap the stack in an array, leaving that array solely on the stack.

### Control Operations

Symbol|Arity|Function|Note
------|-----|--------|----
`?`|2|Constructive if-statement.|Reads: `if STOS: pass, else: pop tos`
`¿`|2|Destructive if-statement.|Reads: `if STOS: pop STOS, else: pop TOS & STOS`
`!`|1|Logical not.
`x`|1|Execute the TOS.|The TOS must be a code block.
`ẋ`|2|Execute the TOS as a new program, with the STOS as the input.|The TOS must be a code block.
`:`|2|Conditional execution|Reads: `if TOS: exec STOS, else pass`. Arguments must be supplied as `Code, Object`.
`@`|3|Conditional execution.|Reads: `if TOS: exec TTOS, else: exec STOS`. Arguments must be supplied as `Code, Code, Object`.

### Conversion Operations

Symbol|Arity|Function|Note
------|-----|--------|----
`s`|1|Convert the TOS to a string.
`n`|1|Convert the TOS to a number.|Distinction between decimal and integer is made internally.
`a`|1|Convert the TOS to an array.|If the TOS is an integer. This will make a range `[0, TOS)`.

### Arithmetic Operations
Works on all types unless noted otherwise.

Symbol|Arity|Function|Note
------|-----|--------|----
`+`|2|Add the TOS to the STOS.
`-`|2|Subtract the TOS from the STOS.
`*`|2|Multiply the STOS by the TOS.
`/`|2|Divide the STOS by the TOS.
`%`|2|Modulo the STOS by the TOS.
`^`|1|Negate the TOS.
`<`|2|Push whether the STOS is less than the TOS.
`>`|2|Push whether the STOS is greater than the TOS.
`=`|2|Push whether the STOS is equal to the TOS.
`p`|2|Push the STOS to the power of the TOS.|Defaults to 2, if the TOS is not a number.
`r`|2|Push the TOSth root of the STOS.|Defaults to 2, if the TOS is not a number.
`e`|1|Push the primality of the TOS.
`²`|1|Square the TOS.
`³`|1|Cube the TOS.

### Array Operations
Works on all types unless noted otherwise.

Symbol|Arity|Function|Note
------|-----|--------|----
`R`|1|Reverse the TOS.
`S`|2|Split the STOS at the TOS.
`J`|2|Join the STOS with the TOS as the delimiter.
`D`|1|Dump the TOS to the stack.
`G`|1|Push a range of 1 to the TOS (inclusive).
`E`|2|Push a range of the STOS to the TOS (exclusive).
`T`|1|Sort the TOS.|Works on strings and arrays.
`P`|2|Prepend the STOS to the TOS.
`æ`|1|Push whether every element in the TOS is truthy.
`Æ`|1|Push whether any element in the TOS is truthy.

### Loops

Symbol|Arity|Function|Note
------|-----|--------|----
`Ø`|0|Infinitely loop all code before this operator.
`m`|2|Map the TOS to the STOS.
`Q`|2|Find the `nth` element where the executed code block returns true.

### Pre-initialized Variables

Symbol|Function|Note
------|--------|----
`°`|Pushes two zeroes to the stack.
`¹`|Pushes two ones to the stack.

# Various Operations

Symbol|Arity|Function|Note
------|-----|--------|----
`F`|1|Push an array of the first `n` fibonacci numbers.