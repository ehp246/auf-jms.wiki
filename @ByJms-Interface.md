```java
@ByJms(@To("${app.task.inbox}"))
public interface TaskInbox {
    void runJob(Job job);
}
```