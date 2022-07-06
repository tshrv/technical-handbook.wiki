Home to the Python Programming Language

# Todo
1. Context managers
2. Data Descriptors
3. new vs init
4. Metaclasses
5. Python memory management - deep * video https://docs.python.org/3/c-api/memory.html
6. Garbage collection -> generational garbage collection -> algo: mark and sweep -> g0, g1, g2
7. weak references -> track but not use object, prevent memory wastage, weakref module, wrdict, wrlist, etc
8. MRO and how super works
9. Decorators ( class based + functional ) with args
10. Closure -> a function wrapping a function, ex: decorator
11. Scope resolution -> LEGB -> local, enclosed, global, builtins
12. nonlocal -> eclosed scope only, for write only
13. __getattribute__ vs __getattr__ vs __get__
14. Data model ( dunder methods ) *
15. Generator - send throw and yield
16. Iterators
17. Threads *
    1.  make thread by extending class - MyThread(Thread), override def run, call thread.start
    2.  make thread with target function - Target()
    3.  thread pools and concurrent futures - limit no. of threads, process in a batch, threadpool executor, receives task, assigns to thread, returns future(to keep track of progress), thread pool manager will update the future object which user can access later.
    4.  synchronised data structures -> import queue, priority queue
    5.  mutual exclusion (semaphore and bounded semaphone) - limited no of connection
    6.  barriers and conditions - least used, kind of lock, count associated with them, 10T spin up, 1 file each thread.
    7.  events - 1T working, milestone achieved, scraper -> dump file -> parser(html to json) # listening for an event. event.notify by scraper, event.wait() by parser
    8.  timer - T1 T2, R1 R2 -> deadlock -> in thread, if idle for s seconds, stop thread, like timeout (raise exception explicitly) -> deadlock detection
18. GIL -> Byte code, eval loop, prevent race condition
19. Concurrent futures ( executors ) -> import concurrent.futures, to concurrently check the results as_completed using a for loop; executors.map(iterable); future is hashable object -> 
20. Cooperative multitasking ->  async, single threaded, create tasks, event loop, preemption by developer. """YT: What is event loop."""
21. Preemptive multitasking -> multithreading, os decides
22. Multiprocessing ( map async ) * -> create processes, like thrading
    1.  memory sharing -> IPC, many ways in py, Manager(Monitor) -> creates a bi-directional pipe for each process.
    2.  Shared memory by Python, in multiprocessing module
    3.  Bi-directional communication pipe - stdout, stdin, stderr
23. Dataclasses -> Less code for data centric classes.
<!-- 22. inspect ( reflection of python ) * -->
23. Interning, tuples and slots
24. interning -> no need to store redundant object (immutable objects), interning is storing single copy of objects for references, implicit, explicit sys.intern
25. slots -> class is not going to have any other attributes, manage memory accordingly, __slots__: Tuple
26. SOLID with examples *
    1.  L -> compatible interface
27. Design patterns implementation with practical usage: Singleton, Factory, Abstract Factory, Iterator,  Mediator, State, Prototype, Observer *
    1.  Singleton
    2.  Factory -> 
    3.  Abstract Factory -> factory of factories
    4.  Facade -> simplifying class, hoch poch class, sort of abstraction in terms of composition.
    5.  
28. Flask: app context, blueprints, request context, middlewares *
    1.  werkzueg wsgi compatible framework, base for flask
    2.  wsgi - http req -> synchronously handle it, standards defined
    3.  wsgi - gunicorn, modwsgi
29. ORM -
    1.  Active record - row, active connection to db, not transparent - DjangoORM - easy
    2.  Data mapper - low memory, transparent, good for custom work. - SQLAlchemy - manual configurations
        1.  alembic - data migration
    3.  django has separate migration tool
    4.  django.db.models
30. FastAPI: Dependencies, APIrouter *
31. Pydantic *
32. Asyncio: coroutine, eventloop, gather, create task, uvloop *
33. Flask FastAPI: wsgi asgi *
    1.  Flask now supports asgi using asgiref, same as django-channels
34. uvicorn, starlette, gunicorn, Daphne, django channels *
35. ORM: active record and data mapper *


# __new__ vs __init__
`__new__` -> Created the object, an instance of the class, referred to as 'self'
`__init__` -> Common place to initialize the instance with attributes to begin with

Only when `__new__` returns an instance of the class itself, `__init__` is called
