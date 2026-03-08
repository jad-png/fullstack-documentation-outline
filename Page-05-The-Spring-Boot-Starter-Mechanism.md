# Page 5: The Spring Boot Starter Mechanism

> **Goal of this page:** Understand the full mechanics of Spring Boot starters — what they actually are (spoiler: just dependency descriptors), how auto-configuration is discovered and evaluated, how to write your own custom starter, and the best practices that govern this system. This is the mechanism that makes Spring Boot feel "magical," and demystifying it is essential for senior-level mastery.

---

## 1. What Is a Starter, Really?

A starter is **not a library**. It contains **no code**. A starter is a **Maven/Gradle dependency descriptor** — a POM file that lists a curated set of compatible dependencies.

### 1.1 Anatomy of a Starter

Let's look at `spring-boot-starter-web`:

```xml
<!-- spring-boot-starter-web/pom.xml (simplified) -->
<project>
    <artifactId>spring-boot-starter-web</artifactId>
    
    <dependencies>
        <!-- The core Spring Boot starter (logging, auto-config, yaml support) -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter</artifactId>
        </dependency>
        
        <!-- Spring MVC -->
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-webmvc</artifactId>
        </dependency>
        
        <!-- Embedded Tomcat -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-tomcat</artifactId>
        </dependency>
        
        <!-- Jackson (JSON processing) -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-json</artifactId>
        </dependency>
        
        <!-- Bean Validation (Hibernate Validator) -->
        <dependency>
            <groupId>org.hibernate.validator</groupId>
            <artifactId>hibernate-validator</artifactId>
        </dependency>
    </dependencies>
</project>
```

**That's it.** No Java code. No auto-configuration logic. Just a list of dependencies.

> **Analogy:** A starter is like a meal kit subscription. You order "Italian Dinner" and receive a box containing pasta, sauce, cheese, olive oil, and herbs — all compatible brands and quantities. You didn't have to shop for each ingredient individually, check compatibility, or worry about versions. The *cooking instructions* (auto-configuration) come separately from the *ingredients* (starter).

### 1.2 The Starter Dependency Tree

```
spring-boot-starter-web
├── spring-boot-starter
│   ├── spring-boot
│   ├── spring-boot-autoconfigure        ← Auto-configuration logic lives HERE
│   ├── spring-boot-starter-logging
│   │   ├── logback-classic
│   │   ├── log4j-to-slf4j
│   │   └── jul-to-slf4j
│   ├── jakarta.annotation-api
│   ├── spring-core
│   └── snakeyaml                        ← YAML support
├── spring-web
├── spring-webmvc
├── spring-boot-starter-tomcat
│   ├── tomcat-embed-core
│   ├── tomcat-embed-el
│   └── tomcat-embed-websocket
└── spring-boot-starter-json
    ├── jackson-databind
    ├── jackson-datatype-jdk8
    ├── jackson-datatype-jsr310          ← Java 8 date/time support
    └── jackson-module-parameter-names
```

**Key observation:** `spring-boot-autoconfigure` is pulled in by the base `spring-boot-starter`. This single module contains auto-configuration classes for **all** Spring Boot starters — web, data, security, messaging, and more. The auto-configuration classes only activate when their corresponding libraries are on the classpath.

### 1.3 Starter vs. Auto-Configuration: The Critical Distinction

| Concept | What It Is | Where It Lives |
|---------|-----------|---------------|
| **Starter** | A POM listing curated dependencies | `spring-boot-starter-*` (many modules, no code) |
| **Auto-Configuration** | Java `@Configuration` classes with `@Conditional` logic | `spring-boot-autoconfigure` (one module, all the code) |

```
You add:            spring-boot-starter-web (dependencies)
Which brings in:    spring-boot-autoconfigure (contains WebMvcAutoConfiguration.class)
Which auto-configures: DispatcherServlet, Jackson, Tomcat (because those JARs are on classpath)
```

The starter provides the **ingredients**. The auto-configure module provides the **recipes** (conditional configuration logic). They work together but are separate concerns.

---

## 2. The Auto-Configuration Discovery Mechanism

