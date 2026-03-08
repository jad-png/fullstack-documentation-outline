# Page 7: Bean Scopes & Lifecycle Hooks

> **Goal of this page:** Master every bean scope Spring offers, understand when and how beans are created and destroyed in each scope, learn how scope proxies solve the "narrow scope injected into wide scope" problem, and exhaustively cover every lifecycle callback mechanism. This is essential knowledge for building production-grade applications and a frequent senior interview topic.

---

## 1. Bean Scopes — Overview

A **scope** defines the **lifecycle and visibility** of a bean instance — how many instances exist and how long they live.

| Scope | Instances | Lifetime | Destruction |
|-------|-----------|----------|-------------|
| **singleton** | 1 per ApplicationContext | Entire application lifetime | On context close |
| **prototype** | New instance per injection/lookup | Until garbage collected | **Spring does NOT destroy** |
| **request** | 1 per HTTP request | Single HTTP request | End of request |
| **session** | 1 per HTTP session | Entire user session | Session invalidation |
| **application** | 1 per ServletContext | Entire web application | ServletContext shutdown |
| **websocket** | 1 per WebSocket session | WebSocket connection lifetime | Connection close |

---

## 2. Singleton Scope (Default)

### 2.1 Behavior

- **One instance per Spring ApplicationContext** (not per JVM — if you have two contexts, you have two instances)
- Created **eagerly at startup** (during `finishBeanFactoryInitialization()` in the refresh cycle)
- Shared across all injection points — every class that injects this bean gets the **same object reference**
- Destroyed when the ApplicationContext is closed

```java
@Service // Singleton by default
public class OrderService {
    // One instance shared by ALL controllers, services, etc. that inject it
}
```

### 2.2 Thread Safety Implications

Since singleton beans are shared across all request threads, they **must be thread-safe**:

```java
@Service
public class OrderService {
    
    // ❌ DANGER: Mutable shared state — NOT thread-safe
    private int orderCount = 0;
    
    public void createOrder(Order order) {
        orderCount++; // Race condition! Multiple threads increment simultaneously
    }
}

@Service
public class OrderService {
    
    // ✅ SAFE: Stateless — no mutable fields
    private final OrderRepository repository; // immutable reference (the repo itself is thread-safe)
    
    public OrderService(OrderRepository repository) {
        this.repository = repository;
    }
    
    public void createOrder(Order order) {
        repository.save(order); // Each call is independent
    }
}
```

**Rules for thread-safe singletons:**
- **No mutable instance fields** (all fields should be `final` and injected via constructor)
- Use **local variables** for request-specific data (stack-confined, inherently thread-safe)
- If you must have mutable state, use `AtomicInteger`, `ConcurrentHashMap`, or synchronization
- Prefer **stateless** services — pass data through method parameters, return results

> **Analogy:** A singleton bean is like a public library in a town. Everyone shares the same building and books. If someone tears a page out of a book (mutates state), everyone is affected. The building is safe to use concurrently only if visitors follow rules (thread-safety conventions).

### 2.3 Singleton vs. Java's Singleton Pattern

| Aspect | Spring Singleton Scope | GoF Singleton Pattern |
|--------|----------------------|----------------------|
| Scope | One instance per **ApplicationContext** | One instance per **ClassLoader** (JVM-wide) |
| Enforcement | Framework manages creation | Private constructor + static method |
| Multiple instances | Possible (multiple contexts) | Not possible (by design) |
| Testability | Easy (inject mocks) | Hard (static reference, tight coupling) |
| Lifecycle | Managed (init/destroy callbacks) | Unmanaged |

---

## 3. Prototype Scope

### 3.1 Behavior

- **New instance created every time** the bean is requested (injected or looked up)
- Spring creates and configures the bean, then **hands it off** — no further management
- **`@PreDestroy` is NOT called** by Spring — Spring doesn't track prototype instances after creation

```java
@Component
@Scope("prototype")
public class ShoppingCart {
    
    private final List<Item> items = new ArrayList<>();
    
    public void addItem(Item item) {
        items.add(item);
    }
    
    @PreDestroy
    public void cleanup() {
        // ⚠️ THIS WILL NEVER BE CALLED BY SPRING for prototype beans
        items.clear();
    }
}
```

### 3.2 The Prototype-into-Singleton Trap

This is a **classic mistake** and a common interview question:

```java
@Component
@Scope("prototype")
public class ShoppingCart { }

@Service // Singleton!
public class OrderService {
    
    private final ShoppingCart cart; // Injected ONCE at startup
    
    public OrderService(ShoppingCart cart) {
        this.cart = cart; // This is always the SAME cart instance!
    }
    
    public void processOrder() {
        cart.addItem(item); // ❌ Every request shares the same cart!
    }
}
```

**The problem:** The singleton `OrderService` is created once. At creation time, Spring creates ONE `ShoppingCart` and injects it. That's the last time injection happens. Every subsequent call to `processOrder()` uses the **same cart**.

### 3.3 Solutions to the Prototype-into-Singleton Problem

**Solution 1: `ObjectProvider<T>` (Recommended)**

```java
@Service
public class OrderService {
    
    private final ObjectProvider<ShoppingCart> cartProvider;
    
    public OrderService(ObjectProvider<ShoppingCart> cartProvider) {
        this.cartProvider = cartProvider;
    }
    
    public void processOrder() {
        ShoppingCart cart = cartProvider.getObject(); // New instance every call ✅
        cart.addItem(item);
    }
}
```

**Solution 2: `Provider<T>` (Jakarta/JSR-330)**

```java
@Service
public class OrderService {
    
    private final Provider<ShoppingCart> cartProvider;
    
    public OrderService(Provider<ShoppingCart> cartProvider) {
        this.cartProvider = cartProvider;
    }
    
    public void processOrder() {
        ShoppingCart cart = cartProvider.get(); // New instance ✅
    }
}
```

**Solution 3: `@Lookup` Method Injection**

```java
@Service
public abstract class OrderService {
    
    @Lookup
    protected abstract ShoppingCart createCart(); // Spring overrides this!
    
    public void processOrder() {
        ShoppingCart cart = createCart(); // New instance every call ✅
        cart.addItem(item);
    }
}
```

Spring generates a subclass at runtime (CGLIB) that overrides `createCart()` to call `beanFactory.getBean(ShoppingCart.class)` every time.

**Solution 4: Scoped Proxy**

```java
@Component
@Scope(value = "prototype", proxyMode = ScopedProxyMode.TARGET_CLASS)
public class ShoppingCart { }

@Service
public class OrderService {
    
    private final ShoppingCart cart; // This is a PROXY, not a real cart
    
    public OrderService(ShoppingCart cart) {
        this.cart = cart; // Proxy injected
    }
    
    public void processOrder() {
        cart.addItem(item); // Proxy delegates to a NEW cart each time ✅
    }
}
```

> **Recommended approach:** `ObjectProvider<T>` is the most explicit, readable, and debuggable. `@Lookup` is clean but requires an abstract method. Scoped proxies work but hide the prototype behavior.

### 3.4 Why Spring Doesn't Destroy Prototype Beans

Once Spring creates a prototype bean and gives it to the caller, it has **no reference** to it. Spring doesn't maintain a list of created prototypes (that would defeat the purpose — they could be millions). Without a reference, Spring can't call `@PreDestroy`.

**If you need cleanup on prototype beans, implement it yourself:**

```java
@Component
@Scope("prototype")
public class DatabaseConnection implements AutoCloseable {
    
    @Override
    public void close() {
        // Manual cleanup
    }
}

// Caller is responsible for cleanup:
try (DatabaseConnection conn = context.getBean(DatabaseConnection.class)) {
    conn.execute(query);
} // close() called here
```

---

## 4. Web Scopes: Request, Session, Application

These scopes are **only available** in a web-aware `ApplicationContext` (Spring MVC or WebFlux).

### 4.1 Request Scope

```java
@Component
@Scope(value = WebApplicationContext.SCOPE_REQUEST, 
       proxyMode = ScopedProxyMode.TARGET_CLASS)
// Or equivalently:
@RequestScope  // Shortcut annotation (Spring 4.3+)
public class RequestContext {
    
    private String correlationId;
    private Instant startTime = Instant.now();
    private final Map<String, Object> attributes = new HashMap<>();
    
    @PostConstruct
    public void init() {
        this.correlationId = UUID.randomUUID().toString();
    }
    
    @PreDestroy
    public void cleanup() {
        // Called at the END of the HTTP request ✅
        log.info("Request {} took {}ms", correlationId, 
                 Duration.between(startTime, Instant.now()).toMillis());
    }
    
    // Getters and setters...
}
```

