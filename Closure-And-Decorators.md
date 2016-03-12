* Closures returns another functions.
* Functions Are Objects too
* Python functions are **First Class Objects**
* Closures/generators remembers values in enclosing scopes regardless of whether those scopes are still present in memory.
* **@classmethod** and **@staticmethod** are default decorators provided by python
* 2 major implementations of Decorators **Function Decorator** and **Class Decorator**

```python

##############################################
@dec2
@dec1
def func(arg1, arg2, ...):
    pass
This is equivalent to:

def func(arg1, arg2, ...):
    pass
func = dec2(dec1(fund))

#######################################
def make_printer(msg):
    def printer():
        print msg
    return printer       # Closure

printer = make_printer('Foo!')
printer()

###############################################
>>> def outer(msg):
	a = 1
	print('msg: from outer', msg)
	print(locals())
	def inner():
		b = 2
		print("inner")
		print('a', a)
		print('msg', msg)
		print('b', b)
		print(locals())
	return inner

>>> bar = outer('avi')
msg: from outer avi
>>> bar
<function outer.<locals>.inner at 0x105642400>
>>> bar.__class__
<class 'function'>
>>> bar.__closure__
(<cell at 0x1007ceee8: int object at 0x10024ac40>, <cell at 0x1056343a8: str object at 0x1051abd88>)
>>> bar.__name__
'inner'
>>> bar()
inner
a 1             # Python closure property
msg avi         # Closure functions have access to their caller function variables
b 2             # And their locals as well

>>> foo = outer('mehenwal')
msg: from outer mehenwal
{'a': 1, 'msg': 'mehenwal'}
>>> foo
<function outer.<locals>.inner at 0x105649730>
>>> foo.__class__
<class 'function'>
>>> foo.__name__
'inner'
>>> foo.__closure__
(<cell at 0x105634678: int object at 0x10024ac40>, <cell at 0x1056346a8: str object at 0x10564df30>)
>>> foo()
inner
a 1
msg mehenwal
b 2
{'b': 2, 'a': 1, 'msg': 'mehenwal'}

######################################## CLASS DECORATORS
class cd(object):
    def __init__(self, a):
        print('__init__')
        self.fn = a
        print(self.fn)
        self.fn()
    def __call__(self):
        print('__call__')
        self.fn()

@cd
def hello():           # cd.__init__ gets executed
    print('hello')
hello()                # cd.__call__ gets executed

>>> 
__init__
<function hello at 0x105585400>
hello
__call__
hello
```
#### Where to use Functional and Class Decoratores effectively. Use cases