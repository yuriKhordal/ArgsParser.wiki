Represents a command-line option/flag.

# Constructor
Initializes a new argument.
```python
ArgOption()
```

# Properties
## short
The short version of the option. String

## long
The long version of the option. String

## valuesRequired
The amount of values required by the option. ArgValsEnum.

# Methods
## setShort
Set the short version of the option.
```python
setShort(short: str) -> ArgOption
```
`short`: The short version of the option.

## setLong
Set the long version of the option.
```python
setLong(long: str) -> ArgOption
```
`long`: The long version of the option.

## setValuesRequired
Set the amount of values required by the option.
```python
setValuesRequired(required: ArgValsEnum) -> ArgOption
```
`required`: The amount of values required by the option.