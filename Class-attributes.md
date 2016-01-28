* Dynamically updating the class attributes updates all instances irrespective of time instantiated.
* Dynamic attributes added to instance are NOT passed to class.
* Attributes could me added/ modified/ deleted dynamically.
* `getattr()`, `delattr()`, `hasattr()`, `.__dict__`, `vars()`, `dir()`
 
``` python
>>> class P(object):
	pass

>>> P
<class '__main__.P'>
>>> P()
<__main__.P object at 0x10564d668>
>>> P.a
Traceback (most recent call last):
  File "<pyshell#62>", line 1, in <module>
    P.a
AttributeError: type object 'P' has no attribute 'a'
>>> P.a = 'avi'
>>> P.a
'avi'
>>> x = P()
>>> x.a
'avi'
>>> x.b
Traceback (most recent call last):
  File "<pyshell#67>", line 1, in <module>
    x.b
AttributeError: 'P' object has no attribute 'b'
>>> P.b = 'mehenwal'
>>> P.b
'mehenwal'
>>> x.b                                      # Dynamic Instance attribute updation
'mehenwal'
>>> x.c = 'kumar'
>>> C.c                                      # Instance attributes are not passed to class
Traceback (most recent call last):
  File "<pyshell#72>", line 1, in <module>
    C.c
AttributeError: type object 'C' has no attribute 'c'
>>> dir(P)
['__class__', '__delattr__', '__dict__', '__dir__', '__doc__', '__eq__', '__format__', '__ge__', '__getattribute__', '__gt__', '__hash__', '__init__', '__le__', '__lt__', '__module__', '__ne__', '__new__', '__reduce__', '__reduce_ex__', '__repr__', '__setattr__', '__sizeof__', '__str__', '__subclasshook__', '__weakref__', 'a', 'b']
>>> dir(x)
['__class__', '__delattr__', '__dict__', '__dir__', '__doc__', '__eq__', '__format__', '__ge__', '__getattribute__', '__gt__', '__hash__', '__init__', '__le__', '__lt__', '__module__', '__ne__', '__new__', '__reduce__', '__reduce_ex__', '__repr__', '__setattr__', '__sizeof__', '__str__', '__subclasshook__', '__weakref__', 'a', 'b', 'c']
>>> hasattr(C, 'c')
False
>>> hasattr(x, 'c')
True
>>> hasattr(C, 'b')
True
>>> hasattr(x, 'b')
True
>>> getattr(C, 'b')
'avi'
>>> getattr(x, 'b')
'mehenwal'
>>> 
```