### 2.1 The Old Way: `spring.factories` (Spring Boot 2.x)

Before Spring Boot 3.0, auto-configuration classes were registered in `META-INF/spring.factories`:

```properties
# META-INF/spring.factories (in spring-boot-autoconfigure.jar)
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration,\
org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration,\
org.springframework.boot.autoconfigure.orm.jpa.HibernateJpaAutoConfiguration,\
org.springframework.boot.autoconfigure.security.servlet.SecurityAutoConfiguration,\
... (150+ entries)
```

**How it was loaded:**
1. `@EnableAutoConfiguration` triggers `AutoConfigurationImportSelector`
2. `AutoConfigurationImportSelector` calls `SpringFactoriesLoader.loadFactoryNames()`
3. `SpringFactoriesLoader` scans **all JARs** on the classpath for `META-INF/spring.factories`
4. Reads all entries under the `EnableAutoConfiguration` key
5. Returns a list of fully qualified class names

**Problems with this approach:**
- `spring.factories` was a **multipurpose file** — used for auto-config, initializers, listeners, failure analyzers, etc.
- All entries were loaded **eagerly**, even when not needed
- No type safety — just strings in a properties file

### 2.2 The New Way: `.imports` Files (Spring Boot 3.0+)

Spring Boot 3.0 introduced dedicated import files with a purpose-specific path:

```
# META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration
org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration
org.springframework.boot.autoconfigure.orm.jpa.HibernateJpaAutoConfiguration
org.springframework.boot.autoconfigure.security.servlet.SecurityAutoConfiguration
```

**Advantages:**
- **Single purpose** — each file only lists one type of registration
- **Cleaner format** — one class per line, no key prefix needed
- **Better tooling support** — IDEs can provide completion and validation
- **Separate from `spring.factories`** — which is now only used for bootstrapping components

> **Interview note:** If asked about `spring.factories`, mention that Spring Boot 2.x used it and Spring Boot 3.x migrated to `.imports` files. Know both mechanisms.

### 2.3 The Complete Discovery Flow

```
@SpringBootApplication
└── @EnableAutoConfiguration
    └── @Import(AutoConfigurationImportSelector.class)
        │
        ├── 1. Load candidate class names
        │   └── Read META-INF/spring/...AutoConfiguration.imports
        │   └── (Also reads spring.factories for backward compat in 3.x)
        │
        ├── 2. Remove excluded classes
        │   └── Check @EnableAutoConfiguration(exclude = {...})
        │   └── Check spring.autoconfigure.exclude property
        │
        ├── 3. Filter by AutoConfigurationImportFilter
        │   └── OnBeanCondition, OnClassCondition, OnWebApplicationCondition
        │   └── These run BEFORE the config classes are loaded
        │   └── Performance optimization: skip classes early
        │
        ├── 4. Fire AutoConfigurationImportEvent
        │   └── ConditionEvaluationReportAutoConfigurationImportListener records results
        │
        ├── 5. Sort by @AutoConfigureOrder / @AutoConfigureBefore / @AutoConfigureAfter
        │
        └── 6. Return ordered list of auto-configuration class names
            └── These are processed as @Configuration classes
            └── Each @Bean method evaluated against its own @Conditional annotations
```

---

## 3. The @Conditional System — Deep Dive

### 3.1 The Base: `@Conditional` and `Condition`

Every `@ConditionalOn*` annotation is built on the base `@Conditional` annotation:

```java
@Target({ElementType.TYPE, ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
public @interface Conditional {
    Class<? extends Condition>[] value();
}

@FunctionalInterface
public interface Condition {
    boolean matches(ConditionContext context, AnnotatedTypeMetadata metadata);
}
```

You can create a completely custom condition:

```java
public class OnLinuxCondition implements Condition {
    @Override
    public boolean matches(ConditionContext context, AnnotatedTypeMetadata metadata) {
        return System.getProperty("os.name").toLowerCase().contains("linux");
    }
}

@Configuration
@Conditional(OnLinuxCondition.class)
public class LinuxSpecificConfig {
    @Bean
    public FileWatcher fileWatcher() {
        return new InotifyFileWatcher(); // Linux-specific
    }
}
```

