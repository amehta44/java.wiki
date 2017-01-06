22. Difference between JDBC and hibernate

    JDBC is a low-level abstraction of SQL operations and database connection handling. Basically you can do everything with it that is allowed for by SQL - and this is (if implemented correctly) performing better then any tyle of ORM (like Hibernate). ... Hibernate is an ORM (Object-Relational Mapping) library.

23. Explain [hibernate object lifecycle](http://www.connect2java.com/tutorials/hibernate/hibernate-persistence-object-life-cycle/)

    Persistence Object has three life cycle states
    1. Transient state
    2. Persistent state
    3. Detached state
    

24. Difference between [get() and load()](https://www.mkyong.com/hibernate/different-between-session-get-and-session-load/) in hibernate

    Both functions are use to retrieve an object with different mechanism, of course.
    1. session.load()

    It will always return a “proxy” (Hibernate term) without hitting the database. In Hibernate, proxy is an object with the given identifier value, its properties are not initialized yet, it just look like a temporary fake object.
    If no row found , it will throws an ObjectNotFoundException.

    2. session.get()

    It always hit the database and return the real object, an object that represent the database row, not proxy.
    If no row found , it return null.

25. Is sessionfactory a thread safe object?

    SessionFactory is Hibernates concept of a single datastore and is threadsafe so that many threads can access it concurrently and request for sessions and immutable cache of compiled mappings for a single database. A             SessionFactory is usually only built once at startup.
