# Page 9: Properties & Environment Abstraction

> **Goal of this page:** Understand how Spring's `Environment` abstraction works at a deep level — how property sources are composed, resolved, and extended. Master `EnvironmentPostProcessor` for pre-context property manipulation, advanced SpEL in `@Value`, custom property sources, configuration metadata generation, and property encryption strategies. This is the machinery that powers every `@Value("${...}")` and `@ConfigurationProperties` binding in your application.

---

## 1. The Environment Abstraction — Architecture

### 1.1 The Interface Hierarchy

```
PropertyResolver                    ← resolves ${...} placeholders
│
└── Environment                     ← adds profile awareness
    │
    └── ConfigurableEnvironment     ← mutable (add/remove property sources)
        │
        ├── StandardEnvironment     ← used in non-web apps
        │                             (systemProperties + systemEnvironment)
        │
        └── StandardServletEnvironment  ← used in web apps
                                        (adds servletConfigInitParams,
                                         servletContextInitParams, jndiProperties)
```

**Analogy:** The `Environment` is like a **multi-layered filing cabinet**. Each drawer is a `PropertySource`. When you look up a property, you open drawers from top to bottom and stop at the first drawer that has the file.

### 1.2 Core Interfaces Explained

**`PropertyResolver`** — the base capability:
```java
public interface PropertyResolver {
    boolean containsProperty(String key);
    String getProperty(String key);
    String getProperty(String key, String defaultValue);
    <T> T getProperty(String key, Class<T> targetType);
    String getRequiredProperty(String key) throws IllegalStateException;
    String resolvePlaceholders(String text);      // ${...} → value, unresolved kept as-is
    String resolveRequiredPlaceholders(String text); // ${...} → value, unresolved → exception
}
```

**`Environment`** — adds profile management:
```java
public interface Environment extends PropertyResolver {
    String[] getActiveProfiles();
    String[] getDefaultProfiles();
    boolean acceptsProfiles(Profiles profiles);
}
```

**`ConfigurableEnvironment`** — allows mutation:
```java
public interface ConfigurableEnvironment extends Environment {
    MutablePropertySources getPropertySources();  // ← access the property source list
    Map<String, Object> getSystemProperties();
    Map<String, Object> getSystemEnvironment();
    void setActiveProfiles(String... profiles);
    void addActiveProfile(String profile);
    void merge(ConfigurableEnvironment parent);
}
```

### 1.3 How Property Resolution Actually Works

```java
// Inside AbstractEnvironment:
@Override
public String getProperty(String key) {
    return this.propertyResolver.getProperty(key);
}

// The propertyResolver is a PropertySourcesPropertyResolver that iterates:
for (PropertySource<?> propertySource : this.propertySources) {
    Object value = propertySource.getProperty(key);
    if (value != null) {
        // Resolve any nested ${...} placeholders
        value = resolveNestedPlaceholders((String) value);
        // Apply type conversion if needed
        return convertValueIfNecessary(value, targetType);
    }
}
return null;  // Property not found in any source
```

**Key details:**
- **First-match wins** — iteration stops at the first `PropertySource` that has the key
- **Nested placeholder resolution** — `${app.url:${app.host}:${app.port}}` is resolved recursively
- **Default values** — `${my.prop:defaultValue}` returns "defaultValue" if `my.prop` is not found
- **Type conversion** — `ConversionService` handles `String → int`, `String → Duration`, etc.

---

## 2. PropertySource and MutablePropertySources

### 2.1 What Is a PropertySource?

A `PropertySource` is a **named source of key-value pairs**:

```java
public abstract class PropertySource<T> {
    protected final String name;     // Unique name (e.g., "systemProperties")
    protected final T source;        // The underlying source (Map, Properties, etc.)
    
    public abstract Object getProperty(String name);
}
```

Built-in implementations:

| PropertySource Class | Backing Type | When Used |
|---------------------|-------------|-----------|
| `MapPropertySource` | `Map<String, Object>` | Generic map-backed |
| `SystemEnvironmentPropertySource` | `Map<String, Object>` | OS env vars (relaxed naming) |
| `PropertiesPropertySource` | `Properties` | `.properties` files |
| `CommandLinePropertySource` | `String[]` | `--key=value` args |
| `RandomValuePropertySource` | N/A | `random.int`, `random.uuid` |
| `OriginTrackedMapPropertySource` | `Map` | Spring Boot's YAML/properties |
| `CompositePropertySource` | `List<PropertySource>` | Groups multiple sources |

### 2.2 MutablePropertySources — The Ordered List

`MutablePropertySources` is an **ordered list** of `PropertySource` objects with methods for precise positioning:

```java
MutablePropertySources sources = environment.getPropertySources();

// Add with highest precedence (top of the list)
sources.addFirst(new MapPropertySource("custom", Map.of("key", "value")));

// Add with lowest precedence (bottom of the list)
sources.addLast(new MapPropertySource("fallback", Map.of("key", "default")));

// Add relative to another source
sources.addBefore("systemProperties", mySource);
sources.addAfter("systemEnvironment", mySource);

// Replace an existing source
sources.replace("systemProperties", myModifiedSource);

// Remove a source
sources.remove("someSource");

// Check existence
boolean exists = sources.contains("mySource");
```

### 2.3 Inspecting Property Sources at Runtime

```java
@Component
public class PropertySourceInspector implements CommandLineRunner {
    
    @Autowired
    private ConfigurableEnvironment environment;
    
    @Override
    public void run(String... args) {
        System.out.println("=== Property Sources (highest → lowest precedence) ===");
        
        for (PropertySource<?> ps : environment.getPropertySources()) {
            System.out.printf("  [%s] %s%n", 
                ps.getClass().getSimpleName(), 
                ps.getName());
        }
    }
}
```

**Typical output for a Spring Boot web app:**
```
=== Property Sources (highest → lowest precedence) ===
  [SimpleCommandLinePropertySource] commandLineArgs
  [OriginTrackedMapPropertySource] Config resource 'class path resource [application-dev.yml]'
  [OriginTrackedMapPropertySource] Config resource 'class path resource [application.yml]'
  [MapPropertySource] systemProperties
  [SystemEnvironmentPropertySource] systemEnvironment
  [RandomValuePropertySource] random
```

---

## 3. EnvironmentPostProcessor — Modifying the Environment Before Context Refresh

### 3.1 What It Is and When It Runs

`EnvironmentPostProcessor` lets you **add, modify, or remove property sources** before the ApplicationContext is created. This runs extremely early — before any `@Configuration` class is processed.

```
SpringApplication.run()
│
├── Create Environment
├── ━━━ EnvironmentPostProcessors run here ━━━    ← VERY early
├── Create ApplicationContext
├── Refresh ApplicationContext
│   ├── Process @Configuration classes
│   ├── Create beans
│   └── ...
└── Application ready
```

### 3.2 Implementing an EnvironmentPostProcessor

```java
public class DatabasePropertySourcePostProcessor implements EnvironmentPostProcessor {
    
    @Override
    public void postProcessEnvironment(
            ConfigurableEnvironment environment, 
            SpringApplication application) {
        
        // Example: Load properties from a database
        String jdbcUrl = environment.getProperty("config.db.url");
        if (jdbcUrl == null) return;
        
        Map<String, Object> dbProperties = loadFromDatabase(jdbcUrl);
        
        MapPropertySource dbSource = new MapPropertySource(
            "databaseProperties", dbProperties);
        
        // Add BEFORE application.yml but AFTER command-line args
        environment.getPropertySources()
            .addAfter("commandLineArgs", dbSource);
    }
    
    private Map<String, Object> loadFromDatabase(String jdbcUrl) {
        // Direct JDBC — no Spring beans available yet!
        Map<String, Object> props = new HashMap<>();
        try (Connection conn = DriverManager.getConnection(jdbcUrl);
             Statement stmt = conn.createStatement();
             ResultSet rs = stmt.executeQuery(
                 "SELECT key, value FROM config_properties")) {
            while (rs.next()) {
                props.put(rs.getString("key"), rs.getString("value"));
            }
        } catch (SQLException e) {
            throw new RuntimeException("Failed to load config from DB", e);
        }
        return props;
    }
}
```

