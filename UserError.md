Represents an error in the input of a command.
```python
from argsparser import UserError
```

# Constructor
Initializes a new user error with a message.
```python
UserError(message: str)
```
`message`: The message of the error.

# Properties
## message
The message of the error. String.

# Static Methods
## wrongArgNumber
Generate a user error about an incorrect number of arguments.
```python
wrongArgNumber() -> UserError
```

## argsRequired
Generate a user error about a lack of arguments.
```python
argsRequired(opt: str) -> UserError
```
`opt`: The option that requires arguments.

## unknownSOpt
Generate a user error about an unknown short option.
```python
unknownSOpt(opt: str) -> UserError
```
`opt`: The unknown option.

## unknownLOpt
Generate a user error about an unknown long option.
```python
unknownLOpt(opt: str) -> UserError
```
`opt`: The unknown option.

## argOptMiddle
Generate a user error about a short option that requires arguments being
in the middle of an option group. Example: option `-dfn` where `-f` requires
an argument.
```python
argOptMiddle(opt: str, arg: str) -> UserError
```
`opt`: The option that was in the middle.  
`arg`: The entire argument.
