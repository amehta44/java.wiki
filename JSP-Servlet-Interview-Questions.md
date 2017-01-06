1. What is the difference between JSP and Servlets?

    JSP is a webpage scripting language that can generate dynamic content while Servlets are Java programs that are already compiled which also creates dynamic web content. ... It's easier to code in JSP than in Java Servlets. In MVC, jsp act as a view and servlet act as a controller.

2. How to create deadlock condition is servlets?

    [Deadlock](https://en.wikipedia.org/wiki/Deadlock)

3. Can we call destroy() method inside init() method?

    destroy() gets executed and the initialization process continues. It is a trick question in servlets interview.

    In java servlet, destroy() is not supposed to be called by the programmer. But, if it is invoked, it gets executed. The implicit question is, will the servlet get destroyed? No, it will not. destroy() method is not supposed to and will not destroy a java servlet. Don’t get confused by the name. It should have been better, if it was named onDestroy().

    The meaning of destroy() in java servlet is, the content gets executed just before when the container decides to destroy the servlet. But if you invoke the destroy() method yourself, the content just gets executed and then the respective process continues. With respective to this question, the destroy() gets executed and then the servlet initialization gets completed.

    Have a look at this java servlet interview question: [Servlet Life Cycle](http://javapapers.com/servlet-interview-questions/servlet-life-cycle-explain/) – Explain, it might help you to understand better.

4. Difference between servletconfig and servletcontext?

    The ServletConfig parameters are specified for a particular servlet and are unknown to other servlets. It is used for intialising purpose. The ServletContext parameters are specified for an entire application outside of any particular servlet and are available to all the servlets within that application.

5. Explain servlet lifecycle

    [Servlet Life Cycle](http://javapapers.com/servlet-interview-questions/servlet-life-cycle-explain/)

6. Explain jsp life cycle

    [JSP Life Cycle](https://www.tutorialspoint.com/jsp/jsp_life_cycle.htm)

7. Difference between include directive and include action in jsp

    [Difference](http://beginnersbook.com/2013/12/difference-between-include-directive-and-include-tag-in-jsp/)

8. How to handle runtime exceptions in JSP

    [Runtime Exceptions](https://www.tutorialspoint.com/jsp/jsp_exception_handling.htm)
