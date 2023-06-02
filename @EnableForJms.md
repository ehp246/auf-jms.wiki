```java
@EnableForJms(@Inbound(@From("inbox")))
class App {
}
```

# Session