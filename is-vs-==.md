##### Comparison Operators (Binary)

> For all built-in Python objects (like strings, lists, dicts, functions, etc.),

- `if x is y, then x==y` is `True`.
- This may **NOT** be true `if x==y then x is y`
- For comparing against `None`, `is None` is preferred over `== None`.
- `is` checks *Object identity* whereas `==` checks *value equality*

``` python
a = 19998989890
b = 19998989889 +1
>>> a is b
False
>>> a == b
True

>>> a = [1, 2, 3]
>>> b = a
>>> b is a 
True
>>> b == a
True
>>> b = a[:]
>>> b is a      # Just checks for object identity 
False
>>> b == a      # checks for value equality
True

>>> 1000 is 10**3
False
>>> 1000 == 10**3
True
```