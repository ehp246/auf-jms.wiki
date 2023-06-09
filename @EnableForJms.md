`@EnableForJms` allows an application to implement JMS server-side logic, i.e., message consumption, by declaration. The annotation is usually put on the Spring application class. It requires at least one `@me.ehp246.aufjms.api.annotation.EnableForJms.Inbound` value which is used to declare a JMS listener.

E.g.,

```java
@EnableForJms(@Inbound(@From("inbox")))
class App {
}
```
# `@me.ehp246.aufjms.api.annotation.EnableForJms.Inbound`
# JMS Type-based action classes
# Session
# me.ehp246.aufjms.api.inbound.InvocationListener
# Request and Reply pattern