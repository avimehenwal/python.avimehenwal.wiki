- Descriptors are written heavily in python language implementation.
- Every python object has an access to its __dict__
- Descriptors have different behaviours in classes and instances
- bound method. Attached to some class
- Descriptors takes (instance, class)
- descriptors doesn't stops users from directly modifying the __dict__ dictionary


Attribute search in python:

1. instance __dict__
2. class __dict__
3. Inherited parent class __dict__
4. globals() namespace __dict__

A descriptor is an object that defines at least one of:

- __get__()
- __set__()
- __delete__()