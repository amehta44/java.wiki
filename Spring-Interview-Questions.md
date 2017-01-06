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