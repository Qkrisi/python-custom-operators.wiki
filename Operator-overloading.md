You can specify operand types to overload the operator. When running an operator, if no matching overload is found, the program will try to run it without using any custom operators

**By default, the operator accepts inherited types too. To make it strictly only accept the given type, use `@CustomOperators.Operator(symbol, True)`**

Example:

```py
#Module.py

print("Overload with numbers: ", 4§5)
print("Overload with strings: ", "A"§"B")
```

```py
#__main__.py

import CustomOperators

@CustomOperators.Operator("§")
def Power(left: int, right: int):
    return left**right

@CustomOperators.Operator("§")
def AddStrings(left: str, right: str):
    return left+right

CustomOperators.ImportModule("Module")

"""
Output:
Overload with numbers:  1024
Overload with strings:  AB
"""
```