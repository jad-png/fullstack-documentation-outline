# Page 11: Spring MVC Architecture

> **Goal of this page:** Understand the complete Spring MVC request processing pipeline — from the moment an HTTP request hits `DispatcherServlet` to the moment the response is sent back. Master controller annotations, method argument resolution, return value handling, content negotiation, and exception handling. This is the foundation for building REST APIs and web applications with Spring Boot.

---

## 1. The Big Picture — DispatcherServlet

### 1.1 What Is DispatcherServlet?

`DispatcherServlet` is a **front controller** — a single servlet that receives ALL incoming HTTP requests and dispatches them to the appropriate handler (controller method). It's the heart of Spring MVC.

```
Client                          Server
  │                               │
  │  HTTP Request                 │
  ├──────────────────────────────►│
  │                               │
  │                    ┌──────────┴──────────┐
  │                    │   DispatcherServlet  │
  │                    │   (Front Controller) │
  │                    └──────────┬──────────┘
  │                               │
  │              ┌────────────────┼────────────────┐
  │              │                │                 │
  │         Controller A    Controller B      Controller C
  │         /api/orders     /api/users        /api/products
  │              │                │                 │
  │              └────────────────┼────────────────┘
  │                               │
  │  HTTP Response                │
  │◄──────────────────────────────┤
```

> **Analogy:** `DispatcherServlet` is like the **front desk at a hospital**. Every patient (request) checks in at the front desk, which determines which department (controller) should handle the case, sends them there, and collects the results.

### 1.2 How DispatcherServlet Is Registered

In Spring Boot, `DispatcherServlet` is auto-configured by `DispatcherServletAutoConfiguration`:

```java
// What Spring Boot does automatically:
@Bean
public DispatcherServlet dispatcherServlet() {
    DispatcherServlet servlet = new DispatcherServlet();
    servlet.setDispatchOptionsRequest(true);
    servlet.setThrowExceptionIfNoHandlerFound(true);
    return servlet;
}

@Bean
public DispatcherServletRegistrationBean dispatcherServletRegistration() {
    DispatcherServletRegistrationBean registration = 
        new DispatcherServletRegistrationBean(dispatcherServlet(), "/");
    registration.setName("dispatcherServlet");
    registration.setLoadOnStartup(1);
    return registration;
}
```

Key: The servlet is mapped to `"/"` — it handles **every** request (except for explicitly mapped filter-only paths).

### 1.3 DispatcherServlet's Own ApplicationContext

`DispatcherServlet` has its **own** `WebApplicationContext` (child), which has a parent `ApplicationContext`:

```
Root ApplicationContext (parent)
├── Service beans
├── Repository beans
├── DataSource, TransactionManager
└── Shared infrastructure
     │
     ▼ (parent-child relationship)
DispatcherServlet's WebApplicationContext (child)
├── Controllers
├── HandlerMappings
├── HandlerAdapters
├── ViewResolvers
├── ExceptionResolvers
└── Web-specific beans
```

**Why?** In traditional Spring MVC (non-Boot), you could have multiple `DispatcherServlets`, each with its own web context but sharing the same root context. In Spring Boot, there's typically one `DispatcherServlet` and one merged context.

---

## 2. The Complete Request Processing Pipeline

### 2.1 The 9-Step Flow

```
HTTP Request arrives
│
▼
Step 1: DispatcherServlet.doDispatch()
│
├── Step 2: HandlerMapping — Find the handler
│   └── "Which controller method handles GET /api/orders/42?"
│   └── Returns: HandlerExecutionChain (handler + interceptors)
│
├── Step 3: HandlerAdapter — Find the adapter for this handler type
│   └── "How do I invoke this handler?"
│   └── RequestMappingHandlerAdapter for @RequestMapping methods
│
├── Step 4: HandlerInterceptor.preHandle()
│   └── Each interceptor in the chain gets a chance to run
│   └── Returns false → request is rejected (short-circuit)
│
├── Step 5: HandlerAdapter.handle() — Invoke the controller method
│   │
│   ├── 5a. Resolve method arguments
│   │   ├── @PathVariable → extract from URL
│   │   ├── @RequestParam → extract from query string
│   │   ├── @RequestBody → deserialize JSON body
│   │   ├── @RequestHeader → extract header value
│   │   └── (26+ argument resolvers)
│   │
│   ├── 5b. Call the controller method
│   │
│   └── 5c. Handle the return value
│       ├── @ResponseBody → serialize to JSON
│       ├── ResponseEntity → status + headers + body
│       ├── String → view name (resolve to template)
│       └── (15+ return value handlers)
│
├── Step 6: HandlerInterceptor.postHandle()
│   └── Runs after the handler but before view rendering
│
├── Step 7: View Resolution (if applicable)
│   └── ViewResolver converts view name → View object
│   └── View.render() → generate HTML
│
├── Step 8: HandlerInterceptor.afterCompletion()
│   └── Always runs (like finally) — cleanup
│
└── Step 9: Response sent to client
```