**Behavior:**
- New instance created for **each HTTP request**
- Available to all beans processing that request (controllers, services, filters)
- Destroyed when the HTTP response is committed
- `@PreDestroy` IS called (unlike prototype)

### 4.2 Session Scope

```java
@Component
@SessionScope  // Shortcut for @Scope(value = "session", proxyMode = TARGET_CLASS)
public class UserPreferences {
    
    private String theme = "light";
    private String language = "en";
    private int pageSize = 20;
    
    // Stored in the HTTP session — persists across requests for the same user
}
```

**Behavior:**
- One instance per **HTTP session** (per user)
- Persists across multiple requests from the same browser session
- Destroyed when the session expires or is invalidated
- Backed by `HttpSession` — subject to session timeout settings

### 4.3 Application Scope

```java
@Component
@ApplicationScope
public class GlobalCounter {
    
    private final AtomicLong requestCount = new AtomicLong(0);
    
    public long incrementAndGet() {
        return requestCount.incrementAndGet();
    }
}
```

**Behavior:**
- One instance per **`ServletContext`** (per web application)
- Similar to singleton, but scoped to the `ServletContext` rather than the `ApplicationContext`
- In most Spring Boot apps, these are functionally identical
- Differences appear when multiple `ApplicationContext`s share a `ServletContext` (rare)

### 4.4 WebSocket Scope

```java
@Component
@Scope(value = "websocket", proxyMode = ScopedProxyMode.TARGET_CLASS)
public class WebSocketSessionData {
    
    private String username;
    private Set<String> subscribedChannels = new HashSet<>();
    
    // One instance per WebSocket session
}
```

---

## 5. Scope Proxies — Solving the Narrow-into-Wide Problem

### 5.1 The Problem

When a **narrower-scoped** bean (request) is injected into a **wider-scoped** bean (singleton), the singleton is created once, but the request bean should be different for each HTTP request:

```java
@RequestScope
public class RequestContext { }

@Service // Singleton — created ONCE at startup
public class OrderService {
    
    private final RequestContext requestContext; // What gets injected??
    
    // At startup time, there IS no HTTP request — RequestContext can't exist!
    public OrderService(RequestContext requestContext) {
        this.requestContext = requestContext; // ❌ Would fail without a proxy
    }
}
```

### 5.2 The Solution: Scoped Proxies

`ScopedProxyMode.TARGET_CLASS` (or `INTERFACES`) creates a **CGLIB proxy** that delegates to the correct scope:

```java
@Component
@Scope(value = "request", proxyMode = ScopedProxyMode.TARGET_CLASS)
public class RequestContext {
    private String correlationId;
}
```

**How the proxy works:**

```
At startup (no HTTP request):
┌──────────────┐     ┌─────────────────────────────┐
│ OrderService │────▶│ RequestContext$$Proxy        │  ← Lightweight proxy
│ (singleton)  │     │ (holds reference to scope)  │     Created at startup
└──────────────┘     └─────────────────────────────┘     No real RequestContext

During HTTP Request #1:
┌──────────────┐     ┌─────────────────────────────┐     ┌────────────────────┐
│ OrderService │────▶│ RequestContext$$Proxy        │────▶│ RequestContext #1  │
│              │     │   "What scope am I?"         │     │ correlationId=abc  │
│              │     │   → request scope            │     └────────────────────┘
│              │     │   "Get/create for current    │
│              │     │    request"                  │
└──────────────┘     └─────────────────────────────┘

During HTTP Request #2 (concurrent):
┌──────────────┐     ┌─────────────────────────────┐     ┌────────────────────┐
│ OrderService │────▶│ RequestContext$$Proxy        │────▶│ RequestContext #2  │
│ (same inst)  │     │ (same proxy object)         │     │ correlationId=xyz  │
└──────────────┘     └─────────────────────────────┘     └────────────────────┘
```

The proxy delegates to the correct bean instance based on the **current scope context** (the current HTTP request, stored in a `ThreadLocal`).

### 5.3 ScopedProxyMode Options

| Mode | Behavior |
|------|----------|
| `DEFAULT` | No proxy (same as `NO`) |
| `NO` | No proxy — will fail if injected into a wider scope |
| `INTERFACES` | JDK dynamic proxy — target must implement an interface |
| `TARGET_CLASS` | CGLIB proxy — works with classes (no interface needed, recommended) |

### 5.4 How Scope Context Is Stored

