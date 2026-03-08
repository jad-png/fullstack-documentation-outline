# Page 3: Architecture & Under the Hood

> **Goal of this page:** Understand exactly what happens inside the Spring container — from the moment `main()` executes to the moment your application is ready to serve requests. This page traces every internal step, exposes the bean lifecycle in exhaustive detail, and explains the extension points that make Spring's architecture so powerful. This is the knowledge that separates senior engineers from everyone else.

---

## 1. The Complete SpringApplication.run() Execution Sequence

When you call `SpringApplication.run(MyApplication.class, args)`, an intricate 10-phase process unfolds. Here is every step:

```java
@SpringBootApplication
public class MyApplication {
    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args); // Everything starts here
    }
}
```

### Phase 1: SpringApplication Instance Construction

Before `run()` does anything, a `SpringApplication` object is created. During construction:

1. **Primary source is recorded** — `MyApplication.class` is stored as the primary configuration source.
2. **Web application type is deduced** — Spring Boot inspects the classpath:
   - `DispatcherServlet` present + `DispatcherHandler` absent → `SERVLET`
   - `DispatcherHandler` present + Spring WebFlux available → `REACTIVE`
   - Neither → `NONE` (not a web application)
3. **`ApplicationContextInitializer` instances are loaded** — from `META-INF/spring.factories` (Spring Boot 2.x) or `META-INF/spring/org.springframework.boot.ApplicationContextInitializer.imports` (Spring Boot 3.x).
4. **`ApplicationListener` instances are loaded** — event listeners that participate in the startup sequence.
5. **Main application class is deduced** — Spring walks the stack trace to find the class containing `main()`.

```
new SpringApplication(MyApplication.class)
├── Store primary source
├── Deduce web application type (SERVLET / REACTIVE / NONE)
├── Load ApplicationContextInitializers from spring.factories
├── Load ApplicationListeners from spring.factories
└── Deduce main application class from stack trace
```

### Phase 2: Run Method Execution Begins

`SpringApplication.run()` is called. Here's the internal sequence:

```java
// Simplified pseudocode of SpringApplication.run()
public ConfigurableApplicationContext run(String... args) {
    
    // 1. Start timing
    StopWatch stopWatch = new StopWatch();
    stopWatch.start();
    
    // 2. Create BootstrapContext (for early initialization)
    DefaultBootstrapContext bootstrapContext = createBootstrapContext();
    
    // 3. Get SpringApplicationRunListeners (hook for tools/monitoring)
    SpringApplicationRunListeners listeners = getRunListeners(args);
    listeners.starting(bootstrapContext);  // EVENT: starting
    
    // 4. Parse command-line arguments
    ApplicationArguments applicationArguments = new DefaultApplicationArguments(args);
    
    // 5. Prepare Environment
    ConfigurableEnvironment environment = prepareEnvironment(listeners, applicationArguments);
    // EVENT: environmentPrepared
    
    // 6. Print Banner (the Spring logo in console)
    Banner banner = printBanner(environment);
    
    // 7. Create ApplicationContext (the IoC container)
    ConfigurableApplicationContext context = createApplicationContext();
    
    // 8. Prepare Context (apply initializers, register sources)
    prepareContext(context, environment, listeners, applicationArguments, banner);
    // EVENT: contextPrepared → EVENT: contextLoaded
    
    // 9. Refresh Context (THE BIG ONE — beans are created here)
    refreshContext(context);
    
    // 10. After Refresh (call runners)
    afterRefresh(context, applicationArguments);
    // EVENT: started → EVENT: ready
    
    return context;
}
```

### Phase 3: Environment Preparation (Step 5 in Detail)

The `Environment` object is where all configuration lives. During preparation:

1. **Create the appropriate `Environment`** — `ApplicationServletEnvironment` for web apps, `ApplicationEnvironment` for non-web.
2. **Add property sources** in precedence order:
   - Servlet parameters (if web)
   - System properties (`-Dkey=value`)
   - System environment variables
3. **Parse and add command-line arguments** as the highest-priority property source.
4. **Activate profiles** — from `spring.profiles.active` property or `SPRING_PROFILES_ACTIVE` environment variable.
5. **Load `application.yml` / `application.properties`** — via `ConfigDataEnvironmentPostProcessor`:
   - `application.yml` from the classpath
   - `application-{profile}.yml` for active profiles
   - External files (from `spring.config.location` if specified)
6. **Fire `environmentPrepared` event** — listeners can modify the environment at this point.