### 2.2 The Actual Source Code Flow (Simplified)

```java
// DispatcherServlet.doDispatch() — simplified
protected void doDispatch(HttpServletRequest request, HttpServletResponse response) {
    HandlerExecutionChain mappedHandler = null;
    ModelAndView mv = null;
    Exception dispatchException = null;
    
    try {
        // Step 2: Determine handler
        mappedHandler = getHandler(request);
        if (mappedHandler == null) {
            noHandlerFound(request, response);  // 404
            return;
        }
        
        // Step 3: Determine handler adapter
        HandlerAdapter ha = getHandlerAdapter(mappedHandler.getHandler());
        
        // Step 4: Apply pre-handle interceptors
        if (!mappedHandler.applyPreHandle(request, response)) {
            return;  // Interceptor rejected the request
        }
        
        // Step 5: Actually invoke the handler (controller method)
        mv = ha.handle(request, response, mappedHandler.getHandler());
        
        // Step 6: Apply post-handle interceptors
        mappedHandler.applyPostHandle(request, response, mv);
        
    } catch (Exception ex) {
        dispatchException = ex;
    }
    
    // Step 7-8: Process result (render view, handle exception, afterCompletion)
    processDispatchResult(request, response, mappedHandler, mv, dispatchException);
}
```

---

## 3. HandlerMapping — URL to Controller Resolution

### 3.1 What Is HandlerMapping?

`HandlerMapping` determines which handler (controller method) should process a given request. Spring Boot registers several, tried in order:

```
HandlerMapping chain (checked in order):
│
├── 1. RequestMappingHandlerMapping (priority: 0)
│   └── @RequestMapping / @GetMapping / @PostMapping on methods
│   └── This is the one used 99% of the time
│
├── 2. BeanNameUrlHandlerMapping (priority: 1)
│   └── Maps bean names starting with "/" to handlers
│   └── Legacy approach — rarely used
│
├── 3. RouterFunctionMapping (priority: 2)
│   └── Functional endpoint style (RouterFunction)
│
├── 4. SimpleUrlHandlerMapping (priority: Integer.MAX_VALUE)
│   └── Static resources, favicon, etc.
│   └── Configured by ResourceHandlerRegistry
│
└── 5. WelcomePageHandlerMapping
    └── Maps "/" to index.html if present
```

### 3.2 RequestMappingHandlerMapping Internals

At startup, `RequestMappingHandlerMapping` scans all beans for `@RequestMapping` annotations and builds a registry:

```
Startup: Scanning for handler methods...

OrderController:
  GET  /api/orders         → OrderController.getAllOrders()
  GET  /api/orders/{id}    → OrderController.getOrder(Long)
  POST /api/orders         → OrderController.createOrder(OrderDTO)
  PUT  /api/orders/{id}    → OrderController.updateOrder(Long, OrderDTO)
  DELETE /api/orders/{id}  → OrderController.deleteOrder(Long)

UserController:
  GET  /api/users          → UserController.getUsers()
  GET  /api/users/{id}     → UserController.getUser(Long)
  ...
```

At request time, it uses this registry to find the best match:

```java
// Matching considers (in priority order):
// 1. URL path pattern (most specific wins)
// 2. HTTP method (GET, POST, etc.)
// 3. Request parameters (params = "type=admin")
// 4. Request headers (headers = "X-API-Version=2")
// 5. Content type (consumes = "application/json")
// 6. Accept header (produces = "application/json")
```

---

## 4. @Controller vs @RestController

### 4.1 @Controller — Traditional MVC

```java
@Controller
public class WebController {
    
    @GetMapping("/hello")
    public String hello(Model model) {
        model.addAttribute("name", "World");
        return "hello";  // → resolves to hello.html template (Thymeleaf)
    }
    
    @GetMapping("/api/data")
    @ResponseBody  // ← Required to return data directly (not a view name)
    public Map<String, String> getData() {
        return Map.of("key", "value");  // → serialized to JSON
    }
}
```

### 4.2 @RestController — REST API

```java
@RestController  // = @Controller + @ResponseBody on every method
@RequestMapping("/api/orders")
public class OrderController {
    
    @GetMapping  // No @ResponseBody needed — it's implied
    public List<Order> getAll() {
        return orderService.findAll();  // → serialized to JSON automatically
    }
    
    @GetMapping("/{id}")
    public Order getById(@PathVariable Long id) {
        return orderService.findById(id);  // → serialized to JSON automatically
    }
}
```

**Under the hood:**
```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Controller
@ResponseBody  // ← This is the only difference
public @interface RestController {
    @AliasFor(annotation = Controller.class)
    String value() default "";
}
```

