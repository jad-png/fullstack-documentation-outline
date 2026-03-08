# Page 8: Configuration & Profiles

> **Goal of this page:** Master every aspect of Spring's configuration system — how `@Configuration` classes are processed internally, how `@Import` and its variants enable modular configuration, how profiles allow environment-specific behavior, and how property sources are layered and resolved. This is essential for building maintainable, environment-aware applications and understanding how Spring Boot's auto-configuration machinery is wired together.

---

## 1. @Configuration Class Processing — Internals

### 1.1 How @Configuration Classes Are Discovered and Parsed

`ConfigurationClassPostProcessor` (the most important `BeanFactoryPostProcessor`, covered on Page 3) processes `@Configuration` classes in this order:

```
ConfigurationClassPostProcessor.processConfigBeanDefinitions()
│
├── 1. Find all @Configuration candidates in the registry
│   └── Scan existing BeanDefinitions for @Configuration annotation
│       (includes meta-annotations — @SpringBootApplication qualifies)
│
├── 2. Sort by @Order
│
├── 3. Create ConfigurationClassParser
│   └── For each @Configuration class:
│       │
│       ├── a. Process @PropertySource annotations
│       │   └── Add property files to the Environment
│       │
│       ├── b. Process @ComponentScan annotations
│       │   └── Trigger ClassPathBeanDefinitionScanner
│       │   └── Found @Configuration classes are recursively parsed
│       │
│       ├── c. Process @Import annotations
│       │   ├── ImportSelector → returns class names to import
│       │   ├── ImportBeanDefinitionRegistrar → programmatic registration
│       │   └── Regular @Configuration class → recursively parse
│       │
│       ├── d. Process @ImportResource annotations
│       │   └── Load XML bean definitions
│       │
│       ├── e. Process @Bean methods
│       │   └── Create BeanDefinitions for each @Bean method
│       │
│       └── f. Process default methods on interfaces
│           └── @Bean methods on implemented interfaces are picked up
│
├── 4. Validate (no circular @Import chains, etc.)
│
└── 5. Load BeanDefinitions from parsed model
    └── Register all discovered BeanDefinitions in the BeanFactory
```

### 1.2 @Configuration Inter-Class References

```java
@Configuration
public class DatabaseConfig {
    
    @Bean
    public DataSource dataSource() {
        return new HikariDataSource(hikariConfig());
    }
    
    @Bean
    public HikariConfig hikariConfig() {
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl("jdbc:postgresql://localhost/mydb");
        return config;
    }
}

@Configuration
@Import(DatabaseConfig.class)  // Explicitly import another config
public class AppConfig {
    
    @Bean
    public OrderService orderService(DataSource dataSource) {
        // dataSource is resolved from DatabaseConfig via DI
        return new OrderService(dataSource);
    }
}
```

**Key insight:** You do NOT need `@Import` if both config classes are within the component scan scope. `@Import` is used when:
- The config class is **outside** the component scan path
- You want to make the relationship **explicit** and documented
- You're building a **library/starter** that needs to pull in configuration

---

## 2. @Import — The Configuration Composition Mechanism

`@Import` is the fundamental mechanism for composing modular configuration. It has three forms:

### 2.1 Importing Regular @Configuration Classes

```java
@Configuration
@Import({DatabaseConfig.class, SecurityConfig.class, CacheConfig.class})
public class AppConfig {
    // All beans from the imported configs are available
}
```

Equivalent to having all classes in the component scan, but **explicit** and **order-guaranteed**.

### 2.2 ImportSelector — Dynamic Configuration Selection

`ImportSelector` lets you **programmatically decide** which configuration classes to import at startup:

```java
public class FeatureImportSelector implements ImportSelector {
    
    @Override
    public String[] selectImports(AnnotationMetadata importingClassMetadata) {
        // Read annotation attributes from the importing class
        Map<String, Object> attrs = importingClassMetadata
            .getAnnotationAttributes(EnableMyFeature.class.getName());
        
        String mode = (String) attrs.get("mode");
        
        return switch (mode) {
            case "simple" -> new String[]{ SimpleFeatureConfig.class.getName() };
            case "advanced" -> new String[]{ 
                AdvancedFeatureConfig.class.getName(),
                MetricsConfig.class.getName() 
            };
            default -> new String[]{};
        };
    }
}

// Custom enabling annotation
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Import(FeatureImportSelector.class)  // ← selector wired here
public @interface EnableMyFeature {
    String mode() default "simple";
}

// Usage:
@Configuration
@EnableMyFeature(mode = "advanced")
public class AppConfig { }
```