### 3.3 Registering an EnvironmentPostProcessor

Register in `META-INF/spring.factories` (Spring Boot 2.x) or `META-INF/spring/org.springframework.boot.env.EnvironmentPostProcessor.imports` (Spring Boot 3.x):

```properties
# META-INF/spring.factories (Spring Boot 2.x)
org.springframework.boot.env.EnvironmentPostProcessor=\
  com.example.DatabasePropertySourcePostProcessor

# META-INF/spring/org.springframework.boot.env.EnvironmentPostProcessor.imports (Spring Boot 3.x)
com.example.DatabasePropertySourcePostProcessor
```

### 3.4 Real-World Use Cases

| Use Case | What the Processor Does |
|----------|------------------------|
| **Decrypt secrets** | Read encrypted properties, decrypt them, add as a new high-precedence source |
| **Load from external store** | Consul, AWS SSM Parameter Store, Azure Key Vault → add as PropertySource |
| **Dynamic defaults** | Calculate defaults based on hostname, availability zone, or detected hardware |
| **Validate early** | Check that critical properties exist before context creation (fail fast) |
| **Normalize properties** | Transform legacy property names to new names for backward compatibility |

### 3.5 Ordering EnvironmentPostProcessors

```java
@Order(Ordered.HIGHEST_PRECEDENCE + 10)  // Lower number = runs earlier
public class MyEarlyProcessor implements EnvironmentPostProcessor { }

@Order(Ordered.LOWEST_PRECEDENCE)        // Runs after most others
public class MyLateProcessor implements EnvironmentPostProcessor { }
```

Spring Boot's own `ConfigDataEnvironmentPostProcessor` (which loads `application.yml`) runs at `Ordered.HIGHEST_PRECEDENCE + 10`. To add properties that override `application.yml`, your processor needs a **lower order number** (higher priority):

```java
@Order(Ordered.HIGHEST_PRECEDENCE + 5)  // Runs BEFORE application.yml loading
public class OverrideProcessor implements EnvironmentPostProcessor { }
```

---

## 4. Custom PropertySource Implementations

### 4.1 Loading Configuration from AWS SSM Parameter Store

```java
public class AwsSsmPropertySource extends EnumerablePropertySource<SSMClient> {
    
    private final Map<String, String> properties = new HashMap<>();
    
    public AwsSsmPropertySource(String name, SSMClient ssmClient, String prefix) {
        super(name, ssmClient);
        loadProperties(ssmClient, prefix);
    }
    
    private void loadProperties(SSMClient client, String prefix) {
        GetParametersByPathRequest request = GetParametersByPathRequest.builder()
            .path(prefix)
            .recursive(true)
            .withDecryption(true)
            .build();
        
        client.getParametersByPathPaginator(request).parameters().forEach(param -> {
            // Convert /myapp/production/db/url → db.url
            String key = param.name()
                .replace(prefix + "/", "")
                .replace("/", ".");
            properties.put(key, param.value());
        });
    }
    
    @Override
    public Object getProperty(String name) {
        return properties.get(name);
    }
    
    @Override
    public String[] getPropertyNames() {
        return properties.keySet().toArray(String[]::new);
    }
}
```

Wire it in with an `EnvironmentPostProcessor`:
```java
public class AwsSsmEnvironmentPostProcessor implements EnvironmentPostProcessor {
    
    @Override
    public void postProcessEnvironment(
            ConfigurableEnvironment env, SpringApplication app) {
        
        if (!env.containsProperty("aws.ssm.enabled")) return;
        
        String prefix = env.getProperty("aws.ssm.prefix", "/myapp/default");
        SSMClient client = SSMClient.builder().build();
        
        AwsSsmPropertySource ssmSource = 
            new AwsSsmPropertySource("awsSSM", client, prefix);
        
        // High precedence — overrides application.yml
        env.getPropertySources().addAfter("commandLineArgs", ssmSource);
    }
}
```

### 4.2 Loading Configuration from a Database