`@RestController` = `@Controller` + `@ResponseBody`. Every method's return value is written directly to the HTTP response body (serialized by `HttpMessageConverter`) instead of being interpreted as a view name.

---

## 5. @RequestMapping and Specializations

### 5.1 @RequestMapping — The General-Purpose Mapping

```java
@RequestMapping(
    value = "/api/orders",       // URL path (or "path")
    method = RequestMethod.GET,   // HTTP method
    params = "status",            // Required query param
    headers = "X-API-Version=2",  // Required header
    consumes = "application/json",// Request Content-Type must match
    produces = "application/json" // Response Content-Type
)
public List<Order> getOrders(@RequestParam String status) {
    return orderService.findByStatus(status);
}
```

### 5.2 HTTP Method Specializations (Spring 4.3+)

```java
@GetMapping("/orders")          // = @RequestMapping(method = GET)
@PostMapping("/orders")         // = @RequestMapping(method = POST)
@PutMapping("/orders/{id}")     // = @RequestMapping(method = PUT)
@DeleteMapping("/orders/{id}")  // = @RequestMapping(method = DELETE)
@PatchMapping("/orders/{id}")   // = @RequestMapping(method = PATCH)
```

### 5.3 Class-Level + Method-Level Composition

```java
@RestController
@RequestMapping("/api/v1/orders")  // Base path for all methods
public class OrderController {
    
    @GetMapping                     // → GET /api/v1/orders
    public List<Order> getAll() { }
    
    @GetMapping("/{id}")            // → GET /api/v1/orders/{id}
    public Order getById(@PathVariable Long id) { }
    
    @PostMapping                    // → POST /api/v1/orders
    public Order create(@RequestBody OrderDTO dto) { }
    
    @PutMapping("/{id}")            // → PUT /api/v1/orders/{id}
    public Order update(@PathVariable Long id, @RequestBody OrderDTO dto) { }
    
    @DeleteMapping("/{id}")         // → DELETE /api/v1/orders/{id}
    public void delete(@PathVariable Long id) { }
    
    @GetMapping("/search")          // → GET /api/v1/orders/search?status=X&from=Y
    public List<Order> search(
        @RequestParam String status,
        @RequestParam @DateTimeFormat(iso = ISO.DATE) LocalDate from) { }
}
```

### 5.4 URL Pattern Matching

```java
// Exact match
@GetMapping("/api/orders")

// Path variable
@GetMapping("/api/orders/{id}")

// Multiple path variables
@GetMapping("/api/users/{userId}/orders/{orderId}")

// Regex constraint on path variable
@GetMapping("/api/orders/{id:\\d+}")  // Only matches digits

// Ant-style patterns (legacy — still supported)
@GetMapping("/api/*/orders")    // ? = one char, * = one segment, ** = multiple segments
@GetMapping("/api/**/orders")   // Matches /api/v1/orders, /api/v1/v2/orders, etc.

// Spring 6+ PathPattern syntax (default)
@GetMapping("/api/{*path}")     // Captures the rest of the URL into 'path'
// /api/a/b/c → path = "/a/b/c"
```

---

## 6. Method Argument Resolution — The 26+ Resolvers

### 6.1 How Argument Resolution Works

When `RequestMappingHandlerAdapter` invokes a controller method, it uses `HandlerMethodArgumentResolver` to populate each parameter:

```java
public interface HandlerMethodArgumentResolver {
    boolean supportsParameter(MethodParameter parameter);
    Object resolveArgument(MethodParameter parameter,
                          ModelAndViewContainer mavContainer,
                          NativeWebRequest webRequest,
                          WebDataBinderFactory binderFactory);
}
```

Spring iterates through registered resolvers until one returns `true` for `supportsParameter()`, then calls `resolveArgument()`.

### 6.2 Common Argument Types — Complete Reference

#### @PathVariable — From URL Path

```java
@GetMapping("/api/orders/{orderId}/items/{itemId}")
public OrderItem getItem(
    @PathVariable Long orderId,         // Extracted from URL
    @PathVariable("itemId") Long id) {  // Explicit name binding
    // GET /api/orders/42/items/7 → orderId=42, id=7
}

// Optional path variable (Spring 4.3+)
@GetMapping({"/api/orders", "/api/orders/{id}"})
public Object getOrders(@PathVariable(required = false) Long id) {
    return id != null ? orderService.findById(id) : orderService.findAll();
}
```

#### @RequestParam — From Query String

```java
@GetMapping("/api/orders")
public List<Order> search(
    @RequestParam String status,                              // Required
    @RequestParam(defaultValue = "0") int page,               // With default
    @RequestParam(required = false) String sortBy,            // Optional (nullable)
    @RequestParam(name = "q") String query,                   // Different param name
    @RequestParam List<String> tags,                          // Multi-value: ?tags=a&tags=b
    @RequestParam Map<String, String> allParams) {            // ALL query params as map
    // GET /api/orders?status=PENDING&page=2&q=test&tags=urgent&tags=vip
}

// Without @RequestParam — simple types are still resolved from query params (but optional)
@GetMapping("/api/orders")
public List<Order> search(String status, int page) {
    // Works, but 'status' and 'page' are NOT required
}
```

