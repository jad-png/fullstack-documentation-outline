# Page 2: Core Concepts & Terminology

> **Goal of this page:** Deeply understand every core moving part of the Spring container — how beans are defined, how they're created, how dependencies are resolved, and the different configuration styles. This page gives you the precise vocabulary and mental model that senior interviewers expect.

---

## 1. The Two Containers: BeanFactory vs. ApplicationContext

Spring has two container interfaces. Understanding the difference is a common interview question.

### 1.1 BeanFactory

- The **root interface** of the Spring IoC container (`org.springframework.beans.factory.BeanFactory`).
- Provides the **most basic** container functionality:
  - Bean instantiation
  - Dependency injection
  - Bean lifecycle management
- Uses **lazy initialization** by default — beans are created only when first requested via `getBean()`.
- **You almost never interact with `BeanFactory` directly** in modern Spring Boot applications.

```java
// You would never write this in a real app, but conceptually:
BeanFactory factory = new XmlBeanFactory(new ClassPathResource("beans.xml"));
MyService service = factory.getBean(MyService.class); // Bean created HERE, on demand
```

### 1.2 ApplicationContext

- **Extends** `BeanFactory` — it *is* a `BeanFactory` plus much more.
- The **actual container used** in all real Spring applications.
- Adds enterprise features on top of `BeanFactory`:

| Feature | BeanFactory | ApplicationContext |
|---------|:-----------:|:------------------:|
| Bean instantiation & DI | ✅ | ✅ |
| Eager initialization (singletons created at startup) | ❌ | ✅ |
| `BeanPostProcessor` auto-registration | ❌ (manual) | ✅ |
| `BeanFactoryPostProcessor` auto-registration | ❌ (manual) | ✅ |
| Internationalization (`MessageSource`) | ❌ | ✅ |
| Event publishing (`ApplicationEventPublisher`) | ❌ | ✅ |
| Environment & property resolution | ❌ | ✅ |
| `@Autowired` / annotation processing | ❌ | ✅ |
| AOP proxy creation | ❌ | ✅ |

> **Analogy:** `BeanFactory` is a basic vending machine — put in a request, get an object. `ApplicationContext` is an entire warehouse management system — it tracks inventory, handles events, manages environments, and proactively prepares everything at opening time.

### 1.3 ApplicationContext Implementations

Spring provides several concrete implementations, each for a different use case:

| Implementation | Use Case |
|---------------|----------|
| `AnnotationConfigApplicationContext` | Standalone apps using Java-based `@Configuration` classes |
| `AnnotationConfigServletWebServerApplicationContext` | Spring Boot web applications (the default) |
| `AnnotationConfigReactiveWebServerApplicationContext` | Spring Boot WebFlux (reactive) applications |
| `ClassPathXmlApplicationContext` | XML-based configuration (legacy) |
| `GenericWebApplicationContext` | Servlet-based web apps without Spring Boot |

**In Spring Boot, you never create these manually.** `SpringApplication.run()` selects the correct implementation based on your classpath:

- Servlet web dependency present → `AnnotationConfigServletWebServerApplicationContext`
- Reactive web dependency present → `AnnotationConfigReactiveWebServerApplicationContext`
- Neither → `AnnotationConfigApplicationContext`

---

## 2. What Is a Bean, Really?

### 2.1 The Definition

A **bean** is any object that is:
1. **Instantiated** by the Spring container
2. **Configured** by the Spring container (dependencies injected, properties set)
3. **Managed** by the Spring container (lifecycle controlled — creation through destruction)

That's it. A bean is just a Java object whose life is controlled by Spring, not by you.

### 2.2 Not Every Object Is a Bean

This is a critical distinction:

```java
// THIS is a bean — Spring creates and manages it
@Service
public class OrderService {
    // ...
}

// THIS is NOT a bean — you created it yourself with 'new'
OrderService manual = new OrderService();
```