### 3.2 Spring Boot's Built-in Condition Annotations — Complete Reference

**Class Conditions:**
```java
@ConditionalOnClass(DataSource.class)
// Matches if DataSource.class is on the classpath
// Used for: "only configure if the user has this library"

@ConditionalOnMissingClass("com.mongodb.client.MongoClient")
// Matches if MongoClient is NOT on the classpath
```

**Bean Conditions:**
```java
@ConditionalOnBean(DataSource.class)
// Matches if a DataSource bean is already registered
// Used for: "only configure if another component provided this"

@ConditionalOnMissingBean(DataSource.class)
// Matches if NO DataSource bean exists
// Used for: "provide a default, but let the user override"
// THIS IS THE MOST IMPORTANT CONDITION — enables "your bean wins"

@ConditionalOnSingleCandidate(DataSource.class)
// Matches if exactly one DataSource bean exists (or one is @Primary)
```

**Property Conditions:**
```java
@ConditionalOnProperty(name = "feature.enabled", havingValue = "true")
// Matches if the property equals the specified value

@ConditionalOnProperty(name = "feature.enabled", matchIfMissing = true)
// Matches if property is "true" OR if property is not set at all

@ConditionalOnProperty(prefix = "app", name = "mode", havingValue = "async")
// Matches if app.mode=async
```

**Resource Conditions:**
```java
@ConditionalOnResource(resources = "classpath:schema.sql")
// Matches if the resource file exists

@ConditionalOnResource(resources = "classpath:templates/")
// Matches if the directory exists
```

**Web Application Conditions:**
```java
@ConditionalOnWebApplication
// Matches if this is any web application

@ConditionalOnWebApplication(type = Type.SERVLET)
// Matches only in a Servlet-based web app

@ConditionalOnWebApplication(type = Type.REACTIVE)
// Matches only in a WebFlux reactive app

@ConditionalOnNotWebApplication
// Matches if this is NOT a web application
```

**Expression Condition:**
```java
@ConditionalOnExpression("${feature.a:true} && !${feature.b:false}")
// Matches based on a SpEL expression evaluation
```

**Java Version Condition:**
```java
@ConditionalOnJava(range = Range.EQUAL_OR_NEWER, value = JavaVersion.TWENTY_ONE)
// Matches if running on Java 21+
```

### 3.3 Condition Evaluation Order

Conditions are **not all evaluated at the same time**. Spring Boot optimizes by evaluating in phases:

```
Phase 1: FILTER PHASE (before class loading)
    ├── @ConditionalOnClass / @ConditionalOnMissingClass
    ├── @ConditionalOnWebApplication / @ConditionalOnNotWebApplication
    └── @ConditionalOnBean / @ConditionalOnMissingBean (class-level only)
    
    → Classes that fail here are NEVER loaded into the JVM
    → This is the key performance optimization

Phase 2: PARSE PHASE (during @Configuration class parsing)
    ├── Class-level conditions re-evaluated (for bean conditions, ordering matters)
    └── @Conditional on the class itself

Phase 3: REGISTRATION PHASE (during @Bean method processing)
    ├── @ConditionalOnMissingBean on individual @Bean methods
    ├── @ConditionalOnProperty
    ├── @ConditionalOnResource
    └── Any other @Conditional
```

**Why ordering matters for `@ConditionalOnBean` / `@ConditionalOnMissingBean`:**

These conditions depend on which beans are **already registered** at evaluation time. If two auto-configurations both check `@ConditionalOnMissingBean(DataSource.class)`, the result depends on which is evaluated first. This is why `@AutoConfigureBefore` and `@AutoConfigureAfter` exist — to control evaluation order.

### 3.4 The Conditions Evaluation Report

Enable with `debug=true` in `application.properties` or `--debug` command-line flag:

```
============================
CONDITIONS EVALUATION REPORT
============================

Positive matches:
-----------------

   AopAutoConfiguration matched:
      - @ConditionalOnProperty (spring.aop.auto=true) matched (OnPropertyCondition)

   AopAutoConfiguration.ClassProxyingConfiguration matched:
      - @ConditionalOnMissingClass did not find unwanted class 
        'org.aspectj.weaver.Advice' (OnClassCondition)

   DataSourceAutoConfiguration matched:
      - @ConditionalOnClass found required classes 'javax.sql.DataSource',
        'org.springframework.jdbc.datasource.embedded.EmbeddedDatabaseType'
        (OnClassCondition)
      - @ConditionalOnMissingBean (types: io.r2dbc.spi.ConnectionFactory;
        SearchStrategy: all) did not find any beans (OnBeanCondition)

Negative matches:
-----------------

   ActiveMQAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class
           'jakarta.jms.ConnectionFactory' (OnClassCondition)

   CassandraAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class
           'com.datastax.oss.driver.api.core.CqlSession' (OnClassCondition)

Exclusions:
-----------

   org.springframework.boot.autoconfigure.security.servlet.SecurityAutoConfiguration

Unconditional classes:
----------------------

   org.springframework.boot.autoconfigure.context.ConfigurationPropertiesAutoConfiguration
   org.springframework.boot.autoconfigure.context.LifecycleAutoConfiguration
```

> **This report is your best debugging tool** for understanding why something is or isn't auto-configured. Whenever something "doesn't work," check this report first.

---

## 4. Anatomy of a Real Auto-Configuration Class

Let's trace through `WebMvcAutoConfiguration` — one of the most important auto-configurations:

```java
@AutoConfiguration(after = {
    DispatcherServletAutoConfiguration.class,
    TaskExecutionAutoConfiguration.class,
    ValidationAutoConfiguration.class
})
@ConditionalOnWebApplication(type = Type.SERVLET)           // Only in servlet web apps
@ConditionalOnClass({ Servlet.class, DispatcherServlet.class, WebMvcConfigurer.class })  // MVC classes on classpath
@ConditionalOnMissingBean(WebMvcConfigurationSupport.class) // User hasn't provided full MVC config
@AutoConfigureOrder(Ordered.HIGHEST_PRECEDENCE + 10)
public class WebMvcAutoConfiguration {

    // --- Static Resources ---
    @Bean
    @ConditionalOnMissingBean(WebMvcConfigurer.class)
    public WebMvcConfigurer defaultConfigurer() {
        return new WebMvcConfigurer() {
            @Override
            public void addResourceHandlers(ResourceHandlerRegistry registry) {
                // Serve static files from /static, /public, /resources, /META-INF/resources
            }
        };
    }
    
    // --- HttpMessageConverters (JSON, XML, etc.) ---
    @Bean
    @ConditionalOnMissingBean
    public HttpMessageConverters messageConverters(ObjectProvider<HttpMessageConverter<?>> converters) {
        return new HttpMessageConverters(converters.orderedStream().toList());
    }
    
    // --- Nested config for view resolution ---
    @Configuration
    @ConditionalOnProperty(prefix = "spring.mvc.view", name = "prefix")
    static class ViewResolverConfiguration {
        @Bean
        @ConditionalOnMissingBean
        public InternalResourceViewResolver viewResolver(
                @Value("${spring.mvc.view.prefix}") String prefix,
                @Value("${spring.mvc.view.suffix}") String suffix) {
            InternalResourceViewResolver resolver = new InternalResourceViewResolver();
            resolver.setPrefix(prefix);
            resolver.setSuffix(suffix);
            return resolver;
        }
    }
    
    // --- Welcome page support ---
    @Bean
    @ConditionalOnMissingBean(WelcomePage.class)
    public WelcomePage welcomePage(/* ... */) {
        // Looks for index.html in static resources
    }
}
```

**Reading the annotations:**
1. `@AutoConfiguration(after = ...)` — runs after DispatcherServlet is configured
2. `@ConditionalOnWebApplication(type = SERVLET)` — skip entirely for reactive or non-web apps
3. `@ConditionalOnClass(DispatcherServlet.class)` — skip if Spring MVC isn't on classpath
4. `@ConditionalOnMissingBean(WebMvcConfigurationSupport.class)` — skip if user provided their own complete MVC config (e.g., `@EnableWebMvc`)
5. Each `@Bean` method has its own `@ConditionalOnMissingBean` — user beans always override

