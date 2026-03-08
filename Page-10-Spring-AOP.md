# Page 10: Spring AOP (Aspect-Oriented Programming)

> **Goal of this page:** Deeply understand Aspect-Oriented Programming in Spring — what problems it solves, how proxies implement it under the hood, how to write aspects with `@Aspect`, master pointcut expression syntax, understand advice ordering, confront the self-invocation trap, and know when to choose Spring AOP vs full AspectJ. AOP is the foundation for `@Transactional`, `@Cacheable`, `@Async`, `@Secured`, and many other Spring features.

---

## 1. The Problem AOP Solves

### 1.1 Cross-Cutting Concerns

Some behaviors span multiple classes and don't fit cleanly into an object hierarchy:

```
OrderService          PaymentService         UserService
┌───────────────┐    ┌───────────────┐     ┌───────────────┐
│ ┌─ logging ─┐ │    │ ┌─ logging ─┐ │     │ ┌─ logging ─┐ │
│ ┌─ security ┐│    │ ┌─ security ┐│     │ ┌─ security ┐│
│ ┌─ tx mgmt ─┐│    │ ┌─ tx mgmt ─┐│     │ ┌─ tx mgmt ─┐│
│ ┌─ metrics ─┐│    │ ┌─ metrics ─┐│     │ ┌─ metrics ─┐│
│               │    │               │     │               │
│  BUSINESS     │    │  BUSINESS     │     │  BUSINESS     │
│  LOGIC        │    │  LOGIC        │     │  LOGIC        │
│               │    │               │     │               │
└───────────────┘    └───────────────┘     └───────────────┘
```

Without AOP, you'd copy-paste logging, security checks, transaction management, and metrics into every method. This creates:
- **Code duplication** — the same concern repeated across classes
- **Tangled code** — business logic mixed with infrastructure concerns
- **Scatter** — changing the logging format means editing dozens of files

### 1.2 AOP Solution

AOP lets you define cross-cutting behavior **once**, in an **aspect**, and apply it **declaratively**:

```
┌─────────────────────────────────────────────────┐
│ Logging Aspect        → applied across all       │
│ Security Aspect       → applied across all       │
│ Transaction Aspect    → applied where needed     │
│ Metrics Aspect        → applied across all       │
└─────────────────────────────────────────────────┘
         ↓ woven into ↓
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ OrderService │  │PaymentService│  │ UserService  │
│  (pure       │  │  (pure       │  │  (pure       │
│   business   │  │   business   │  │   business   │
│   logic)     │  │   logic)     │  │   logic)     │
└──────────────┘  └──────────────┘  └──────────────┘
```

> **Analogy:** AOP is like a **security camera system** in a building. Each room (service class) doesn't need its own camera logic. The security system (aspect) is installed once and monitors all rooms transparently.

---

## 2. AOP Terminology — Precise Definitions

| Term | Definition | Example |
|------|-----------|---------|
| **Aspect** | A module that encapsulates a cross-cutting concern | `LoggingAspect`, `TransactionAspect` |
| **Join Point** | A point during execution where an aspect can be applied. In Spring AOP, this is **always a method execution** | `orderService.placeOrder()` being called |
| **Pointcut** | A predicate that matches join points — "which methods?" | `execution(* com.example.service.*.*(..))` |
| **Advice** | The action taken at a join point — "what to do?" | Log before method, commit after method |
| **Target Object** | The object being advised (the original bean) | The actual `OrderService` instance |
| **AOP Proxy** | The wrapper object created by Spring (JDK proxy or CGLIB subclass) | The proxy that intercepts calls to `OrderService` |
| **Weaving** | The process of applying aspects to target objects | Spring does this at **runtime** (proxy creation) |
| **Advisor** | A Spring-specific concept: a pointcut + a single piece of advice | `TransactionInterceptor` + `TransactionAttributeSourcePointcut` |
| **Introduction** | Adding new interfaces/methods to existing classes via AOP | Making all services implement `Auditable` |

**Critical distinction:** In Spring AOP, a join point is **always a method execution**. AspectJ supports field access, constructor calls, exception handlers, etc. Spring AOP does not.

---

## 3. How Spring AOP Works Under the Hood

### 3.1 Proxy-Based AOP

Spring AOP is **proxy-based** — it creates a wrapper around your bean that intercepts method calls:

