Import the library
```python
from custCLI import CLI, Command, Parameter, DataType
```

Create a function
```python
# Function that prints the first param
def printString(params):
    print(params[0])
```

Then create a command
```python
# A Command object that holds info about the command
command1 = Command(
    name= "printString",
    description= "A command that prints a string to the terminal",
    function= printString,
    params= [
        Parameter(
            name= "String",
            description= "The string to print",
            dataType= DataType.STRING
        )
    ]
)
```

Create a CLI and add all commands you want to use
```python
# A CLI object that hold info about the CLI
myCLI = CLI(
    CLIname= "ExampleCLI",
    CLIdescription= "A CLI you can use as template",
    commands= [command1]
)
```

Use the CLI by continuesly looping `newCommand()`
```python
# Start the CLI
myCLI.printHeader()
while True:
    myCLI.newCommand()
```


```