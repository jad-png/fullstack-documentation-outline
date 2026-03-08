# Page 6: Dependency Injection In Depth

> **Goal of this page:** Go beyond the basics of DI covered on Page 2. This page dives into all the injection strategies, edge cases, advanced resolution mechanisms, and the subtle behaviors that senior engineers must understand. You'll learn how Spring resolves ambiguity, how lazy injection works, how to inject collections, and the programmatic alternatives to annotation-driven injection.

---

## 1. Constructor Injection — The Full Picture

### 1.1 The Single Constructor Rule

Since **Spring 4.3**, if a class has **exactly one constructor**, `@Autowired` is **optional** — Spring will use it automatically:

```java
@Service
public class OrderService {
    
    private final PaymentService paymentService;
    private final InventoryService inventoryService;
    
    // @Autowired is NOT needed — Spring uses this constructor automatically
    public OrderService(PaymentService paymentService, InventoryService inventoryService) {
        this.paymentService = paymentService;
        this.inventoryService = inventoryService;
    }
}
```

**The rule precisely:**
- **1 constructor** → Spring uses it (no annotation needed)
- **Multiple constructors, one with `@Autowired`** → Spring uses the annotated one
- **Multiple constructors, none with `@Autowired`** → Spring tries the **no-arg constructor**; if none exists → error
- **Multiple constructors, multiple with `@Autowired`** → Error (unless all but one have `required = false`)

### 1.2 Multiple Constructors with @Autowired

```java
@Service
public class OrderService {
    
    private final PaymentService paymentService;
    private final NotificationService notificationService;
    
    @Autowired(required = false)
    public OrderService(PaymentService paymentService, NotificationService notificationService) {
        this.paymentService = paymentService;
        this.notificationService = notificationService;
    }
    
    @Autowired(required = false)
    public OrderService(PaymentService paymentService) {
        this.paymentService = paymentService;
        this.notificationService = null;
    }
}
```

When multiple constructors have `@Autowired(required = false)`, Spring picks the one with the **most satisfiable parameters** — the "greediest" constructor whose dependencies can all be resolved.

> **Best practice:** Avoid multi-constructor injection. It adds complexity and makes behavior harder to predict. Prefer a single constructor with required dependencies and use `@Nullable` or `Optional<T>` for optional ones.

### 1.3 Constructor Injection with Records (Java 16+)

Java records provide a natural fit for constructor injection:

```java
@ConfigurationProperties(prefix = "app.mail")
public record MailProperties(
    String host,
    int port,
    @DefaultValue("false") boolean ssl,
    @DefaultValue("noreply@example.com") String from
) {}
```

