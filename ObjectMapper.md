Auf JMS requires Jackson's ObjectMapper at runtime. 

It tries to resolve this dependency in following process:
1. First, it looks for a bean with the name: `aufJmsObjectMapper`. If found, the bean will be used.
1. If no `aufJmsObjectMapper` is found, it looks for default bean of `com.fasterxml.jackson.databind.ObjectMapper` type. If found, this instance will be used. 
1. If no bean is found, the library will instantiate a private instance to use.

With the above process, an application can customize `ObjectMapper` specifically for Auf JMS as below:
```java
@Bean
public ObjectMapper aufJmsObjectMapper() {
    return new ObjectMapper();
}
```