### Phase 4: ApplicationContext Creation (Step 7 in Detail)

Based on the deduced web application type:

| Web Type | Context Implementation Created |
|----------|-------------------------------|
| `SERVLET` | `AnnotationConfigServletWebServerApplicationContext` |
| `REACTIVE` | `AnnotationConfigReactiveWebServerApplicationContext` |
| `NONE` | `AnnotationConfigApplicationContext` |

At this point, the context is **empty** — no beans, no definitions. It's just an initialized container waiting for instructions.

### Phase 5: Context Preparation (Step 8 in Detail)

Before the critical **refresh** step:

1. **Set the environment** on the context.
2. **Apply `ApplicationContextInitializer`s** — callbacks that can customize the context before refresh. Used by Spring Cloud (bootstrap context), for instance.
3. **Fire `contextPrepared` event**.
4. **Register special singleton beans:**
   - `springApplicationArguments` — the parsed command-line args
   - `springBootBanner` — the banner printer
5. **Load bean definitions from primary source** — the `MyApplication.class` is processed as a `@Configuration` class. Its `@ComponentScan` and `@EnableAutoConfiguration` are registered for processing.
6. **Fire `contextLoaded` event**.

### Phase 6: Context Refresh — The Heart of Spring (Step 9)

This is where **everything happens**. `AbstractApplicationContext.refresh()` is a **13-step orchestrated process** defined in Spring Framework itself (not Spring Boot). Every Spring application, whether Boot or not, goes through this:

```java
// AbstractApplicationContext.refresh() — THE 13 STEPS
public void refresh() {
    // 1. prepareRefresh()
    //    → Initialize property sources, validate required properties
    
    // 2. obtainFreshBeanFactory()
    //    → Get or create the internal BeanFactory (DefaultListableBeanFactory)
    
    // 3. prepareBeanFactory(beanFactory)
    //    → Configure the BeanFactory: set ClassLoader, add BeanPostProcessors
    //    → Register default environment beans (environment, systemProperties)
    
    // 4. postProcessBeanFactory(beanFactory)
    //    → Template method — subclasses add web-specific processors
    //    → Web contexts register web scope (request, session) here
    
    // 5. invokeBeanFactoryPostProcessors(beanFactory)  ★★★ CRITICAL ★★★
    //    → THIS is where @Configuration classes are parsed
    //    → THIS is where component scanning happens
    //    → THIS is where auto-configuration is triggered
    //    → THIS is where BeanDefinitions are registered
    //    → ConfigurationClassPostProcessor runs here
    
    // 6. registerBeanPostProcessors(beanFactory)
    //    → Instantiate and register all BeanPostProcessor beans
    //    → Ordered by PriorityOrdered → Ordered → unordered
    //    → These will process beans during creation in step 11
    
    // 7. initMessageSource()
    //    → Set up internationalization (i18n) MessageSource
    
    // 8. initApplicationEventMulticaster()
    //    → Set up the event system for @EventListener
    
    // 9. onRefresh()
    //    → Template method — web contexts CREATE THE EMBEDDED SERVER here
    //    → Tomcat/Jetty/Undertow is instantiated (but NOT started yet)
    
    // 10. registerListeners()
    //    → Register ApplicationListener beans with the multicaster
    
    // 11. finishBeanFactoryInitialization(beanFactory)  ★★★ CRITICAL ★★★
    //    → Instantiate ALL remaining singleton beans
    //    → This is where constructor injection happens
    //    → This is where @PostConstruct is called
    //    → This is where AOP proxies are created
    //    → This is the longest step — most of your app is built here
    
    // 12. finishRefresh()
    //    → Clear caches
    //    → Publish ContextRefreshedEvent
    //    → START the embedded server (Tomcat begins accepting connections)
    //    → Register with JMX if configured
    
    // 13. (In finally block) resetCommonCaches()
    //    → Clear reflection and annotation caches to free memory
}
```

> **This 13-step process is one of the most important things to know for a senior interview.** Steps 5, 6, 9, 11, and 12 are the critical ones.