For web scopes, Spring uses `RequestContextHolder` — a `ThreadLocal`-based mechanism:

```java
// Simplified internal mechanism
public class RequestContextHolder {
    
    private static final ThreadLocal<RequestAttributes> requestAttributes = 
        new ThreadLocal<>();
    
    public static RequestAttributes currentRequestAttributes() {
        return requestAttributes.get(); // Returns the current request's attributes
    }
}
```

- **Request scope:** Bean stored as an attribute of the current `HttpServletRequest`
- **Session scope:** Bean stored as an attribute of the current `HttpSession`
- **Thread binding:** The Servlet container binds the request to the thread; Spring's `RequestContextFilter` exposes it via `ThreadLocal`

> **Critical implication:** Web-scoped beans **only work on the request thread**. If you spawn a new thread (`@Async`, `CompletableFuture`, manual thread), the new thread has no `RequestContextHolder` binding — accessing a request-scoped bean will fail with `IllegalStateException: No thread-bound request found`.

---

## 6. Custom Scopes

### 6.1 Implementing a Custom Scope

You can create your own scope by implementing the `Scope` interface:

```java
public class TenantScope implements Scope {
    
    private final ThreadLocal<Map<String, Object>> scopedObjects = 
        ThreadLocal.withInitial(HashMap::new);
    
    @Override
    public Object get(String name, ObjectFactory<?> objectFactory) {
        Map<String, Object> scope = scopedObjects.get();
        return scope.computeIfAbsent(name, k -> objectFactory.getObject());
    }
    
    @Override
    public Object remove(String name) {
        return scopedObjects.get().remove(name);
    }
    
    @Override
    public void registerDestructionCallback(String name, Runnable callback) {
        // Store callback to run when scope ends
    }
    
    @Override
    public Object resolveContextualObject(String key) {
        return null; // Optional: resolve scope-specific references
    }
    
    @Override
    public String getConversationId() {
        return TenantContext.getCurrentTenantId(); // Identifies the current scope context
    }
}
```

### 6.2 Registering a Custom Scope

```java
@Configuration
public class ScopeConfig {
    
    @Bean
    public static CustomScopeConfigurer customScopeConfigurer() {
        CustomScopeConfigurer configurer = new CustomScopeConfigurer();
        configurer.addScope("tenant", new TenantScope());
        return configurer;
    }
}

// Usage:
@Component
@Scope("tenant")
public class TenantConfiguration {
    // One instance per tenant
}
```

**Real-world use cases for custom scopes:**
- **Tenant scope** — one instance per tenant in a multi-tenant application
- **Conversation scope** — one instance per multi-step wizard/workflow
- **Thread scope** — one instance per thread (useful for batch processing)
- **Feature flag scope** — different instances based on feature flags

---

## 7. Lifecycle Callbacks — Complete Reference

### 7.1 The Full Callback Order

Every singleton bean can use multiple lifecycle callback mechanisms. Here they are in **execution order**:

```
═══════════════════════════════════════════════════════════
  INITIALIZATION CALLBACKS (in order of execution)
═══════════════════════════════════════════════════════════

  1. @PostConstruct                     (JSR-250 annotation)
     └── Standard, clean, no Spring dependency
  
  2. InitializingBean.afterPropertiesSet()   (Spring interface)
     └── Couples code to Spring; use for framework code
  
  3. @Bean(initMethod = "init")         (Custom method)
     └── For third-party classes where you can't add annotations
  
═══════════════════════════════════════════════════════════
  DESTRUCTION CALLBACKS (in order of execution)
═══════════════════════════════════════════════════════════

  1. @PreDestroy                        (JSR-250 annotation)
     └── Standard, clean, no Spring dependency
  
  2. DisposableBean.destroy()           (Spring interface)
     └── Couples code to Spring; use for framework code
  
  3. @Bean(destroyMethod = "close")     (Custom method)
     └── For third-party classes
     └── Default: Spring auto-detects close()/shutdown() methods!
```

### 7.2 @PostConstruct — The Primary Initialization Callback

