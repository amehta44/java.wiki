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

8. How to create deadlock condition is servlets?

    [Deadlock](https://en.wikipedia.org/wiki/Deadlock)

9. Can we call destroy() method inside init() method?

    destroy() gets executed and the initialization process continues. It is a trick question in servlets interview.

    In java servlet, destroy() is not supposed to be called by the programmer. But, if it is invoked, it gets executed. The implicit question is, will the servlet get destroyed? No, it will not. destroy() method is not supposed to and will not destroy a java servlet. Don’t get confused by the name. It should have been better, if it was named onDestroy().

    The meaning of destroy() in java servlet is, the content gets executed just before when the container decides to destroy the servlet. But if you invoke the destroy() method yourself, the content just gets executed and then the respective process continues. With respective to this question, the destroy() gets executed and then the servlet initialization gets completed.

    Have a look at this java servlet interview question: [Servlet Life Cycle](http://javapapers.com/servlet-interview-questions/servlet-life-cycle-explain/) – Explain, it might help you to understand better.

10. Difference between servletconfig and servletcontext?

    The ServletConfig parameters are specified for a particular servlet and are unknown to other servlets. It is used for intialising purpose. The ServletContext parameters are specified for an entire application outside of any particular servlet and are available to all the servlets within that application.

11. Explain servlet lifecycle

    [Servlet Life Cycle](http://javapapers.com/servlet-interview-questions/servlet-life-cycle-explain/)

12. Explain jsp life cycle

    [JSP Life Cycle](https://www.tutorialspoint.com/jsp/jsp_life_cycle.htm)

13. Difference between include directive and include action in jsp

    [Difference](http://beginnersbook.com/2013/12/difference-between-include-directive-and-include-tag-in-jsp/)

14. How to handle runtime exceptions in JSP

    [Runtime Exceptions](https://www.tutorialspoint.com/jsp/jsp_exception_handling.htm)

15. What is POM?

    A Project Object Model or POM is the fundamental unit of work in Maven. It is an XML file that contains information about the project and configuration details used by Maven to build the project. It contains default values for most projects.

16. Explain [Maven build life cycle](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html)

    The default lifecycle comprises of the following phases (for a complete list of the lifecycle phases, refer to the Lifecycle Reference):

    validate - validate the project is correct and all necessary information is available
    compile - compile the source code of the project
    test - test the compiled source code using a suitable unit testing framework. These tests should not require the code be packaged or deployed
    package - take the compiled code and package it in its distributable format, such as a JAR.
    verify - run any checks on results of integration tests to ensure quality criteria are met
    install - install the package into the local repository, for use as a dependency in other projects locally
    deploy - done in the build environment, copies the final package to the remote repository for sharing with other developers and projects.

    These lifecycle phases (plus the other lifecycle phases not shown here) are executed sequentially to complete the default lifecycle.

17. What is local repository, central repository, and remote repository?

    Maven local repository is a folder location on your machine. It gets created when you run any maven command for the first time.

    Maven central repository is repository provided by Maven community. It contains a large number of commonly used libraries.

    Sometime, Maven does not find a mentioned dependency in central repository as well then it stopped build process and output error message to console. To prevent such situation, Maven provides concept of Remote Repository which is developer's own custom repository containing required libraries or other project jars.

18. What are Maven profiles?

    A Build profile is a set of configuration values which can be used to set or override default values of Maven build. Using a build profile, you can customize build for different environments such as Production v/s Development environments.

    Profiles are specified in pom.xml file using its activeProfiles / profiles elements and are triggered in variety of ways. Profiles modify the POM at build time, and are used to give parameters different target environments (for example, the path of the database server in the development, testing, and production environments).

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