```
refresh()
│
├── [1-4]   Setup: BeanFactory preparation, environment, web scopes
│
├── [5]     ★ BeanFactoryPostProcessors: scan, parse, register BeanDefinitions
│           └── ConfigurationClassPostProcessor is THE key player here
│               ├── Component scanning (@ComponentScan)
│               ├── @Configuration parsing (@Bean methods)
│               ├── @Import processing
│               └── Auto-configuration class loading & evaluation
│
├── [6]     Register BeanPostProcessors (they'll act on beans in step 11)
│
├── [7-8]   MessageSource, Event multicaster
│
├── [9]     ★ Create embedded server (Tomcat instance created, NOT started)
│
├── [10]    Register event listeners
│
├── [11]    ★★ Instantiate ALL singleton beans
│           ├── Resolve dependencies (constructor injection)
│           ├── Apply BeanPostProcessors
│           │   ├── @Autowired processing (AutowiredAnnotationBeanPostProcessor)
│           │   ├── @PostConstruct call (CommonAnnotationBeanPostProcessor)
│           │   └── AOP proxy wrapping (AbstractAutoProxyCreator)
│           └── Initialize beans (afterPropertiesSet, custom init-method)
│
├── [12]    ★ Finish: publish ContextRefreshedEvent, START embedded server
│
└── [13]    Cleanup: reset caches
```

### Phase 7: After Refresh (Step 10 of run())

After the context is refreshed:

1. **`ApplicationStartedEvent` is published**.
2. **`ApplicationRunner` and `CommandLineRunner` beans are called** — in `@Order` sequence.
   - `CommandLineRunner` receives raw `String[] args`
   - `ApplicationRunner` receives parsed `ApplicationArguments`
3. **`ApplicationReadyEvent` is published** — the application is fully started.

```java
@Component
public class DataLoader implements CommandLineRunner {
    @Override
    public void run(String... args) {
        // Load initial data, warm caches, etc.
        // Runs AFTER all beans are created but BEFORE the app accepts traffic
    }
}
```

---

## 2. The Complete Bean Lifecycle — All 11 Stages

Every **singleton** bean goes through these stages in order. This is the most comprehensive lifecycle view:

```
┌─────────────────────────────────────────────────────────────────┐
│                    BEAN LIFECYCLE (11 STAGES)                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. BeanDefinition Registration                                 │
│     └── Blueprint is stored in the BeanFactory registry         │
│                                                                 │
│  2. BeanFactoryPostProcessor Processing                         │
│     └── BeanDefinitions can be modified (e.g., placeholder      │
│         resolution replaces ${db.url} with actual value)        │
│                                                                 │
│  3. Instantiation (Constructor Call)                            │
│     └── Spring calls the constructor (with injected args)       │
│                                                                 │
│  4. Populate Properties (Dependency Injection)                  │
│     └── @Autowired fields and setter injection happen here      │
│                                                                 │
│  5. BeanNameAware.setBeanName()                                 │
│     └── If bean implements BeanNameAware, Spring passes          │
│         the bean's name                                         │
│                                                                 │
│  6. BeanFactoryAware.setBeanFactory()                           │
│     └── If bean implements BeanFactoryAware, Spring passes       │
│         the BeanFactory reference                               │
│                                                                 │
│  7. ApplicationContextAware.setApplicationContext()              │
│     └── If bean implements ApplicationContextAware, Spring       │
│         passes the ApplicationContext reference                  │
│                                                                 │
│  8. BeanPostProcessor.postProcessBeforeInitialization()         │
│     └── ALL BeanPostProcessors run their "before" hook          │
│     └── @PostConstruct is called HERE (by                       │
│         CommonAnnotationBeanPostProcessor)                      │
│                                                                 │
│  9. InitializingBean.afterPropertiesSet()                       │
│     └── If bean implements InitializingBean, this callback fires │
│                                                                 │
│  10. Custom init-method                                         │
│      └── @Bean(initMethod = "init") — your custom method        │
│                                                                 │
│  11. BeanPostProcessor.postProcessAfterInitialization()         │
│      └── ALL BeanPostProcessors run their "after" hook          │
│      └── AOP PROXIES ARE CREATED HERE                           │
│      └── @Transactional proxying happens HERE                   │
│                                                                 │
│  ═══════════ BEAN IS NOW READY FOR USE ═══════════              │
│                                                                 │
│  ... application runs ...                                       │
│                                                                 │
│  DESTRUCTION (on context close / shutdown):                     │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │ D1. @PreDestroy method called                               ││
│  │ D2. DisposableBean.destroy() called                         ││
│  │ D3. Custom destroy-method called                            ││
│  └─────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────┘
```

### 2.1 Why the Order Matters

- **Stage 3 (Constructor)** — dependencies injected via constructor are available immediately. The object is in a valid state from the start.
- **Stage 4 (Field/Setter Injection)** — dependencies injected via `@Autowired` fields are available AFTER construction, NOT during.
- **Stage 8 (`@PostConstruct`)** — this is the **first safe place** to access all injected dependencies. Use this for initialization logic.
- **Stage 11 (After Initialization)** — AOP proxies are created here. This means...