```java
@Service
public class CacheService {
    
    private final DataRepository repository;
    private Map<String, Data> cache;
    
    public CacheService(DataRepository repository) {
        this.repository = repository;
        // DON'T initialize cache here — repository might not be fully ready
        // (especially with setter injection or AOP proxies)
    }
    
    @PostConstruct
    public void init() {
        // ✅ SAFE — all dependencies are injected, all @Autowired fields populated
        this.cache = repository.findAll().stream()
            .collect(Collectors.toMap(Data::getKey, Function.identity()));
        log.info("Cache initialized with {} entries", cache.size());
    }
    
    @PreDestroy
    public void shutdown() {
        log.info("Clearing cache of {} entries", cache.size());
        cache.clear();
    }
}
```

**Key points about `@PostConstruct`:**
- Called **after** constructor injection AND field/setter injection
- Called **before** `BeanPostProcessor.postProcessAfterInitialization()` (i.e., before AOP proxies)
- The bean is **not yet proxied** — `@Transactional` methods won't work if called from `@PostConstruct`
- Called exactly **once** (for singletons)
- Method must be `void`, take no arguments, and throw no checked exceptions
- Part of `jakarta.annotation` (JSR-250) — not Spring-specific

### 7.3 InitializingBean — The Spring Interface Approach

```java
@Service
public class HealthCheckService implements InitializingBean {
    
    @Override
    public void afterPropertiesSet() throws Exception {
        // Called after @PostConstruct (if both exist)
        performInitialHealthCheck();
    }
}
```

**When to use:** In Spring framework code or libraries where you need guaranteed execution within the Spring lifecycle. For application code, prefer `@PostConstruct`.

### 7.4 @Bean(initMethod / destroyMethod)

For third-party classes where you can't add `@PostConstruct`:

```java
@Configuration
public class InfraConfig {
    
    @Bean(initMethod = "start", destroyMethod = "stop")
    public ThirdPartyService thirdPartyService() {
        ThirdPartyService service = new ThirdPartyService();
        service.setConfig(config);
        return service;
        // Spring will call service.start() after creation
        // Spring will call service.stop() on shutdown
    }
}
```

**Auto-detection of destroy methods:** If no `destroyMethod` is specified, Spring automatically looks for `close()` or `shutdown()` methods on the bean. To disable: `@Bean(destroyMethod = "")`.

### 7.5 SmartInitializingSingleton — After ALL Singletons Are Created

```java
@Component
public class SystemVerifier implements SmartInitializingSingleton {
    
    @Override
    public void afterSingletonsInstantiated() {
        // Called ONCE after ALL singleton beans have been created and initialized
        // Useful for verification that requires all beans to exist
        log.info("All singletons ready — performing system integrity check");
        verifyAllServicesHealthy();
    }
}
```

**Execution order:**
1. All singletons created (including `@PostConstruct` / `afterPropertiesSet()` for each)
2. `SmartInitializingSingleton.afterSingletonsInstantiated()` called on qualifying beans
3. `ApplicationRunner` / `CommandLineRunner` called
4. Server starts accepting requests

### 7.6 SmartLifecycle — Fine-Grained Start/Stop Control

`SmartLifecycle` provides **phased** startup and shutdown, which is critical for services that must start/stop in a specific order:

```java
@Component
public class MessageConsumer implements SmartLifecycle {
    
    private volatile boolean running = false;
    
    @Override
    public void start() {
        // Called during ApplicationContext refresh
        // Start consuming messages from Kafka/RabbitMQ
        running = true;
        log.info("Message consumer started");
    }
    
    @Override
    public void stop() {
        // Called during ApplicationContext close
        // Stop consuming messages gracefully
        running = false;
        log.info("Message consumer stopped");
    }
    
    @Override
    public boolean isRunning() {
        return running;
    }
    
    @Override
    public int getPhase() {
        // Lower phase = starts FIRST, stops LAST
        // Higher phase = starts LAST, stops FIRST
        // Default is 0. Embedded server is Integer.MAX_VALUE (starts last, stops first)
        return 100;
    }
    
    @Override
    public boolean isAutoStartup() {
        return true; // Start automatically with the context
    }
    
    @Override
    public void stop(Runnable callback) {
        // Async stop — call callback.run() when done
        stop();
        callback.run(); // Signal completion
    }
}
```

**Phase ordering in shutdown:**

```
Shutdown Signal
│
├── Phase Integer.MAX_VALUE (FIRST to stop)
│   └── Embedded server stops accepting new requests
│
├── Phase 100
│   └── Message consumer stops
│
├── Phase 50
│   └── Background scheduler stops
│
├── Phase 0 (DEFAULT — LAST to stop)
│   └── Default lifecycle beans
│
└── @PreDestroy / DisposableBean.destroy()
    └── Individual bean destruction
```