#### @RequestBody — From HTTP Request Body

```java
@PostMapping("/api/orders")
public Order create(@RequestBody @Valid OrderDTO orderDTO) {
    // JSON → OrderDTO (deserialized by Jackson's HttpMessageConverter)
    // @Valid triggers JSR-380 validation
    return orderService.create(orderDTO);
}

// With validation errors available
@PostMapping("/api/orders")
public ResponseEntity<?> create(
        @RequestBody @Valid OrderDTO orderDTO,
        BindingResult bindingResult) {
    if (bindingResult.hasErrors()) {
        return ResponseEntity.badRequest().body(bindingResult.getAllErrors());
    }
    return ResponseEntity.created(uri).body(orderService.create(orderDTO));
}
```

#### @RequestHeader — From HTTP Headers

```java
@GetMapping("/api/data")
public Data getData(
    @RequestHeader("Authorization") String authHeader,
    @RequestHeader(value = "X-Request-Id", required = false) String requestId,
    @RequestHeader("Accept-Language") List<Locale> locales,   // Multi-value header
    @RequestHeader Map<String, String> allHeaders) {          // ALL headers
}
```

#### @CookieValue — From Cookies

```java
@GetMapping("/api/preferences")
public Preferences getPrefs(
    @CookieValue("sessionId") String sessionId,
    @CookieValue(value = "theme", defaultValue = "light") String theme) {
}
```

#### @ModelAttribute — Form Data Binding

```java
// Binds form fields to object properties
@PostMapping("/register")
public String register(@ModelAttribute @Valid UserForm userForm,
                       BindingResult result) {
    if (result.hasErrors()) return "register-form";
    userService.register(userForm);
    return "redirect:/login";
}

// @ModelAttribute on method — adds to Model before any handler method
@ModelAttribute("categories")
public List<Category> populateCategories() {
    return categoryService.findAll();
    // Available in all views rendered by this controller
}
```

#### HttpServletRequest / HttpServletResponse — Raw Servlet API

```java
@GetMapping("/api/info")
public Info getInfo(HttpServletRequest request, HttpServletResponse response) {
    String ip = request.getRemoteAddr();
    response.setHeader("X-Custom", "value");
    return new Info(ip);
}
```

#### Other Supported Types (Auto-Resolved)

```java
@GetMapping("/api/data")
public Data getData(
    Principal principal,                // Current authenticated user
    Locale locale,                      // Request locale
    TimeZone timeZone,                  // Request timezone
    InputStream requestBody,            // Raw request body stream
    OutputStream responseBody,          // Raw response output stream
    @AuthenticationPrincipal User user,  // Spring Security user
    UriComponentsBuilder uriBuilder,    // For building URIs
    Pageable pageable,                  // Spring Data pagination (page, size, sort)
    @RequestAttribute String attr) {    // Request attributes (set by filter/interceptor)
}
```

---

## 7. Return Value Handling

### 7.1 Common Return Types

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {
    
    // ─── Direct object → serialized to JSON ───
    @GetMapping("/{id}")
    public Order getById(@PathVariable Long id) {
        return orderService.findById(id);
        // → 200 OK, Content-Type: application/json, body: {...}
    }
    
    // ─── ResponseEntity → full control ───
    @GetMapping("/{id}")
    public ResponseEntity<Order> getById(@PathVariable Long id) {
        return orderService.findOptionalById(id)
            .map(order -> ResponseEntity.ok()
                .header("X-Order-Status", order.getStatus().name())
                .body(order))
            .orElse(ResponseEntity.notFound().build());
        // → 200 OK with custom headers, or 404 Not Found
    }
    
    // ─── ResponseEntity for creation ───
    @PostMapping
    public ResponseEntity<Order> create(@RequestBody @Valid OrderDTO dto) {
        Order created = orderService.create(dto);
        URI location = ServletUriComponentsBuilder.fromCurrentRequest()
            .path("/{id}")
            .buildAndExpand(created.getId())
            .toUri();
        return ResponseEntity.created(location).body(created);
        // → 201 Created, Location: /api/orders/42, body: {...}
    }
    
    // ─── void → no body ───
    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)  // 204
    public void delete(@PathVariable Long id) {
        orderService.delete(id);
    }
    
    // ─── String (in @Controller) → view name ───
    // @GetMapping("/form") public String showForm() { return "order-form"; }
    
    // ─── Map/List → serialized directly ───
    @GetMapping("/stats")
    public Map<String, Object> getStats() {
        return Map.of("total", 1000, "pending", 42, "completed", 958);
    }
    
    // ─── Streaming ───
    @GetMapping("/export")
    public StreamingResponseBody export() {
        return outputStream -> {
            // Write large data in chunks
            orderService.streamAll(order -> {
                outputStream.write(serialize(order));
                outputStream.flush();
            });
        };
    }
}
```

### 7.2 @ResponseStatus — Setting Default Status Code

```java
@PostMapping
@ResponseStatus(HttpStatus.CREATED)  // 201 instead of default 200
public Order create(@RequestBody OrderDTO dto) {
    return orderService.create(dto);
}

