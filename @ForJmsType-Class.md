```java
@ForJmsType
class Inc {
    public int invoke(int i) {
        return ++i;
    }
}
```