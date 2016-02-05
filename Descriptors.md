Every python object has an access to its __dict__

Attribute search in python:

1. instance __dict__
2. class __dict__
3. Inherited parent class __dict__
4. globals() namespace __dict__

A descriptor is an object that defines at least one of:

- __get__()
- __set__()
- __delete__()