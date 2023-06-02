```java
@EnableForJms(@Inbound(@From("inbox")))
class App {
}
```

```java
@ForJmsType
class Inc {
    public int invoke(int i) {
        return ++i;
    }
}
```