> **Real-world use:** In a microservice, you want the server to stop accepting requests FIRST, then wait for in-flight requests to complete, then stop message consumers. `SmartLifecycle` phases give you this control.

### 7.7 ApplicationRunner and CommandLineRunner

```java
@Component
@Order(1) // Runs first
public class DataMigrationRunner implements ApplicationRunner {
    
    @Override
    public void run(ApplicationArguments args) throws Exception {
        // Access parsed command-line args
        boolean migrate = args.containsOption("migrate");
        List<String> profiles = args.getOptionValues("profile");
        
        if (migrate) {
            performDataMigration();
        }
    }
}

@Component
@Order(2) // Runs second
public class CacheWarmupRunner implements CommandLineRunner {
    
    @Override
    public void run(String... args) throws Exception {
        // Access raw command-line args
        warmupCaches();
    }
}
```

**Differences:**

| Feature | `CommandLineRunner` | `ApplicationRunner` |
|---------|-------------------|-------------------|
| Arguments | Raw `String[] args` | Parsed `ApplicationArguments` (option args, non-option args) |
| Use case | Simple startup tasks | When you need to parse command-line options |
| Timing | After all singletons initialized, before server accepts requests | Same |

### 7.8 Lifecycle Callback Complete Timeline

```
╔════════════════════════════════════════════════════════════════════╗
║                    COMPLETE LIFECYCLE TIMELINE                     ║
╠════════════════════════════════════════════════════════════════════╣
║                                                                    ║
║  STARTUP:                                                          ║
║  ─────────────────────────────────────────────────────────         ║
║  1.  Constructor called (with injected dependencies)               ║
║  2.  @Autowired setter/field injection                             ║
║  3.  BeanNameAware.setBeanName()                                   ║
║  4.  BeanFactoryAware.setBeanFactory()                             ║
║  5.  ApplicationContextAware.setApplicationContext()               ║
║  6.  BeanPostProcessor.postProcessBeforeInitialization()           ║
║  7.  ► @PostConstruct ◄                                           ║
║  8.  InitializingBean.afterPropertiesSet()                         ║
║  9.  @Bean(initMethod = "customInit")                              ║
║  10. BeanPostProcessor.postProcessAfterInitialization()            ║
║      └── AOP PROXY CREATED HERE                                    ║
║  11. SmartInitializingSingleton.afterSingletonsInstantiated()       ║
║      └── After ALL singletons created                              ║
║  12. SmartLifecycle.start() — by phase order                       ║
║  13. ContextRefreshedEvent published                               ║
║  14. Embedded server starts accepting connections                  ║
║  15. ApplicationStartedEvent published                             ║
║  16. ApplicationRunner.run() / CommandLineRunner.run()             ║
║  17. ApplicationReadyEvent published                               ║
║                                                                    ║
║  ═══════════ APPLICATION IS RUNNING ═══════════                    ║
║                                                                    ║
║  SHUTDOWN:                                                         ║
║  ─────────────────────────────────────────────────────────         ║
║  18. ContextClosedEvent published                                  ║
║  19. SmartLifecycle.stop() — REVERSE phase order                   ║
║      └── Embedded server stops (highest phase, stops first)        ║
║      └── In-flight requests drain (graceful shutdown)              ║
║  20. ► @PreDestroy ◄                                               ║
║  21. DisposableBean.destroy()                                      ║
║  22. @Bean(destroyMethod = "customDestroy")                        ║
║  23. ApplicationContext closed                                     ║
║                                                                    ║
╚════════════════════════════════════════════════════════════════════╝
```

---

## 8. Practical Patterns Using Scopes and Lifecycle

### 8.1 Pattern: Request-Scoped Audit Context

```java
@Component
@RequestScope
public class AuditContext {
    
    private String userId;
    private String action;
    private final Instant timestamp = Instant.now();
    private final List<String> changes = new ArrayList<>();
    
    @PreDestroy
    public void flush() {
        // Automatically save audit trail when request completes
        auditRepository.save(new AuditEntry(userId, action, changes, timestamp));
    }
}

@Service
public class OrderService {
    
    private final AuditContext auditContext; // Proxy to request-scoped bean
    
    public void updateOrder(Order order) {
        auditContext.setAction("UPDATE_ORDER");
        auditContext.addChange("status: " + order.getStatus());
        // AuditContext.flush() called automatically at request end
    }
}
```

