Welcome to Auf JMS wiki!

Auf JMS provides a declarative programming model for JMS client and server implementations in the context of a Spring application. 

On the client side, its API is centered on `@ByJms` annotation and plain-Java interfaces.
On the server side, its API is centered on `@ForJmsType` annotation and plain-Java classes that implement business logic.

`@ByJms`-annotated interfaces are registered by the library and made available for injection/auto-wiring as Spring beans. Method invocations on the interfaces are transformed into JMS messages sent to the designated destinations. The library hides low-level details of JMS-client API so that the application can focus on high-level business logic. 

In its basic form, the interfaces implement message publishing behind the scene. With additional configurations, the `@ByJms` interfaces can implement also request/reply pattern to communicate with a JMS server synchronously via asynchronous messages.

If you are curious on the low-level implementation technique employed by `@ByJms` interfaces, look into [`java.lang.reflect.Proxy`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/reflect/Proxy.html) class.

On the server side, `@ForJmsType` with the support of `@EnableForJms` that declares a JMS listener enables implementing message processing in plain-Java classes that focuses purely on business logic.