```java
public class JdbcPropertySource extends EnumerablePropertySource<DataSource> {
    
    private final Map<String, Object> properties;
    
    public JdbcPropertySource(String name, DataSource dataSource, String appName) {
        super(name, dataSource);
        this.properties = loadProperties(dataSource, appName);
    }
    
    private Map<String, Object> loadProperties(DataSource ds, String appName) {
        Map<String, Object> props = new LinkedHashMap<>();
        String sql = "SELECT prop_key, prop_value FROM app_config WHERE app_name = ?";
        
        try (Connection conn = ds.getConnection();
             PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setString(1, appName);
            try (ResultSet rs = ps.executeQuery()) {
                while (rs.next()) {
                    props.put(rs.getString("prop_key"), rs.getString("prop_value"));
                }
            }
        } catch (SQLException e) {
            throw new UncheckedIOException(new IOException("Config load failed", e));
        }
        return Collections.unmodifiableMap(props);
    }
    
    @Override
    public Object getProperty(String name) { return properties.get(name); }
    
    @Override
    public String[] getPropertyNames() {
        return properties.keySet().toArray(String[]::new);
    }
}
```

---

## 5. @Value — Deep Dive with SpEL

### 5.1 Basic @Value Patterns

```java
@Component
public class NotificationService {
    
    // Simple property
    @Value("${app.notification.from}")
    private String fromAddress;
    
    // With default value
    @Value("${app.notification.max-retries:3}")
    private int maxRetries;
    
    // Boolean with default
    @Value("${app.notification.enabled:true}")
    private boolean enabled;
    
    // Duration (Spring Boot)
    @Value("${app.notification.timeout:30s}")
    private Duration timeout;
    
    // List from comma-separated value
    @Value("${app.notification.channels:email,sms}")
    private List<String> channels;
    
    // Injecting system property
    @Value("${java.home}")
    private String javaHome;
    
    // Injecting OS environment variable
    @Value("${HOME}")
    private String homeDir;
}
```

### 5.2 SpEL (Spring Expression Language) in @Value

SpEL uses `#{...}` (hash + braces) vs. property placeholders `${...}` (dollar + braces). They can be combined.

```java
@Component
public class SpelExamples {
    
    // ─── Literal expressions ───
    @Value("#{42}")
    private int number;
    
    @Value("#{'Hello World'}")
    private String greeting;
    
    // ─── Bean references ───
    @Value("#{dataSource.url}")              // Access bean property
    private String dbUrl;
    
    @Value("#{orderService.getMaxRetries()}") // Call bean method
    private int maxRetries;
    
    // ─── System properties via SpEL ───
    @Value("#{systemProperties['java.version']}")
    private String javaVersion;
    
    @Value("#{systemEnvironment['PATH']}")
    private String path;
    
    // ─── Conditional / Ternary ───
    @Value("#{${app.feature.enabled:false} ? 'Feature ON' : 'Feature OFF'}")
    private String featureStatus;
    
    // ─── String manipulation ───
    @Value("#{${app.name:'MyApp'}.toUpperCase()}")
    private String appNameUpper;
    
    @Value("#{${app.url:'http://localhost'}.substring(7)}")
    private String hostFromUrl;
    
    // ─── Null-safe navigation ───
    @Value("#{myBean?.someProperty}")  // Returns null if myBean is null
    private String safeValue;
    
    // ─── Math ───
    @Value("#{${app.base-price:100} * 1.2}")
    private double priceWithTax;
    
    // ─── Collection expressions ───
    @Value("#{${app.values:{1,2,3,4,5}}.?[#this > 3]}")  // Filter: select where > 3
    private List<Integer> filteredValues;  // [4, 5]
    
    @Value("#{${app.names:{'Alice','Bob','Charlie'}}.![#this.toUpperCase()]}")  // Project
    private List<String> upperNames;  // ["ALICE", "BOB", "CHARLIE"]
    
    // ─── Combining ${...} and #{...} ───
    @Value("#{T(java.lang.Math).random() * ${app.max-value:100}}")
    private double randomValue;
}
```

