- **Inheritance** `is-a` relationship
- **Composition** `has-a` relationship
- **Instance Attributes** in Python are not inherited when they are defined in the constructor and parent class constructor is not called, unless you do all of it manually. Simply because they don't exist when the class is created, unless there's no __init__ in the derived class
- Derived class will automatically have all **Class Attributes** 

``` python
class Person(object):
    id = 'some_id'                       # Class Attribute
    def __init__(self, name, phone):
        self.name = name                 # Instance Attribute
        self.phone = phone
class Teenager(Person):
    def __init__(self, name, phone, website):
        super(Teenager, self).__init__(name, phone)  # More pythonic
        #Person.__init__(self, name, phone)          # Works the same way as super()
        self.website=website


class Base(object):
    def __init__(self, foo):
        print 'Base'
class Derived(Base):
    pass

Derived()              # TypeError
Derived(42)            # prints Base
```

In computer science, function composition (not to be confused with object composition) is an act or mechanism to combine simple functions to build more complicated ones. Like the usual composition of functions in mathematics, the result of each function is passed as the argument of the next, and the result of the last one is the result of the whole.

When you are doing this kind of specialization, there are three ways that the parent and child classes can interact:

1. Actions on the child imply an action on the parent.
2. Actions on the child override the action on the parent.
3. Actions on the child alter the action on the parent.

``` python
class Parent(object):

    def override(self):
        print "PARENT override()"

    def implicit(self):
        print "PARENT implicit()"

    def altered(self):
        print "PARENT altered()"

class Child(Parent):

    def override(self):
        print "CHILD override()"

    def altered(self):
        print "CHILD, BEFORE PARENT altered()"
        super(Child, self).altered()
        print "CHILD, AFTER PARENT altered()"

dad = Parent()
son = Child()

dad.implicit()   # Implicit Inheritance
son.implicit()

dad.override()   # Override Explicit Inheritance
son.override()

dad.altered()    # Override before or after on-demand
son.altered()

$ python ex44d.py
PARENT implicit()
PARENT implicit()
PARENT override()
CHILD override()
PARENT altered()
CHILD, BEFORE PARENT altered()
PARENT altered()
CHILD, AFTER PARENT altered()
```