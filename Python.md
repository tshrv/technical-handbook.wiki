Home to the Python Programming Language

# Todo
1. Context managers
2. Data Descriptors
3. new vs init
4. Metaclasses
5. Python memory management *
6. Garbage collection
7. MRO and how super works
8. Decorators ( class based + functional ) with args
9. __getattribute__ vs __getattr__ vs __get__
10. Data model ( dunder methods ) *
11. Generator - send throw and yield  *
12. Iterators
13. Threads  *
14. Concurrent futures ( executors ) *
15. Multiprocessing ( map async ) *
16. Dataclasses *
17. inspect ( reflection of python ) *
18. Interning, tuples and slots *
19. SOLID with examples *
20. Design patterns implementation with practical usage: Singleton, Factory, Abstract Factory, Iterator,  Mediator, State, Prototype, Observer *
21. Flask: app context, blueprints, request context, middlewares *
22. FastAPI: Dependencies, APIrouter *
23. Pydantic *
24. Asyncio: coroutine, eventloop, gather, create task, uvloop *
25. Flask FastAPI: wsgi asgi *
26. uvicorn, starlette, gunicorn, Daphne, django channels *
27. ORM: active record and data mapper *


# __new__ vs __init__
`__new__` -> Created the object, an instance of the class, referred to as 'self'
`__init__` -> Common place to initialize the instance with attributes to begin with

Only when `__new__` returns an instance of the class itself, `__init__` is called
