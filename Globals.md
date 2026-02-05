## `VERSION`
The ERLScript version currently running.

## `print(...: string)` -> `string`
## `warn(...: string)` -> `string`
## `error(...: string)` -> `string`

## `math`:
[Look at the luau math library](https://create.roblox.com/docs/reference/engine/libraries/math)

## `iterator`:
### `table(tableQuery: anyTable) -> function() -> (name, value, index)`
### `string(stringQuery) -> function() -> (index, character)`
### `number(numberQuery) -> function() -> (index)`

## `table`:
### `clear(tableQuery) -> table`
Sets every value in the table to nil.
### `clone(tableQuery) -> table`
Shallow clones the table.
### `concat(tableQuery, sep: string, i: number) -> string`
Joins every member of the table together with the separator `sep`, starting from `i`.
### `find(haystack, needle: any, init: number) -> any | nil`
Finds a member of the table with the key of `needle`, starting from init.
### `insert(tableQuery, value: any, position: number | nil)`
Inserts an element at `position` (defaults to the end of the table).
### `parameters(fun: (...: any) -> any, tableQuery, ...: string)`
Runs the function with the arguments being `tableQuery`, plus any additional arguments passed in to the function.
### `entries(tableQuery) -> {string}`
Returns all entries in the table, including array indexes & keys.
### `len(tableQuery) -> number`
Returns the length of the table.

## `true`: `boolean`
## `false`: `boolean`
## `nil`: `nil`