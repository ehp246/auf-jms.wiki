The annotation turns on the client/producer-side capability of the library. It defines infrastructure beans needed to create JMS producers, scans for `@ByJms` interfaces, and registers them as injectable Spring beans. As with the Enable annotations from Spring Boot, it's usually applied to the application class as below:

```java
@EnableByJms
@SpringBootApplication
class ClientApplication {
    public static void main(final String[] args) {
        SpringApplication.run(ClientApplication.class, args);
    }
}
```

The configurations specified by this annotation, e.g., TTL and Delay, apply to the application globally unless overridden by a higher-priority source.