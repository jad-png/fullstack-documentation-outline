# Page 4: Java Fundamentals That Spring Relies On

> **Goal of this page:** Spring Framework is not magic — it's built on top of specific Java language features and JVM capabilities. Without understanding these mechanisms, you'll never truly understand *how* Spring works under the hood. This page covers the five pillars of Java that Spring exploits: Reflection, Proxies, Annotations, Generics, and ClassLoaders. Senior interviewers expect you to connect Spring behavior back to these fundamentals.

---

## 1. The Java Reflection API

Reflection is the **single most important Java feature** that enables Spring. Without it, dependency injection, component scanning, and annotation processing would be impossible.

### 1.1 What Is Reflection?

**Reflection** is the ability of a Java program to **examine and modify its own structure and behavior at runtime**. Normally, Java is statically typed — you know every class, method, and field at compile time. Reflection breaks that rule.

```java
// Normal Java — you know the type at compile time
OrderService service = new OrderService();
service.processOrder(order);

// Reflection — you discover and invoke at runtime
Class<?> clazz = Class.forName("com.example.OrderService");
Object instance = clazz.getDeclaredConstructor().newInstance();
Method method = clazz.getMethod("processOrder", Order.class);
method.invoke(instance, order);
```

> **Analogy:** Normal Java is like cooking from a recipe — you know every ingredient and step ahead of time. Reflection is like being a food critic who walks into an unfamiliar kitchen, opens every drawer and cabinet to discover what's available, reads labels on every ingredient, and then figures out how to use them — all without having seen the recipe beforehand.

### 1.2 The Core Reflection Classes

| Class | Purpose | Spring Usage |
|-------|---------|-------------|
| `java.lang.Class<?>` | Represents a class/interface at runtime | Entry point — Spring gets the `Class` object for every bean |
| `java.lang.reflect.Constructor<?>` | Represents a constructor | Spring invokes constructors to create beans |
| `java.lang.reflect.Method` | Represents a method | Spring invokes `@Bean` methods, `@PostConstruct`, handler methods |
| `java.lang.reflect.Field` | Represents a field | Spring reads `@Autowired` and `@Value` fields and injects values |
| `java.lang.reflect.Parameter` | Represents a method/constructor parameter | Spring reads parameter types/names for constructor injection |
| `java.lang.reflect.Modifier` | Utility for access modifiers | Spring checks if methods/fields are `public`, `private`, `static`, etc. |
| `java.lang.annotation.Annotation` | Base type for all annotations | Spring reads annotations to determine configuration |

### 1.3 How Spring Uses Reflection — Concrete Examples

**Example 1: Constructor Injection**

When Spring needs to create this bean:

```java
@Service
public class OrderService {
    private final PaymentService paymentService;
    
    public OrderService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}
```

Spring internally does something equivalent to:

```java
// 1. Get the Class object
Class<?> clazz = OrderService.class;

// 2. Find the constructor
Constructor<?>[] constructors = clazz.getDeclaredConstructors();
Constructor<?> ctor = constructors[0]; // finds the single constructor

// 3. Read parameter types
Class<?>[] paramTypes = ctor.getParameterTypes(); // [PaymentService.class]

// 4. Look up beans of those types from the container
Object paymentService = beanFactory.getBean(PaymentService.class);

// 5. Invoke the constructor with resolved dependencies
Object orderService = ctor.newInstance(paymentService);
```

**Example 2: Field Injection (`@Autowired`)**

```java
@Service
public class OrderService {
    @Autowired
    private PaymentService paymentService; // private field!
}
```

Spring internally does:

```java
// 1. Get all fields
Field[] fields = OrderService.class.getDeclaredFields();

// 2. Find fields annotated with @Autowired
for (Field field : fields) {
    if (field.isAnnotationPresent(Autowired.class)) {
        
        // 3. Make the private field accessible (bypass access control)
        field.setAccessible(true);
        
        // 4. Look up bean of the field's type
        Object dependency = beanFactory.getBean(field.getType());
        
        // 5. Set the field value on the bean instance
        field.set(orderServiceInstance, dependency);
    }
}
```

