- using super gives you a layer of **indirection** with forward compatibility
- Main advantage of `super()` comes while using **Multiple Inheritance**
- There isn't, really. super() looks at the next class in the MRO (**method resolution order**, accessed with cls.\_\_mro\_\_) to call the methods. Just calling the base __init__ calls the base __init__. As it happens, the MRO has exactly one item-- the base. So you're really doing the exact same thing, but in a nicer way with super() (particularly if you get into multiple inheritance later).
- The primary difference in this code is that you get a layer of indirection in the __init__ with super, which references the parent class.
- The main difference is that ChildA.__init__ will unconditionally call Base.__init__ whereas ChildB.__init__ will call __init__ is whatever class happens to be ChildB ancestor in self's line of ancestors (which may differ from what you expect).
- then Base is no longer the parent of ChildB for ChildC instances. Now super(ChildB, self) will point to Mixin if self is a ChildC instance.
You have inserted Mixin in between ChildB and Base. And you can take advantage of it with super()


``` python
super().__init__()               # python 3.x
super(ChildB, self).__init__()   # python 2.x


class Base(object):
    def __init__(self):
        print "Base created"

class ChildA(Base):
    def __init__(self):
        Base.__init__(self)

class ChildB(Base):
    def __init__(self):
        super(ChildB, self).__init__()

ChildA() 
ChildB()


class Mixin(Base):
  def __init__(self):
    print "Mixin stuff"
    super(Mixin, self).__init__()

class ChildC(ChildB, Mixin):  # Mixin is now between ChildB and Base
  pass

ChildC()
help(ChildC) # shows that the the Method Resolution Order is ChildC->ChildB->Mixin->Base

```