> **Critical insight:** Inside `@PostConstruct`, `this` refers to the **raw bean**, not the proxy. If your method relies on AOP behavior (like `@Transactional`), it won't be active during `@PostConstruct` because the proxy hasn't been created yet. This is a common production bug.

### 2.2 Initialization Callback Precedence

If a bean uses multiple initialization mechanisms, they execute in this order:

```
1. @PostConstruct                              (JSR-250 annotation)
2. InitializingBean.afterPropertiesSet()       (Spring interface)
3. @Bean(initMethod = "customInit")            (Custom method)
```

Similarly for destruction:

```
1. @PreDestroy                                 (JSR-250 annotation)
2. DisposableBean.destroy()                    (Spring interface)
3. @Bean(destroyMethod = "customDestroy")      (Custom method)
```

> **Best practice:** Use `@PostConstruct` / `@PreDestroy`. They're standard (JSR-250), clean, and don't couple your code to Spring interfaces.

---

## 3. BeanPostProcessor — Spring's Most Powerful Extension Point

`BeanPostProcessor` is the mechanism that makes most of Spring's "magic" work. Understanding it is essential.

### 3.1 The Interface

```java
public interface BeanPostProcessor {
    
    // Called BEFORE initialization callbacks (@PostConstruct)
    default Object postProcessBeforeInitialization(Object bean, String beanName) {
        return bean;
    }
    
    // Called AFTER initialization callbacks (@PostConstruct)
    default Object postProcessAfterInitialization(Object bean, String beanName) {
        return bean; // Can return a DIFFERENT object (e.g., a proxy)
    }
}
```

**Key detail:** The "after" method can return a **different object** than what was passed in. This is exactly how AOP proxies are created — the original bean goes in, a proxy wrapping that bean comes out.

### 3.2 Spring's Built-in BeanPostProcessors

| BeanPostProcessor | What It Does |
|-------------------|-------------|
| `AutowiredAnnotationBeanPostProcessor` | Processes `@Autowired` and `@Value` annotations — performs field and setter injection |
| `CommonAnnotationBeanPostProcessor` | Processes `@PostConstruct`, `@PreDestroy`, and `@Resource` |
| `AbstractAutoProxyCreator` | Creates AOP proxies for beans that match pointcut expressions (handles `@Transactional`, `@Cacheable`, `@Async`, custom aspects) |
| `PersistenceAnnotationBeanPostProcessor` | Processes `@PersistenceContext` and `@PersistenceUnit` for JPA |
| `ScheduledAnnotationBeanPostProcessor` | Processes `@Scheduled` annotations to register scheduled tasks |
| `AsyncAnnotationBeanPostProcessor` | Processes `@Async` annotations to create async proxies |

### 3.3 The Processing Flow

Every singleton bean passes through **every registered `BeanPostProcessor`** — twice (before and after initialization):

```
Bean "orderService" created via constructor
│
├── BPP₁.postProcessBeforeInit(orderService)  ← AutowiredAnnotationBPP: inject @Autowired fields
├── BPP₂.postProcessBeforeInit(orderService)  ← CommonAnnotationBPP: call @PostConstruct
├── BPP₃.postProcessBeforeInit(orderService)  ← ScheduledAnnotationBPP: register @Scheduled
│
├── InitializingBean.afterPropertiesSet()      ← if implemented
├── Custom init-method                          ← if specified
│
├── BPP₁.postProcessAfterInit(orderService)   ← AutowiredAnnotationBPP: (no-op)
├── BPP₂.postProcessAfterInit(orderService)   ← CommonAnnotationBPP: (no-op)
├── BPP₃.postProcessAfterInit(orderService)   ← AbstractAutoProxyCreator: CREATE PROXY
│                                                  └── Returns proxy instead of original!
│
└── Container stores the PROXY (not the original bean)
```

> **Analogy:** `BeanPostProcessor` is like a quality-control assembly line. Every product (bean) passes through every inspection station (BPP). Some stations just inspect (no-op). Some stations modify the product. One station might even replace the product with a wrapped/upgraded version (proxy).

---

## 4. BeanFactoryPostProcessor — Modifying Blueprints

While `BeanPostProcessor` works on **bean instances** (after creation), `BeanFactoryPostProcessor` works on **`BeanDefinition`s** (before creation).

### 4.1 The Interface