> **Key insight:** `field.setAccessible(true)` is how Spring injects into **private** fields. This bypasses Java's access control. It's also why field injection is controversial — it breaks encapsulation at a language level.

**Example 3: `@PostConstruct` Invocation**

```java
// Spring finds methods annotated with @PostConstruct
for (Method method : clazz.getDeclaredMethods()) {
    if (method.isAnnotationPresent(PostConstruct.class)) {
        method.setAccessible(true);
        method.invoke(beanInstance); // call the init method
    }
}
```

### 1.4 Reflection Performance Implications

Reflection is **significantly slower** than direct method calls:

| Operation | Relative Speed |
|-----------|---------------|
| Direct method call | 1x (baseline) |
| Reflected method call (first time) | ~50-100x slower |
| Reflected method call (cached `Method` object) | ~5-10x slower |
| Reflected field access | ~5-10x slower |

**How Spring mitigates this:**

- **Caches reflection metadata** — `Method`, `Field`, and `Constructor` objects are resolved once at startup and cached in `ReflectionUtils` / `AnnotationUtils`
- **Uses reflection primarily at startup** — not on every request. The cost is paid once during bean initialization
- **Spring 6 / Boot 3 introduced Ahead-of-Time (AOT) processing** — generates code at build time that replaces runtime reflection, critical for GraalVM native images

> **Senior interview tip:** "What are the performance implications of Spring's reflection usage?" Answer: Reflection adds startup cost, which Spring mitigates by caching metadata. At runtime, reflection is not used for request handling — the dispatcher finds the handler once and caches it. For further optimization, Spring 6's AOT compilation can eliminate reflection entirely for native images.

### 1.5 Module System Implications (Java 9+)

Java 9's **module system (`JPMS`)** restricts reflective access between modules. This means:

- `field.setAccessible(true)` can throw `InaccessibleObjectException` if the target module doesn't open the package
- Spring Boot adds `--add-opens` JVM arguments automatically to maintain functionality
- This is why you sometimes see warnings like: `WARNING: An illegal reflective access operation has occurred`

---

## 2. Java Proxy Mechanism

Proxies are the second pillar. Without them, `@Transactional`, `@Cacheable`, `@Async`, and AOP would not work.

### 2.1 What Is a Proxy?

A **proxy** is a wrapper object that **intercepts method calls** to the real object. The caller thinks they're calling the real object, but they're actually calling the proxy, which can add behavior before/after delegating to the real thing.

```
Caller → [Proxy] → Real Object
              ↓
         Intercept call
         Add behavior (start transaction, check cache, log, etc.)
         Delegate to real object
         Add behavior (commit transaction, cache result, etc.)
         Return result
```

> **Analogy:** A proxy is like a personal assistant who screens your phone calls. Callers think they're reaching you, but the assistant intercepts the call first — they might log it, check authorization, handle simple requests, or forward the call to you. To the caller, the experience is transparent.

### 2.2 JDK Dynamic Proxies

Java's built-in proxy mechanism from `java.lang.reflect.Proxy`. **Only works with interfaces.**

```java
// The interface
public interface PaymentService {
    void processPayment(BigDecimal amount);
}

// The real implementation
public class StripePaymentService implements PaymentService {
    @Override
    public void processPayment(BigDecimal amount) {
        // actual payment logic
    }
}

// Creating a JDK Dynamic Proxy
PaymentService proxy = (PaymentService) Proxy.newProxyInstance(
    PaymentService.class.getClassLoader(),
    new Class<?>[]{ PaymentService.class },
    new InvocationHandler() {
        private final PaymentService target = new StripePaymentService();
        
        @Override
        public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
            System.out.println("Before: starting transaction");
            Object result = method.invoke(target, args); // delegate to real object
            System.out.println("After: committing transaction");
            return result;
        }
    }
);

proxy.processPayment(new BigDecimal("99.99"));
// Output:
// Before: starting transaction
// (actual payment processing)
// After: committing transaction
```

