# ArgsParser
```Python
from argsparser import ArgsParser
```
Represents a parser of command line arguments.
# Constructor
Initialize a new arguments parser with no options.
```Python
ArgParser()
```
# Methods
## addOption
Add an option to the list of known options.
```Python
addOption(long: str, short: str = "", required: ArgValsEnum = ArgValsEnum.ONE) -> ArgsParser
```
param `long`: The long version of the option. Without `--`.  
param `short`: Optional. The short version of the option. Without `-`.  
param `required`: Optional. The amount of aditional arguments required by the option.  
## addFlag
Add a flag to the list of known options.
```Python
addFlag(long: str, short: str = None) -> ArgsParser
```
param `long`: The long version of the option. Without `--`.  
param `short`: Optional. The short version of the option. Without `-`.  
## parse
Parse the arguments of a command.
```Python
parse(*args: str) -> Tuple[dict, list]
```
param `args`: The arguments to parse.
return: A pair of a dictionary and a list. The dictionary is all the options paired with their respective additional arguments. The list is all the remaining arguments that don't belong to any option. The options in the dictionary are strings of the long version of the option.