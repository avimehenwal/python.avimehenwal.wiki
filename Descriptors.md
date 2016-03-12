- An attribute is an mutable value descriptors gives you extra control over how attributes work.
- Descriptors are written heavily in python language implementation.
- Every python object has an access to its __dict__
- Descriptors have different behaviours in classes and instances
- bound method. Attached to some class
- Descriptors takes (instance, class)
- descriptors doesn't stops users from directly modifying the __dict__ dictionary
- property object are quiet similar to descriptors. Another way of doing this. With property we pass a getter and setter
- Examples of built-in descriptors in property, classmethod, staticmethod 


Attribute search in python:

1. instance __dict__
2. class __dict__
3. Inherited parent class __dict__
4. globals() namespace __dict__

A descriptor is an object that defines at least one of:

- \_\_get\_\_()
- \_\_set\_\_()
- \_\_delete\_\_()

#### Slots
- __slots__ = ['x', 'y']
- ways to restricting the attributes a class can have
- slots prevent instances to have __dict__
- classes with __slots__ do have access to __dict__


#### Advantages and Risks
1. Efficiency
2. Faster access , memory optimisation
3. Lower occupancy
4. lots and lots of instances for the same class
5. Can't stop user from adding attributes to __dict__ (security issue)


##### how to choose between descriptors and property
- Property works best when they know about the class
- Descriptors are general
- Descriptors when behaviour differs for classes and instances

#### Resources
- Data Model Reference
- Descriptor HowTo Guide
- Guido's History of Python blog
- Good example in Django
- hybrid attributes in SQLAlchemy
- Tools/demo/eiffel.py
- grep __get__ site_packages
- [Discovering Descriptors](https://www.youtube.com/watch?v=D3-NZXHO5QI)
- [Understanding __get__ and __set__ and Python descriptors](http://stackoverflow.com/questions/3798835/understanding-get-and-set-and-python-descriptors)