### 5.3 SpEL Operators Reference

| Operator | Example | Description |
|----------|---------|-------------|
| `+`, `-`, `*`, `/`, `%` | `#{2 + 3}` | Arithmetic |
| `==`, `!=`, `<`, `>`, `<=`, `>=` | `#{age > 18}` | Comparison |
| `and`, `or`, `not`, `!` | `#{active and valid}` | Logical |
| `?:` (Elvis) | `#{name ?: 'Unknown'}` | If null, use default |
| `?.` | `#{obj?.property}` | Null-safe navigation |
| `T()` | `#{T(java.lang.Math).PI}` | Type reference |
| `instanceof` | `#{obj instanceof T(String)}` | Type check |
| `matches` | `#{'123' matches '\\d+'}` | Regex matching |
| `.?[]` | `#{list.?[age > 18]}` | Collection selection (filter) |
| `.![]` | `#{list.![name]}` | Collection projection (map) |
| `.^[]` / `.$[]` | `#{list.^[age > 18]}` | First / last match |
| `new` | `#{new java.util.Date()}` | Constructor call |

### 5.4 When to Use @Value vs @ConfigurationProperties

| Criteria | `@Value` | `@ConfigurationProperties` |
|----------|---------|---------------------------|
| **Number of properties** | 1-3 properties | 4+ related properties |
| **Type safety** | Loose (runtime errors) | Strong (IDE completion) |
| **Validation** | Manual | JSR-380 annotations |
| **Relaxed binding** | No (`server.port` only) | Yes (`server.port`, `SERVER_PORT`, etc.) |
| **Meta-data** | None | Generated (IDE autocomplete) |
| **Immutability** | Final fields with constructor | Records, `@ConstructorBinding` |
| **SpEL support** | Yes (`#{...}`) | No |
| **Best for** | Simple values, conditional logic | Grouped configuration |

**Rule of thumb:** Use `@Value` for one-off injections with SpEL logic. Use `@ConfigurationProperties` for everything else.

---

## 6. Placeholder Resolution — Under the Hood

### 6.1 How `${...}` Placeholders Are Resolved

```
@Value("${app.url:http://localhost:${server.port:8080}}")
                    │
                    ▼
PropertySourcesPropertyResolver.resolvePlaceholders()
                    │
                    ▼
PropertyPlaceholderHelper.replacePlaceholders()
    │
    ├── Parse: find ${...} tokens
    ├── For "app.url":
    │   ├── Search each PropertySource in order
    │   ├── Found? → return value
    │   └── Not found? → process default: "http://localhost:${server.port:8080}"
    │       └── Recursively resolve nested placeholders:
    │           └── ${server.port:8080} → search, found "9090" → "9090"
    │       └── Result: "http://localhost:9090"
    │
    └── Return resolved string
```

### 6.2 PropertySourcesPlaceholderConfigurer

This `BeanFactoryPostProcessor` resolves `${...}` placeholders in bean definitions:

```java
// Spring Boot auto-configures this, but here's what it does:
@Bean
public static PropertySourcesPlaceholderConfigurer propertyConfigurer() {
    PropertySourcesPlaceholderConfigurer configurer = 
        new PropertySourcesPlaceholderConfigurer();
    
    configurer.setPlaceholderPrefix("${");
    configurer.setPlaceholderSuffix("}");
    configurer.setValueSeparator(":");     // For defaults: ${key:default}
    configurer.setIgnoreUnresolvablePlaceholders(false); // Throw on missing
    
    return configurer;
}
```

**Important:** This bean **must be `static`**. As a `BeanFactoryPostProcessor`, it needs to be instantiated before all other beans. A `static @Bean` method can be invoked without instantiating the enclosing `@Configuration` class.

### 6.3 Nested and Recursive Placeholders

```yaml
# application.yml
app:
  env: production
  region: us-east
  
  # Nested placeholders (resolved recursively)
  config-key: config-${app.env}-${app.region}
  # Resolves to: config-production-us-east
  
  # Default with another placeholder
  api-url: ${API_URL:https://api-${app.region}.example.com}
  # If API_URL env var not set → https://api-us-east.example.com
  
  # Self-referencing (allowed for different scopes)
  base-path: /api/v1
  users-path: ${app.base-path}/users   # → /api/v1/users
  orders-path: ${app.base-path}/orders  # → /api/v1/orders
```

