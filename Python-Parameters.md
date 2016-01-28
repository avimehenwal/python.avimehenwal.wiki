A **parameter** is the variable which is part of the method’s signature (method declaration). An **argument** is an expression used when calling the method.

##### Python Parameters:

1. Positional Parameters
2. Default Parameters
3. Named Parameters
4. Mandatory Parameters
5. Optional Parameters

``` python
>>> def add(x, y):
...     return x + y
>>> lst = [1,2]
>>> add(lst[0], lst[1]) # 1
3
>>> add(*lst) # 2
3

>>> dct = {'x': 1, 'y': 2}
>>> def bar(x, y):
...     return x + y
>>> bar(**dct)
3
```