Frames are Gogh's built-in functions.

Symbol|Arity|Function|Note
------|-----|--------|----
` `|0|No-op
`¤`|0|Empty the stack.
`¦`|2|Swap the top two stack elements.
`©`|1|Copy the `n`th-from-top stack element.|Needs at least `n+1` elements on the stack. `n` defaults to `0` if the top stack element is not an integer.
`®`|3|Rotate the top 3 stack elements leftward.
`×`|1|Discard the top stack element.
`÷`|1|Duplicate the top stack element.
`«`|1|Rotate the stack `n` elements leftward.|`n` defaults to 1 if the top stack element is not an integer.
`»`|1|Rotate the stack `n` elements rightward.|`n` defaults to 1 if the top stack element is not an integer.
`s`|1|Convert the top stack element to a string.
`n`|1|Convert the top stack element to a number.|Distinction between decimal and integer is made internally.
`a`|1|Convert the top stack element to an array.
`+`|2|Add the top two stack elements.