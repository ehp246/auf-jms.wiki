`@ByJms`-annotated interfaces are implemented by the library automatically and made available for injection as Spring beans. Each interface can be thought of as a JMS producer. Method invocations on the interfaces are transformed into an out-going JMS message. 

E.g., for an interface declared as below
```java
@ByJms(value = @To("${app.task.inbox}"), properties = { "AppName", "AufJms", "AppVersion", "${app.version}" })
public interface TaskInbox {
    void runJob(Job job);
}
```
When `runJob` is invoked, an out-going JMS message is composed and produced as below:

# Destination
`@ByJms.value` defines the destination, i.e., a topic or queue, which can be configured by a Spring property placeholder.

# JMS Type
The JMSType header is defined by the method name with the first letter in upper case. I.e., `RunJob`.

# Correlation Id
The Correlation Id header is set to a random `UUID` in string automatically. 

To provide an application value, see `@OfCorrelationId`.
 
#Custome  Properties
The message has two static custom properties, i.e., `AppName` and `AppVersion`.

To specify custom message properties dynamically, see `@OfProperty`.

# Message Type and Body
The message is of `TextMessage`. This can not be changed. The body is the JSON string of `Job` argument.

# Return
`void` return type specifies there is no reply expected. The invocation returns immediately after the message is sent.

See [Request and Reply Pattern](Request-and-Reply-Pattern) for information on request/reply pattern.

# Transaction
The library creates JMS producers used to send the messages by `jakarta.jms.ConnectionFactory.createContext()`. The session will be non-transacted.

# Request and Reply Pattern
By default, the `@ByJms` interfaces send messages out without expecting a synchronous reply. To implement synchronous request/reply pattern, see [Request and Reply Pattern](Request-and-Reply-Pattern).

# Serialization to JSON
## Parameter Type
## `@JsonView`