**This is exactly how Spring's `@Enable*` annotations work:**
- `@EnableAsync` → imports `AsyncConfigurationSelector`
- `@EnableScheduling` → imports `SchedulingConfiguration`
- `@EnableCaching` → imports `CachingConfigurationSelector`
- `@EnableAutoConfiguration` → imports `AutoConfigurationImportSelector`

### 2.3 DeferredImportSelector — Auto-Configuration's Secret

`DeferredImportSelector` extends `ImportSelector` but is processed **after** all regular `@Configuration` classes:

```java
public class AutoConfigurationImportSelector implements DeferredImportSelector {
    
    @Override
    public String[] selectImports(AnnotationMetadata metadata) {
        // Load auto-configuration classes
        // This runs AFTER all user @Configuration classes are processed
        // So @ConditionalOnMissingBean can see user-defined beans
    }
}
```

**Why "deferred" matters:** Auto-configuration needs to run LAST so that `@ConditionalOnMissingBean` can correctly detect user-defined beans. If auto-config ran first, it would always think beans were "missing."

```
Processing order:
1. User @Configuration classes (your code)      ← processed first
2. @Import / ImportSelector classes             ← processed second
3. DeferredImportSelector classes               ← processed LAST
   └── AutoConfigurationImportSelector
       └── @ConditionalOnMissingBean works correctly
           because user beans are already registered
```

### 2.4 ImportBeanDefinitionRegistrar — Programmatic Bean Registration

The most powerful (and lowest-level) import mechanism. You get direct access to the `BeanDefinitionRegistry`:

```java
public class MyBeanRegistrar implements ImportBeanDefinitionRegistrar {
    
    @Override
    public void registerBeanDefinitions(
            AnnotationMetadata importingClassMetadata,
            BeanDefinitionRegistry registry) {
        
        // Programmatically register beans
        RootBeanDefinition definition = new RootBeanDefinition(MyService.class);
        definition.setScope(BeanDefinition.SCOPE_SINGLETON);
        definition.getPropertyValues().add("timeout", 5000);
        
        registry.registerBeanDefinition("myService", definition);
    }
}
```

**Real-world uses:**
- **Spring Data** uses this to register repository beans (scans for interfaces extending `Repository<T, ID>`)
- **MyBatis-Spring** uses this to register mapper interfaces as beans
- **Spring Cloud OpenFeign** uses this to register `@FeignClient` interfaces as proxy beans

> **The pattern:** Library scans for user-defined interfaces → creates proxy implementations at runtime → registers them as beans via `ImportBeanDefinitionRegistrar`. The user gets injectable, working implementations from just an interface declaration.

---

## 3. @Profile — Environment-Specific Configuration

### 3.1 What Profiles Are

A **profile** is a named logical grouping of beans. Beans associated with a profile are only registered when that profile is **active**. This enables environment-specific configuration:

```java
@Configuration
@Profile("development")
public class DevConfig {
    
    @Bean
    public DataSource dataSource() {
        // In-memory H2 database for local development
        return new EmbeddedDatabaseBuilder()
            .setType(EmbeddedDatabaseType.H2)
            .addScript("schema.sql")
            .addScript("test-data.sql")
            .build();
    }
}

@Configuration
@Profile("production")
public class ProdConfig {
    
    @Bean
    public DataSource dataSource() {
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl("jdbc:postgresql://prod-db:5432/myapp");
        config.setMaximumPoolSize(20);
        return new HikariDataSource(config);
    }
}
```

### 3.2 Activating Profiles

Profiles can be activated from multiple sources (highest precedence first):

