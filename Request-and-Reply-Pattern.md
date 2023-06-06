On the client side,

```java
@EnableByJms(requestReplyTo = @To("${reply.topic}"))
@EnableForJms(@Inbound(@From("inbox")))
class App {
}
```

```java
@ByJms(@To("inbox"))
interface ClientProxy {
    int inc(int i);
}
```

On the server side,