**How it works internally:**
1. JDK generates a new class at runtime (e.g., `$Proxy0`) that **implements** the given interface(s)
2. Every method call on the proxy is routed to the `InvocationHandler.invoke()` method
3. The handler can inspect the method name, arguments, and decide what to do
4. The handler typically delegates to the real object, adding behavior around it

**Limitations:**
- **Only works with interfaces** — the target class must implement an interface
- Cannot proxy `final` methods (interfaces don't have final methods, so this is moot)
- Cannot proxy `private` methods

### 2.3 CGLIB Proxies

**CGLIB (Code Generation Library)** creates proxies by **generating a subclass** of the target class at runtime using bytecode manipulation.

```java
// No interface needed!
public class OrderService {
    public void createOrder(Order order) {
        // business logic
    }
}

// CGLIB creates something like this at runtime:
public class OrderService$$EnhancerBySpringCGLIB$$abc123 extends OrderService {
    
    private MethodInterceptor interceptor;
    
    @Override
    public void createOrder(Order order) {
        // Intercept the call
        interceptor.intercept(this, method, args, methodProxy);
    }
}
```

**How it works:**
1. CGLIB generates a **subclass** of your actual class using the ASM bytecode library
2. All non-final methods are **overridden** in the subclass
3. Overridden methods delegate to a `MethodInterceptor` (similar to `InvocationHandler`)
4. The interceptor adds behavior and delegates to the real method via `MethodProxy.invokeSuper()`

**Advantages over JDK proxies:**
- **Works with classes** — no interface required
- Slightly better performance for method invocation (uses indexed method access, not reflection)

**Limitations:**
- **Cannot proxy `final` classes** — can't subclass what's final
- **Cannot proxy `final` methods** — can't override them
- **Cannot proxy `private` methods** — subclass can't see them
- **Constructor is called twice** — once for the real object, once for the subclass (Spring uses `Objenesis` to avoid this)

### 2.4 How Spring Chooses Which Proxy Type

```
Does the bean implement at least one interface?
│
├── YES → Should we force CGLIB?
│         │
│         ├── proxyTargetClass = true → CGLIB proxy
│         └── proxyTargetClass = false → JDK Dynamic Proxy
│
└── NO → CGLIB proxy (only option)
```

**Spring Boot default (since 2.0):** `spring.aop.proxy-target-class=true` — **CGLIB is the default**, even when interfaces are present.

**Why Spring Boot switched to CGLIB by default:**
- Developers were confused when injecting by class type failed with JDK proxies (proxy doesn't extend the class, only implements the interface)
- CGLIB proxies can be injected by both interface type and class type
- Consistency — one proxy strategy everywhere

### 2.5 The Self-Invocation Problem — Deep Dive

This is one of the **most frequently asked senior interview questions** about Spring proxies:

```java
@Service
public class OrderService {
    
    @Transactional
    public void createOrder(Order order) {
        // ... create order logic ...
        sendConfirmation(order); // ← THIS CALL BYPASSES THE PROXY
    }
    
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void sendConfirmation(Order order) {
        // This should run in a NEW transaction, but it won't!
    }
}
```

**Why it fails:**

```
External caller → [Proxy] → createOrder()
                              ↓
                    this.sendConfirmation()  ← Direct call on 'this'
                                               'this' is the RAW OBJECT
                                               NOT the proxy
                                               Transaction advice NOT applied
```

When `createOrder()` calls `sendConfirmation()`, `this` refers to the **raw bean instance**, not the proxy. The proxy only intercepts calls **from outside the object**.

**Solutions:**

```java
// Solution 1: Inject self (works but smells)
@Service
public class OrderService {
    @Autowired
    private OrderService self; // Spring injects the PROXY
    
    @Transactional
    public void createOrder(Order order) {
        self.sendConfirmation(order); // Goes through proxy ✅
    }
}

// Solution 2: Extract to a separate class (recommended)
@Service
public class OrderService {
    private final ConfirmationService confirmationService;
    
    @Transactional
    public void createOrder(Order order) {
        confirmationService.sendConfirmation(order); // Different bean → goes through proxy ✅
    }
}

// Solution 3: Use ApplicationContext to get self
@Service
public class OrderService implements ApplicationContextAware {
    private ApplicationContext context;
    
    @Transactional
    public void createOrder(Order order) {
        context.getBean(OrderService.class).sendConfirmation(order); // ✅
    }
}
```

> **Interview answer:** "The self-invocation problem occurs because Spring AOP is proxy-based. Method calls within the same object use `this`, which bypasses the proxy. The proxy only intercepts calls from external callers. The cleanest fix is to move the called method to a separate bean."

---

## 3. Annotations Under the Hood

### 3.1 What Annotations Really Are in Java

At the JVM level, annotations are just **metadata** attached to program elements. They are defined as special interface types:

```java
// This is how @Service is actually defined
@Target(ElementType.TYPE)           // can be placed on classes
@Retention(RetentionPolicy.RUNTIME) // available at runtime via reflection
@Documented                         // included in Javadoc
@Component                          // THIS is a meta-annotation (annotation on an annotation)
public @interface Service {
    @AliasFor(annotation = Component.class)
    String value() default "";
}
```

### 3.2 Retention Policies — When Annotations Exist

| Retention | Available At | Example | Spring Relevance |
|-----------|-------------|---------|-----------------|
| `SOURCE` | Compile time only, discarded by compiler | `@Override`, `@SuppressWarnings` | Not used by Spring at runtime |
| `CLASS` | Written to `.class` file, but not loaded by JVM | `@NonNull` (some implementations) | Used by ASM for classpath scanning without loading the class |
| `RUNTIME` | Available via reflection at runtime | `@Component`, `@Autowired`, `@Transactional` | **All Spring annotations use this** |

> **Key insight:** Spring annotations MUST have `RetentionPolicy.RUNTIME`. If an annotation isn't `RUNTIME`, reflection can't see it, and Spring can't process it.

### 3.3 Meta-Annotations — Annotations on Annotations

This is how Spring creates its annotation hierarchy. `@Service` is annotated with `@Component`:

```
@Component                  ← ROOT annotation (Spring detects this)
    ├── @Service            ← meta-annotated with @Component
    ├── @Repository         ← meta-annotated with @Component
    ├── @Controller         ← meta-annotated with @Component
    │       └── @RestController  ← meta-annotated with @Controller (and @ResponseBody)
    └── @Configuration      ← meta-annotated with @Component
```

**How Spring detects these:**

Spring doesn't just check `class.isAnnotationPresent(Component.class)`. It **recursively** searches through meta-annotations. When it sees `@Service`, it inspects the annotation itself and finds that `@Service` is annotated with `@Component` → match found.

This is handled by Spring's `AnnotationUtils` and `MergedAnnotations` API (Spring 5.2+):

```java
// Spring's approach (simplified)
MergedAnnotations annotations = MergedAnnotations.from(clazz, SearchStrategy.TYPE_HIERARCHY);
boolean isComponent = annotations.isPresent(Component.class);
// Returns true for @Service, @Repository, @Controller, etc.
```

### 3.4 Composed Annotations — Creating Your Own

You can create custom annotations that **compose** multiple Spring annotations:

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Service
@Transactional(readOnly = true)
@Profile("production")
public @interface ProductionReadOnlyService {
    // Any class annotated with @ProductionReadOnlyService gets all three behaviors
}

@ProductionReadOnlyService
public class ReportingService {
    // This is a @Service + @Transactional(readOnly=true) + @Profile("production")
}
```

### 3.5 @AliasFor — Attribute Forwarding

`@AliasFor` allows annotation attributes to be forwarded to meta-annotations:

```java
@Retention(RetentionPolicy.RUNTIME)
@RequestMapping(method = RequestMethod.GET)     // meta-annotation
public @interface GetMapping {
    
    @AliasFor(annotation = RequestMapping.class, attribute = "path")
    String[] value() default {};
    
    @AliasFor(annotation = RequestMapping.class, attribute = "path")
    String[] path() default {};
}
```

When you write `@GetMapping("/orders")`, Spring resolves it as `@RequestMapping(method = GET, path = "/orders")`.

### 3.6 How Component Scanning Uses ASM (Not Reflection)

A critical performance optimization:

**Problem:** If Spring used reflection to scan the classpath, it would need to **load every class into the JVM** — thousands of classes, including third-party libraries — just to check if they have `@Component`.

**Solution:** Spring uses the **ASM bytecode library** to read `.class` files directly from the filesystem/JARs without loading them into the JVM:

```
Traditional reflection approach:
  ClassLoader.loadClass("com.example.SomeClass")  ← loads class into JVM
  class.getAnnotations()                            ← check for @Component
  Result: Thousands of classes loaded unnecessarily

Spring's ASM approach:
  Read SomeClass.class bytes from JAR              ← reads raw bytes
  ASM ClassReader parses bytecode metadata          ← no class loading
  Check for @Component annotation in metadata       ← fast byte comparison
  Only load classes that ARE components              ← minimal class loading
```

This is why component scanning is fast even in large projects with huge classpaths.

> **Interview tip:** "How does Spring scan the classpath efficiently?" Answer: Spring uses the ASM bytecode library to read class metadata directly from `.class` files without loading them into the JVM. Only classes that match the filter (have `@Component` or its meta-annotations) are actually loaded via the ClassLoader.

---

## 4. Generics and Type Erasure

### 4.1 The Problem: Type Erasure

Java uses **type erasure** — generic type information is removed by the compiler:

```java
// What you write:
List<String> names = new ArrayList<>();
List<Integer> numbers = new ArrayList<>();

// What the JVM sees after erasure:
List names = new ArrayList();
List numbers = new ArrayList();
// The generic types <String> and <Integer> are GONE at runtime
```

### 4.2 Why This Matters for Spring

Consider this injection scenario:

```java
@Service
public class OrderService {
    
    // Spring needs to distinguish between Repository<Order> and Repository<Product>
    private final Repository<Order> orderRepo;
    private final Repository<Product> productRepo;
    
    public OrderService(Repository<Order> orderRepo, Repository<Product> productRepo) {
        this.orderRepo = orderRepo;
        this.productRepo = productRepo;
    }
}
```

After type erasure, both parameters look like `Repository` — how does Spring know which is which?

### 4.3 How Spring Preserves Generic Type Information

Java erases type parameters from **runtime objects**, but **preserves them in class metadata**:

- **Field declarations** retain their generic types in the `.class` file
- **Method return types and parameter types** retain generics
- **Superclass/interface declarations** retain generics

Spring reads this preserved information using its `ResolvableType` API:

```java
// Spring's ResolvableType can resolve generics from field/method/constructor declarations
ResolvableType type = ResolvableType.forConstructorParameter(constructor, 0);
// type = Repository<Order>
// type.getGeneric(0) = Order

ResolvableType type2 = ResolvableType.forConstructorParameter(constructor, 1);
// type2 = Repository<Product>
// type2.getGeneric(0) = Product
```

**Where the generic info is stored in bytecode:**

```
// The compiled .class file contains a "Signature" attribute:
// Constructor signature: (LRepository<LOrder;>;LRepository<LProduct;>;)V
// Spring reads this via reflection: constructor.getGenericParameterTypes()
```

### 4.4 ResolvableType — Spring's Generic Type Resolver

`ResolvableType` is Spring's utility for navigating generic types. It's used throughout the framework:

```java
// Resolving collection element types
ResolvableType listType = ResolvableType.forField(
    MyClass.class.getDeclaredField("orders")
); // List<Order>
ResolvableType elementType = listType.getGeneric(0); // Order

// Resolving map key/value types
ResolvableType mapType = ResolvableType.forField(
    MyClass.class.getDeclaredField("orderMap")
); // Map<String, Order>
ResolvableType keyType = mapType.getGeneric(0);   // String
ResolvableType valueType = mapType.getGeneric(1);  // Order

// Resolving through inheritance
class OrderRepo extends JpaRepository<Order, Long> {}
ResolvableType repoType = ResolvableType.forClass(OrderRepo.class);
ResolvableType superType = repoType.as(JpaRepository.class);
ResolvableType entityType = superType.getGeneric(0); // Order
ResolvableType idType = superType.getGeneric(1);     // Long
```

> **This is how Spring Data knows your entity type and ID type.** When you write `interface OrderRepository extends JpaRepository<Order, Long>`, Spring uses `ResolvableType` to extract `Order` and `Long` from the generic signature.

### 4.5 Practical Impact: Generic Bean Injection

Spring 4.0+ fully supports **generics as a qualifier**:

```java
@Configuration
public class AppConfig {
    @Bean
    public Repository<Order> orderRepository() { return new OrderRepository(); }
    
    @Bean
    public Repository<Product> productRepository() { return new ProductRepository(); }
}

@Service
public class OrderService {
    // Spring correctly injects orderRepository, not productRepository
    // because it matches the generic type <Order>
    public OrderService(Repository<Order> repo) { }
}
```

Before Spring 4.0, you would have needed `@Qualifier` to disambiguate. Now, generics serve as a natural qualifier.

---

## 5. ClassLoaders

### 5.1 What Is a ClassLoader?

A **ClassLoader** is the JVM component responsible for loading `.class` files (compiled Java bytecode) into memory as `Class<?>` objects. It's a hierarchy:

```
Bootstrap ClassLoader (native code)
│   └── Loads: java.lang.*, java.util.*, core JDK classes
│
├── Platform ClassLoader (Java 9+, was "Extension" before)
│   └── Loads: javax.*, java.sql.*, etc.
│
└── Application ClassLoader (System ClassLoader)
    └── Loads: Your application classes and dependencies (classpath)
```

### 5.2 ClassLoader Delegation Model

ClassLoaders follow a **parent-first delegation model**:

```
Request to load "com.example.OrderService"
│
├── Ask Bootstrap ClassLoader → "I don't have it"
├── Ask Platform ClassLoader → "I don't have it"
└── Ask Application ClassLoader → "Found it! Loading..."
```

Each ClassLoader asks its parent first. If the parent can't find the class, the child attempts to load it. This prevents application code from overriding core JDK classes.

### 5.3 How Spring Boot Uses ClassLoaders

**Classpath Checking (Auto-Configuration):**

Spring Boot checks whether classes are present on the classpath using `ClassUtils.isPresent()`:

```java
// Simplified version of what @ConditionalOnClass does
public static boolean isPresent(String className, ClassLoader classLoader) {
    try {
        classLoader.loadClass(className);
        return true;
    } catch (ClassNotFoundException e) {
        return false;
    }
}
```

This is how conditions like `@ConditionalOnClass(DataSource.class)` work — Spring asks the ClassLoader to load the class. If it succeeds, the condition passes.

**Spring Boot's Fat JAR ClassLoader (`LaunchedURLClassLoader`):**

When you create a Spring Boot fat JAR (`java -jar myapp.jar`), the internal structure is:

```
myapp.jar
├── BOOT-INF/
│   ├── classes/          ← Your compiled .class files
│   └── lib/              ← All dependency JARs (nested JARs)
│       ├── spring-web-6.1.0.jar
│       ├── jackson-core-2.16.0.jar
│       └── ... hundreds of JARs
├── META-INF/
│   └── MANIFEST.MF       ← Main-Class: JarLauncher
└── org/springframework/boot/loader/
    └── JarLauncher.class  ← The actual entry point
```

**The problem:** The JVM can't natively load classes from JARs inside JARs (nested JARs). Spring Boot solves this with `LaunchedURLClassLoader` — a custom ClassLoader that:

1. `JarLauncher` starts first (it's the real `Main-Class`)
2. Creates a `LaunchedURLClassLoader` that knows how to read from nested JARs in `BOOT-INF/lib/`
3. Loads your `main()` class using this custom ClassLoader
4. Calls your `main()` method

**Spring Boot DevTools ClassLoader (`RestartClassLoader`):**

DevTools uses a **dual ClassLoader** strategy for fast restarts:

```
Base ClassLoader
└── Loads: Third-party libraries (these don't change)
    └── Never unloaded during restart

Restart ClassLoader
└── Loads: YOUR application classes (these change during development)
    └── Thrown away and recreated on every restart
```

When you change a file:
1. The `RestartClassLoader` is discarded
2. A new `RestartClassLoader` is created
3. Only your application classes are reloaded
4. Third-party libraries stay loaded → fast restart (~1-2 seconds vs. 10-30 seconds for a full restart)

### 5.4 Thread Context ClassLoader

Each Java thread has a **context ClassLoader** (`Thread.currentThread().getContextClassLoader()`). Spring and many libraries use this to load classes in environments with custom ClassLoader hierarchies (like application servers, OSGi, or fat JARs):

```java
// Spring frequently uses:
ClassLoader cl = Thread.currentThread().getContextClassLoader();
Class<?> clazz = cl.loadClass("com.example.SomeClass");
```

This allows Spring to work correctly regardless of the ClassLoader setup — whether in a fat JAR, a WAR deployed to Tomcat, or an OSGi container.

---

## 6. Additional Java Features Spring Leverages

### 6.1 Java Interfaces and Polymorphism

Spring's entire abstraction model is built on interfaces:

```java
// Spring defines interfaces:
public interface ApplicationContext { }
public interface BeanFactory { }
public interface DataSource { }

// Multiple implementations exist:
class AnnotationConfigApplicationContext implements ApplicationContext { }
class ClassPathXmlApplicationContext implements ApplicationContext { }
class HikariDataSource implements DataSource { }
```

**Why this matters:** When Spring auto-configures a `DataSource`, your code depends on the `DataSource` **interface**, not `HikariDataSource`. You can swap implementations (HikariCP → Tomcat pool → DBCP2) without changing your code.

### 6.2 Functional Interfaces and Lambdas

Spring 5+ heavily uses Java 8 functional interfaces:

```java
// Spring's ObjectProvider — a lazy, safe dependency lookup
@Service
public class OrderService {
    private final ObjectProvider<NotificationService> notificationProvider;
    
    public OrderService(ObjectProvider<NotificationService> notificationProvider) {
        this.notificationProvider = notificationProvider;
    }
    
    public void process() {
        // Only resolves the bean when needed (lazy)
        notificationProvider.ifAvailable(ns -> ns.sendNotification());
    }
}

// Spring's functional bean registration (Spring 5+)
GenericApplicationContext context = new GenericApplicationContext();
context.registerBean(OrderService.class, () -> new OrderService()); // supplier lambda
```

### 6.3 Try-with-Resources and AutoCloseable

`ApplicationContext` extends `Closeable` (which extends `AutoCloseable`):

```java
try (ConfigurableApplicationContext context = SpringApplication.run(App.class, args)) {
    // Application runs
} // Context is automatically closed, triggering shutdown lifecycle
```

### 6.4 ServiceLoader (SPI Mechanism)

Java's `ServiceLoader` is a simple **Service Provider Interface** mechanism. Spring Boot's auto-configuration discovery was inspired by this pattern:

```
// Java SPI: META-INF/services/com.example.PaymentService
com.example.StripePaymentService
com.example.PayPalPaymentService

// Spring Boot (pre-3.0): META-INF/spring.factories
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
com.example.MyAutoConfiguration

// Spring Boot 3.0+: META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
com.example.MyAutoConfiguration
```

Both systems follow the same pattern: a text file lists fully qualified class names, and a loader reads and instantiates them.

---

## 7. Putting It All Together — How Java Features Map to Spring Features

| Spring Feature | Java Mechanism Used | How |
|---------------|-------------------|-----|
| **Component scanning** | ASM (bytecode reading) + Reflection | ASM reads `.class` files to find annotations without loading classes; Reflection loads qualifying classes |
| **Dependency injection** | Reflection (`Constructor.newInstance()`, `Field.set()`) | Spring reads constructor params or field types and injects beans |
| **`@Transactional`** | Proxies (CGLIB/JDK) | Spring wraps the bean in a proxy that manages transaction boundaries |
| **`@Cacheable`** | Proxies (CGLIB/JDK) | Proxy intercepts method call, checks cache, returns cached value or delegates |
| **`@Async`** | Proxies + `Executor` | Proxy intercepts call and submits it to a thread pool executor |
| **`@EventListener`** | Reflection (`Method.invoke()`) | Spring finds annotated methods and invokes them when events are published |
| **Auto-configuration** | ClassLoader (`Class.forName()`) | Checks if classes/JARs are on the classpath to decide what to configure |
| **Configuration properties** | Reflection + `JavaBeans` | Spring reads setters/constructor params and binds property values |
| **Spring Data repositories** | JDK Dynamic Proxy + Generics | Creates proxy implementing your repository interface; reads entity type from generics |
| **`@SpringBootApplication`** | Meta-annotations | Composed annotation that combines three annotations via meta-annotation reading |
| **Fat JAR execution** | Custom ClassLoader | `LaunchedURLClassLoader` reads nested JARs inside the uber JAR |
| **DevTools restart** | ClassLoader (dual-CL strategy) | Throws away and recreates the ClassLoader for your application classes |

---

## 8. Common Interview Questions — Page 4 Topics

| Question | What They're Testing |
|----------|---------------------|
| "How does `@Autowired` work on private fields?" | `Field.setAccessible(true)` bypasses access control via reflection |
| "What's the difference between JDK Dynamic Proxies and CGLIB?" | JDK = interface-based, CGLIB = subclass-based; CGLIB can't proxy `final` classes/methods |
| "Why doesn't `@Transactional` work when calling a method within the same class?" | Self-invocation bypasses the proxy — `this` is the raw object, not the proxy |
| "How does Spring scan the classpath without loading every class?" | ASM bytecode library reads `.class` file metadata without ClassLoader loading |
| "How does Spring Data know your entity type from `JpaRepository<Order, Long>`?" | `ResolvableType` reads generic type info preserved in class metadata (not erased) |
| "What is `@AliasFor` and how does it work?" | It allows composed annotations to forward attributes to meta-annotations |
| "How does a Spring Boot fat JAR work?" | `JarLauncher` + `LaunchedURLClassLoader` — custom ClassLoader reads nested JARs |
| "Why is field injection considered bad practice?" | Requires reflection to bypass access control, makes fields mutable, hides dependencies, prevents simple testing |

---

## 9. What's Coming Next

Page 5 dives into **The Spring Boot Starter Mechanism** — how Spring Boot's most distinctive feature works:

- **What starters actually are** — just curated POMs, not code
- **The `spring-boot-autoconfigure` module** — where auto-configuration logic lives
- **`spring.factories` vs. `.imports` files** — the old and new discovery mechanisms
- **Writing a custom starter** — step-by-step creation of a reusable auto-configuration module
- **Conditional evaluation order** — how Spring Boot evaluates `@Conditional` annotations efficiently
- **Starter best practices** — naming conventions, dependency management, configuration metadata

---

**Reply "Next" or "Continue" to generate Page 5.**