```bash
# 1. Command-line argument (highest precedence)
java -jar myapp.jar --spring.profiles.active=production,metrics

# 2. JVM system property
java -Dspring.profiles.active=production -jar myapp.jar

# 3. Environment variable
export SPRING_PROFILES_ACTIVE=production

# 4. In application.yml (lowest precedence)
spring:
  profiles:
    active: development
```

### 3.3 Default Profile

When **no profile** is explicitly activated, Spring uses the **"default"** profile:

```java
@Configuration
@Profile("default")  // Only active when NO profiles are set
public class DefaultConfig {
    
    @Bean
    public DataSource dataSource() {
        // Simple default — local H2
        return new EmbeddedDatabaseBuilder().setType(EmbeddedDatabaseType.H2).build();
    }
}
```

You can change the default profile:
```yaml
spring:
  profiles:
    default: local  # Use "local" profile when no profile is specified
```

### 3.4 Profile Expressions (Spring 5.1+)

Profiles support logical operators for complex conditions:

```java
// NOT — active when production is NOT active
@Profile("!production")

// AND — active only when BOTH are active
@Profile("production & metrics")

// OR — active when EITHER is active
@Profile("development | staging")

// Complex combination
@Profile("(production & us-east) | staging")

// Applied to beans:
@Bean
@Profile("!test")  // Available everywhere EXCEPT in test profile
public DataSource dataSource() { /* real datasource */ }

@Bean
@Profile("test")   // Only in test profile
public DataSource testDataSource() { /* mock/in-memory */ }
```

### 3.5 @Profile on Individual Beans vs. Classes

```java
// On the entire class — ALL beans in this class are conditional
@Configuration
@Profile("production")
public class ProdConfig {
    @Bean public DataSource dataSource() { /* ... */ }
    @Bean public CacheManager cacheManager() { /* ... */ }
}

// On individual beans — granular control
@Configuration
public class DataConfig {
    
    @Bean
    @Profile("development")
    public DataSource devDataSource() {
        return new EmbeddedDatabaseBuilder().setType(EmbeddedDatabaseType.H2).build();
    }
    
    @Bean
    @Profile("production")
    public DataSource prodDataSource() {
        return new HikariDataSource(hikariConfig());
    }
    
    @Bean // No profile — always created
    public JdbcTemplate jdbcTemplate(DataSource dataSource) {
        return new JdbcTemplate(dataSource);
    }
}
```

### 3.6 Profile-Specific Configuration Files

Spring Boot automatically loads profile-specific property files:

```
src/main/resources/
├── application.yml                    # Always loaded (base config)
├── application-development.yml        # Loaded when "development" profile is active
├── application-production.yml         # Loaded when "production" profile is active
├── application-test.yml               # Loaded when "test" profile is active
└── application-local.yml              # Loaded when "local" profile is active
```

**Loading and precedence rules:**

```
1. application.yml                     (always loaded — base defaults)
2. application-{profile}.yml           (loaded for each active profile)

Profile-specific properties OVERRIDE base properties.
If multiple profiles are active, later profiles override earlier ones:
  --spring.profiles.active=base,production
  → application-base.yml loaded first
  → application-production.yml loaded second (overrides base)
```

**Example:**

```yaml
# application.yml (base)
server:
  port: 8080
logging:
  level:
    root: INFO
app:
  feature-flags:
    new-checkout: false

# application-development.yml
server:
  port: 8081
logging:
  level:
    com.example: DEBUG
app:
  feature-flags:
    new-checkout: true

# application-production.yml
server:
  port: 80
logging:
  level:
    root: WARN
    com.example: INFO
```

### 3.7 Profile Groups (Spring Boot 2.4+)

Group multiple profiles under a single name:

```yaml
# application.yml
spring:
  profiles:
    group:
      production:
        - proddb
        - prodmq
        - prodmetrics
      development:
        - devdb
        - devtools
        - devmock
```

Now `--spring.profiles.active=production` activates `proddb`, `prodmq`, AND `prodmetrics` together.

### 3.8 @Profile Internals — How It Actually Works

`@Profile` is implemented as a `@Conditional`:

```java
@Target({ElementType.TYPE, ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
@Conditional(ProfileCondition.class)  // ← It's just a @Conditional!
public @interface Profile {
    String[] value();
}

class ProfileCondition implements Condition {
    @Override
    public boolean matches(ConditionContext context, AnnotatedTypeMetadata metadata) {
        MultiValueMap<String, Object> attrs = 
            metadata.getAllAnnotationAttributes(Profile.class.getName());
        
        for (Object value : attrs.get("value")) {
            if (context.getEnvironment().acceptsProfiles(Profiles.of((String[]) value))) {
                return true;
            }
        }
        return false;
    }
}
```

> `@Profile` is syntactic sugar for `@Conditional(ProfileCondition.class)`. It checks the active profiles in the `Environment`.

---

## 4. The Complete Property Source Hierarchy

### 4.1 The 17-Level Precedence Order (Spring Boot 3.x)

Properties are resolved from **highest to lowest** precedence. The first source that defines a property wins:

```
Priority (highest → lowest):
───────────────────────────────────────────────────────────────

 1. DevTools home directory settings    (~/.config/spring-boot/)
 2. @TestPropertySource annotations     (test only)
 3. @SpringBootTest properties attr     (test only)
 4. Command-line arguments              (--server.port=9090)
 5. SPRING_APPLICATION_JSON             (inline JSON env var)
 6. ServletConfig init parameters
 7. ServletContext init parameters
 8. JNDI attributes                     (java:comp/env/)
 9. Java System properties              (-Dserver.port=9090)
10. OS Environment variables            (SERVER_PORT=9090)
11. RandomValuePropertySource           (random.int, random.uuid)
12. Profile-specific .yml OUTSIDE jar   (./config/application-prod.yml)
13. Profile-specific .yml INSIDE jar    (classpath:application-prod.yml)
14. Application .yml OUTSIDE jar        (./config/application.yml)
15. Application .yml INSIDE jar         (classpath:application.yml)
16. @PropertySource on @Configuration   (custom property files)
17. Default properties                  (SpringApplication.setDefaultProperties())
```

### 4.2 External Configuration Locations

Spring Boot searches for `application.yml` in these locations (highest precedence first):

```
1. ./config/                           ← directory next to the JAR
2. ./config/*/                         ← immediate subdirectories of config/
3. ./                                  ← same directory as the JAR
4. classpath:/config/                  ← config/ in the classpath
5. classpath:/                         ← root of the classpath (src/main/resources)
```

**Override with:**
```bash
java -jar myapp.jar --spring.config.location=file:/etc/myapp/
java -jar myapp.jar --spring.config.additional-location=file:/etc/myapp/extra.yml
```

- `spring.config.location` → **replaces** all default locations
- `spring.config.additional-location` → **adds** to the default locations

### 4.3 Practical Property Resolution Examples

```yaml
# application.yml
app:
  name: MyApplication
  database:
    url: jdbc:h2:mem:testdb
    pool-size: 5
```

```bash
# Override at deployment with environment variables (relaxed binding):
export APP_DATABASE_URL=jdbc:postgresql://prod:5432/myapp
export APP_DATABASE_POOL_SIZE=20

# Or with command-line args (highest non-test precedence):
java -jar myapp.jar --app.database.url=jdbc:postgresql://prod:5432/myapp
```

**Relaxed binding for environment variables:**

| Property (YAML) | Environment Variable |
|-----------------|---------------------|
| `app.database.url` | `APP_DATABASE_URL` |
| `app.database.pool-size` | `APP_DATABASE_POOL_SIZE` or `APP_DATABASE_POOLSIZE` |
| `spring.jpa.hibernate.ddl-auto` | `SPRING_JPA_HIBERNATE_DDL_AUTO` or `SPRING_JPA_HIBERNATE_DDLAUTO` |

The rule: Replace `.` with `_`, remove `-`, uppercase everything.

### 4.4 @PropertySource — Adding Custom Property Files

```java
@Configuration
@PropertySource("classpath:custom-config.properties")
@PropertySource("classpath:overrides.properties")
public class CustomPropertyConfig {
    // Properties from these files are added to the Environment
    // Lower precedence than application.yml by default
}

// With YAML support (Spring Boot):
@Configuration
@PropertySource(
    value = "classpath:custom.yml",
    factory = YamlPropertySourceFactory.class  // Custom factory needed for YAML
)
public class YamlPropertyConfig { }
```

