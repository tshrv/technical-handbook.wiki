Home to the Python Programming Language

# Todo
1. Context managers
2. Data Descriptors
3. new vs init
4. Metaclasses
5. Python memory management
6. Garbage collection
7. MRO and how super works
8. Decorators ( class based + functional ) with args
9. Getattribute vs getattr vs get
10. Data model ( dunder methods )

# __new__ vs __init__
`__new__` -> Created the object, an instance of the class, referred to as 'self'
`__init__` -> Common place to initialize the instance with attributes to begin with

Only when `__new__` returns an instance of the class itself, `__init__` is called