```java
@FunctionalInterface
public interface BeanFactoryPostProcessor {
    void postProcessBeanFactory(ConfigurableListableBeanFactory beanFactory);
}
```

### 4.2 The Most Important Implementation: PropertySourcesPlaceholderConfigurer

This is the processor that resolves `${...}` placeholders in your configuration:

```java
@Service
public class DatabaseService {
    @Value("${db.url}") // This is just a STRING at definition time
    private String dbUrl; // Needs to be resolved to "jdbc:postgresql://..."
}
```

`PropertySourcesPlaceholderConfigurer` runs **before beans are created** and replaces placeholder strings in `BeanDefinition`s with actual values from the `Environment`.

### 4.3 ConfigurationClassPostProcessor — The Most Critical BFPP

`ConfigurationClassPostProcessor` implements `BeanDefinitionRegistryPostProcessor` (a sub-interface of `BeanFactoryPostProcessor`). It is arguably **the single most important class in Spring Framework**:

**What it does:**
1. **Finds `@Configuration` classes** in the bean definitions
2. **Parses them** using `ConfigurationClassParser`:
   - Processes `@ComponentScan` → triggers classpath scanning → registers discovered beans
   - Processes `@Import` → loads imported configuration classes
   - Processes `@ImportResource` → loads XML configurations
   - Processes `@Bean` methods → registers them as `BeanDefinition`s
   - Processes `@PropertySource` → adds property files to the Environment
3. **Loads auto-configuration classes** via `@EnableAutoConfiguration` → `AutoConfigurationImportSelector`:
   - Reads `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`
   - Evaluates `@Conditional` annotations on each class
   - Registers bean definitions from qualifying auto-configuration classes
4. **Enhances `@Configuration` classes** with CGLIB proxies (for singleton `@Bean` method semantics)

```
ConfigurationClassPostProcessor
│
├── Parse @Configuration classes
│   ├── Process @ComponentScan → discover @Component classes
│   ├── Process @Bean methods → register BeanDefinitions
│   ├── Process @Import → load additional config
│   └── Process @EnableAutoConfiguration
│       └── AutoConfigurationImportSelector
│           ├── Load candidate auto-configs from META-INF
│           ├── Filter by @Conditional annotations
│           └── Register surviving BeanDefinitions
│
└── Enhance @Configuration classes with CGLIB proxies
```

---

## 5. Auto-Configuration Internals

### 5.1 How Auto-Configuration Actually Works

Auto-configuration is not magic — it's a systematic, condition-based bean registration process:

**Step 1: Discovery**
- `AutoConfigurationImportSelector` reads all files at:
  ```
  META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
  ```
- Spring Boot ships with **~150 auto-configuration classes** in `spring-boot-autoconfigure.jar`

**Step 2: Filtering**
- Each auto-configuration class has `@Conditional` annotations
- Classes that don't match conditions are **excluded** before any beans are processed
- This is done via `AutoConfigurationImportFilter` for performance (avoids loading the class)

**Step 3: Ordering**
- Auto-configuration classes are ordered via `@AutoConfigureOrder`, `@AutoConfigureBefore`, `@AutoConfigureAfter`
- This ensures, for example, that `DataSourceAutoConfiguration` runs before `JpaAutoConfiguration`

**Step 4: Conditional Evaluation**
- Each remaining class (and its `@Bean` methods) is evaluated against its conditions

### 5.2 The @Conditional Annotation Family

Every auto-configuration class is guarded by conditions. Here are the most important ones:

| Annotation | Condition |
|-----------|-----------|
| `@ConditionalOnClass(DataSource.class)` | Activate only if `DataSource` is on the classpath |
| `@ConditionalOnMissingClass("com.example.Foo")` | Activate only if class is NOT on classpath |
| `@ConditionalOnBean(DataSource.class)` | Activate only if a `DataSource` bean already exists |
| `@ConditionalOnMissingBean(DataSource.class)` | Activate only if NO `DataSource` bean exists yet (the user hasn't defined their own) |
| `@ConditionalOnProperty(name = "feature.enabled", havingValue = "true")` | Activate only if property matches |
| `@ConditionalOnWebApplication(type = SERVLET)` | Activate only in a Servlet web application |
| `@ConditionalOnResource(resources = "classpath:schema.sql")` | Activate only if resource exists |
| `@ConditionalOnExpression("${feature.a} && !${feature.b}")` | Activate based on SpEL expression |

### 5.3 A Real Auto-Configuration Example

Here's a simplified version of what `DataSourceAutoConfiguration` looks like internally:

```java
@AutoConfiguration(before = JpaAutoConfiguration.class)
@ConditionalOnClass({ DataSource.class, EmbeddedDatabaseType.class })
@ConditionalOnMissingBean(type = "io.r2dbc.spi.ConnectionFactory")
@EnableConfigurationProperties(DataSourceProperties.class)
public class DataSourceAutoConfiguration {

    @Configuration
    @Conditional(EmbeddedDatabaseCondition.class)
    @ConditionalOnMissingBean({ DataSource.class, XADataSource.class })
    static class EmbeddedDatabaseConfiguration {
        
        @Bean
        @ConditionalOnMissingBean
        public DataSource dataSource(DataSourceProperties properties) {
            // Create an embedded H2/HSQL/Derby DataSource
            return properties.initializeDataSourceBuilder().build();
        }
    }
    
    @Configuration
    @Conditional(PooledDataSourceCondition.class)
    @ConditionalOnMissingBean({ DataSource.class, XADataSource.class })
    static class PooledDataSourceConfiguration {
        
        @Bean
        @ConditionalOnMissingBean
        @ConditionalOnClass(HikariDataSource.class)
        public HikariDataSource dataSource(DataSourceProperties properties) {
            // Create a HikariCP pooled DataSource
            return createHikariDataSource(properties);
        }
    }
}
```

**Reading this line by line:**
- Only activate if `DataSource` class is on the classpath (you have a JDBC driver)
- Only activate if no R2DBC `ConnectionFactory` exists (not a reactive data setup)
- If no `DataSource` bean exists (user hasn't defined one) AND H2/HSQL is present → create an embedded DB
- If no `DataSource` bean exists AND HikariCP is present → create a HikariCP pool
- If the user **defines their own** `DataSource` bean → `@ConditionalOnMissingBean` prevents all of this from activating

> **This is why "your bean wins."** `@ConditionalOnMissingBean` is the mechanism behind convention-over-configuration. Spring Boot auto-configures only what you haven't configured yourself.

### 5.4 Debugging Auto-Configuration

**The Conditions Evaluation Report** — add to `application.properties`:
```properties
debug=true
```

This prints a detailed report at startup showing:
- **Positive matches** — auto-configurations that activated and why
- **Negative matches** — auto-configurations that were skipped and why
- **Unconditional classes** — configs with no conditions (always active)

```
============================
CONDITIONS EVALUATION REPORT
============================

Positive matches:
-----------------
   DataSourceAutoConfiguration matched:
      - @ConditionalOnClass found required classes 'javax.sql.DataSource',
        'org.springframework.jdbc.datasource.embedded.EmbeddedDatabaseType'

   DataSourceAutoConfiguration.PooledDataSourceConfiguration matched:
      - PooledDataSourceCondition AnyNestedCondition 1 matched

Negative matches:
-----------------
   MongoAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class
           'com.mongodb.client.MongoClient'
```

---

## 6. Circular Dependencies — Understanding and Avoiding Them

### 6.1 What Is a Circular Dependency?

```java
@Service
public class ServiceA {
    public ServiceA(ServiceB serviceB) { } // needs B
}

@Service  
public class ServiceB {
    public ServiceB(ServiceA serviceA) { } // needs A
}
```

A needs B, B needs A → neither can be created first → **deadlock**.

### 6.2 How Spring Historically "Solved" This

For **setter/field injection**, Spring used a **three-level cache** (three maps) to resolve circular dependencies:

```
singletonObjects         (1st cache) — Fully initialized singletons
earlySingletonObjects    (2nd cache) — Early references (partially created)
singletonFactories       (3rd cache) — ObjectFactory for getting early references
```

**The process:**
1. Spring starts creating `ServiceA` — calls constructor, but doesn't inject fields yet
2. `ServiceA` is "early exposed" — placed in the 3rd-level cache as a factory
3. Spring tries to inject `ServiceB` into `ServiceA` → starts creating `ServiceB`
4. `ServiceB` needs `ServiceA` → Spring finds the early reference in the cache
5. `ServiceB` gets the early (incomplete) `ServiceA` reference and finishes initialization
6. `ServiceB` is complete → injected into `ServiceA` → `ServiceA` finishes initialization

**This only works with setter/field injection**, not constructor injection (because the constructor hasn't returned yet — no object exists to cache).

### 6.3 Spring Boot's Stance on Circular Dependencies

Starting with **Spring Boot 2.6**, circular dependencies are **prohibited by default**:
```
The dependencies of some beans in the application context form a cycle:
   serviceA → serviceB → serviceA
```

To opt back in (not recommended):
```properties
spring.main.allow-circular-references=true
```

**Why Spring is moving away from this:**
- Circular dependencies are a **design smell** — they indicate tightly coupled classes
- The three-level cache is complex and causes subtle bugs with AOP proxies
- Constructor injection (the recommended style) can't support circularity at all

### 6.4 How to Fix Circular Dependencies

| Strategy | Example |
|----------|---------|
| **Redesign** — extract shared logic into a third class | `ServiceA → SharedLogic ← ServiceB` |
| **Use `@Lazy` on one dependency** | `public ServiceA(@Lazy ServiceB serviceB)` — creates a lazy proxy |
| **Use events** — decouple with `ApplicationEvent` | A publishes event, B listens — no direct dependency |
| **Use an interface** | Depend on abstractions, not concrete classes |

> **Best approach:** Redesign. If two classes can't exist without each other, they might be one class, or they share a concern that should be extracted.

---

## 7. Bean Creation Internals — What AbstractAutowireCapableBeanFactory Does

The actual bean creation happens in `AbstractAutowireCapableBeanFactory.createBean()`. Here's the internal flow:

```
createBean(beanName, mbd, args)
│
├── resolveBeforeInstantiation()
│   └── Give InstantiationAwareBeanPostProcessors a chance to return a proxy
│       instead of the real bean (short-circuit, rarely used)
│
├── doCreateBean(beanName, mbd, args)
│   │
│   ├── createBeanInstance()
│   │   ├── Is there a Supplier? → call it
│   │   ├── Is there a factory method (@Bean)? → call it
│   │   ├── Autowire constructor? → resolve args, call constructor
│   │   └── Default constructor → call no-arg constructor
│   │
│   ├── applyMergedBeanDefinitionPostProcessors()
│   │   └── Collect metadata for @Autowired, @Value, @PostConstruct, etc.
│   │       (but don't act on them yet)
│   │
│   ├── addSingletonFactory() [if circular refs allowed]
│   │   └── Expose early reference in 3rd-level cache
│   │
│   ├── populateBean()
│   │   ├── InstantiationAwareBeanPostProcessor.postProcessAfterInstantiation()
│   │   ├── Autowire by type or by name (legacy autowire modes)
│   │   └── InstantiationAwareBeanPostProcessor.postProcessProperties()
│   │       └── THIS is where @Autowired field injection happens
│   │           (AutowiredAnnotationBeanPostProcessor processes @Autowired here)
│   │
│   ├── initializeBean()
│   │   ├── invokeAwareMethods() → BeanNameAware, BeanFactoryAware, etc.
│   │   ├── applyBeanPostProcessorsBeforeInitialization()
│   │   │   └── @PostConstruct is called here
│   │   ├── invokeInitMethods()
│   │   │   ├── InitializingBean.afterPropertiesSet()
│   │   │   └── Custom init-method
│   │   └── applyBeanPostProcessorsAfterInitialization()
│   │       └── AOP PROXY IS CREATED HERE (if applicable)
│   │
│   └── registerDisposableBeanIfNecessary()
│       └── Register for @PreDestroy / DisposableBean / custom destroy
│
└── Return the fully initialized bean (or its proxy)
```

---

## 8. The Embedded Server Lifecycle

### 8.1 When the Server Is Created vs. Started

This is a common misconception:

| When | What Happens | Where in refresh() |
|------|-------------|-------------------|
| **Step 9** (`onRefresh()`) | Embedded server is **created** (Tomcat instance allocated, connectors configured) but **NOT started** | Before beans are instantiated |
| **Step 12** (`finishRefresh()`) | Embedded server is **started** (begins accepting connections) | After ALL beans are initialized |

**Why this order matters:** All beans (controllers, filters, exception handlers) must be fully initialized before the server starts accepting requests. Otherwise, you'd get requests before the app is ready.

### 8.2 Web Server Customization

The embedded server is customized through `WebServerFactoryCustomizer`:

```java
@Component
public class TomcatCustomizer implements WebServerFactoryCustomizer<TomcatServletWebServerFactory> {
    @Override
    public void customize(TomcatServletWebServerFactory factory) {
        factory.setPort(9090);
        factory.addConnectorCustomizers(connector -> {
            connector.setMaxPostSize(10 * 1024 * 1024); // 10MB
        });
    }
}
```

Or more commonly, through properties:
```yaml
server:
  port: 9090
  tomcat:
    max-connections: 10000
    threads:
      max: 200
      min-spare: 20
```

---

## 9. Shutdown Lifecycle

When the JVM receives a shutdown signal (SIGTERM, `context.close()`, Ctrl+C):

```
Shutdown Signal Received
│
├── ContextClosedEvent published
│
├── Embedded server stops accepting NEW connections
│   └── In-flight requests are given a grace period to complete
│       (server.shutdown=graceful + spring.lifecycle.timeout-per-shutdown-phase=30s)
│
├── Singleton beans are destroyed in REVERSE creation order
│   ├── @PreDestroy methods called
│   ├── DisposableBean.destroy() called
│   └── Custom destroy methods called
│
├── BeanFactory is cleared
│
└── ApplicationContext is closed
```

### 9.1 Graceful Shutdown (Spring Boot 2.3+)

```yaml
server:
  shutdown: graceful

spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s
```

With graceful shutdown:
- New requests get **HTTP 503** immediately
- In-flight requests are given up to 30 seconds to complete
- After timeout, remaining connections are forcefully closed
- Then bean destruction proceeds

> **Interview question:** "How would you ensure your Spring Boot app shuts down cleanly in Kubernetes?" Answer: Enable graceful shutdown, set an appropriate timeout, configure Kubernetes `terminationGracePeriodSeconds` to be longer than Spring's shutdown phase timeout, and use `preStop` hooks if needed.

---

## 10. Thread Model — Who Runs What

Understanding which threads execute what is critical for production debugging:

| Thread | What It Does |
|--------|-------------|
| `main` | Runs `SpringApplication.run()`, context refresh, bean creation, server startup |
| `http-nio-8080-exec-*` | Tomcat request processing threads (default pool: 200 max). One per HTTP request |
| `scheduling-*` | `@Scheduled` task threads (default pool: 1 thread!) |
| `task-*` or `SimpleAsyncTaskExecutor` | `@Async` method threads |
| `HikariPool-*` | HikariCP connection pool housekeeping |
| `Spring-Boot-shutdown-hook` | Runs shutdown lifecycle when JVM terminates |

> **Critical production insight:** The default `@Scheduled` pool size is **1 thread**. If one scheduled task blocks or runs long, all other scheduled tasks are delayed. Always configure:
> ```yaml
> spring:
>   task:
>     scheduling:
>       pool:
>         size: 5
> ```

---

## 11. Common Interview Questions — Page 3 Topics

| Question | What They're Testing |
|----------|---------------------|
| "Walk me through what happens when a Spring Boot app starts." | Can you describe the startup sequence (Environment → Context → Refresh → Beans → Server)? |
| "What is the bean lifecycle?" | Can you list the stages from BeanDefinition to destruction, including BPP hooks? |
| "What is a `BeanPostProcessor` and how does Spring use it?" | Do you understand the extension point mechanism that enables AOP, `@Autowired`, `@PostConstruct`? |
| "How does auto-configuration work?" | Can you explain the conditional bean registration based on classpath, existing beans, and properties? |
| "When is `@PostConstruct` called relative to AOP proxy creation?" | Before — proxies are created in `postProcessAfterInitialization`, while `@PostConstruct` runs in `postProcessBeforeInitialization`. |
| "What is a circular dependency and how does Spring handle it?" | Three-level cache for setter injection; prohibited by default in Boot 2.6+; redesign is the correct fix. |
| "What is `ConfigurationClassPostProcessor`?" | The BFPP that parses `@Configuration`, `@ComponentScan`, `@Import`, and triggers auto-configuration. |
| "Explain the 13 steps of context refresh." | The full `AbstractApplicationContext.refresh()` sequence — BFPPs → BPPs → Singletons → Server start. |

---

## 12. What's Coming Next

Page 4 shifts to the **Java fundamentals that Spring relies on** — the mechanisms without which none of what we've discussed would be possible:

- **Reflection API deep dive** — `Class`, `Method`, `Field`, `Constructor` introspection, performance costs
- **JDK Dynamic Proxies vs. CGLIB proxies** — how Spring decides which to use, bytecode generation, limitations
- **Annotations under the hood** — retention policies, meta-annotations, composed annotations, how `AnnotationUtils` works
- **Generics and type erasure** — how Spring resolves generic types despite erasure (`ResolvableType`)
- **ClassLoaders** — how Spring Boot's custom classloader enables DevTools and fat JAR execution

---

**Reply "Next" or "Continue" to generate Page 4.**