**Limitation:** `@PropertySource` does NOT support profile-specific files (no `custom-{profile}.yml`) and doesn't support YAML by default (needs a custom factory).

### 4.5 Environment Variable Naming Strategy

For properties with list/array indices:

```yaml
# application.yml
app:
  servers:
    - host: server1.example.com
      port: 8080
    - host: server2.example.com
      port: 8081
```

As environment variables:
```bash
APP_SERVERS_0_HOST=server1.example.com
APP_SERVERS_0_PORT=8080
APP_SERVERS_1_HOST=server2.example.com
APP_SERVERS_1_PORT=8081
```

---

## 5. @Conditional — Beyond the Built-in Conditions

### 5.1 Writing Custom Conditions

```java
// Condition: only active during business hours
public class BusinessHoursCondition implements Condition {
    
    @Override
    public boolean matches(ConditionContext context, AnnotatedTypeMetadata metadata) {
        int hour = LocalTime.now().getHour();
        return hour >= 9 && hour < 17; // 9 AM to 5 PM
    }
}

@Configuration
@Conditional(BusinessHoursCondition.class)
public class BusinessHoursConfig {
    
    @Bean
    public SupportService liveSupportService() {
        return new LiveChatSupportService(); // Only available during business hours
    }
}
```

### 5.2 Custom Condition with Annotation Attributes

```java
// Custom annotation
@Target({ElementType.TYPE, ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
@Conditional(OnFeatureFlagCondition.class)
public @interface ConditionalOnFeatureFlag {
    String value(); // Feature flag name
}

// Condition implementation
public class OnFeatureFlagCondition implements Condition {
    
    @Override
    public boolean matches(ConditionContext context, AnnotatedTypeMetadata metadata) {
        Map<String, Object> attrs = metadata.getAnnotationAttributes(
            ConditionalOnFeatureFlag.class.getName());
        
        String flagName = (String) attrs.get("value");
        String propertyName = "feature.flags." + flagName;
        
        return "true".equalsIgnoreCase(
            context.getEnvironment().getProperty(propertyName, "false"));
    }
}

// Usage:
@Bean
@ConditionalOnFeatureFlag("new-checkout")
public CheckoutService newCheckoutService() {
    return new NewCheckoutService();
}

@Bean
@ConditionalOnFeatureFlag("legacy-checkout")
public CheckoutService legacyCheckoutService() {
    return new LegacyCheckoutService();
}
```

```yaml
feature:
  flags:
    new-checkout: true
    legacy-checkout: false
```

### 5.3 ConfigurationCondition — Controlling Evaluation Phase

Regular `Condition` evaluates during the PARSE phase. If you need your condition to evaluate during the REGISTER phase (when bean definitions are being registered), use `ConfigurationCondition`:

```java
public class OnSpecificBeanCondition implements ConfigurationCondition {
    
    @Override
    public ConfigurationPhase getConfigurationPhase() {
        // PARSE_CONFIGURATION — evaluate when @Configuration class is parsed
        // REGISTER_BEAN — evaluate when individual @Bean methods are registered
        return ConfigurationPhase.REGISTER_BEAN;
    }
    
    @Override
    public boolean matches(ConditionContext context, AnnotatedTypeMetadata metadata) {
        return context.getBeanFactory().containsBeanDefinition("someSpecificBean");
    }
}
```

**Why this matters:** `@ConditionalOnBean` uses `REGISTER_BEAN` phase — it needs to check what beans are already registered. If it ran during `PARSE_CONFIGURATION`, most beans wouldn't be registered yet.

---

## 6. Configuration Composition Patterns

### 6.1 Modular Configuration Classes