---

## 7. Property Origin Tracking (Spring Boot 2.0+)

### 7.1 What Is Origin Tracking?

Spring Boot tracks **where** each property came from — the file, line number, and column:

```java
@Component
public class OriginTracker implements CommandLineRunner {
    
    @Autowired
    private ConfigurableEnvironment environment;
    
    @Override
    public void run(String... args) {
        for (PropertySource<?> ps : environment.getPropertySources()) {
            if (ps instanceof OriginLookup<?> originLookup) {
                Origin origin = originLookup.getOrigin("server.port");
                if (origin != null) {
                    System.out.println("server.port origin: " + origin);
                    // Output: "server.port origin: class path resource 
                    //          [application.yml] - 3:9"
                    //          (line 3, column 9)
                }
            }
        }
    }
}
```

### 7.2 Why Origin Tracking Matters

When a binding error occurs, Spring Boot tells you exactly where the bad value came from:

```
***************************
APPLICATION FAILED TO START
***************************

Description:

Failed to bind properties under 'server.port' to java.lang.Integer:

    Property: server.port
    Value: "abc"
    Origin: class path resource [application.yml] - 2:9
    Reason: Failed to convert value of type 'java.lang.String' to 
            required type 'java.lang.Integer'
```

This is invaluable when you have properties from multiple sources and need to debug which source provided the wrong value.

---

## 8. Configuration Metadata — IDE Integration

### 8.1 What Is Configuration Metadata?

Spring Boot generates `META-INF/spring-configuration-metadata.json` describing all properties — this powers IDE autocomplete, validation, and documentation.

### 8.2 Generating Metadata for @ConfigurationProperties

Add the annotation processor:

```xml
<!-- Maven -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-configuration-processor</artifactId>
    <optional>true</optional>
</dependency>
```

```groovy
// Gradle
annotationProcessor 'org.springframework.boot:spring-boot-configuration-processor'
```

The processor scans `@ConfigurationProperties` classes and generates:

```json
{
  "groups": [
    {
      "name": "app.mail",
      "type": "com.example.MailProperties",
      "sourceType": "com.example.MailProperties"
    }
  ],
  "properties": [
    {
      "name": "app.mail.host",
      "type": "java.lang.String",
      "description": "SMTP server hostname",
      "sourceType": "com.example.MailProperties"
    },
    {
      "name": "app.mail.port",
      "type": "java.lang.Integer",
      "description": "SMTP server port",
      "defaultValue": 587,
      "sourceType": "com.example.MailProperties"
    }
  ],
  "hints": []
}
```

### 8.3 Adding Descriptions with Javadoc

```java
@ConfigurationProperties(prefix = "app.mail")
public class MailProperties {
    
    /**
     * SMTP server hostname.
     * Must be reachable from the application server.
     */
    private String host;
    
    /**
     * SMTP server port number.
     * Common values: 25 (unencrypted), 465 (SSL), 587 (STARTTLS).
     */
    private int port = 587;
    
    /**
     * Whether to use STARTTLS encryption when connecting.
     */
    private boolean starttls = true;
}
```

The Javadoc comments become the `"description"` field in the metadata JSON → shown as hover documentation in IntelliJ/VS Code.

### 8.4 Custom Hints for IDE Autocompletion

Create `META-INF/additional-spring-configuration-metadata.json`:

```json
{
  "properties": [
    {
      "name": "app.mail.encryption",
      "type": "java.lang.String",
      "description": "Encryption method for SMTP connection"
    }
  ],
  "hints": [
    {
      "name": "app.mail.encryption",
      "values": [
        {
          "value": "none",
          "description": "No encryption (port 25)"
        },
        {
          "value": "ssl",
          "description": "SSL/TLS encryption (port 465)"
        },
        {
          "value": "starttls",
          "description": "STARTTLS encryption (port 587)"
        }
      ]
    },
    {
      "name": "app.cache.type",
      "providers": [
        {
          "name": "class-reference",
          "parameters": {
            "target": "org.springframework.cache.CacheManager"
          }
        }
      ]
    }
  ]
}
```

