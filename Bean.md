The objects that form the backbone of your application and that are managed by the Spring IoC container are called beans. A bean is an object that is instantiated, assembled, and otherwise managed by a Spring IoC container. These beans are created with the configuration metadata that you supply to the container.

The bean definition contains the information called configuration metadata which is needed for the container to know the followings:
* How to create a bean
* Bean's lifecycle details
* Bean's dependencies

All the above configuration metadata translates into a set of the following properties that make up each bean definition.
* ***class -*** This attribute is mandatory and specify the bean class to be used to create the bean.
* ***name -*** This attribute specifies the bean identifier uniquely. In XML-based configuration metadata, you use the id and/or name attributes to specify the bean identifier(s).
* ***scope -*** This attribute specifies the scope of the objects created from a particular bean definition.
* ***constructor-arg -*** This is used to inject the dependencies.
* ***properties -*** This is used to inject the dependencies
* ***autowiring mode-*** This is used to inject the dependencies 
* ***lazy-initialization mode -*** A lazy-initialized bean tells the IoC container to create a bean instance when it is first requested, rather than at startup.
* ***initialization method -***	A callback to be called just after all necessary properties on the bean have been set by the container.
* ***destruction method -*** A callback to be used when the container containing the bean is destroyed.

### Bean Scope
When defining a <bean> in Spring, you have the option of declaring a scope for that bean. For example, To force Spring to produce a new bean instance each time one is needed, you should declare the bean's scope attribute to be prototype. Similar way if you want Spring to return the same bean instance each time one is needed, you should declare the bean's scope attribute to be singleton.

The Spring Framework supports following five scopes, three of which are available only if you use a web-aware ApplicationContext.
* ***singleton***	This scopes the bean definition to a single instance per Spring IoC container (default).
* ***prototype***	This scopes a single bean definition to have any number of object instances.
* ***request***	This scopes a bean definition to an HTTP request. Only valid in the context of a web-aware Spring ApplicationContext.
* ***session***	This scopes a bean definition to an HTTP session. Only valid in the context of a web-aware Spring ApplicationContext.
* ***global-session***	This scopes a bean definition to a global HTTP session. Only valid in the context of a web-aware Spring ApplicationContext.