```java
// Each concern in its own configuration class
@Configuration
public class DataAccessConfig {
    @Bean public DataSource dataSource() { /* ... */ }
    @Bean public JdbcTemplate jdbcTemplate(DataSource ds) { return new JdbcTemplate(ds); }
}

@Configuration
public class MessagingConfig {
    @Bean public RabbitTemplate rabbitTemplate(ConnectionFactory cf) { /* ... */ }
}

@Configuration
public class SecurityConfig {
    @Bean public SecurityFilterChain filterChain(HttpSecurity http) { /* ... */ }
}

// Aggregate config — pulls everything together
@Configuration
@Import({DataAccessConfig.class, MessagingConfig.class, SecurityConfig.class})
public class AppConfig { }
```

### 6.2 The @Enable* Pattern — Creating Your Own

```java
// Step 1: Create the configuration
@Configuration
public class AuditingConfiguration {
    
    @Bean
    public AuditEventListener auditEventListener() {
        return new AuditEventListener();
    }
    
    @Bean
    public AuditRepository auditRepository(DataSource dataSource) {
        return new JdbcAuditRepository(dataSource);
    }
}

// Step 2: Create the @Enable annotation
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Import(AuditingConfiguration.class)
public @interface EnableAuditing {
}

// Step 3: Users just add the annotation
@SpringBootApplication
@EnableAuditing
public class MyApplication {
    // AuditEventListener and AuditRepository are now available
}
```

### 6.3 The @Enable* Pattern with Customization via Callback Interface

Spring's own `@EnableWebMvc`, `@EnableAsync`, etc. use this pattern:

```java
// Callback interface for customization
public interface AuditingConfigurer {
    default void configureAuditEvents(AuditEventRegistry registry) {}
    default AuditFormatter auditFormatter() { return new DefaultAuditFormatter(); }
}

// Configuration that uses the customizer
@Configuration
public class AuditingConfiguration {
    
    @Autowired(required = false)
    private List<AuditingConfigurer> configurers = Collections.emptyList();
    
    @Bean
    public AuditEventRegistry auditEventRegistry() {
        AuditEventRegistry registry = new AuditEventRegistry();
        configurers.forEach(c -> c.configureAuditEvents(registry));
        return registry;
    }
    
    @Bean
    public AuditFormatter auditFormatter() {
        return configurers.stream()
            .map(AuditingConfigurer::auditFormatter)
            .findFirst()
            .orElse(new DefaultAuditFormatter());
    }
}

// User customization:
@Configuration
@EnableAuditing
public class AppConfig implements AuditingConfigurer {
    
    @Override
    public void configureAuditEvents(AuditEventRegistry registry) {
        registry.register("LOGIN", AuditLevel.INFO);
        registry.register("PAYMENT", AuditLevel.HIGH);
    }
    
    @Override
    public AuditFormatter auditFormatter() {
        return new JsonAuditFormatter(); // Custom formatter
    }
}
```

> **This is exactly how `WebMvcConfigurer` works.** You implement the interface, override the methods you care about, and Spring's auto-configuration picks up your customizations.

---

## 7. Configuration Properties Binding Under the Hood

### 7.1 How Spring Boot Binds Properties to Objects

When you use `@ConfigurationProperties(prefix = "app")`, Spring Boot's `Binder` API does the work:

```
Binder process:
│
├── 1. Create a Bindable<T> for the target type
│
├── 2. For each property in the prefix:
│   ├── Read the property value from Environment
│   ├── Convert the value to the target type (using ConversionService)
│   └── Bind to the object:
│       ├── JavaBean binding — call setter methods
│       ├── Constructor binding — match constructor params by name
│       └── Record binding — use canonical constructor
│
├── 3. Apply nested binding (recursively bind nested objects)
│
├── 4. Validate with JSR-380 (@Valid, @NotNull, etc.)
│
└── 5. Return the bound object
```

### 7.2 Custom Type Conversion

Spring Boot can bind non-trivial types:

```yaml
app:
  timeout: 30s                    # Duration
  max-file-size: 10MB            # DataSize
  schedule: "0 0 * * * *"        # Cron expression (as String)
  start-date: 2026-01-15         # LocalDate
  allowed-origins:               # List
    - https://example.com
    - https://api.example.com
  headers:                       # Map
    X-Custom: value1
    X-Another: value2
```