@DeleteMapping("/{id}")
@ResponseStatus(HttpStatus.NO_CONTENT)  // 204
public void delete(@PathVariable Long id) {
    orderService.delete(id);
}

// On exceptions:
@ResponseStatus(HttpStatus.NOT_FOUND)
public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String message) {
        super(message);
    }
}
// Throwing this exception → automatic 404 response
```

---

## 8. HttpMessageConverter — Serialization Engine

### 8.1 What Is HttpMessageConverter?

`HttpMessageConverter` converts between Java objects and HTTP request/response bodies:

```java
public interface HttpMessageConverter<T> {
    boolean canRead(Class<?> clazz, MediaType mediaType);     // Can deserialize?
    boolean canWrite(Class<?> clazz, MediaType mediaType);    // Can serialize?
    List<MediaType> getSupportedMediaTypes();
    T read(Class<? extends T> clazz, HttpInputMessage inputMessage);   // Deserialize
    void write(T t, MediaType contentType, HttpOutputMessage outputMessage); // Serialize
}
```

### 8.2 Default Converters (Ordered by Priority)

```
HttpMessageConverter chain:
│
├── ByteArrayHttpMessageConverter          application/octet-stream, */*
├── StringHttpMessageConverter             text/plain, */*
├── ResourceHttpMessageConverter           */*
├── ResourceRegionHttpMessageConverter     */*
├── SourceHttpMessageConverter             application/xml, text/xml
├── AllEncompassingFormHttpMessageConverter application/x-www-form-urlencoded, multipart/form-data
├── MappingJackson2HttpMessageConverter    application/json, application/*+json  ← THE BIG ONE
├── MappingJackson2XmlHttpMessageConverter application/xml (if Jackson XML on classpath)
└── Jaxb2RootElementHttpMessageConverter   application/xml (if JAXB on classpath)
```

**Jackson (`MappingJackson2HttpMessageConverter`) handles JSON serialization/deserialization** — it's the default and most commonly used converter.

### 8.3 Customizing Jackson

```java
@Configuration
public class JacksonConfig {
    
    @Bean
    public Jackson2ObjectMapperBuilderCustomizer jsonCustomizer() {
        return builder -> builder
            .simpleDateFormat("yyyy-MM-dd")
            .serializers(new LocalDateTimeSerializer(
                DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss")))
            .featuresToDisable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS)
            .featuresToEnable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES)
            .serializationInclusion(JsonInclude.Include.NON_NULL)
            .propertyNamingStrategy(PropertyNamingStrategies.SNAKE_CASE);
    }
}
```

Or via `application.yml`:
```yaml
spring:
  jackson:
    serialization:
      write-dates-as-timestamps: false
      indent-output: true
    deserialization:
      fail-on-unknown-properties: true
    default-property-inclusion: non_null
    date-format: "yyyy-MM-dd HH:mm:ss"
    property-naming-strategy: SNAKE_CASE
    time-zone: UTC
```

### 8.4 Custom HttpMessageConverter

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    
    @Override
    public void extendMessageConverters(List<HttpMessageConverter<?>> converters) {
        // Add a custom CSV converter
        converters.add(new CsvMessageConverter());
    }
}

public class CsvMessageConverter extends AbstractHttpMessageConverter<List<?>> {
    
    public CsvMessageConverter() {
        super(new MediaType("text", "csv"));
    }
    
    @Override
    protected boolean supports(Class<?> clazz) {
        return List.class.isAssignableFrom(clazz);
    }
    
    @Override
    protected void writeInternal(List<?> objects, HttpOutputMessage outputMessage)
            throws IOException {
        // Convert list to CSV format
        try (var writer = new OutputStreamWriter(outputMessage.getBody())) {
            for (Object obj : objects) {
                writer.write(toCsvLine(obj));
                writer.write("\n");
            }
        }
    }
    
    @Override
    protected List<?> readInternal(Class<? extends List<?>> clazz,
                                    HttpInputMessage inputMessage) {
        throw new UnsupportedOperationException("CSV reading not implemented");
    }
}
```

Usage — the `Accept` header drives format selection:
```http
GET /api/orders HTTP/1.1
Accept: text/csv          → CsvMessageConverter used
Accept: application/json  → Jackson used
```

---

## 9. Content Negotiation

### 9.1 How Spring Determines Response Format

```
Content Negotiation Strategy (checked in order):
│
├── 1. URL path extension (DISABLED by default in Spring Boot 2.6+)
│   └── /api/orders.json → application/json
│   └── /api/orders.xml  → application/xml
│
├── 2. Request parameter (DISABLED by default)
│   └── /api/orders?format=json
│
├── 3. Accept header (DEFAULT strategy)
│   └── Accept: application/json → JSON
│   └── Accept: application/xml  → XML
│   └── Accept: text/csv         → CSV (if converter exists)
│   └── Accept: */*              → first compatible converter
│
└── 4. Default content type (configured fallback)
    └── Usually application/json in Spring Boot
