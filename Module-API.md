# MODULE:
## METHODS:
### `runTime(settings: runTimeSettings)`  -> `runTime`
Creates a new runTime, which allows you to execute code.
### `runTimeSettings()` -> `runTimeSettings`
Returns a new table of settings for the runTime to use.

# RUNTIME:
## METHODS:
### `execute(code: string)` -> `value<any>`
Executes some ERLScript code.
### `runTimeError(errorType: errorType, ...string)` -> `string`
Errors with a type and description.
### `runTimeWarn(errorType: errorType, ...string)` -> `string`
Warns with a type and description.
### `setGlobalScopeVariables()`: `nil`

## PROPERTIES:
### `environment`: `environment`
The global environment, which contains all built in variables and functions. (including variables like nil, true, & false)
### `keywords`: `{string}`
A list of identifiers the lexer makes keywords instead.
### `settings`: `runTimeSettings`

### `lexer`: `lexer`
### `parser`: `parser`
### `executor`: `executor`