```
Caller                    AOP Proxy                   Target Object
  │                          │                              │
  │  orderService.place()    │                              │
  ├─────────────────────────►│                              │
  │                          │  @Before advice              │
  │                          │  (logging, security check)   │
  │                          │                              │
  │                          │  target.place()              │
  │                          ├─────────────────────────────►│
  │                          │                              │ execute business logic
  │                          │◄─────────────────────────────┤
  │                          │                              │
  │                          │  @AfterReturning advice      │
  │                          │  (metrics, audit)            │
  │                          │                              │
  │◄─────────────────────────┤                              │
  │      result              │                              │
```

### 3.2 JDK Dynamic Proxy vs CGLIB — AOP Context

```
Decision point: When creating the AOP proxy for a bean:
│
├── Does the bean implement at least one interface?
│   ├── YES → Default: JDK Dynamic Proxy
│   │         (proxy implements the same interfaces)
│   │
│   └── NO  → CGLIB Proxy
│             (proxy is a subclass of the bean class)
│
└── Spring Boot 3.x default: CGLIB for ALL beans
    (spring.aop.proxy-target-class=true by default)
```

**JDK Dynamic Proxy:**
```java
// Interface
public interface OrderService {
    void placeOrder(Order order);
}

// Implementation
@Service
public class OrderServiceImpl implements OrderService {
    public void placeOrder(Order order) { /* business logic */ }
}

// Proxy is: Proxy implements OrderService
// You can cast to OrderService but NOT to OrderServiceImpl
```

**CGLIB Proxy:**
```java
// No interface needed
@Service
public class OrderService {
    public void placeOrder(Order order) { /* business logic */ }
}

// Proxy is: OrderService$$SpringCGLIB$$0 extends OrderService
// You can cast to OrderService (it IS an OrderService subclass)
// Methods MUST NOT be final (can't override final methods)
```

### 3.3 The Interceptor Chain

When multiple aspects apply to the same method, Spring builds an **interceptor chain**:

```
Caller
  │
  ▼
┌──────────────────────────────────────────┐
│ ExposeInvocationInterceptor             │  (always first — sets up ThreadLocal)
├──────────────────────────────────────────┤
│ TransactionInterceptor (@Transactional) │  begin tx ──┐
├──────────────────────────────────────────┤             │
│ LoggingInterceptor (custom aspect)      │  log ──┐    │
├──────────────────────────────────────────┤        │    │
│ SecurityInterceptor (@Secured)          │  check │    │
├──────────────────────────────────────────┤        │    │
│ Target Method                           │  ◄─────┘    │
├──────────────────────────────────────────┤             │
│ (unwinding back through chain)          │  commit/rb ─┘
└──────────────────────────────────────────┘
```