```

### 9.2 Configuring Content Negotiation

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    
    @Override
    public void configureContentNegotiation(ContentNegotiationConfigurer configurer) {
        configurer
            .favorParameter(true)                              // Enable ?format=json
            .parameterName("format")
            .defaultContentType(MediaType.APPLICATION_JSON)     // Default if nothing matches
            .mediaType("json", MediaType.APPLICATION_JSON)
            .mediaType("xml", MediaType.APPLICATION_XML)
            .mediaType("csv", new MediaType("text", "csv"));
    }
}
```

### 9.3 produces / consumes on Endpoints

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {
    
    // Only accepts JSON input, returns JSON output
    @PostMapping(
        consumes = MediaType.APPLICATION_JSON_VALUE,   // Request body must be JSON
        produces = MediaType.APPLICATION_JSON_VALUE)    // Response will be JSON
    public Order create(@RequestBody OrderDTO dto) { }
    
    // Same data, different format based on Accept header
    @GetMapping(produces = MediaType.APPLICATION_JSON_VALUE)
    public List<Order> getOrdersJson() { return orderService.findAll(); }
    
    @GetMapping(produces = MediaType.APPLICATION_XML_VALUE)
    public List<Order> getOrdersXml() { return orderService.findAll(); }
}
```

---

## 10. Exception Handling — The Complete Picture

### 10.1 Exception Resolution Chain

When a controller method throws an exception, `DispatcherServlet` uses `HandlerExceptionResolver` to determine the response:

```
Exception thrown by controller method
│
▼
ExceptionHandlerExceptionResolver (priority: 0)
├── Check @ExceptionHandler in the SAME controller class
├── Check @ExceptionHandler in @ControllerAdvice classes
└── Found? → invoke the handler method → return ModelAndView
│
▼ (not handled)
ResponseStatusExceptionResolver (priority: 1)
├── Check if exception has @ResponseStatus annotation
└── Found? → set response status code
│
▼ (not handled)
DefaultHandlerExceptionResolver (priority: 2)
├── Handles standard Spring MVC exceptions
├── TypeMismatchException → 400
├── HttpRequestMethodNotSupportedException → 405
├── HttpMediaTypeNotSupportedException → 415
├── NoHandlerFoundException → 404
└── etc.
│
▼ (still not handled)
Container-level error page (if configured)
```

### 10.2 @ExceptionHandler — Controller-Level

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {
    
    @GetMapping("/{id}")
    public Order getById(@PathVariable Long id) {
        return orderService.findById(id)
            .orElseThrow(() -> new OrderNotFoundException(id));
    }
    
    // Handles OrderNotFoundException thrown by methods in THIS controller only
    @ExceptionHandler(OrderNotFoundException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public ErrorResponse handleNotFound(OrderNotFoundException ex) {
        return new ErrorResponse(
            HttpStatus.NOT_FOUND.value(),
            ex.getMessage(),
            Instant.now()
        );
    }
    
    // Handle multiple exception types
    @ExceptionHandler({IllegalArgumentException.class, ConstraintViolationException.class})
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public ErrorResponse handleBadRequest(Exception ex) {
        return new ErrorResponse(
            HttpStatus.BAD_REQUEST.value(),
            ex.getMessage(),
            Instant.now()
        );
    }
}
```

### 10.3 @ControllerAdvice — Global Exception Handling