### 8.2 Pattern: Lazy-Initialized Expensive Resource

```java
@Service
public class ReportEngine implements SmartInitializingSingleton {
    
    private volatile MLModel model; // Loaded lazily on first use
    private final AtomicBoolean initialized = new AtomicBoolean(false);
    
    @Override
    public void afterSingletonsInstantiated() {
        // Start async model loading after all beans are ready
        CompletableFuture.runAsync(this::loadModel);
    }
    
    private void loadModel() {
        this.model = MLModel.loadFromFile("/models/prediction-v3.bin");
        initialized.set(true);
        log.info("ML model loaded successfully");
    }
    
    public Prediction predict(Data input) {
        if (!initialized.get()) {
            throw new ServiceUnavailableException("Model still loading");
        }
        return model.predict(input);
    }
}
```

### 8.3 Pattern: Graceful Shutdown with SmartLifecycle

```java
@Component
public class BackgroundJobProcessor implements SmartLifecycle {
    
    private final ExecutorService executor = Executors.newFixedThreadPool(5);
    private volatile boolean running = false;
    
    @Override
    public int getPhase() {
        return 50; // Stop before default phase (0), but after server (MAX_VALUE)
    }
    
    @Override
    public void start() {
        running = true;
        for (int i = 0; i < 5; i++) {
            executor.submit(this::processJobs);
        }
    }
    
    @Override
    public void stop(Runnable callback) {
        running = false;
        executor.shutdown();
        try {
            // Wait up to 30 seconds for in-progress jobs to complete
            if (executor.awaitTermination(30, TimeUnit.SECONDS)) {
                log.info("All background jobs completed");
            } else {
                log.warn("Some jobs did not complete within 30 seconds");
                executor.shutdownNow();
            }
        } catch (InterruptedException e) {
            executor.shutdownNow();
            Thread.currentThread().interrupt();
        }
        callback.run(); // Signal that shutdown phase is complete
    }
    
    @Override
    public boolean isRunning() { return running; }
    
    @Override
    public boolean isAutoStartup() { return true; }
    
    private void processJobs() {
        while (running) {
            // Process jobs from queue
        }
    }
}
```

---

## 9. Common Interview Questions — Page 7 Topics

| Question | What They're Testing |
|----------|---------------------|
| "What bean scopes does Spring support?" | Can you name all six and explain when each is used? |
| "What happens if you inject a prototype bean into a singleton?" | You get the same prototype instance forever. Fix with `ObjectProvider`, `@Lookup`, or scoped proxy |
| "Does Spring call `@PreDestroy` on prototype beans?" | **No** — Spring doesn't track prototype instances after creation |
| "How does a request-scoped bean get injected into a singleton?" | Via a **scoped proxy** (CGLIB) that delegates to the correct instance for the current request's `ThreadLocal` |
| "What's the difference between `@PostConstruct` and `InitializingBean`?" | `@PostConstruct` is JSR-250 standard, called first; `InitializingBean` is Spring-specific, called second |
| "When is `@PostConstruct` called relative to AOP proxy creation?" | **Before** — proxies are created in `postProcessAfterInitialization`, `@PostConstruct` runs in `postProcessBeforeInitialization` |
| "How would you ensure ordered shutdown?" | `SmartLifecycle` with phases — higher phase stops first (server), lower phase stops later (background tasks) |
| "What is `SmartInitializingSingleton`?" | Callback that runs once ALL singletons are created and initialized — good for cross-bean verification |
| "Can you access request-scoped beans in `@Async` methods?" | Not by default — the new thread has no `RequestContextHolder`. You'd need to propagate the context manually |

---

## 10. What's Coming Next

Page 8 dives into **Configuration & Profiles**:

- **`@Configuration` class processing internals** — full vs. lite mode recap, `@Import`, `ImportSelector`, `ImportBeanDefinitionRegistrar`
- **`@Profile` mechanism** — how profiles activate beans, profile expressions (`!`, `&`, `|`)
- **Profile-specific configuration files** — `application-{profile}.yml`, precedence rules
- **`@Conditional` custom conditions** — beyond the built-in conditions, writing business-specific conditions
- **Configuration composition patterns** — modular configuration, `@Import` chains, grouped configs
- **Property source precedence** — complete 17-level hierarchy with practical examples

---

**Reply "Next" or "Continue" to generate Page 8.**