> **Critical gotcha:** Adding `@EnableWebMvc` to your application **disables all of Spring Boot's MVC auto-configuration** because it imports `WebMvcConfigurationSupport`, which triggers the `@ConditionalOnMissingBean(WebMvcConfigurationSupport.class)` condition — the entire auto-config class is skipped.

---

## 5. Writing a Custom Spring Boot Starter — Step by Step

This is a common senior interview topic: "Have you ever created a custom starter? Walk me through it."

### 5.1 Project Structure (Two Modules)

A custom starter follows the convention of **two modules**:

```
my-feature/
├── my-feature-spring-boot-starter/          ← Module 1: The Starter (just dependencies)
│   └── pom.xml
│
└── my-feature-spring-boot-autoconfigure/    ← Module 2: The Auto-Configuration (the logic)
    ├── pom.xml
    └── src/main/java/
    │   └── com/example/myfeature/autoconfigure/
    │       ├── MyFeatureAutoConfiguration.java
    │       ├── MyFeatureProperties.java
    │       └── MyFeatureService.java
    └── src/main/resources/
        └── META-INF/
            └── spring/
                └── org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

> **Naming convention:** Third-party starters should be named `{feature}-spring-boot-starter`, NOT `spring-boot-starter-{feature}`. The `spring-boot-starter-*` prefix is reserved for official Spring Boot starters.

### 5.2 Module 1: The Starter POM

```xml
<!-- my-feature-spring-boot-starter/pom.xml -->
<project>
    <artifactId>my-feature-spring-boot-starter</artifactId>
    <packaging>pom</packaging> <!-- No code, just dependencies -->
    
    <dependencies>
        <!-- Pull in the auto-configuration module -->
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>my-feature-spring-boot-autoconfigure</artifactId>
            <version>${project.version}</version>
        </dependency>
        
        <!-- Pull in the actual feature library -->
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>my-feature-core</artifactId>
            <version>${my-feature.version}</version>
        </dependency>
    </dependencies>
</project>
```

### 5.3 Module 2: The Auto-Configuration

**Step 1: Define configuration properties**

```java
@ConfigurationProperties(prefix = "myfeature")
public class MyFeatureProperties {
    
    /**
     * Whether to enable the feature. Defaults to true.
     */
    private boolean enabled = true;
    
    /**
     * The API endpoint to connect to.
     */
    private String endpoint = "https://api.example.com";
    
    /**
     * Connection timeout in milliseconds.
     */
    private int timeoutMs = 5000;
    
    /**
     * Maximum retry attempts.
     */
    private int maxRetries = 3;
    
    // Getters and setters (or use @ConstructorBinding for immutability)
    
    public boolean isEnabled() { return enabled; }
    public void setEnabled(boolean enabled) { this.enabled = enabled; }
    
    public String getEndpoint() { return endpoint; }
    public void setEndpoint(String endpoint) { this.endpoint = endpoint; }
    
    public int getTimeoutMs() { return timeoutMs; }
    public void setTimeoutMs(int timeoutMs) { this.timeoutMs = timeoutMs; }
    
    public int getMaxRetries() { return maxRetries; }
    public void setMaxRetries(int maxRetries) { this.maxRetries = maxRetries; }
}
```

**Step 2: Create the service class**

```java
public class MyFeatureService {
    
    private final String endpoint;
    private final int timeoutMs;
    private final int maxRetries;
    
    public MyFeatureService(String endpoint, int timeoutMs, int maxRetries) {
        this.endpoint = endpoint;
        this.timeoutMs = timeoutMs;
        this.maxRetries = maxRetries;
    }
    
    public String callApi(String request) {
        // Actual feature implementation
        return "Response from " + endpoint;
    }
}
```

**Step 3: Write the auto-configuration class**

```java
@AutoConfiguration
@ConditionalOnClass(MyFeatureService.class)                    // Only if the library is on classpath
@ConditionalOnProperty(prefix = "myfeature", name = "enabled", 
                       havingValue = "true", matchIfMissing = true) // Enabled by default