Each interceptor calls `invocation.proceed()` to pass control to the next interceptor (or the target if it's last). This is the **Chain of Responsibility** pattern.

---

## 4. Writing Aspects with @Aspect

### 4.1 Basic Setup

```java
@Aspect          // Declares this as an aspect
@Component       // Required — aspect must be a Spring bean
public class LoggingAspect {
    
    private static final Logger log = LoggerFactory.getLogger(LoggingAspect.class);
    
    // Pointcut + Advice combined
    @Before("execution(* com.example.service.*.*(..))")
    public void logBefore(JoinPoint joinPoint) {
        log.info("Entering: {}.{}() with args: {}",
            joinPoint.getTarget().getClass().getSimpleName(),
            joinPoint.getSignature().getName(),
            Arrays.toString(joinPoint.getArgs()));
    }
}
```

**Enable AspectJ support:**
```java
@SpringBootApplication
// @EnableAspectJAutoProxy  ← NOT needed in Spring Boot (auto-configured)
public class MyApplication { }
```

Spring Boot auto-configures `@EnableAspectJAutoProxy` via `AopAutoConfiguration` if `spring-boot-starter-aop` is on the classpath.

### 4.2 The Five Advice Types

#### @Before — Runs Before the Method

```java
@Before("execution(* com.example.service.OrderService.placeOrder(..))")
public void validateOrder(JoinPoint joinPoint) {
    Order order = (Order) joinPoint.getArgs()[0];
    if (order.getItems().isEmpty()) {
        throw new IllegalArgumentException("Order must have at least one item");
    }
    log.info("Placing order with {} items", order.getItems().size());
}
```

- Runs before the target method
- Cannot prevent the method from executing (unless it throws an exception)
- Cannot modify the return value

#### @AfterReturning — Runs After Successful Return

```java
@AfterReturning(
    pointcut = "execution(* com.example.service.OrderService.placeOrder(..))",
    returning = "result"  // Binds the return value to the parameter
)
public void logOrderPlaced(JoinPoint joinPoint, OrderConfirmation result) {
    log.info("Order placed successfully: {}", result.getOrderId());
    metricsService.incrementOrderCount();
}
```

- Runs only if the method returns **normally** (no exception)
- The `returning` parameter name must match the advice method parameter name
- The parameter type acts as a **filter** — only matches if the return type is assignable

#### @AfterThrowing — Runs After an Exception

```java
@AfterThrowing(
    pointcut = "execution(* com.example.service.*.*(..))",
    throwing = "ex"  // Binds the exception to the parameter
)
public void logException(JoinPoint joinPoint, Exception ex) {
    log.error("Exception in {}.{}(): {}",
        joinPoint.getTarget().getClass().getSimpleName(),
        joinPoint.getSignature().getName(),
        ex.getMessage());
    alertService.notifyOnCall(ex);
}
```

- Runs only if the method throws an exception
- Does **NOT** swallow the exception — it continues propagating
- The parameter type acts as a filter (e.g., `RuntimeException ex` only catches RuntimeExceptions)

#### @After (Finally) — Runs After Method Completion (Success or Failure)

```java
@After("execution(* com.example.service.*.*(..))")
public void logCompletion(JoinPoint joinPoint) {
    log.debug("Completed: {}.{}()",
        joinPoint.getTarget().getClass().getSimpleName(),
        joinPoint.getSignature().getName());
}
```

- Like a `finally` block — runs regardless of normal return or exception
- Cannot access the return value or exception

#### @Around — The Most Powerful Advice

```java
@Around("execution(* com.example.service.*.*(..))")
public Object measureExecutionTime(ProceedingJoinPoint joinPoint) throws Throwable {
    String methodName = joinPoint.getSignature().toShortString();
    long start = System.nanoTime();
    
    try {
        Object result = joinPoint.proceed();  // ← Call the actual method
        
        long elapsed = System.nanoTime() - start;
        log.info("{} executed in {} ms", methodName, elapsed / 1_000_000);
        
        return result;  // ← MUST return the result (or a modified one)
        
    } catch (Exception ex) {
        long elapsed = System.nanoTime() - start;
        log.error("{} failed after {} ms: {}", methodName, elapsed / 1_000_000, ex.getMessage());
        throw ex;  // ← Re-throw (or handle/transform)
    }
}
```

`@Around` can:
- **Prevent** the method from executing (don't call `proceed()`)
- **Modify arguments** — `joinPoint.proceed(newArgs)`
- **Modify the return value** — return something different
- **Swallow exceptions** — catch and return a default value
- **Retry** — call `proceed()` multiple times
- **Measure timing** — wrap `proceed()` with timing logic

**Real-world @Around example — retry logic:**
```java
@Around("@annotation(retryable)")
public Object retry(ProceedingJoinPoint joinPoint, Retryable retryable) throws Throwable {
    int maxAttempts = retryable.maxAttempts();
    long delay = retryable.delay();
    
    Exception lastException = null;
    for (int attempt = 1; attempt <= maxAttempts; attempt++) {
        try {
            return joinPoint.proceed();
        } catch (Exception ex) {
            lastException = ex;
            log.warn("Attempt {}/{} failed: {}", attempt, maxAttempts, ex.getMessage());
            if (attempt < maxAttempts) {
                Thread.sleep(delay * attempt);  // Exponential backoff
            }
        }
    }
    throw lastException;
}
```

### 4.3 Advice Execution Order Within a Single Aspect

```
For a SUCCESSFUL method call:
  1. @Around (before proceed)
  2. @Before
  3. Target method executes
  4. @AfterReturning
  5. @After
  6. @Around (after proceed)

For a method that THROWS an exception:
  1. @Around (before proceed)
  2. @Before
  3. Target method throws
  4. @AfterThrowing
  5. @After
  6. @Around (catch block)
```

---

## 5. Pointcut Expressions — Complete Reference

### 5.1 The `execution()` Pointcut

The most common pointcut. Pattern:

```
execution(modifiers? return-type declaring-type? method-name(params) throws?)
```

| Example | Matches |
|---------|---------|
| `execution(* *(..))` | Any method, any class, any args |
| `execution(public * *(..))` | Any public method |
| `execution(* com.example.service.*.*(..))` | Any method in any class in the `service` package |
| `execution(* com.example.service..*.*(..))` | Same + subpackages (`..` = recursive) |
| `execution(* com.example.service.OrderService.*(..))` | Any method in `OrderService` |
| `execution(* com.example.service.OrderService.place*(..))` | Methods starting with "place" in `OrderService` |
| `execution(String *(..))` | Any method returning `String` |
| `execution(* *(String, ..))` | First param is `String`, then anything |
| `execution(* *(String, int))` | Exactly `String` and `int` params |
| `execution(* *())` | No-arg methods only |
| `execution(public * com.example..*.get*(..))` | Public getters in any class under `com.example` |

**Parameter patterns:**
- `()` → no parameters
- `(..)` → any number of parameters of any type
- `(*)` → exactly one parameter of any type
- `(String, ..)` → first param is String, then any
- `(String, *)` → exactly two params, first is String

### 5.2 Other Pointcut Designators

#### `within()` — Match by Type

```java
// All methods in classes within the service package
@Pointcut("within(com.example.service.*)")
public void inServiceLayer() {}

// All methods in classes within service package and subpackages
@Pointcut("within(com.example.service..*)")
public void inServiceLayerRecursive() {}

// All methods in a specific class
@Pointcut("within(com.example.service.OrderService)")
public void inOrderService() {}
```

#### `@annotation()` — Match by Method Annotation

```java
// Match methods annotated with @Transactional
@Pointcut("@annotation(org.springframework.transaction.annotation.Transactional)")
public void transactionalMethods() {}

// Match methods annotated with a custom annotation
@Pointcut("@annotation(com.example.annotations.Auditable)")
public void auditableMethods() {}

// Bind the annotation to access its values:
@Before("@annotation(auditable)")  // lowercase = parameter name
public void audit(JoinPoint jp, Auditable auditable) {
    log.info("Audit action: {}", auditable.action());
}
```

#### `@within()` — Match by Class Annotation

```java
// All methods in classes annotated with @Service
@Pointcut("@within(org.springframework.stereotype.Service)")
public void inServiceBeans() {}

// All methods in classes annotated with @RestController
@Pointcut("@within(org.springframework.web.bind.annotation.RestController)")
public void inRestControllers() {}
```

#### `bean()` — Match by Spring Bean Name (Spring-Specific)

```java
// Match a specific bean
@Pointcut("bean(orderService)")
public void orderServiceBean() {}

// Match beans with name pattern
@Pointcut("bean(*Service)")
public void allServiceBeans() {}

// Match beans NOT matching pattern
@Pointcut("bean(*Service) && !bean(internalService)")
public void publicServiceBeans() {}
```

#### `args()` — Match by Argument Types at Runtime

```java
// Methods that receive a String argument (at runtime)
@Pointcut("args(String)")
public void methodsWithStringArg() {}

// Bind the argument:
@Before("execution(* com.example.service.*.*(..)) && args(order, ..)")
public void beforeWithOrder(JoinPoint jp, Order order) {
    log.info("Processing order: {}", order.getId());
}
```

#### `this()` and `target()` — Match by Proxy vs Target Type

```java
// Match when the proxy (this) implements AccountService
@Pointcut("this(com.example.service.AccountService)")
public void proxyImplementsAccountService() {}

// Match when the target object implements AccountService
@Pointcut("target(com.example.service.AccountService)")
public void targetImplementsAccountService() {}
```

Difference matters with JDK proxies: `this()` checks the proxy type, `target()` checks the underlying object type.

### 5.3 Combining Pointcuts

```java
@Aspect
@Component
public class SecurityAuditAspect {
    
    // Reusable named pointcuts
    @Pointcut("within(com.example.service..*)")
    public void inServiceLayer() {}
    
    @Pointcut("@annotation(com.example.annotations.RequiresAuth)")
    public void requiresAuthentication() {}
    
    @Pointcut("execution(public * *(..))")
    public void publicMethods() {}
    
    // Combine with logical operators
    @Pointcut("inServiceLayer() && publicMethods()")
    public void publicServiceMethods() {}
    
    // AND
    @Before("inServiceLayer() && requiresAuthentication()")
    public void checkAuth(JoinPoint jp) { /* ... */ }
    
    // OR
    @Before("inServiceLayer() || @within(org.springframework.web.bind.annotation.RestController)")
    public void logAccess(JoinPoint jp) { /* ... */ }
    
    // NOT
    @Before("inServiceLayer() && !execution(* get*(..))")
    public void logMutations(JoinPoint jp) { /* ... */ }
}
```

### 5.4 Named Pointcuts — Best Practice

Define pointcuts separately for reuse and readability:

```java
@Aspect
@Component
public class SystemArchitecture {
    
    // Define architectural layers as pointcuts
    @Pointcut("within(com.example.controller..*)")
    public void webLayer() {}
    
    @Pointcut("within(com.example.service..*)")
    public void serviceLayer() {}
    
    @Pointcut("within(com.example.repository..*)")
    public void dataAccessLayer() {}
    
    @Pointcut("serviceLayer() || dataAccessLayer()")
    public void businessLogicLayer() {}
}

// Other aspects reference these pointcuts:
@Aspect
@Component
public class PerformanceAspect {
    
    @Around("com.example.aspect.SystemArchitecture.serviceLayer()")
    public Object measureServicePerformance(ProceedingJoinPoint pjp) throws Throwable {
        // Use the named pointcut from SystemArchitecture
        long start = System.nanoTime();
        Object result = pjp.proceed();
        log.info("{} took {} ms", pjp.getSignature().toShortString(),
            (System.nanoTime() - start) / 1_000_000);
        return result;
    }
}
```

---

## 6. JoinPoint and ProceedingJoinPoint — API Reference

### 6.1 JoinPoint (available in all advice types)

```java
public interface JoinPoint {
    Object[] getArgs();                       // Method arguments
    Signature getSignature();                  // Method signature
    Object getTarget();                        // Target object (the real bean)
    Object getThis();                          // Proxy object
    String toShortString();                    // Short description
    String toLongString();                     // Detailed description
    StaticPart getStaticPart();               // Static information about the join point
}

// Signature details:
MethodSignature methodSig = (MethodSignature) joinPoint.getSignature();
Method method = methodSig.getMethod();         // Reflective method
Class<?> returnType = methodSig.getReturnType();
String[] paramNames = methodSig.getParameterNames();
Class<?>[] paramTypes = methodSig.getParameterTypes();
```

### 6.2 ProceedingJoinPoint (only in @Around)

```java
public interface ProceedingJoinPoint extends JoinPoint {
    Object proceed() throws Throwable;                    // Call with original args
    Object proceed(Object[] args) throws Throwable;       // Call with modified args
}

// Modifying arguments:
@Around("execution(* com.example.service.OrderService.placeOrder(..))")
public Object sanitizeInput(ProceedingJoinPoint pjp) throws Throwable {
    Object[] args = pjp.getArgs();
    if (args[0] instanceof Order order) {
        // Sanitize before passing to the real method
        order.setNotes(HtmlUtils.htmlEscape(order.getNotes()));
        args[0] = order;
    }
    return pjp.proceed(args);  // Pass modified args
}
```

---

## 7. Advice Ordering Between Aspects

### 7.1 The @Order Annotation

When multiple aspects match the same join point, `@Order` controls execution sequence:

```java
@Aspect
@Component
@Order(1)  // Lower number = higher priority = runs FIRST on the way IN
public class SecurityAspect {
    @Before("execution(* com.example.service.*.*(..))")
    public void checkSecurity(JoinPoint jp) {
        log.info("1. Security check");
    }
}

@Aspect
@Component
@Order(2)
public class LoggingAspect {
    @Before("execution(* com.example.service.*.*(..))")
    public void logEntry(JoinPoint jp) {
        log.info("2. Logging");
    }
}

@Aspect
@Component
@Order(3)
public class MetricsAspect {
    @Before("execution(* com.example.service.*.*(..))")
    public void recordMetrics(JoinPoint jp) {
        log.info("3. Metrics");
    }
}
```

### 7.2 The Onion Model

```
Request enters →
┌─────────────────────────────────────────────┐
│ @Order(1) SecurityAspect                    │
│   ┌─────────────────────────────────────┐   │
│   │ @Order(2) LoggingAspect             │   │
│   │   ┌─────────────────────────────┐   │   │
│   │   │ @Order(3) MetricsAspect     │   │   │
│   │   │   ┌─────────────────────┐   │   │   │
│   │   │   │   Target Method     │   │   │   │
│   │   │   └─────────────────────┘   │   │   │
│   │   └─────────────────────────────┘   │   │
│   └─────────────────────────────────────┘   │
└─────────────────────────────────────────────┘
                                ← Response exits

@Before order:  Security(1) → Logging(2) → Metrics(3) → Target
@After order:   Target → Metrics(3) → Logging(2) → Security(1)
```

**The rule:**
- **@Before:** Lower `@Order` number runs **first** (outermost layer enters first)
- **@After/@AfterReturning/@AfterThrowing:** Lower `@Order` number runs **last** (outermost layer exits last)
- **@Around:** Lower `@Order` wraps the outer layer

This is exactly like nested function calls or the **Russian nesting doll** pattern.

### 7.3 Ordering Within the Same Aspect

Within a single aspect class, the order of advice methods **is not guaranteed** (it depends on JVM reflection ordering). Best practice: put related logic in a single `@Around` advice rather than relying on ordering of multiple advice methods in the same aspect.

---

## 8. The Self-Invocation Problem — Critical Interview Topic

### 8.1 The Problem

```java
@Service
public class OrderService {
    
    @Transactional
    public void processOrder(Order order) {
        // ... business logic ...
        
        // This calls the internal method DIRECTLY — bypasses the proxy!
        this.updateInventory(order);  // ← @Cacheable is NOT applied!
    }
    
    @Cacheable("inventory")
    public Inventory updateInventory(Order order) {
        // This caching aspect WILL NOT work when called from processOrder()
        return inventoryRepo.findByOrder(order);
    }
}
```

**Why it fails:** When `processOrder()` calls `this.updateInventory()`, the `this` reference is the **target object** (the real `OrderService`), NOT the proxy. The proxy only intercepts calls from **outside** the object:

```
External call (goes through proxy — AOP works):
  caller → proxy.updateInventory() → [cache check] → target.updateInventory()

Self-invocation (bypasses proxy — AOP does NOT work):
  target.processOrder() → this.updateInventory() → (no proxy, no cache)
```

### 8.2 Solutions

#### Solution 1: Inject Self (Recommended)

```java
@Service
public class OrderService {
    
    @Lazy
    @Autowired
    private OrderService self;  // Inject the proxy
    
    @Transactional
    public void processOrder(Order order) {
        // Call through the proxy — AOP works!
        self.updateInventory(order);
    }
    
    @Cacheable("inventory")
    public Inventory updateInventory(Order order) {
        return inventoryRepo.findByOrder(order);
    }
}
```

`@Lazy` prevents the circular dependency issue — the proxy is injected lazily.

#### Solution 2: Extract to a Separate Bean

```java
@Service
public class OrderService {
    
    private final InventoryService inventoryService;
    
    public OrderService(InventoryService inventoryService) {
        this.inventoryService = inventoryService;
    }
    
    @Transactional
    public void processOrder(Order order) {
        inventoryService.updateInventory(order);  // External call — AOP works
    }
}

@Service
public class InventoryService {
    
    @Cacheable("inventory")
    public Inventory updateInventory(Order order) {
        return inventoryRepo.findByOrder(order);
    }
}
```

This is often the **cleanest** solution — it also improves separation of concerns.

#### Solution 3: ApplicationContext Lookup

```java
@Service
public class OrderService implements ApplicationContextAware {
    
    private ApplicationContext context;
    
    @Override
    public void setApplicationContext(ApplicationContext ctx) {
        this.context = ctx;
    }
    
    @Transactional
    public void processOrder(Order order) {
        // Get the proxy from the context
        OrderService proxy = context.getBean(OrderService.class);
        proxy.updateInventory(order);  // Goes through proxy
    }
    
    @Cacheable("inventory")
    public Inventory updateInventory(Order order) {
        return inventoryRepo.findByOrder(order);
    }
}
```

#### Solution 4: Use AspectJ Weaving (Compile-Time)

With AspectJ's compile-time or load-time weaving, there is no proxy — the aspect code is woven directly into the class bytecode, so self-invocation works:

```java
@EnableTransactionManagement(mode = AdviceMode.ASPECTJ)
@EnableCaching(mode = AdviceMode.ASPECTJ)
```

This requires the AspectJ compiler or load-time weaving agent but completely eliminates the self-invocation problem.

---

## 9. Spring AOP vs AspectJ — Detailed Comparison

| Feature | Spring AOP | AspectJ |
|---------|-----------|---------|
| **Weaving** | Runtime (proxy-based) | Compile-time, post-compile, or load-time |
| **Join points** | Method execution only | Method, field, constructor, exception handler, etc. |
| **Self-invocation** | ❌ Does NOT work | ✅ Works (bytecode is modified) |
| **Performance** | Small overhead per proxy call | Zero runtime overhead (code is woven) |
| **`final` methods** | ❌ Cannot proxy | ✅ Can weave into (compile-time) |
| **`private` methods** | ❌ Cannot proxy | ✅ Can weave into |
| **Non-Spring objects** | ❌ Only Spring beans | ✅ Any Java object |
| **Complexity** | Low (just annotations) | Higher (need AspectJ compiler/agent) |
| **Spring integration** | Native | Requires spring-aspects module |
| **Common use** | 95% of Spring apps | Performance-critical apps, need field-level AOP |

### 9.1 When to Use AspectJ Over Spring AOP

- You need to advise **non-public** or **final** methods
- You need to advise **field access** or **constructors**
- **Self-invocation** must trigger aspects
- **Performance** is critical and proxy overhead is measurable
- You need to advise **non-Spring-managed objects** (e.g., domain entities)

### 9.2 Load-Time Weaving (LTW) — The Middle Ground

```java
@EnableLoadTimeWeaving
@SpringBootApplication
public class MyApplication { }
```

```bash
java -javaagent:spring-instrument.jar -jar myapp.jar
```

LTW modifies bytecode as classes are loaded by the ClassLoader — no compile-time setup needed, but requires the Java agent.

---

## 10. AOP in Practice — Where Spring Uses It Internally

| Feature | Aspect/Interceptor | What It Does |
|---------|-------------------|-------------|
| `@Transactional` | `TransactionInterceptor` | Begins/commits/rollbacks transactions |
| `@Cacheable` | `CacheInterceptor` | Checks cache before method, stores result after |
| `@Async` | `AsyncExecutionInterceptor` | Runs method in a separate thread |
| `@Retryable` | `RetryOperationsInterceptor` | Retries on failure |
| `@Secured` / `@PreAuthorize` | `MethodSecurityInterceptor` | Checks authorization before method |
| `@Validated` | `MethodValidationInterceptor` | Validates method arguments (JSR-380) |

All of these follow the same pattern:
1. Create an aspect/interceptor
2. Define a pointcut (usually `@annotation(...)`)
3. Apply advice (`@Around` in most cases)
4. The proxy intercepts the call and applies the logic

### 10.1 How @Transactional Works (AOP Perspective)

```java
// Simplified TransactionInterceptor logic:
public Object invoke(MethodInvocation invocation) throws Throwable {
    TransactionAttribute txAttr = getTransactionAttribute(invocation.getMethod());
    PlatformTransactionManager tm = getTransactionManager(txAttr);
    
    TransactionStatus status = tm.getTransaction(txAttr);  // Begin TX
    
    try {
        Object result = invocation.proceed();  // Call the actual method
        tm.commit(status);                     // Commit on success
        return result;
    } catch (Throwable ex) {
        if (txAttr.rollbackOn(ex)) {
            tm.rollback(status);               // Rollback on matching exception
        } else {
            tm.commit(status);                 // Commit on non-matching exception
        }
        throw ex;
    }
}
```

---

## 11. Writing a Complete Real-World Aspect

### 11.1 Custom Annotation + Aspect for Method Auditing

```java
// Step 1: Custom annotation
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Audited {
    String action();
    String entity() default "";
}

// Step 2: Aspect
@Aspect
@Component
@Order(5)
public class AuditAspect {
    
    private final AuditService auditService;
    private final SecurityContextService securityContext;
    
    public AuditAspect(AuditService auditService, SecurityContextService securityContext) {
        this.auditService = auditService;
        this.securityContext = securityContext;
    }
    
    @Around("@annotation(audited)")
    public Object audit(ProceedingJoinPoint pjp, Audited audited) throws Throwable {
        String user = securityContext.getCurrentUsername();
        String action = audited.action();
        String entity = audited.entity().isEmpty() 
            ? pjp.getTarget().getClass().getSimpleName() 
            : audited.entity();
        
        AuditEntry entry = AuditEntry.builder()
            .user(user)
            .action(action)
            .entity(entity)
            .args(serializeArgs(pjp.getArgs()))
            .timestamp(Instant.now())
            .build();
        
        try {
            Object result = pjp.proceed();
            entry.setStatus("SUCCESS");
            entry.setResult(serializeResult(result));
            return result;
        } catch (Exception ex) {
            entry.setStatus("FAILURE");
            entry.setError(ex.getMessage());
            throw ex;
        } finally {
            auditService.save(entry);  // Always record the audit entry
        }
    }
    
    private String serializeArgs(Object[] args) {
        // Serialize to JSON, masking sensitive fields
        return objectMapper.writeValueAsString(args);
    }
}

// Step 3: Usage
@Service
public class PaymentService {
    
    @Audited(action = "CHARGE", entity = "Payment")
    @Transactional
    public PaymentResult processPayment(PaymentRequest request) {
        // Business logic — automatically audited
        return paymentGateway.charge(request);
    }
    
    @Audited(action = "REFUND", entity = "Payment")
    @Transactional
    public RefundResult processRefund(String paymentId, BigDecimal amount) {
        return paymentGateway.refund(paymentId, amount);
    }
}
```

---

## 12. Common Pitfalls and Best Practices

### 12.1 Pitfalls

| Pitfall | Why | Fix |
|---------|-----|-----|
| Aspect on `final` method | CGLIB can't override final methods | Remove `final` or use AspectJ |
| Aspect on `private` method | Proxy can't intercept private | Make method `public` or `protected` (CGLIB only) |
| Aspect on `static` method | Not an instance method call | Refactor to instance method |
| Self-invocation | `this` bypasses proxy | Inject self, extract to separate bean, or use AspectJ |
| Forgetting `@Component` | Aspect not detected as a bean | Add `@Component` (or register manually) |
| `@Around` not returning result | Method returns null to caller | Always `return pjp.proceed()` |
| `@Around` not rethrowing | Exception swallowed silently | Always rethrow or handle explicitly |
| Too broad pointcut | Performance impact, unexpected matches | Use specific pointcuts, test with logging |

### 12.2 Best Practices

- **Narrow pointcuts** — match only what you need; avoid `execution(* *(..))` in production
- **Named pointcuts** — define reusable pointcuts in a shared class (`SystemArchitecture`)
- **@Around for complex logic**, simpler advice types for simple logic
- **Always specify `@Order`** when multiple aspects exist — don't rely on default ordering
- **Test your aspects** — unit test the advice logic, integration test the pointcut matching
- **Be careful with exception handling** — don't accidentally swallow exceptions in `@Around`
- **Keep aspects stateless** — aspects are singletons; use `ThreadLocal` if you need per-request state

---

## 13. Common Interview Questions — Page 10 Topics

| Question | What They're Testing |
|----------|---------------------|
| "What is AOP and why is it needed?" | Separation of cross-cutting concerns from business logic; avoids duplication and tangling |
| "How does Spring AOP work internally?" | Proxy-based: JDK dynamic proxy (interfaces) or CGLIB (classes). Interceptor chain pattern |
| "Explain the self-invocation problem" | `this.method()` bypasses the proxy. Solutions: inject self, extract to separate bean, use AspectJ |
| "What's the difference between Spring AOP and AspectJ?" | Proxy-based vs bytecode-woven; method-only vs all joinpoints; runtime vs compile-time |
| "What advice types are available?" | `@Before`, `@After`, `@AfterReturning`, `@AfterThrowing`, `@Around` (most powerful) |
| "How do you control aspect ordering?" | `@Order` on the aspect class. Lower number = higher priority = outer layer |
| "What is a pointcut expression?" | Predicate matching join points. `execution()`, `within()`, `@annotation()`, `bean()`, `args()` |
| "How does `@Transactional` use AOP?" | `TransactionInterceptor` wraps method with begin/commit/rollback via `@Around` advice |
| "Can you advise private methods with Spring AOP?" | No. Proxy-based AOP only intercepts public (JDK) or non-private non-final (CGLIB) methods |

---

## 14. What's Coming Next

Page 11 enters the **Web Layer** — **Spring MVC Architecture**:

- **DispatcherServlet** — the heart of Spring MVC, request processing pipeline
- **Handler mapping** — how URLs map to controller methods
- **`@Controller` vs `@RestController`** — response body handling, content negotiation
- **`@RequestMapping`** and its specializations (`@GetMapping`, `@PostMapping`, etc.)
- **Method argument resolution** — `@PathVariable`, `@RequestParam`, `@RequestBody`, `@ModelAttribute`
- **Return value handling** — `ResponseEntity`, `@ResponseBody`, `HttpMessageConverter`
- **Exception handling** — `@ExceptionHandler`, `@ControllerAdvice`, `ProblemDetail`

---

**Reply "Next" or "Continue" to generate Page 11.**
