##### Scope in python follows this order:

Python scoping is easier and little different than other programming languages

1. Search the local scope
2. Search the scope of any enclosing functions
3. Search the global scope
4. Search the built-ins

**Notice** that if and other looping/branching constructs are not listed - only classes, functions, and modules provide scope in Python, so anything declared in an if block has the same scope as anything decleared outside the block

``` python
if condition:           # variables in if scope are considered local
  x = 'something'
else:
  x = 'something else'
print(x)

>>> for i in range(3):  # variable in for loop is considered local
	print(i)
	avi = 'avi mehenwal'

	
0
1
2
>>> avi
'avi mehenwal'
>>> 
```