This gives users a dropdown in their IDE when typing `app.mail.encryption=`.

### 8.5 Deprecating Properties

```java
@ConfigurationProperties(prefix = "app")
public class AppProperties {
    
    /**
     * @deprecated Use {@link #apiBaseUrl} instead
     */
    @Deprecated
    @DeprecatedConfigurationProperty(
        replacement = "app.api-base-url",
        reason = "Renamed for consistency"
    )
    public String getApiUrl() {
        return getApiBaseUrl();
    }
    
    private String apiBaseUrl;
    
    public String getApiBaseUrl() {
        return apiBaseUrl;
    }
}
```

IDE shows the property as struck-through with a migration hint.

---

## 9. Property Encryption

### 9.1 The Problem

Sensitive values (database passwords, API keys) should not be stored in plain text, even in external configuration files.

### 9.2 Jasypt Spring Boot

```xml
<dependency>
    <groupId>com.github.ulisesbocchio</groupId>
    <artifactId>jasypt-spring-boot-starter</artifactId>
    <version>3.0.5</version>
</dependency>
```

```yaml
# application.yml
jasypt:
  encryptor:
    password: ${JASYPT_PASSWORD}  # Master password from env var
    algorithm: PBEWITHHMACSHA512ANDAES_256

spring:
  datasource:
    password: ENC(encrypted_base64_string_here)
```

**How it works:**
1. Jasypt registers an `EnvironmentPostProcessor`
2. After properties are loaded, it scans for values wrapped in `ENC(...)`
3. Decrypts them using the master password
4. Replaces the encrypted values with plaintext in the `Environment`
5. Your code sees decrypted values — `@Value("${spring.datasource.password}")` returns the plaintext

### 9.3 Spring Cloud Vault

```yaml
spring:
  cloud:
    vault:
      uri: https://vault.example.com:8200
      authentication: TOKEN
      token: ${VAULT_TOKEN}
      kv:
        enabled: true
        backend: secret
        default-context: myapp
        profile-separator: /
```

Vault secrets at path `secret/myapp` are loaded as properties:
- `secret/myapp` → base properties
- `secret/myapp/production` → profile-specific properties

### 9.4 Custom Encryption with EnvironmentPostProcessor

```java
public class DecryptingEnvironmentPostProcessor implements EnvironmentPostProcessor {
    
    private static final String PREFIX = "{cipher}";
    
    @Override
    public void postProcessEnvironment(
            ConfigurableEnvironment environment, 
            SpringApplication application) {
        
        Map<String, Object> decrypted = new LinkedHashMap<>();
        
        for (PropertySource<?> source : environment.getPropertySources()) {
            if (source instanceof EnumerablePropertySource<?> enumSource) {
                for (String key : enumSource.getPropertyNames()) {
                    Object value = enumSource.getProperty(key);
                    if (value instanceof String strVal && strVal.startsWith(PREFIX)) {
                        String encrypted = strVal.substring(PREFIX.length());
                        decrypted.put(key, decrypt(encrypted));
                    }
                }
            }
        }
        
        if (!decrypted.isEmpty()) {
            // Add decrypted values with HIGHEST precedence
            environment.getPropertySources().addFirst(
                new MapPropertySource("decryptedProperties", decrypted));
        }
    }
    
    private String decrypt(String encrypted) {
        // Your decryption logic (AES, KMS, etc.)
        String masterKey = System.getenv("ENCRYPTION_KEY");
        return AesUtil.decrypt(encrypted, masterKey);
    }
}
```

---

## 10. ApplicationContextInitializer — Another Early Extension Point

### 10.1 What It Is

`ApplicationContextInitializer` runs **after** `EnvironmentPostProcessors` but **before** the context is refreshed. It receives the `ConfigurableApplicationContext`:

```java
public class MyContextInitializer 
        implements ApplicationContextInitializer<ConfigurableApplicationContext> {
    
    @Override
    public void initialize(ConfigurableApplicationContext context) {
        ConfigurableEnvironment env = context.getEnvironment();
        
        // Add property sources
        env.getPropertySources().addLast(
            new MapPropertySource("myProps", Map.of("init.time", 
                Instant.now().toString())));
        
        // Register bean definitions programmatically
        if (context instanceof GenericApplicationContext gac) {
            gac.registerBean("earlyBean", EarlyService.class);
        }
    }
}
```

### 10.2 Registration

```properties
# META-INF/spring.factories
org.springframework.context.ApplicationContextInitializer=\
  com.example.MyContextInitializer
```

Or programmatically:
```java
public static void main(String[] args) {
    SpringApplication app = new SpringApplication(MyApplication.class);
    app.addInitializers(new MyContextInitializer());
    app.run(args);
}
```

### 10.3 Bootstrap Timeline Summary

```
SpringApplication.run(args)
│
├── 1. Create & configure Environment
│       ├── Add system properties
│       ├── Add system environment
│       └── Parse command-line args
│
├── 2. EnvironmentPostProcessors                    ← modify property sources
│       ├── ConfigDataEnvironmentPostProcessor      ← loads application.yml
│       ├── RandomValuePropertySource               ← adds random.*
│       └── Your custom processors
│
├── 3. Create ApplicationContext
│
├── 4. ApplicationContextInitializers               ← customize context before refresh
│       └── Your custom initializers
│
├── 5. AbstractApplicationContext.refresh()          ← the big one (Page 3)
│       ├── BeanFactoryPostProcessors
│       ├── Bean creation
│       └── ...
│
├── 6. ApplicationRunner / CommandLineRunner
│
└── 7. Application ready
```

---

## 11. Common Interview Questions — Page 9 Topics

| Question | What They're Testing |
|----------|---------------------|
| "Explain the `Environment` abstraction" | `PropertyResolver` → `Environment` → `ConfigurableEnvironment`; ordered `PropertySource` list; first-match wins |
| "What is `EnvironmentPostProcessor`?" | Early hook to add/modify property sources before context refresh; registered via spring.factories |
| "How does `${...}` placeholder resolution work?" | `PropertySourcesPlaceholderConfigurer` (a `BeanFactoryPostProcessor`) iterates property sources, resolves recursively, supports defaults |
| "Difference between `${...}` and `#{...}`?" | `${}` = property placeholder (resolved from Environment). `#{}` = SpEL expression (evaluated by SpEL engine, can call methods, do math, filter collections) |
| "How would you encrypt properties?" | Jasypt `ENC(...)`, Spring Cloud Vault, custom `EnvironmentPostProcessor` for decryption |
| "When would you create a custom `PropertySource`?" | Loading config from non-file sources: database, AWS SSM, Consul, Zookeeper, etc. |
| "How does Spring Boot know where to find application.yml?" | `ConfigDataEnvironmentPostProcessor` searches predefined locations (classpath:/, classpath:/config/, ./, ./config/) |
| "What is configuration metadata?" | JSON file generated by annotation processor from `@ConfigurationProperties`; powers IDE autocomplete and validation |

---

## 12. What's Coming Next

Page 10 dives into **Spring AOP (Aspect-Oriented Programming)**:

- **AOP fundamentals** — cross-cutting concerns, aspects, joinpoints, pointcuts, advice
- **Proxy mechanics** — JDK dynamic proxy vs CGLIB (revisited from Page 4 with AOP context)
- **`@Aspect` annotation** — defining aspects with `@Before`, `@After`, `@Around`, `@AfterReturning`, `@AfterThrowing`
- **Pointcut expressions** — `execution()`, `within()`, `@annotation()`, `args()`, `bean()`
- **Advice ordering** — `@Order` between aspects, advice execution sequence within an aspect
- **Self-invocation problem** — why `this.method()` bypasses the proxy and how to solve it
- **Spring AOP vs AspectJ** — runtime weaving vs compile-time/load-time weaving

---

**Reply "Next" or "Continue" to generate Page 10.**