@EnableConfigurationProperties(MyFeatureProperties.class)       // Bind properties
public class MyFeatureAutoConfiguration {
    
    @Bean
    @ConditionalOnMissingBean  // Let users override with their own MyFeatureService bean
    public MyFeatureService myFeatureService(MyFeatureProperties properties) {
        return new MyFeatureService(
            properties.getEndpoint(),
            properties.getTimeoutMs(),
            properties.getMaxRetries()
        );
    }
    
    @Bean
    @ConditionalOnBean(MyFeatureService.class)
    @ConditionalOnMissingBean
    public MyFeatureHealthIndicator myFeatureHealthIndicator(MyFeatureService service) {
        return new MyFeatureHealthIndicator(service); // Actuator health check
    }
}
```

**Step 4: Register the auto-configuration**

```
# src/main/resources/META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
com.example.myfeature.autoconfigure.MyFeatureAutoConfiguration
```

**Step 5: Add configuration metadata (optional but recommended)**

Create `META-INF/additional-spring-configuration-metadata.json`:

```json
{
  "properties": [
    {
      "name": "myfeature.enabled",
      "type": "java.lang.Boolean",
      "description": "Whether to enable MyFeature auto-configuration.",
      "defaultValue": true
    },
    {
      "name": "myfeature.endpoint",
      "type": "java.lang.String",
      "description": "The API endpoint to connect to.",
      "defaultValue": "https://api.example.com"
    },
    {
      "name": "myfeature.timeout-ms",
      "type": "java.lang.Integer",
      "description": "Connection timeout in milliseconds.",
      "defaultValue": 5000
    }
  ]
}
```

This enables **IDE autocompletion** for your custom properties in `application.yml`.

### 5.4 Usage by Consumers

```xml
<!-- In the consumer's pom.xml — just add the starter -->
<dependency>
    <groupId>com.example</groupId>
    <artifactId>my-feature-spring-boot-starter</artifactId>
    <version>1.0.0</version>
</dependency>
```

```yaml
# In the consumer's application.yml — customize if needed
myfeature:
  endpoint: https://api.production.example.com
  timeout-ms: 10000
  max-retries: 5
```

```java
// In the consumer's code — just inject and use
@Service
public class BusinessService {
    
    private final MyFeatureService myFeatureService; // Auto-configured!
    
    public BusinessService(MyFeatureService myFeatureService) {
        this.myFeatureService = myFeatureService;
    }
}
```

---

## 6. The spring-boot-dependencies BOM (Bill of Materials)

### 6.1 What It Is

`spring-boot-dependencies` is a **BOM** — a Maven concept that manages dependency **versions** centrally without adding the dependencies themselves:

```xml
<!-- spring-boot-dependencies/pom.xml (simplified) -->
<project>
    <artifactId>spring-boot-dependencies</artifactId>
    <packaging>pom</packaging>
    
    <properties>
        <jackson.version>2.17.0</jackson.version>
        <hibernate.version>6.4.0.Final</hibernate.version>
        <tomcat.version>10.1.18</tomcat.version>
        <hikaricp.version>5.1.0</hikaricp.version>
        <!-- 300+ managed versions -->
    </properties>
    
    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>com.fasterxml.jackson.core</groupId>
                <artifactId>jackson-databind</artifactId>
                <version>${jackson.version}</version>
            </dependency>
            <!-- Hundreds of managed dependencies -->
        </dependencies>
    </dependencyManagement>
</project>
```

### 6.2 How It Works in Your Project

```xml
<!-- Your pom.xml -->
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.3.0</version>
</parent>

<dependencies>
    <!-- NO version specified — managed by the BOM -->
    <dependency>
        <groupId>com.fasterxml.jackson.core</groupId>
        <artifactId>jackson-databind</artifactId>
        <!-- version inherited from spring-boot-dependencies -->
    </dependency>
