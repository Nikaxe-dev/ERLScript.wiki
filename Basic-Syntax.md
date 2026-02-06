ANYTHING not mentioned here is the same as luau.

## Tables
In ERLScript tables only have one difference to lua. They do not support `:` methods. That's it.

## `:` Functions
In ERLScript `:` functions are used with `.` instead.

## Variables
Instead of `local`, ERLScript uses the `var` keyword.

Eg. `var person = {name = "Sam", age = 22}`

## If statements
ERLScript if statements work more like javaScript, with curly brace syntax & parenthesis surrounding the condition.
ERLScript still uses `elseif` instead of `else if` for the statements though.
Example if statement syntax:
```lua
if (condition) {
    print("CONDITION!")
} elseif (other_condition) {
    print("OTHER CONDITION!")
} else {
    print("NO CONDITION!")
}
```
If statements can also be written inside functions, allowing for easy ternary operators: `print(if (condition) {0} else {1})`

## While loops & For loops
Keeping with the theme of javascript + lua, while & for loops also use the curlybrace syntax.

Although, for loops work differently from both languages.
For loops use two pairs of parenthesizes and one pair of curly braces for the code block.
The first pair is for the loop parameters, while the second contains the object or function (I'll get to that in a second) to iterate over.

For loop example (the default table iterator provides a third argument, `index` because it can iterate over any kind of table):
```lua
for (name, value, index) ({32, 56, 11, 21, 10}) {
    print(name, value, index)
}
```
For loops also support custom-made iterator functions, with an example of the default table iterator function implemented in ERLScript here:
```lua
function tableIterator(tableQuery) {
	var entries = table.entries(tableQuery)
	var index = 0

	return function () {
		index += 1
		if (index <= table.len(entries)) {
			var entry = entries[index]
			var tableEntity = tableQuery[entry]
			return {entry, tableEntity, index}
		}
	}
}

for (name, value, index) (tableIterator({32,56,11,21,10})) {
	print(name, value, index)
}
```
Because the language doesn't support functions returning tuples, a table is used in here instead.
By default the language supports these types for iterating over by default.
* number - provides `index`, loops over the provided number amount of times.
* table - provides (`name`, `value`, `index`), loops over the tables entries.
* string - provides (`index`, `character`), loops over the strings characters.

While loop example:
```lua
var index = 0
while (index <= 50) {
    print(index)
}
```

The break statement also allows you to return something along with it, allowing for stuff like this to work: `print(while(true) {break 'BROKEN!'})`