```java
@ConfigurationProperties(prefix = "app")
public class AppProperties {
    private Duration timeout;                    // Parsed from "30s"
    private DataSize maxFileSize;                // Parsed from "10MB"
    private String schedule;
    private LocalDate startDate;                 // Parsed from "2026-01-15"
    private List<String> allowedOrigins;         // From YAML list
    private Map<String, String> headers;         // From YAML map
}
```

**Supported Duration formats:**
- `10s` → 10 seconds
- `5m` → 5 minutes
- `2h` → 2 hours
- `1d` → 1 day
- `PT30S` → ISO-8601 format (30 seconds)

**Supported DataSize formats:**
- `10MB` → 10 megabytes
- `1GB` → 1 gigabyte
- `512KB` → 512 kilobytes

### 7.3 Validation on Configuration Properties

```java
@ConfigurationProperties(prefix = "app.mail")
@Validated  // ← Required to enable validation
public class MailProperties {
    
    @NotBlank(message = "SMTP host is required")
    private String host;
    
    @Min(value = 1, message = "Port must be positive")
    @Max(value = 65535, message = "Port must be ≤ 65535")
    private int port = 587;
    
    @Email(message = "From address must be a valid email")
    private String from;
    
    @Valid  // ← Required to cascade validation into nested objects
    private Retry retry = new Retry();
    
    public static class Retry {
        @Min(0)
        private int maxAttempts = 3;
        
        @DurationMin(seconds = 1)
        @DurationMax(minutes = 5)
        private Duration backoff = Duration.ofSeconds(5);
    }
}
```

If validation fails at startup:
```
***************************
APPLICATION FAILED TO START
***************************

Description:

Binding to target org.example.MailProperties failed:

    Property: app.mail.host
    Value: ""
    Reason: SMTP host is required

    Property: app.mail.port
    Value: -1
    Reason: Port must be positive

Action:

Update your application's configuration
```

---

## 8. Spring Cloud Config (Overview)

For distributed systems, external configuration management becomes critical:

### 8.1 The Problem

- Microservices need **environment-specific configuration** (dev, staging, prod)
- Secrets shouldn't be in source code or bundled properties files
- Configuration changes shouldn't require redeployment
- Multiple services share common configuration

### 8.2 Spring Cloud Config Server

```yaml
# Config Server application.yml
spring:
  cloud:
    config:
      server:
        git:
          uri: https://github.com/myorg/config-repo
          search-paths: '{application}'
```

The config server serves properties from a Git repo:
- `{application}` → the client's `spring.application.name`
- `{profile}` → active profiles
- `{label}` → Git branch/tag

### 8.3 Spring Cloud Config Client

```yaml
# Client application.yml
spring:
  application:
    name: order-service
  config:
    import: configserver:http://config-server:8888
  cloud:
    config:
      fail-fast: true
```

Properties are loaded from the config server **before** the application starts, merging with local properties.

### 8.4 @RefreshScope — Dynamic Property Reload

```java
@RestController
@RefreshScope  // Beans in this scope are recreated on /actuator/refresh
public class FeatureController {
    
    @Value("${feature.new-checkout:false}")
    private boolean newCheckoutEnabled;
    
    // After POST /actuator/refresh → bean is destroyed and recreated
    // with the latest property values from config server
}
```

---

## 9. YAML vs. Properties — Comparison

| Feature | `application.yml` | `application.properties` |
|---------|-------------------|-------------------------|
| Hierarchy | Native nesting | Flat dotted keys |
| Lists | Native YAML lists | Indexed keys (`list[0]=a`) |
| Multi-document | `---` separator | Not supported |
| Profile-specific in same file | Via `spring.config.activate.on-profile` | Not supported |
| Comments | `#` | `#` or `!` |
| Boolean representation | `true`, `false`, `yes`, `no`, `on`, `off` | `true`, `false` |
| Readability | Better for nested/complex config | Better for flat config |
| Spring @PropertySource | Not supported natively | Supported |

**Multi-document YAML (Spring Boot 2.4+):**
```yaml
# Base config (always active)
app:
  name: MyApp
  
---
# Development-specific
spring:
  config:
    activate:
      on-profile: development
server:
  port: 8081
  
---
# Production-specific
spring:
  config:
    activate:
      on-profile: production
server:
  port: 80
```