</dependencies>
```

The inheritance chain:
```
Your pom.xml
└── inherits from: spring-boot-starter-parent
    └── inherits from: spring-boot-dependencies (the BOM)
        └── manages versions for 300+ libraries
```

### 6.3 Overriding Managed Versions

If you need a different version of a managed dependency:

```xml
<properties>
    <!-- Override the Jackson version managed by Spring Boot -->
    <jackson-bom.version>2.18.0</jackson-bom.version>
</properties>
```

> **Warning:** Overriding managed versions can break compatibility. Spring Boot tests specific version combinations together. Only override when you have a specific reason (e.g., a security patch).

---

## 7. Starter Ecosystem — Official vs. Third-Party

### 7.1 Official Spring Boot Starters

| Starter | What It Auto-Configures |
|---------|------------------------|
| `spring-boot-starter` | Core (logging, YAML, auto-configuration infrastructure) |
| `spring-boot-starter-web` | Spring MVC, Jackson, embedded Tomcat, validation |
| `spring-boot-starter-webflux` | Spring WebFlux, Netty, reactive JSON |
| `spring-boot-starter-data-jpa` | JPA, Hibernate, HikariCP, Spring Data repositories |
| `spring-boot-starter-data-redis` | Redis client (Lettuce), `RedisTemplate`, connection factory |
| `spring-boot-starter-data-mongodb` | MongoDB client, `MongoTemplate`, repositories |
| `spring-boot-starter-security` | Spring Security filter chain, authentication, CSRF |
| `spring-boot-starter-actuator` | Health endpoints, metrics, info, environment |
| `spring-boot-starter-test` | JUnit 5, Mockito, AssertJ, Spring Test, MockMvc |
| `spring-boot-starter-validation` | Hibernate Validator, JSR-380 Bean Validation |
| `spring-boot-starter-cache` | Cache abstraction, `@Cacheable` support |
| `spring-boot-starter-mail` | `JavaMailSender` |
| `spring-boot-starter-amqp` | RabbitMQ (connection factory, `RabbitTemplate`) |
| `spring-boot-starter-oauth2-client` | OAuth2/OIDC client support |
| `spring-boot-starter-oauth2-resource-server` | JWT/opaque token resource server |

### 7.2 Swapping Embedded Servers

```xml
<!-- Default: Tomcat (included in starter-web) -->
<!-- To switch to Jetty: -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <exclusions>
        <exclusion>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-tomcat</artifactId>
        </exclusion>
    </exclusions>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-jetty</artifactId>
</dependency>
```

This works because:
1. Excluding `starter-tomcat` removes Tomcat JARs from classpath
2. `TomcatServletWebServerFactory` auto-config has `@ConditionalOnClass(Tomcat.class)` → fails → skipped
3. Adding `starter-jetty` puts Jetty JARs on classpath
4. `JettyServletWebServerFactory` auto-config has `@ConditionalOnClass(Server.class)` → passes → activated

No code changes needed. **Pure classpath manipulation.**

---

## 8. Configuration Metadata & IDE Support

### 8.1 The `spring-configuration-metadata.json` File

Spring Boot generates a metadata file describing all `@ConfigurationProperties`:

```json
{
  "groups": [
    {
      "name": "server",
      "type": "org.springframework.boot.autoconfigure.web.ServerProperties",
      "sourceType": "org.springframework.boot.autoconfigure.web.ServerProperties"
    }
  ],
  "properties": [
    {
      "name": "server.port",
      "type": "java.lang.Integer",
      "description": "Server HTTP port.",
      "defaultValue": 8080
    },
    {
      "name": "server.servlet.context-path",
      "type": "java.lang.String",
      "description": "Context path of the application."
    }
  ],
  "hints": [
    {
      "name": "spring.jpa.hibernate.ddl-auto",
      "values": [
        { "value": "none", "description": "Disable DDL handling." },
        { "value": "validate", "description": "Validate the schema, make no changes." },
        { "value": "update", "description": "Update the schema if necessary." },
        { "value": "create", "description": "Create the schema, destroying previous data." },
        { "value": "create-drop", "description": "Create and then destroy on SessionFactory close." }
      ]
    }
  ]
}
```

### 8.2 Generating Metadata for Your Properties

Add the annotation processor to your build:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-configuration-processor</artifactId>
    <optional>true</optional>
</dependency>
```