```java
@RestControllerAdvice  // = @ControllerAdvice + @ResponseBody
public class GlobalExceptionHandler {
    
    private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);
    
    // ─── Custom business exceptions ───
    @ExceptionHandler(ResourceNotFoundException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public ProblemDetail handleNotFound(ResourceNotFoundException ex, WebRequest request) {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
            HttpStatus.NOT_FOUND, ex.getMessage());
        problem.setTitle("Resource Not Found");
        problem.setProperty("timestamp", Instant.now());
        problem.setProperty("path", ((ServletWebRequest) request).getRequest().getRequestURI());
        return problem;
    }
    
    // ─── Validation errors ───
    @ExceptionHandler(MethodArgumentNotValidException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public ProblemDetail handleValidation(MethodArgumentNotValidException ex) {
        ProblemDetail problem = ProblemDetail.forStatus(HttpStatus.BAD_REQUEST);
        problem.setTitle("Validation Failed");
        
        Map<String, String> fieldErrors = new LinkedHashMap<>();
        ex.getBindingResult().getFieldErrors().forEach(error ->
            fieldErrors.put(error.getField(), error.getDefaultMessage()));
        
        problem.setProperty("errors", fieldErrors);
        return problem;
    }
    
    // ─── Missing required parameters ───
    @ExceptionHandler(MissingServletRequestParameterException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public ProblemDetail handleMissingParam(MissingServletRequestParameterException ex) {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
            HttpStatus.BAD_REQUEST, 
            String.format("Required parameter '%s' of type '%s' is missing",
                ex.getParameterName(), ex.getParameterType()));
        problem.setTitle("Missing Parameter");
        return problem;
    }
    
    // ─── Access denied ───
    @ExceptionHandler(AccessDeniedException.class)
    @ResponseStatus(HttpStatus.FORBIDDEN)
    public ProblemDetail handleAccessDenied(AccessDeniedException ex) {
        return ProblemDetail.forStatusAndDetail(
            HttpStatus.FORBIDDEN, "You don't have permission to access this resource");
    }
    
    // ─── Catch-all ───
    @ExceptionHandler(Exception.class)
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    public ProblemDetail handleAllOthers(Exception ex) {
        log.error("Unexpected error", ex);
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
            HttpStatus.INTERNAL_SERVER_ERROR, "An unexpected error occurred");
        problem.setTitle("Internal Server Error");
        // Don't expose stack traces to clients!
        return problem;
    }
}
```

### 10.4 ProblemDetail (RFC 7807) — Spring 6+

Spring 6 introduced native support for RFC 7807 Problem Details:

```json
{
  "type": "about:blank",
  "title": "Resource Not Found",
  "status": 404,
  "detail": "Order with id 42 not found",
  "instance": "/api/orders/42",
  "timestamp": "2026-03-08T10:30:00Z",
  "path": "/api/orders/42"
}
```

Enable globally:
```yaml
spring:
  mvc:
    problemdetails:
      enabled: true  # Default in Spring Boot 3.x
```

### 10.5 @ControllerAdvice Scoping

```java
// Apply to specific packages
@RestControllerAdvice(basePackages = "com.example.api")
public class ApiExceptionHandler { }

// Apply to specific controller classes
@RestControllerAdvice(assignableTypes = {OrderController.class, UserController.class})
public class OrderUserExceptionHandler { }

// Apply to controllers with specific annotations
@RestControllerAdvice(annotations = RestController.class)
public class RestExceptionHandler { }
```

---

## 11. HandlerInterceptor — Pre/Post Processing

### 11.1 What Are Interceptors?

Interceptors wrap controller execution with pre/post processing. They're like servlet filters but Spring-aware:

```java
public interface HandlerInterceptor {
    
    // Before the controller method — return false to stop processing
    default boolean preHandle(HttpServletRequest request,
                             HttpServletResponse response,
                             Object handler) { return true; }
    
    // After the controller method (before view rendering)
    default void postHandle(HttpServletRequest request,
                           HttpServletResponse response,
                           Object handler,
                           ModelAndView modelAndView) { }
    
    // After everything (like finally) — always runs
    default void afterCompletion(HttpServletRequest request,
                                HttpServletResponse response,
                                Object handler,
                                Exception ex) { }
}
```

### 11.2 Example — Request Logging Interceptor

```java
@Component
public class RequestLoggingInterceptor implements HandlerInterceptor {
    
    private static final Logger log = LoggerFactory.getLogger(RequestLoggingInterceptor.class);
    
    @Override
    public boolean preHandle(HttpServletRequest request,
                            HttpServletResponse response,
                            Object handler) {
        request.setAttribute("startTime", System.nanoTime());
        
        String method = request.getMethod();
        String uri = request.getRequestURI();
        String queryString = request.getQueryString();
        
        log.info("→ {} {} {}", method, uri, 
            queryString != null ? "?" + queryString : "");
        
        return true;  // Continue processing
    }
    
    @Override
    public void afterCompletion(HttpServletRequest request,
                               HttpServletResponse response,
                               Object handler,
                               Exception ex) {
        long startTime = (long) request.getAttribute("startTime");
        long elapsed = (System.nanoTime() - startTime) / 1_000_000;
        
        log.info("← {} {} {} in {} ms",
            request.getMethod(),
            request.getRequestURI(),
            response.getStatus(),
            elapsed);
    }
}
```