---

## 10. Practical Configuration Strategies

### 10.1 Secrets Management

```yaml
# ❌ BAD — secrets in application.yml (committed to Git)
spring:
  datasource:
    password: my-secret-password

# ✅ GOOD — reference environment variable
spring:
  datasource:
    password: ${DB_PASSWORD}

# ✅ GOOD — use Spring Cloud Vault
spring:
  cloud:
    vault:
      uri: https://vault.example.com
      token: ${VAULT_TOKEN}
      kv:
        backend: secret
        application-name: order-service
```

### 10.2 Configuration Architecture for Multiple Environments

```
config/
├── application.yml                  # Shared defaults (port, logging format, etc.)
├── application-local.yml            # Local dev (H2, debug logging)
├── application-dev.yml              # Dev environment (dev database, info logging)
├── application-staging.yml          # Staging (staging DB, warn logging)
├── application-prod.yml             # Production (prod DB, error logging, tuned pools)
└── application-test.yml             # Test (H2, MockBeans, no external services)
```

**Principle:** Base `application.yml` contains ALL properties with **safe defaults**. Profile-specific files only override what changes. This makes it obvious what's different per environment.

### 10.3 Type-Safe Configuration Design

```java
// Group related properties into cohesive, validated objects
@ConfigurationProperties(prefix = "app")
@Validated
public record AppProperties(
    @NotBlank String name,
    @Valid Server server,
    @Valid Security security,
    @Valid Features features
) {
    public record Server(
        @DefaultValue("8080") int port,
        @DefaultValue("30s") Duration requestTimeout,
        @DefaultValue("200") int maxThreads
    ) {}
    
    public record Security(
        @DefaultValue("true") boolean enabled,
        @NotBlank String jwtSecret,
        @DefaultValue("1h") Duration tokenExpiry,
        List<String> allowedOrigins
    ) {}
    
    public record Features(
        @DefaultValue("false") boolean newCheckout,
        @DefaultValue("false") boolean betaRecommendations,
        @DefaultValue("true") boolean emailNotifications
    ) {}
}
```

---

## 11. Common Interview Questions — Page 8 Topics

| Question | What They're Testing |
|----------|---------------------|
| "What is `@Import` and how is it used?" | Direct class import, `ImportSelector`, `ImportBeanDefinitionRegistrar` — configuration composition |
| "How do Spring Boot profiles work?" | `@Profile` is `@Conditional(ProfileCondition.class)`, activated via properties/env vars, controls bean registration |
| "What is the property source precedence order?" | Command-line args > system props > env vars > profile-specific yml > application.yml > defaults |
| "How can you override a property at runtime?" | Environment variable, command-line arg, or external config file in higher-precedence location |
| "What is `DeferredImportSelector`?" | Runs AFTER regular imports — used by auto-configuration so `@ConditionalOnMissingBean` sees user beans |
| "How would you manage configuration for multiple environments?" | Profile-specific files, externalized config, Spring Cloud Config for microservices, Vault for secrets |
| "What is the `@Enable*` pattern?" | `@Import` + `ImportSelector` or direct config import. User adds annotation, Spring imports configuration |
| "How does Spring Boot validate configuration properties?" | `@Validated` + JSR-380 annotations on `@ConfigurationProperties` class; fails fast at startup |

---

## 12. What's Coming Next

Page 9 dives into **Properties & Environment Abstraction**:

- **The `Environment` abstraction in detail** — `PropertyResolver`, `PropertySource`, `MutablePropertySources`
- **Custom `PropertySource` implementations** — loading config from databases, Consul, AWS Parameter Store
- **Property encryption** — Jasypt, Spring Cloud Vault, custom `EnvironmentPostProcessor`
- **`EnvironmentPostProcessor`** — modifying the Environment before the context is refreshed
- **`@Value` SpEL deep dive** — complex expressions, bean references, collection manipulation, conditional expressions
- **Configuration metadata generation** — the annotation processor and IDE integration

---

**Reply "Next" or "Continue" to generate Page 9.**