This runs at compile time and generates `META-INF/spring-configuration-metadata.json` from your `@ConfigurationProperties` classes. IDEs (IntelliJ, VS Code with Spring extensions) read this file to provide:

- **Autocompletion** for property names in `application.yml`
- **Type validation** (warns if you put a string where an integer is expected)
- **Documentation** on hover (from Javadoc on the property fields)
- **Deprecation warnings** for removed/changed properties

---

## 9. Failure Analyzers — User-Friendly Error Messages

When auto-configuration fails, Spring Boot uses **Failure Analyzers** to convert cryptic exceptions into human-readable messages:

```
***************************
APPLICATION FAILED TO START
***************************

Description:

Failed to configure a DataSource: 'url' attribute is not specified and no 
embedded datasource could be configured.

Reason: Failed to determine a suitable driver class

Action:

Consider the following:
    If you want an embedded database (H2, HSQL or Derby), please put it on 
    the classpath.
    If you have database settings to be loaded from a particular profile you 
    may need to activate it (no profiles are currently active).
```

**How they work:**

```java
public class DataSourceBeanCreationFailureAnalyzer 
        extends AbstractFailureAnalyzer<BeanCreationException> {
    
    @Override
    protected FailureAnalysis analyze(Throwable rootFailure, BeanCreationException cause) {
        if (isDataSourceRelated(cause)) {
            return new FailureAnalysis(
                "Failed to configure a DataSource...",   // Description
                "Consider the following...",             // Action
                cause                                    // Root cause
            );
        }
        return null; // Not my problem, let another analyzer try
    }
}
```

Custom starters can register their own failure analyzers in the `.imports` file.

---

## 10. Common Interview Questions — Page 5 Topics

| Question | What They're Testing |
|----------|---------------------|
| "What is a Spring Boot starter?" | It's a dependency descriptor (POM) with no code — just curated, version-compatible dependencies |
| "How does auto-configuration get discovered?" | `.imports` files (3.x) or `spring.factories` (2.x) → `AutoConfigurationImportSelector` → conditional filtering → ordering → registration |
| "What is `@ConditionalOnMissingBean` and why is it important?" | It's the mechanism that lets user-defined beans override auto-configured defaults — the foundation of convention-over-configuration |
| "Have you ever written a custom starter?" | Walk through the two-module structure, properties class, auto-configuration class, `.imports` registration, metadata generation |
| "How do you debug why an auto-configuration isn't activating?" | Set `debug=true` and read the Conditions Evaluation Report |
| "What happens if you add `@EnableWebMvc` to your app?" | It imports `WebMvcConfigurationSupport`, which triggers `@ConditionalOnMissingBean(WebMvcConfigurationSupport.class)` → disables ALL MVC auto-configuration |
| "How do you override a Spring Boot-managed dependency version?" | Override the version property in your POM (e.g., `<jackson-bom.version>`) |
| "What's the difference between `spring.factories` and `.imports` files?" | `spring.factories` was multipurpose (auto-config + initializers + listeners); `.imports` is single-purpose and cleaner; 3.0 migrated to `.imports` |

---

## 11. What's Coming Next

Page 6 goes deep into **Dependency Injection In Depth**:

- **Constructor injection mechanics** — single constructor rule, `@Autowired` on multiple constructors, `@ConstructorBinding`
- **`ObjectProvider<T>`** — lazy, safe, optional dependency lookup
- **`@Lazy` injection** — how lazy proxies work and when to use them
- **`@Autowired` on collections** — injecting `List<T>`, `Map<String, T>`, ordering with `@Order`
- **Generic injection** — how Spring uses `ResolvableType` to resolve `Repository<Order>` vs `Repository<Product>`
- **Injection of the ApplicationContext itself** — and why you should almost never do it
- **Programmatic bean lookup** — `ObjectProvider`, `ListableBeanFactory`, `getBeansOfType()`

---

**Reply "Next" or "Continue" to generate Page 6.**