The second object exists in the JVM, but Spring knows nothing about it. It won't get:
- Dependencies injected
- AOP proxies applied (`@Transactional` won't work)
- Lifecycle callbacks called (`@PostConstruct` won't fire)

> **Interview insight:** "If I use `new` to create an object that has `@Autowired` fields, will they be populated?" **No.** The `@Autowired` annotation is only processed by the Spring container for beans it manages. A manually created object is invisible to Spring.

### 2.3 BeanDefinition — The Blueprint

Before Spring creates a bean, it creates a **`BeanDefinition`** — an internal metadata object that describes *how* to create the bean:

```
BeanDefinition for "orderService":
├── Bean Class:        com.example.OrderService
├── Scope:             singleton
├── Lazy Init:         false
├── Constructor Args:  [PaymentService, InventoryService]
├── Init Method:       init()
├── Destroy Method:    cleanup()
├── Autowire Mode:     constructor
└── Depends On:        [paymentService, inventoryService]
```

**Key points:**
- `BeanDefinition` is created during the **configuration phase** (scanning, processing `@Configuration` classes).
- Actual bean **instances** are created later, during the **instantiation phase**.
- `BeanFactoryPostProcessors` can **modify** `BeanDefinition` objects before beans are created — this is how property placeholder resolution works.

> **Analogy:** A `BeanDefinition` is like an architectural blueprint. The blueprint describes every detail of a building (materials, dimensions, connections). The building (bean instance) is constructed later from that blueprint. You can modify the blueprint before construction begins, but once the building is up, the blueprint is irrelevant.

---

## 3. How Spring Discovers Beans — The Three Configuration Styles

Spring has evolved through three configuration paradigms. All three still work, but modern Spring Boot uses a combination of the last two.

### 3.1 XML Configuration (Legacy — Know It, Don't Use It)

The original way to configure Spring. Beans were declared in XML files:

```xml
<!-- applicationContext.xml -->
<beans>
    <bean id="orderService" class="com.example.OrderService">
        <constructor-arg ref="paymentService"/>
    </bean>
    
    <bean id="paymentService" class="com.example.PaymentService"/>
</beans>
```

**Problems:**
- Verbose and error-prone (typos in class names caught only at runtime)
- No type safety — refactoring a class name doesn't update the XML
- Difficult to navigate and maintain in large applications

**Why you should still know it:** Legacy systems. Some companies have millions of lines of XML config. You may encounter `ClassPathXmlApplicationContext` or `<import>` tags in older codebases.

### 3.2 Java-Based Configuration (`@Configuration` + `@Bean`)

Introduced in **Spring 3.0**. Each bean is declared explicitly as a method in a `@Configuration` class:

```java
@Configuration
public class AppConfig {
    
    @Bean
    public OrderService orderService(PaymentService paymentService) {
        return new OrderService(paymentService);
    }
    
    @Bean
    public PaymentService paymentService() {
        return new StripePaymentService();
    }
}
```

**Advantages:**
- **Type-safe** — the compiler catches errors
- **Refactorable** — renaming a class updates everywhere
- **Debuggable** — you can set breakpoints in `@Bean` methods
- **Flexible** — you can add conditional logic, call other methods, use any Java feature

**When to use it:**
- When you need **programmatic control** over bean creation
- When configuring **third-party library classes** (you can't put `@Component` on someone else's class)
- When bean creation involves **complex logic** (conditional branching, factory patterns)

### 3.3 Annotation-Based Configuration (Component Scanning)

The most common approach in Spring Boot. You annotate classes directly:

```java
@Service
public class OrderService {
    
    private final PaymentService paymentService;
    
    // Constructor injection — Spring resolves PaymentService automatically
    public OrderService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}
```

Spring **scans** the classpath for classes with stereotype annotations and registers them as beans automatically.

**How scanning works internally:**
1. `@ComponentScan` (included in `@SpringBootApplication`) specifies base packages to scan
2. Spring uses **ASM bytecode analysis** (not reflection) to read class metadata efficiently without loading every class
3. Classes with `@Component` (or its specializations) are turned into `BeanDefinition` objects
4. Those `BeanDefinition`s are registered in the container

---

## 4. Stereotype Annotations — The Bean Markers

All stereotype annotations are **specializations** of `@Component`. They all do the same core thing (register the class as a bean), but carry additional semantic meaning:

```
                    @Component
                   /    |     \
                  /     |      \
           @Service  @Repository  @Controller
                                       |
                                  @RestController
```

| Annotation | Semantic Intent | Extra Behavior |
|-----------|----------------|----------------|
| `@Component` | Generic Spring-managed component | Base; no special extras |
| `@Service` | Business logic / service layer | None (purely semantic — but your team reads it!) |
| `@Repository` | Data access / persistence layer | Enables **exception translation** — converts JDBC/JPA exceptions into Spring's `DataAccessException` hierarchy |
| `@Controller` | Web controller (MVC) | Marks class as a web handler; return values are resolved as **view names** |
| `@RestController` | REST API controller | Combines `@Controller` + `@ResponseBody` — return values are serialized directly to JSON/XML |

**Why the distinctions matter:**
- **Readability** — a developer instantly knows `@Repository` is data access code
- **Targeted behavior** — Spring can apply specific functionality to specific stereotypes (exception translation for `@Repository`)
- **AOP targeting** — you can write pointcut expressions that target only `@Service` classes or only `@Repository` classes

> **Interview tip:** "What's the functional difference between `@Component` and `@Service`?" Answer: At the container level, **none** — both register a bean. The difference is **semantic** and **organizational**. However, `@Repository` has real additional behavior (exception translation), and `@Controller` is required for Spring MVC handler detection.

---

## 5. Dependency Injection — How Wiring Actually Works

### 5.1 The Three Injection Styles

**Constructor Injection (Recommended)**
```java
@Service
public class OrderService {
    
    private final PaymentService paymentService;
    private final InventoryService inventoryService;
    
    // If there's only ONE constructor, @Autowired is optional (Spring 4.3+)
    public OrderService(PaymentService paymentService, 
                        InventoryService inventoryService) {
        this.paymentService = paymentService;
        this.inventoryService = inventoryService;
    }
}
```

**Why constructor injection is preferred:**
- Fields can be `final` → **immutable** objects → thread-safe by design
- Dependencies are **explicit** — you see them all in the constructor signature
- **Cannot create invalid objects** — all required dependencies must be provided
- Easy to **test** — just call `new OrderService(mockPayment, mockInventory)`
- Makes it **obvious when a class has too many responsibilities** (10-parameter constructor = code smell)

**Setter Injection (For Optional Dependencies)**
```java
@Service
public class OrderService {
    
    private NotificationService notificationService;
    
    @Autowired(required = false) // optional dependency
    public void setNotificationService(NotificationService notificationService) {
        this.notificationService = notificationService;
    }
}
```

**Field Injection (Avoid — But Know It)**
```java
@Service
public class OrderService {
    
    @Autowired
    private PaymentService paymentService; // NOT final, NOT explicit
}
```

**Why field injection is problematic:**
- Fields can't be `final` → mutable → potential thread safety issues
- Dependencies are **hidden** — you must read every field to know what's required
- **Impossible to instantiate without reflection** — breaks simple unit testing
- Tight coupling to the Spring container

### 5.2 The Dependency Resolution Algorithm

When Spring encounters a dependency to inject, it follows this resolution order:

```
1. MATCH BY TYPE
   └── How many beans of the required type exist?
       │
       ├── Exactly ONE → Inject it ✅
       │
       ├── ZERO → 
       │   ├── @Autowired(required=true)  → throw NoSuchBeanDefinitionException ❌
       │   └── @Autowired(required=false) → inject null ✅
       │
       └── MULTIPLE → Disambiguation needed:
           │
           ├── 2. CHECK FOR @Primary
           │   └── One bean marked @Primary? → Inject it ✅
           │
           ├── 3. CHECK FOR @Qualifier
           │   └── @Qualifier("specificName") matches? → Inject it ✅
           │
           ├── 4. MATCH BY PARAMETER NAME
           │   └── Parameter name matches a bean name? → Inject it ✅
           │
           └── 5. NONE MATCHED → throw NoUniqueBeanDefinitionException ❌
```

### 5.3 Disambiguation: @Primary vs. @Qualifier

**`@Primary`** — "When in doubt, use this one"

```java
public interface PaymentService { /* ... */ }

@Service
@Primary  // ← This is the default implementation
public class StripePaymentService implements PaymentService { }

@Service
public class PayPalPaymentService implements PaymentService { }

@Service
public class OrderService {
    // Injects StripePaymentService because it's @Primary
    public OrderService(PaymentService paymentService) { }
}
```

**`@Qualifier`** — "I want this specific one"

```java
@Service
public class OrderService {
    
    // Explicitly chooses PayPal, overriding @Primary
    public OrderService(@Qualifier("payPalPaymentService") PaymentService paymentService) { }
}
```

**When to use which:**
- `@Primary` → when one implementation should be the **default** across the entire application
- `@Qualifier` → when you need a **specific** implementation at a specific injection point
- `@Qualifier` **overrides** `@Primary` at the injection point where it's used

---

## 6. The @SpringBootApplication Annotation — Deconstructed

This single annotation is the most important one in Spring Boot. It's a **composed annotation** — a shortcut for three annotations combined:

```java
@SpringBootApplication
// is equivalent to:
@SpringBootConfiguration     // → @Configuration (marks this class as a source of bean definitions)
@EnableAutoConfiguration      // → triggers Spring Boot's auto-configuration mechanism
@ComponentScan                // → scans the current package and all sub-packages for @Component classes
```

### 6.1 @SpringBootConfiguration

- A specialization of `@Configuration`
- Marks the class as a **configuration class** — Spring will process `@Bean` methods in it
- Only one `@SpringBootConfiguration` should exist per application (convention, not enforced)

### 6.2 @EnableAutoConfiguration

- The heart of Spring Boot's "magic"
- Tells Spring Boot to **automatically configure beans** based on:
  - JARs on the classpath
  - Beans you've already defined
  - Properties in `application.yml`
- Uses `@Import(AutoConfigurationImportSelector.class)` internally
- `AutoConfigurationImportSelector` reads `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` to find all auto-configuration classes
- Each auto-configuration class uses `@Conditional` annotations to decide whether to activate

### 6.3 @ComponentScan

- Tells Spring where to scan for annotated classes
- **By default** (no arguments), scans the package of the annotated class **and all sub-packages**
- This is why your `@SpringBootApplication` class should be at the **root package** of your project:

```
com.example.myapp/
├── MyApplication.java          ← @SpringBootApplication HERE
├── controller/
│   └── OrderController.java    ← ✅ scanned (sub-package)
├── service/
│   └── OrderService.java       ← ✅ scanned (sub-package)
└── repository/
    └── OrderRepository.java    ← ✅ scanned (sub-package)

com.example.other/
└── SomeService.java            ← ❌ NOT scanned (different root package)
```

> **Interview gotcha:** "My `@Service` class isn't being picked up by Spring. What could be wrong?" Most common answer: **It's not in a package that's being scanned.** Either move it under the `@SpringBootApplication` class's package, or add `@ComponentScan(basePackages = "com.example.other")`.

---

## 7. @Configuration and Full vs. Lite Mode

This is a subtlety that separates mid-level from senior-level understanding.

### 7.1 Full Mode (`@Configuration`)

```java
@Configuration
public class AppConfig {
    
    @Bean
    public ServiceA serviceA() {
        return new ServiceA();
    }
    
    @Bean
    public ServiceB serviceB() {
        // Calling serviceA() here does NOT create a new instance!
        // Spring intercepts the call and returns the singleton bean.
        return new ServiceB(serviceA());
    }
}
```

**How it works:**
- Spring creates a **CGLIB proxy subclass** of `AppConfig`
- All `@Bean` method calls are **intercepted** by the proxy
- When `serviceB()` calls `serviceA()`, the proxy checks: "Does a `serviceA` bean already exist?" If yes, return it. If no, create it.
- This guarantees **singleton semantics** — `serviceA()` always returns the same instance

### 7.2 Lite Mode (`@Component` with `@Bean` methods)

```java
@Component  // NOT @Configuration!
public class AppConfig {
    
    @Bean
    public ServiceA serviceA() {
        return new ServiceA();
    }
    
    @Bean
    public ServiceB serviceB() {
        // Calling serviceA() here CREATES A NEW INSTANCE!
        // No proxy interception. This is a plain Java method call.
        return new ServiceB(serviceA());
    }
}
```

**In lite mode:**
- **No CGLIB proxy** is created for the class
- `@Bean` methods are treated as regular factory methods
- Inter-`@Bean` method calls create **new instances** each time — violating singleton scope!
- This is a subtle bug that can be very hard to track down

> **Senior interview question:** "What's the difference between `@Configuration` and `@Component` when used with `@Bean` methods?" Answer: `@Configuration` enables **CGLIB proxying** for inter-bean method references, ensuring singletons. `@Component` (lite mode) does not — direct calls between `@Bean` methods create new instances.

### 7.3 `proxyBeanMethods` in Spring Boot

Spring Boot 2.2+ introduced an option to control this:

```java
@Configuration(proxyBeanMethods = false) // Lite mode on a @Configuration class
public class AppConfig {
    // No CGLIB proxy — faster startup, but no inter-bean reference guarantee
}
```

This is used extensively in Spring Boot's own auto-configuration classes for **performance** — they don't call `@Bean` methods from other `@Bean` methods, so the proxy is unnecessary overhead.

---

## 8. Bean Naming — How Spring Identifies Beans

Every bean has a **name** (also called an **ID**). Understanding naming is important for debugging:

### 8.1 Default Naming Rules

| Source | Naming Rule | Example |
|--------|-------------|---------|
| `@Component` / `@Service` / etc. | Class name with **lowercase first letter** | `OrderService` → `"orderService"` |
| Two consecutive uppercase letters | Name is **unchanged** | `URLParser` → `"URLParser"` (not `"uRLParser"`) |
| `@Bean` method | The **method name** | `@Bean public DataSource dataSource()` → `"dataSource"` |
| Explicit name | Whatever you specify | `@Service("customName")` or `@Bean("customName")` |

### 8.2 Why Bean Names Matter

- `@Qualifier("beanName")` references beans by name
- `applicationContext.getBean("beanName")` looks up by name
- Spring's fallback injection strategy uses **parameter name matching against bean names**
- Debugging: error messages reference bean names — you need to know what they are

---

## 9. The Environment and Property Resolution

### 9.1 What Is the Environment?

The `Environment` is a Spring abstraction representing **two key things:**
1. **Profiles** — named logical groupings of bean configurations (e.g., `dev`, `staging`, `prod`)
2. **Properties** — key-value configuration pairs from multiple sources

### 9.2 Property Source Hierarchy

Spring Boot resolves properties from **17+ sources**, in a strict precedence order (highest wins):

```
1.  Command-line arguments (--server.port=9090)
2.  SPRING_APPLICATION_JSON (inline JSON)
3.  ServletConfig / ServletContext parameters
4.  JNDI attributes
5.  Java System properties (-Dserver.port=9090)
6.  OS Environment variables (SERVER_PORT=9090)
7.  RandomValuePropertySource (random.int, random.uuid)
8.  Profile-specific application-{profile}.yml OUTSIDE jar
9.  Profile-specific application-{profile}.yml INSIDE jar
10. application.yml OUTSIDE jar
11. application.yml INSIDE jar
12. @PropertySource annotations on @Configuration classes
13. Default properties (SpringApplication.setDefaultProperties)
```

> **Interview insight:** "Where should I put secrets?" **Not** in `application.yml` inside the JAR. Use environment variables (level 6), command-line args (level 1), or a secrets manager (Vault, AWS Secrets Manager) injected as environment variables.

### 9.3 Accessing Properties

**Using `@Value`:**
```java
@Service
public class EmailService {
    
    @Value("${email.smtp.host}")
    private String smtpHost;
    
    @Value("${email.smtp.port:587}") // default value after ':'
    private int smtpPort;
}
```

**Using `@ConfigurationProperties` (preferred for groups of related properties):**
```java
@ConfigurationProperties(prefix = "email.smtp")
public class SmtpProperties {
    private String host;
    private int port = 587; // default
    // getters and setters
}
```

> `@ConfigurationProperties` is preferred because it's **type-safe**, **validated** (can use JSR-380 annotations), **immutable** (with constructor binding), and **documented** via metadata generation.

---

## 10. Understanding "Convention over Configuration" in Practice

This principle is central to Spring Boot's design. Here's what it looks like concretely:

| What You Want | Convention (Zero Config) | Override (Your Config) |
|---------------|-------------------------|----------------------|
| Web server port | `8080` | `server.port=9090` |
| Context path | `/` | `server.servlet.context-path=/api` |
| DataSource | Auto-configured from classpath (H2/Postgres/MySQL) | Define a `@Bean DataSource` yourself |
| JSON serialization | Jackson with sensible defaults | Customize `ObjectMapper` bean |
| Logging | Logback, INFO level, console output | `logback-spring.xml` or `logging.level.*` properties |
| Component scan | Package of `@SpringBootApplication` + sub-packages | `@ComponentScan(basePackages = ...)` |
| Transaction manager | Auto-configured `PlatformTransactionManager` | Define your own `@Bean TransactionManager` |

**The mental model:** Spring Boot creates beans with sensible defaults. If you define your own bean of the same type, **yours wins** (via `@ConditionalOnMissingBean`). You're always in control.

---

## 11. Key Mental Model: The Container Lifecycle (Preview)

Here's a simplified view of the container lifecycle phases. Page 3 dives into full detail:

```
╔═══════════════════════════════════════════════════════════╗
║  Phase 1: DEFINITION PHASE                               ║
║  ┌─────────────────────────────────────────────────────┐  ║
║  │ • Scan for @Component classes                       │  ║
║  │ • Process @Configuration classes                    │  ║
║  │ • Process @Import and auto-configuration            │  ║
║  │ • Create BeanDefinition objects                     │  ║
║  │ • BeanFactoryPostProcessors modify definitions      │  ║
║  └─────────────────────────────────────────────────────┘  ║
╠═══════════════════════════════════════════════════════════╣
║  Phase 2: INSTANTIATION PHASE                            ║
║  ┌─────────────────────────────────────────────────────┐  ║
║  │ • Create bean instances (constructors called)       │  ║
║  │ • Inject dependencies (DI happens)                  │  ║
║  │ • BeanPostProcessors run (proxies created, etc.)    │  ║
║  │ • @PostConstruct methods called                     │  ║
║  │ • InitializingBean.afterPropertiesSet() called      │  ║
║  └─────────────────────────────────────────────────────┘  ║
╠═══════════════════════════════════════════════════════════╣
║  Phase 3: READY PHASE                                    ║
║  ┌─────────────────────────────────────────────────────┐  ║
║  │ • ApplicationContext is refreshed                   │  ║
║  │ • ApplicationRunner / CommandLineRunner execute      │  ║
║  │ • Embedded server starts (if web app)               │  ║
║  │ • Application is ready to serve requests            │  ║
║  └─────────────────────────────────────────────────────┘  ║
╠═══════════════════════════════════════════════════════════╣
║  Phase 4: SHUTDOWN PHASE                                 ║
║  ┌─────────────────────────────────────────────────────┐  ║
║  │ • @PreDestroy methods called                        │  ║
║  │ • DisposableBean.destroy() called                   │  ║
║  │ • Custom destroy methods called                     │  ║
║  │ • ApplicationContext closed                         │  ║
║  └─────────────────────────────────────────────────────┘  ║
╚═══════════════════════════════════════════════════════════╝
```

---

## 12. Common Interview Questions — Page 2 Topics

| Question | What They're Testing |
|----------|---------------------|
| "What's the difference between `BeanFactory` and `ApplicationContext`?" | Do you know the container hierarchy and what `ApplicationContext` adds? |
| "How does Spring resolve dependencies when multiple beans match a type?" | Do you know the `@Primary` → `@Qualifier` → name matching resolution chain? |
| "What's the difference between `@Configuration` and `@Component` with `@Bean` methods?" | Do you understand CGLIB proxy behavior and singleton guarantees? |
| "Why is constructor injection preferred?" | Can you articulate immutability, testability, and explicit dependencies? |
| "Where does `application.yml` sit in the property precedence order?" | Do you understand the 17-source property hierarchy? |
| "What is a `BeanDefinition`?" | Do you know that beans have a blueprint phase before instantiation? |
| "What does `@SpringBootApplication` actually do?" | Can you deconstruct it into `@Configuration` + `@EnableAutoConfiguration` + `@ComponentScan`? |

---

## 13. What's Coming Next

Page 3 goes **under the hood** into the architecture and internal execution flow:

- **The complete `SpringApplication.run()` execution sequence** — every step from JVM entry to application readiness
- **Bean lifecycle in exhaustive detail** — all 11 stages from `BeanDefinition` to destruction
- **`BeanPostProcessor` internals** — how Spring creates proxies, processes annotations, and weaves behavior
- **Auto-configuration internals** — the exact mechanism of `@Conditional` evaluation
- **Circular dependency detection and resolution** — and why Spring is removing support for it
- **Context refresh internals** — what `AbstractApplicationContext.refresh()` actually does (the 13-step process)

---

**Reply "Next" or "Continue" to generate Page 3.**