For `@ConfigurationProperties`, this gives you **immutable, constructor-bound** configuration automatically. No setters, no `@ConstructorBinding` annotation needed in Spring Boot 3.x (it's the default for single-constructor classes).

---

## 2. Optional Dependencies — Five Approaches

Not every dependency is mandatory. Here's how to handle optional dependencies, ranked by preference:

### 2.1 `ObjectProvider<T>` (Recommended)

```java
@Service
public class OrderService {
    
    private final ObjectProvider<NotificationService> notificationProvider;
    
    public OrderService(ObjectProvider<NotificationService> notificationProvider) {
        this.notificationProvider = notificationProvider;
    }
    
    public void processOrder(Order order) {
        // Safe — does nothing if NotificationService doesn't exist
        notificationProvider.ifAvailable(ns -> ns.sendNotification(order));
        
        // Or get with a fallback
        NotificationService ns = notificationProvider.getIfAvailable(NoOpNotificationService::new);
    }
}
```

**Why `ObjectProvider` is best:**
- **Lazy** — the bean is only resolved when you call `getIfAvailable()` / `ifAvailable()`
- **Safe** — never throws an exception if the bean doesn't exist
- **Flexible** — supports `getIfUnique()`, `stream()`, `orderedStream()`, `ifAvailable()`
- **Constructor injection compatible** — you can keep fields `final`
- **Spring-specific** but clean — no `null` fields, no boolean checks

### 2.2 `Optional<T>` (Java 8+)

```java
@Service
public class OrderService {
    
    private final Optional<NotificationService> notificationService;
    
    public OrderService(Optional<NotificationService> notificationService) {
        this.notificationService = notificationService;
    }
    
    public void processOrder(Order order) {
        notificationService.ifPresent(ns -> ns.sendNotification(order));
    }
}
```

Works, but `Optional` in fields/constructors is considered an anti-pattern by some style guides (it was designed for return types). `ObjectProvider` is Spring's idiomatic alternative.

### 2.3 `@Nullable` Annotation

```java
@Service
public class OrderService {
    
    private final NotificationService notificationService; // can be null
    
    public OrderService(@Nullable NotificationService notificationService) {
        this.notificationService = notificationService;
    }
}
```

Spring treats `@Nullable` parameters as optional. If no bean is found, `null` is injected instead of throwing an exception.

### 2.4 `@Autowired(required = false)` — Setter Injection

```java
@Service
public class OrderService {
    
    private NotificationService notificationService;
    
    @Autowired(required = false)
    public void setNotificationService(NotificationService notificationService) {
        this.notificationService = notificationService;
    }
}
```

If the bean doesn't exist, the setter is simply never called. The field stays `null`.

### 2.5 Default Values with `@Value`

```java
@Service
public class EmailService {
    
    @Value("${email.smtp.host:localhost}")       // defaults to "localhost"
    private String host;
    
    @Value("${email.smtp.port:587}")             // defaults to 587
    private int port;
    
    @Value("${email.retry.enabled:false}")       // defaults to false
    private boolean retryEnabled;
    
    @Value("${email.recipients:admin@app.com,ops@app.com}")  // comma-separated list
    private List<String> defaultRecipients;
}
```

The syntax is `${property.name:defaultValue}`. The part after `:` is used when the property is not defined anywhere.

---

## 3. @Lazy Injection — Deferring Bean Creation

### 3.1 What @Lazy Does

By default, all singleton beans are created **eagerly** at startup. `@Lazy` defers creation until **first use**:

```java
@Service
@Lazy  // This bean won't be created until someone calls a method on it
public class ExpensiveReportService {
    
    public ExpensiveReportService() {
        // Heavy initialization: load ML models, warm caches, etc.
        System.out.println("ExpensiveReportService created!"); // Only printed on first use
    }
}
```

### 3.2 @Lazy at the Injection Point

More commonly, you use `@Lazy` at the injection point to create a **lazy proxy**:

```java
@Service
public class OrderService {
    
    private final ExpensiveReportService reportService;
    
    // @Lazy creates a lightweight proxy immediately
    // The real ExpensiveReportService is created only when a method is called
    public OrderService(@Lazy ExpensiveReportService reportService) {
        this.reportService = reportService; // This is a PROXY, not the real thing
    }
    
    public void generateReport() {
        reportService.generate(); // NOW the real bean is created (first method call)
    }
}
```

### 3.3 How @Lazy Proxies Work Internally

```
At startup:
┌──────────────┐     ┌───────────────────┐
│ OrderService │────▶│ Lazy Proxy        │  (lightweight, no real init)
│              │     │ (CGLIB subclass)  │
└──────────────┘     └───────────────────┘

On first method call:
┌──────────────┐     ┌───────────────────┐     ┌──────────────────────────┐
│ OrderService │────▶│ Lazy Proxy        │────▶│ Real ExpensiveReport     │
│              │     │ intercepts call   │     │ Service (created NOW)    │
└──────────────┘     └───────────────────┘     └──────────────────────────┘
```

The proxy is a CGLIB subclass that:
1. Holds a reference to the `BeanFactory` and the bean name
2. On the first method call, asks the `BeanFactory` to create the real bean
3. Stores the real bean reference
4. Delegates all current and future method calls to the real bean

### 3.4 @Lazy to Break Circular Dependencies

`@Lazy` is one solution for circular dependencies:

```java
@Service
public class ServiceA {
    
    public ServiceA(@Lazy ServiceB serviceB) {
        // serviceB is a lazy proxy — ServiceB is NOT created yet
        // The circular dependency is broken
    }
}

@Service
public class ServiceB {
    
    public ServiceB(ServiceA serviceA) {
        // ServiceA is fully created (its constructor got a lazy proxy for B)
    }
}
```

**Creation order:**
1. Spring creates `ServiceA` — passes a lazy proxy for `ServiceB`
2. `ServiceA` is fully initialized
3. Spring creates `ServiceB` — passes the real `ServiceA` (already exists)
4. `ServiceB` is fully initialized
5. When `ServiceA` first calls a method on `serviceB`, the proxy resolves to the real `ServiceB`

> **Important:** This "fixes" the circular dependency but doesn't fix the design problem. Prefer redesigning to eliminate the cycle.

---

## 4. Injecting Collections

Spring can inject **all beans of a type** into a collection. This is a powerful pattern for plugin architectures.

### 4.1 Injecting a `List<T>`

```java
public interface OrderValidator {
    boolean validate(Order order);
}

@Component
@Order(1)
public class StockValidator implements OrderValidator {
    public boolean validate(Order order) { /* check stock */ return true; }
}

@Component
@Order(2)
public class FraudValidator implements OrderValidator {
    public boolean validate(Order order) { /* check fraud */ return true; }
}

@Component
@Order(3)
public class AddressValidator implements OrderValidator {
    public boolean validate(Order order) { /* check address */ return true; }
}

@Service
public class OrderService {
    
    private final List<OrderValidator> validators; // ALL validators injected!
    
    public OrderService(List<OrderValidator> validators) {
        this.validators = validators; // [StockValidator, FraudValidator, AddressValidator]
    }
    
    public boolean validateOrder(Order order) {
        return validators.stream()
            .allMatch(v -> v.validate(order));
    }
}
```

**Ordering:** Beans in a `List` are ordered by:
1. `@Order(value)` — lower value = higher priority
2. `Ordered` interface implementation
3. `@Priority` (from Jakarta)
4. Registration order (if no ordering specified)

### 4.2 Injecting a `Map<String, T>`

```java
@Service
public class PaymentRouter {
    
    // Key = bean name, Value = bean instance
    private final Map<String, PaymentProcessor> processors;
    
    public PaymentRouter(Map<String, PaymentProcessor> processors) {
        this.processors = processors;
        // {"stripeProcessor": StripeProcessor, "paypalProcessor": PayPalProcessor}
    }
    
    public void processPayment(String method, Payment payment) {
        PaymentProcessor processor = processors.get(method + "Processor");
        if (processor != null) {
            processor.process(payment);
        }
    }
}
```

> **Pattern: Strategy Pattern with DI.** Inject all implementations as a `Map`. The key is the bean name, the value is the implementation. Select the right strategy at runtime based on the key. This eliminates `if/else` chains and switch statements.

### 4.3 Injecting a `Set<T>`

```java
@Service
public class EventBroadcaster {
    
    private final Set<EventListener> listeners;
    
    public EventBroadcaster(Set<EventListener> listeners) {
        this.listeners = listeners; // All EventListener beans, unordered
    }
}
```

### 4.4 Injecting with `ObjectProvider<T>` Stream

```java
@Service
public class OrderService {
    
    private final List<OrderValidator> validators;
    
    public OrderService(ObjectProvider<OrderValidator> validatorProvider) {
        // orderedStream() respects @Order annotations
        this.validators = validatorProvider.orderedStream().toList();
    }
}
```

`ObjectProvider.orderedStream()` is often preferred over direct `List<T>` injection because:
- It provides a **lazy** stream — beans are resolved on demand
- `orderedStream()` guarantees ordering by `@Order` / `Ordered`
- If no beans exist, the stream is empty (no error)

---

## 5. @Qualifier and Custom Qualifiers

### 5.1 Basic @Qualifier

```java
@Service
public class NotificationService {
    
    private final MessageSender sender;
    
    public NotificationService(@Qualifier("emailSender") MessageSender sender) {
        this.sender = sender; // Specifically the emailSender bean
    }
}
```

### 5.2 Custom Qualifier Annotations

Instead of using string-based `@Qualifier("name")`, create type-safe custom qualifiers:

```java
// Define the qualifier
@Target({ElementType.FIELD, ElementType.PARAMETER, ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
@Qualifier  // This makes it a qualifier annotation
public @interface EmailChannel {}

@Target({ElementType.FIELD, ElementType.PARAMETER, ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
@Qualifier
public @interface SmsChannel {}

// Apply to implementations
@Component
@EmailChannel
public class EmailSender implements MessageSender { }

@Component
@SmsChannel
public class SmsSender implements MessageSender { }

// Inject using the custom qualifier
@Service
public class NotificationService {
    
    public NotificationService(@EmailChannel MessageSender sender) {
        // Type-safe! No magic strings. Compiler-checked.
    }
}
```

**Advantages over `@Qualifier("string")`:**
- **Compile-time safety** — misspelling creates a compiler error, not a runtime error
- **Refactorable** — rename the annotation and all usages update
- **Semantic** — `@EmailChannel` carries meaning; `@Qualifier("emailSender")` is opaque
- **Composable** — you can combine multiple qualifier annotations

### 5.3 @Primary vs. @Qualifier — Decision Matrix

| Scenario | Use |
|----------|-----|
| One implementation should be the **default** everywhere | `@Primary` |
| Specific injection points need specific implementations | `@Qualifier` |
| Both exist on the same type | `@Qualifier` **wins** at that injection point; `@Primary` applies everywhere else |
| Plugin/strategy pattern — all implementations needed | Collection injection (`List<T>`, `Map<String, T>`) |
| Compile-time safety for qualifier strings | Custom qualifier annotation |

---

## 6. The Complete Dependency Resolution Algorithm

When Spring resolves a dependency, here is the **precise** algorithm (simplified from `DefaultListableBeanFactory.doResolveDependency()`):

```
resolveDependency(DependencyDescriptor descriptor)
│
├── 1. Is the type a special case?
│   ├── BeanFactory → inject the BeanFactory itself
│   ├── ApplicationContext → inject the context
│   ├── ResourceLoader → inject the ResourceLoader
│   ├── ApplicationEventPublisher → inject the event publisher
│   ├── MessageSource → inject the message source
│   └── ObjectProvider<T> → create lazy provider for type T
│
├── 2. Is the type a collection?
│   ├── List<T> → find ALL beans of type T, order them
│   ├── Set<T> → find ALL beans of type T
│   ├── Map<String, T> → find ALL beans of type T, key = bean name
│   └── T[] (array) → find ALL beans of type T
│
├── 3. Is the type Optional<T>?
│   └── Resolve T (treat as optional — null becomes Optional.empty())
│
├── 4. Find candidate beans by type
│   └── Search BeanFactory for all beans assignable to the required type
│       (including generics matching via ResolvableType)
│   │
│   ├── ZERO candidates:
│   │   ├── @Autowired(required = true) → throw NoSuchBeanDefinitionException
│   │   ├── @Autowired(required = false) → return null
│   │   └── @Nullable → return null
│   │
│   ├── ONE candidate → return it ✅
│   │
│   └── MULTIPLE candidates → disambiguate:
│       │
│       ├── 5. Filter by @Qualifier (if present on injection point)
│       │   └── Match qualifier name/annotation against bean definitions
│       │   └── If exactly one matches → return it ✅
│       │
│       ├── 6. Filter by @Primary
│       │   └── If exactly one candidate has @Primary → return it ✅
│       │   └── Multiple @Primary → throw NoUniqueBeanDefinitionException
│       │
│       ├── 7. Filter by @Priority (jakarta.annotation.Priority)
│       │   └── Highest priority (lowest number) wins → return it ✅
│       │
│       ├── 8. Match by parameter/field name
│       │   └── Does the field/parameter name match a bean name?
│       │   └── "paymentService" field matches "paymentService" bean → return it ✅
│       │
│       └── 9. No disambiguation possible
│           └── throw NoUniqueBeanDefinitionException
```

### 6.1 The Name-Matching Fallback (Step 8) — How It Works

```java
@Service
public class OrderService {
    
    // The parameter name "stripePaymentService" is used for name-matching
    public OrderService(PaymentService stripePaymentService) {
        // If there are multiple PaymentService beans and one is named 
        // "stripePaymentService", Spring picks that one (step 8)
    }
}
```

**How Spring reads parameter names:**
- **Java 8+** with `-parameters` compiler flag: names preserved in bytecode
- **Spring's `StandardReflectionParameterNameDiscoverer`** reads them
- **Without `-parameters` flag**: parameter names are `arg0`, `arg1`, etc. — name matching fails
- **Spring Boot** enables `-parameters` by default in the `spring-boot-starter-parent` POM

> **Interview gotcha:** "I renamed a bean and injection broke. Why?" Likely because injection was relying on **parameter name matching** (step 8). Without `@Qualifier`, Spring falls back to matching the parameter name against bean names. Renaming either the parameter or the bean breaks the match.

---

## 7. @Value — Deep Dive

### 7.1 Property Placeholder Resolution

```java
@Service
public class EmailService {
    
    // Simple property
    @Value("${email.host}")
    private String host;
    
    // With default value
    @Value("${email.port:587}")
    private int port;
    
    // Nested property reference
    @Value("${email.from:${app.name}@example.com}")
    private String from;
    
    // OS environment variable
    @Value("${SMTP_PASSWORD}")
    private String password;
}
```

### 7.2 SpEL (Spring Expression Language) in @Value

```java
@Service
public class ConfigService {
    
    // Literal
    @Value("#{42}")
    private int answer;
    
    // Arithmetic
    @Value("#{${max.connections} * 2}")
    private int doubleMaxConnections;
    
    // Method call on a bean
    @Value("#{systemProperties['user.timezone']}")
    private String timezone;
    
    // Ternary
    @Value("#{${feature.enabled} ? 'active' : 'inactive'}")
    private String status;
    
    // Bean reference
    @Value("#{appConfig.maxRetries}")
    private int retries;
    
    // List from comma-separated string
    @Value("#{'${allowed.origins}'.split(',')}")
    private List<String> allowedOrigins;
}
```

**The difference:**
- `${...}` — **Property placeholders** — resolved by `PropertySourcesPlaceholderConfigurer` (a `BeanFactoryPostProcessor`)
- `#{...}` — **SpEL expressions** — resolved by `AutowiredAnnotationBeanPostProcessor` (a `BeanPostProcessor`)
- You can combine them: `#{${some.property} + 10}` — property is resolved first, then SpEL evaluates

### 7.3 @Value vs. @ConfigurationProperties

| Feature | `@Value` | `@ConfigurationProperties` |
|---------|----------|---------------------------|
| Granularity | Per-field | Binds entire prefix to a POJO |
| Type safety | Limited (strings, conversion) | Full (validated, bound, metadata) |
| Validation | Not supported | JSR-380 (`@NotNull`, `@Min`, etc.) |
| Immutability | Can use with `final` (constructor arg) | Constructor binding (records work) |
| IDE support | Basic | Full autocompletion with metadata |
| Relaxed binding | No (`email.smtp-host` ≠ `email.smtpHost`) | Yes (all formats map to the same property) |
| Best for | One-off values, simple configs | Structured, grouped configuration |

**Relaxed binding in `@ConfigurationProperties`:**

All of these map to the same property:
```yaml
# application.yml — all equivalent for @ConfigurationProperties:
email:
  smtp-host: mail.example.com      # kebab-case (recommended)
  smtpHost: mail.example.com       # camelCase
  smtp_host: mail.example.com      # underscore
  SMTP_HOST: mail.example.com      # UPPER_CASE (environment variable style)
```

`@Value` does NOT support relaxed binding — you must use the exact property name.

---

## 8. @ConfigurationProperties — The Preferred Approach

### 8.1 Basic Usage

```java
@ConfigurationProperties(prefix = "app.datasource")
@Validated  // enables JSR-380 validation
public class DataSourceProperties {
    
    @NotBlank
    private String url;
    
    @NotBlank
    private String username;
    
    private String password;
    
    @Min(1)
    @Max(100)
    private int maxPoolSize = 10;
    
    private Duration connectionTimeout = Duration.ofSeconds(30);
    
    private Map<String, String> properties = new HashMap<>();
    
    // Getters and setters...
}
```

```yaml
app:
  datasource:
    url: jdbc:postgresql://localhost:5432/mydb
    username: admin
    password: secret
    max-pool-size: 20                    # relaxed binding: maxPoolSize
    connection-timeout: 45s              # Duration parsing: "45s", "5m", "1h"
    properties:
      hibernate.dialect: org.hibernate.dialect.PostgreSQLDialect
      hibernate.show_sql: true
```

### 8.2 Immutable @ConfigurationProperties with Constructor Binding

```java
@ConfigurationProperties(prefix = "app.datasource")
public class DataSourceProperties {
    
    private final String url;
    private final String username;
    private final String password;
    private final int maxPoolSize;
    
    // Single constructor → constructor binding is automatic (Spring Boot 3.x)
    public DataSourceProperties(
            String url,
            String username,
            @DefaultValue("") String password,
            @DefaultValue("10") int maxPoolSize) {
        this.url = url;
        this.username = username;
        this.password = password;
        this.maxPoolSize = maxPoolSize;
    }
    
    // Only getters — truly immutable
    public String getUrl() { return url; }
    public String getUsername() { return username; }
    public String getPassword() { return password; }
    public int getMaxPoolSize() { return maxPoolSize; }
}
```

Or with records (even cleaner):

```java
@ConfigurationProperties(prefix = "app.datasource")
public record DataSourceProperties(
    String url,
    String username,
    @DefaultValue("") String password,
    @DefaultValue("10") int maxPoolSize
) {}
```

### 8.3 Nested Properties

```java
@ConfigurationProperties(prefix = "app")
public class AppProperties {
    
    private final Server server;
    private final Security security;
    
    public AppProperties(Server server, @DefaultValue Security security) {
        this.server = server;
        this.security = security;
    }
    
    public record Server(
        @DefaultValue("8080") int port,
        @DefaultValue("60s") Duration timeout
    ) {}
    
    public record Security(
        @DefaultValue("true") boolean enabled,
        String jwtSecret,
        @DefaultValue("3600s") Duration tokenExpiry
    ) {}
    
    // Getters...
}
```

```yaml
app:
  server:
    port: 9090
    timeout: 120s
  security:
    enabled: true
    jwt-secret: my-secret-key
    token-expiry: 7200s
```

### 8.4 Enabling @ConfigurationProperties

Three ways to make Spring process `@ConfigurationProperties` classes:

```java
// Way 1: @EnableConfigurationProperties on a @Configuration class
@Configuration
@EnableConfigurationProperties(DataSourceProperties.class)
public class AppConfig { }

// Way 2: @ConfigurationPropertiesScan (scans for all @ConfigurationProperties classes)
@SpringBootApplication
@ConfigurationPropertiesScan("com.example.config")
public class MyApplication { }

// Way 3: Make it a @Component (works but not recommended)
@Component
@ConfigurationProperties(prefix = "app.datasource")
public class DataSourceProperties { }
```

> **Best practice:** Use `@EnableConfigurationProperties` in auto-configuration classes and `@ConfigurationPropertiesScan` in application code.

---

## 9. Programmatic Bean Lookup — When You Can't Use Injection

Sometimes you need to look up beans dynamically — when the type isn't known at compile time or depends on runtime data.

### 9.1 ApplicationContext.getBean()

```java
@Service
public class DynamicProcessorService implements ApplicationContextAware {
    
    private ApplicationContext context;
    
    @Override
    public void setApplicationContext(ApplicationContext context) {
        this.context = context;
    }
    
    public void processWithStrategy(String strategyName, Data data) {
        // Dynamic lookup — strategy determined at runtime
        Processor processor = context.getBean(strategyName, Processor.class);
        processor.process(data);
    }
}
```

**When this is acceptable:**
- The bean name/type is determined at **runtime** (user input, config, etc.)
- You're writing **framework code** (not application business logic)
- You're implementing a **plugin system** where plugins are registered dynamically

**When to avoid:**
- When you know the dependency at compile time — use injection instead
- In business logic — it couples your code to the Spring container
- This is called the **Service Locator anti-pattern** when overused

### 9.2 ObjectProvider<T> for Safe Lookups

```java
@Service
public class NotificationService {
    
    private final ObjectProvider<SmsGateway> smsGatewayProvider;
    
    public NotificationService(ObjectProvider<SmsGateway> smsGatewayProvider) {
        this.smsGatewayProvider = smsGatewayProvider;
    }
    
    public void sendNotification(String message) {
        // getIfAvailable — returns null if bean doesn't exist
        SmsGateway gateway = smsGatewayProvider.getIfAvailable();
        
        // getIfAvailable with fallback
        SmsGateway gatewayWithFallback = smsGatewayProvider
            .getIfAvailable(() -> new NoOpSmsGateway());
        
        // getIfUnique — returns the bean only if exactly one exists
        SmsGateway unique = smsGatewayProvider.getIfUnique();
        
        // Stream all beans of this type (lazy)
        smsGatewayProvider.stream().forEach(gw -> gw.send(message));
        
        // Ordered stream (respects @Order)
        smsGatewayProvider.orderedStream().forEach(gw -> gw.send(message));
    }
}
```

### 9.3 ListableBeanFactory — Querying the Container

```java
@Service
public class BeanInspector {
    
    private final ListableBeanFactory beanFactory;
    
    public BeanInspector(ListableBeanFactory beanFactory) {
        this.beanFactory = beanFactory;
    }
    
    public void inspect() {
        // Get all bean names
        String[] allNames = beanFactory.getBeanDefinitionNames();
        
        // Get all beans of a specific type
        Map<String, PaymentService> paymentBeans = 
            beanFactory.getBeansOfType(PaymentService.class);
        
        // Get all beans with a specific annotation
        Map<String, Object> scheduledBeans = 
            beanFactory.getBeansWithAnnotation(Scheduled.class);
        
        // Check if a bean exists
        boolean exists = beanFactory.containsBean("orderService");
        
        // Check if a bean is a singleton
        boolean isSingleton = beanFactory.isSingleton("orderService");
        
        // Check the type of a bean
        Class<?> type = beanFactory.getType("orderService");
    }
}
```

---

## 10. Injection of Spring Infrastructure Beans

Spring automatically makes several infrastructure objects available for injection:

```java
@Service
public class InfrastructureAwareService {
    
    private final ApplicationContext context;         // The IoC container
    private final Environment environment;            // Properties & profiles
    private final ApplicationEventPublisher publisher; // Event publishing
    private final ResourceLoader resourceLoader;      // Resource loading
    private final MessageSource messageSource;        // i18n messages
    private final BeanFactory beanFactory;            // Low-level container
    
    public InfrastructureAwareService(
            ApplicationContext context,
            Environment environment,
            ApplicationEventPublisher publisher,
            ResourceLoader resourceLoader,
            MessageSource messageSource,
            BeanFactory beanFactory) {
        this.context = context;
        this.environment = environment;
        this.publisher = publisher;
        this.resourceLoader = resourceLoader;
        this.messageSource = messageSource;
        this.beanFactory = beanFactory;
    }
}
```

> **Note:** `ApplicationContext` implements ALL of these interfaces (`Environment` excluded), so injecting `ApplicationContext` gives you access to all. However, inject **only what you need** — follow the Interface Segregation Principle.

---

## 11. Common Injection Pitfalls & Debugging

### 11.1 `NoSuchBeanDefinitionException`

```
NoSuchBeanDefinitionException: No qualifying bean of type 'com.example.MyService'
```

**Causes and fixes:**
| Cause | Fix |
|-------|-----|
| Class missing `@Component` / `@Service` | Add the stereotype annotation |
| Class in a package not scanned | Move it under `@SpringBootApplication` class package, or add `@ComponentScan` |
| Bean is `@Conditional` and condition failed | Check Conditions Evaluation Report (`debug=true`) |
| You're using `new` to create the dependent object | Let Spring create both objects |
| Interface has no concrete implementation as a bean | Create an implementation class with `@Component` |

### 11.2 `NoUniqueBeanDefinitionException`

```
NoUniqueBeanDefinitionException: No qualifying bean of type 'PaymentService' available:
expected single matching bean but found 2: stripeService,paypalService
```

**Fixes:**
1. Add `@Primary` to the default implementation
2. Add `@Qualifier("beanName")` at the injection point
3. Create a custom qualifier annotation
4. Rename the parameter to match the desired bean name

### 11.3 `BeanCurrentlyInCreationException`

```
BeanCurrentlyInCreationException: Error creating bean with name 'serviceA':
Requested bean is currently in creation: Is there an unresolvable circular reference?
```

**Fixes:**
1. **Redesign** — extract shared logic into a third class
2. Use `@Lazy` on one injection point
3. Switch from constructor injection to setter injection (not recommended)
4. Use events to decouple
5. As a last resort: `spring.main.allow-circular-references=true`

### 11.4 Injection into Non-Spring-Managed Objects

```java
// THIS WON'T WORK — JPA entities are not Spring beans
@Entity
public class Order {
    @Autowired  // ← NEVER WORKS! This object is created by JPA, not Spring
    private PricingService pricingService;
}
```

For JPA entities, use **domain events** or pass services as method parameters:
```java
// Better approach
@Entity
public class Order {
    public BigDecimal calculateTotal(PricingService pricingService) {
        return pricingService.calculatePrice(this.items);
    }
}
```

---

## 12. Common Interview Questions — Page 6 Topics

| Question | What They're Testing |
|----------|---------------------|
| "How does Spring resolve dependencies when multiple beans match?" | The full resolution algorithm: type → qualifier → primary → priority → name matching |
| "What is `ObjectProvider` and when would you use it?" | Lazy, safe, optional bean resolution — for optional deps and plugin architectures |
| "How does `@Lazy` injection work?" | CGLIB proxy created immediately, real bean initialized on first method call |
| "Can you inject all beans of a type?" | Yes — `List<T>`, `Set<T>`, `Map<String, T>`, or `ObjectProvider<T>.stream()` |
| "What's the difference between `@Value` and `@ConfigurationProperties`?" | `@Value` = per-field, no validation, no relaxed binding; `@ConfigurationProperties` = type-safe POJOs with validation, binding, metadata |
| "What is relaxed binding?" | `kebab-case`, `camelCase`, `UPPER_CASE` all map to the same property in `@ConfigurationProperties` |
| "Why is field injection discouraged?" | Can't use `final`, hides dependencies, requires reflection to bypass access control, untestable without Spring |
| "What happens if I use `@Autowired` on a JPA entity?" | Nothing — JPA entities aren't Spring beans. `@Autowired` is only processed for Spring-managed objects |

---

## 13. What's Coming Next

Page 7 dives into **Bean Scopes & Lifecycle Hooks**:

- **All six bean scopes** — singleton, prototype, request, session, application, websocket — with semantics, creation timing, and destruction behavior
- **Scope proxies** — how a request-scoped bean gets injected into a singleton-scoped bean (`@Scope(proxyMode = ScopedProxyMode.TARGET_CLASS)`)
- **Custom scopes** — implementing your own scope (thread-scoped, tenant-scoped)
- **Lifecycle callbacks in full detail** — `@PostConstruct`, `@PreDestroy`, `InitializingBean`, `DisposableBean`, `@Bean(initMethod)`, `SmartInitializingSingleton`, `SmartLifecycle`
- **`ApplicationRunner` vs. `CommandLineRunner`** — post-startup initialization
- **Graceful shutdown hooks** — `@PreDestroy` ordering, `SmartLifecycle` phases

---

**Reply "Next" or "Continue" to generate Page 7.**
