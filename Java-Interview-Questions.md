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

8. How to create deadlock condition is servlets?

9. Can we call destroy() method inside init() method?

10. Difference between servlet config and servlet context?

11. Explain servlet lifecycle

12. Explain jsp life cycle

13. Difference between include directive and include action in jsp

14. How to handle runtime exceptions in JSP

15. What is POM?

16. Explain Maven build life cycle

17. What is local repository, central repository, and remote repository?

18. What are Maven profiles?

19. What is IOC

20. What is dependency injection

21. Difference between bean factory and application context?

22. Difference between JDBC and hibernate

23. Explain hibernate object lifecycle

24. Difference between get() and load() in hibernate

25. Is sessionfactory a thread safe object?