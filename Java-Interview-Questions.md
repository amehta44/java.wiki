1. Can we override static methods in Java?

    Static methods cannot be overridden because method overriding only occurs in the context of dynamic (i.e. runtime) lookup of methods. Static methods (by their name) are looked up statically (i.e. at compile-time). Method overriding happens in the type of subtype polymorphism that exists in languages like Java and C++.

2. Difference between creating string using new() and string literal?

    When you create String object using new() operator, it always create a new object in heap memory. 

    On the other hand, if you create object using String literal syntax e.g. "Java", it may return an existing object from String pool (a cache of String object in Perm gen space, which is now moved to heap space in recent Java release), if it's already exists. Otherwise it will create a new string object and put in string pool for future re-use.

    Read more: http://www.java67.com/2014/08/difference-between-string-literal-and-new-String-object-Java.html#ixzz4UueGFuCp

3. What happens if we don't override equals() and hashCode()?

    If you don't override hashcode() then the default implementation in Object class will be used by collections. This implementation gives different values for different objects, even if they are equal according to the equals() method.

4. Can you access non-static variable from static context?

    There is a logical concept behind such restriction. Static members are linked to classes and get memory once the class is loaded but non-static or instance members get once when an instance is created for that class. If we call any non-static member from static context, it means that when static member is loaded i.e when class us loaded,  it will search for the non-static member which is not in existence till then as we have not created any instance till now, hence here is the ambiguity as we are trying to call such members which don't ever came into existence.


5. What happens if you execute return statement or System.exit() in try or catch block? Will the finally block execute?

    If return is called in try or catch, finally block will execute wherease calling System.exit(0) will cause termination current thread no matter what goes after it.

6. Can you access non-static variable from static method?

7. What is immutable class and how to write immutable class in Java?

    We can also create immutable class by creating final class that have final data members.

    Class is immutable because:

    * The instance variable of the class is final i.e. we cannot change the value of it after creating an object.
    * The class is final so we cannot create the subclass.
    * There is no setter methods i.e. we have no option to change the value of the instance variable.


19. What is IOC

    In IoC, the code could also be linked statically during compilation, but finding the code to execute by reading its description from external configuration instead of with a direct reference in the code itself.

20. What is dependency injection

    In dependency injection, a dependent object or module is coupled to the object it needs at run time.

21. Difference between [bean factory and application context](http://docs.spring.io/spring/docs/2.5.x/reference/beans.html#context-introduction-ctx-vs-beanfactory)?

    Bean Factory

    * Bean instantiation/wiring

    Application Context

    * Bean instantiation/wiring
    * Automatic BeanPostProcessor registration
    * Automatic BeanFactoryPostProcessor registration
    * Convenient MessageSource access (for i18n)
    * ApplicationEvent publication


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
