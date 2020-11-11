Operator rules are commnads that are execute before/after the operator got executed

To create a rule, use `CustomOperators.AddRule`

| parameter name | type | default value | description |
| --- | --- | --- | --- |
| symbol | str | - | the symbol of the operator |
| apply | list of CustomOperators.Apply | - | specifies in what cases should the rule apply |
| command | str | - | the command to run |
| before | bool | True | if True, the command will run before the operator, otherwise after |

**CustomOperators.Apply**

An enumeration of cases where a rule can apply

| value | description |
| --- | --- |
| Left | Only left operand is present |
| Right | Only right operand is present |
| Both | There's an operand on both sides |

For ex. if you want the rule to apply when there's either an operand on the right side, or on both sides, use `[CustomOperators.Apply.Right, CustomOperators.Apply.Both]`

**Command format**

The command string is formatted in a way that `{0}` represents the left, `{1}` represents the right operand (empty string if doesn't exist)

## Example

**Increment operator (++):**

```py
#Module.py

x = 4
print("Before increment: ", x++)
print("After increment: ", x)
print("New increment: ", ++x)
```

```py
#__main__.py
#__main__.py

import CustomOperators

@CustomOperators.Operator("++")
def Power(base: int):
	return base
CustomOperators.AddRule("++", [CustomOperators.Apply.Left], "{0}+=1", False)
CustomOperators.AddRule("++", [CustomOperators.Apply.Right], "{1}+=1")

CustomOperators.ImportModule("Module")

"""
Output:
Before increment:  4
After increment:  5
New increment:  6
"""
```