### 11.3 Registering Interceptors

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    
    @Autowired
    private RequestLoggingInterceptor loggingInterceptor;
    
    @Autowired
    private AuthenticationInterceptor authInterceptor;
    
    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        // Apply to all paths
        registry.addInterceptor(loggingInterceptor)
                .order(1);
        
        // Apply to specific paths with exclusions
        registry.addInterceptor(authInterceptor)
                .addPathPatterns("/api/**")
                .excludePathPatterns("/api/public/**", "/api/health")
                .order(2);
    }
}
```

### 11.4 Filter vs Interceptor — When to Use Which

| Feature | Servlet Filter | HandlerInterceptor |
|---------|---------------|-------------------|
| **Scope** | All requests (including static resources) | Only requests mapped to handlers |
| **Spring-aware** | Not by default (but possible with `DelegatingFilterProxy`) | Full Spring integration |
| **Access to handler** | No | Yes (`handler` parameter) |
| **Access to ModelAndView** | No | Yes (in `postHandle`) |
| **Exception access** | No | Yes (in `afterCompletion`) |
| **Use cases** | CORS, encoding, compression, security | Logging, auth checks, locale, timing |
| **Order** | Runs BEFORE interceptors | Runs AFTER filters |

```
Request Flow:
  Filter₁ → Filter₂ → DispatcherServlet → Interceptor₁.pre → Interceptor₂.pre
  → Controller → Interceptor₂.post → Interceptor₁.post → Response
```

---

## 12. WebMvcConfigurer — Customizing Spring MVC

`WebMvcConfigurer` is the central callback interface for customizing Spring MVC:

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    
    // CORS Configuration
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
                .allowedOrigins("https://frontend.example.com")
                .allowedMethods("GET", "POST", "PUT", "DELETE")
                .allowedHeaders("*")
                .allowCredentials(true)
                .maxAge(3600);
    }
    
    // Static Resource Handlers
    @Override
    public void addResourceHandlers(ResourceHandlerRegistry registry) {
        registry.addResourceHandler("/static/**")
                .addResourceLocations("classpath:/static/")
                .setCachePeriod(3600);
    }
    
    // Custom Argument Resolvers
    @Override
    public void addArgumentResolvers(List<HandlerMethodArgumentResolver> resolvers) {
        resolvers.add(new CurrentUserArgumentResolver());
    }
    
    // Custom Return Value Handlers
    @Override
    public void addReturnValueHandlers(List<HandlerMethodReturnValueHandler> handlers) {
        handlers.add(new CsvReturnValueHandler());
    }
    
    // Message Converters
    @Override
    public void extendMessageConverters(List<HttpMessageConverter<?>> converters) {
        converters.add(new CsvMessageConverter());
    }
    
    // View Controllers (simple URL → view name mappings)
    @Override
    public void addViewControllers(ViewControllerRegistry registry) {
        registry.addViewController("/").setViewName("index");
        registry.addViewController("/about").setViewName("about");
    }
    
    // Formatters (String → Object conversion for @RequestParam)
    @Override
    public void addFormatters(FormatterRegistry registry) {
        registry.addFormatter(new MoneyFormatter());
    }
}
```

---

## 13. Common Interview Questions — Page 11 Topics

| Question | What They're Testing |
|----------|---------------------|
| "Explain the Spring MVC request processing flow" | DispatcherServlet → HandlerMapping → HandlerAdapter → Controller → ViewResolver. Know the 9 steps |
| "What is DispatcherServlet?" | Front controller pattern; single servlet that dispatches to handlers; auto-configured in Boot |
| "Difference between @Controller and @RestController?" | `@RestController` = `@Controller` + `@ResponseBody`. Views vs JSON responses |
| "How does argument resolution work?" | `HandlerMethodArgumentResolver` chain; each resolver handles specific annotation/type |
| "What is content negotiation?" | Determining response format (JSON/XML/CSV) based on Accept header, params, or extensions |
| "How do you handle exceptions globally?" | `@RestControllerAdvice` + `@ExceptionHandler` methods; ProblemDetail for RFC 7807 |
| "Filter vs HandlerInterceptor?" | Filters are servlet-level (all requests). Interceptors are Spring-level (handler requests only, have access to handler info) |
| "What is HttpMessageConverter?" | Converts between Java objects and HTTP body. `MappingJackson2HttpMessageConverter` for JSON |
| "How does @RequestBody work?" | Reads HTTP body → finds matching `HttpMessageConverter` (by Content-Type) → deserializes to Java object |

---

## 14. What's Coming Next

Page 12 dives into **REST API Design & Best Practices**:

- **RESTful resource design** — URI naming, HTTP method semantics, idempotency
- **Request validation** — `@Valid`, `@Validated`, custom validators, validation groups
- **Pagination and sorting** — `Pageable`, `Page<T>`, HATEOAS links
- **API versioning strategies** — URL path, header, media type
- **File upload/download** — `MultipartFile`, streaming large files
- **HATEOAS** — `RepresentationModel`, `EntityModel`, links
- **Documentation** — OpenAPI/Swagger integration with SpringDoc

---

**Reply "Next" or "Continue" to generate Page 12.**
