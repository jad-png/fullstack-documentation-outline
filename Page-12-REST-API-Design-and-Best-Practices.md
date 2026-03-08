# Page 12: REST API Design & Best Practices

> **Goal of this page:** Master the art and science of designing production-quality REST APIs with Spring Boot — proper resource modeling, HTTP method semantics, request validation, pagination, API versioning, file handling, HATEOAS, and OpenAPI documentation. These are the patterns that separate a junior "it works" API from a senior-level "it scales, it communicates, it evolves" API.

---

## 1. RESTful Resource Design

### 1.1 REST Principles Recap

REST (Representational State Transfer) is an architectural style built on these constraints:

| Constraint | What It Means | Spring Boot Implication |
|-----------|---------------|------------------------|
| **Client-Server** | Separation of concerns | Frontend and backend are independent |
| **Stateless** | Each request contains all needed information | No server-side session (use JWT/tokens) |
| **Cacheable** | Responses must indicate cacheability | `Cache-Control`, `ETag` headers |
| **Uniform Interface** | Standardized resource interaction | Consistent URL design, HTTP methods, status codes |
| **Layered System** | Client can't tell if it's talking to origin or intermediary | Load balancers, API gateways transparent |
| **Code on Demand** (optional) | Server can send executable code | Rarely used in REST APIs |

### 1.2 URI Design — The Rules

**Resources are nouns, not verbs:**

```
✅ GOOD (nouns — resources):
  GET    /api/orders              → list orders
  GET    /api/orders/42           → get order 42
  POST   /api/orders              → create an order
  PUT    /api/orders/42           → replace order 42
  PATCH  /api/orders/42           → partially update order 42
  DELETE /api/orders/42           → delete order 42

❌ BAD (verbs — RPC-style):
  GET    /api/getOrders
  POST   /api/createOrder
  POST   /api/deleteOrder/42
  GET    /api/fetchOrderById?id=42
```

**Nested resources for relationships:**

```
GET    /api/users/7/orders           → orders belonging to user 7
GET    /api/users/7/orders/42        → order 42 of user 7
POST   /api/users/7/orders           → create order for user 7
GET    /api/orders/42/items           → items in order 42
GET    /api/orders/42/items/3         → item 3 in order 42
```

**Limit nesting depth to 2 levels.** Beyond that, use query parameters or top-level resources:

```
❌ Too deep:
  GET /api/users/7/orders/42/items/3/reviews

✅ Better:
  GET /api/order-items/3/reviews
  GET /api/reviews?orderItemId=3
```

**Collection actions (when CRUD isn't enough):**

```
POST   /api/orders/42/cancel         → action on a resource (sub-resource verb)
POST   /api/orders/42/items/batch    → batch operation
POST   /api/orders/search            → complex search (when query params aren't enough)
```

### 1.3 HTTP Method Semantics

| Method | Purpose | Idempotent | Safe | Request Body | Response Body |
|--------|---------|:----------:|:----:|:------------:|:-------------:|
| **GET** | Retrieve resource(s) | ✅ | ✅ | No | Yes |
| **POST** | Create a resource / trigger action | ❌ | ❌ | Yes | Yes |
| **PUT** | Replace entire resource | ✅ | ❌ | Yes | Yes |
| **PATCH** | Partial update | ❌* | ❌ | Yes | Yes |
| **DELETE** | Remove a resource | ✅ | ❌ | No | Optional |
| **HEAD** | Like GET but no body | ✅ | ✅ | No | No |
| **OPTIONS** | Get supported methods | ✅ | ✅ | No | Yes |

- **Idempotent:** Making the same request multiple times has the same effect as making it once
- **Safe:** Does not modify server state
- *PATCH is technically not idempotent by spec but can be implemented as idempotent

**Idempotency matters:** PUT to `/api/orders/42` with the same body always produces the same result. POST to `/api/orders` may create duplicates. This is why clients need idempotency keys for POST in financial systems.

### 1.4 HTTP Status Codes — Use Them Correctly

```java
// ─── 2xx Success ───
200 OK                  // GET, PUT, PATCH success
201 Created             // POST success (include Location header)
202 Accepted            // Async operation started
204 No Content          // DELETE success, PUT with no response body

// ─── 3xx Redirection ───
301 Moved Permanently   // Resource URL changed permanently
304 Not Modified        // Conditional GET — ETag matches

// ─── 4xx Client Errors ───
400 Bad Request         // Validation failed, malformed request
401 Unauthorized        // Not authenticated (missing/invalid credentials)
403 Forbidden           // Authenticated but not authorized
404 Not Found           // Resource doesn't exist
405 Method Not Allowed  // HTTP method not supported for this URL
409 Conflict            // Conflict with current state (duplicate, version mismatch)
415 Unsupported Media   // Content-Type not supported
422 Unprocessable Entity// Syntax OK but semantically invalid (alternate to 400)
429 Too Many Requests   // Rate limited

// ─── 5xx Server Errors ───
500 Internal Server Error  // Unhandled exception
502 Bad Gateway            // Upstream service error
503 Service Unavailable    // Temporarily down (maintenance, overloaded)
504 Gateway Timeout        // Upstream timeout
```

---

## 2. Request Validation

### 2.1 Bean Validation (JSR 380) with @Valid

```java
public class OrderCreateRequest {
    
    @NotBlank(message = "Customer name is required")
    private String customerName;
    
    @NotNull(message = "Customer email is required")
    @Email(message = "Email must be valid")
    private String customerEmail;
    
    @NotEmpty(message = "Order must contain at least one item")
    @Size(max = 100, message = "Order cannot exceed 100 items")
    private List<@Valid OrderItemRequest> items;  // @Valid cascades validation
    
    @NotNull(message = "Shipping address is required")
    @Valid  // Cascades validation into nested object
    private AddressRequest shippingAddress;
    
    @FutureOrPresent(message = "Delivery date must be in the future")
    private LocalDate requestedDeliveryDate;
    
    @DecimalMin(value = "0.01", message = "Total must be positive")
    @Digits(integer = 8, fraction = 2, message = "Invalid monetary amount")
    private BigDecimal total;
}

public class OrderItemRequest {
    
    @NotBlank(message = "Product ID is required")
    private String productId;
    
    @Min(value = 1, message = "Quantity must be at least 1")
    @Max(value = 10000, message = "Quantity cannot exceed 10000")
    private int quantity;
    
    @Positive(message = "Unit price must be positive")
    private BigDecimal unitPrice;
}

public class AddressRequest {
    
    @NotBlank private String street;
    @NotBlank private String city;
    @NotBlank private String state;
    
    @Pattern(regexp = "\\d{5}(-\\d{4})?", message = "Invalid ZIP code")
    private String zipCode;
    
    @NotBlank @Size(min = 2, max = 2) 
    private String countryCode;
}
```

### 2.2 Applying Validation in Controllers

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {
    
    @PostMapping
    public ResponseEntity<Order> createOrder(
            @RequestBody @Valid OrderCreateRequest request) {
        // If validation fails, MethodArgumentNotValidException is thrown
        // BEFORE this method body executes
        Order order = orderService.create(request);
        URI location = URI.create("/api/orders/" + order.getId());
        return ResponseEntity.created(location).body(order);
    }
}
```

### 2.3 Validation Annotations Reference

| Annotation | Target | Description |
|-----------|--------|-------------|
| `@NotNull` | Any type | Must not be null |
| `@NotBlank` | String | Not null, not empty, not whitespace |
| `@NotEmpty` | String, Collection, Map, Array | Not null and not empty |
| `@Size(min, max)` | String, Collection, Map, Array | Size within range |
| `@Min(value)` | Numeric | Minimum value |
| `@Max(value)` | Numeric | Maximum value |
| `@Positive` / `@PositiveOrZero` | Numeric | Must be positive / non-negative |
| `@Negative` / `@NegativeOrZero` | Numeric | Must be negative / non-positive |
| `@DecimalMin` / `@DecimalMax` | Numeric | Min/max for BigDecimal/BigInteger |
| `@Digits(integer, fraction)` | Numeric | Precision constraints |
| `@Email` | String | Valid email format |
| `@Pattern(regexp)` | String | Must match regex |
| `@Past` / `@PastOrPresent` | Date/Time | Must be in the past |
| `@Future` / `@FutureOrPresent` | Date/Time | Must be in the future |
| `@AssertTrue` / `@AssertFalse` | Boolean | Must be true/false |
| `@Valid` | Object | Cascade validation into nested object |

### 2.4 @Validated — Method-Level and Validation Groups

**Method-level validation (path/query params):**

```java
@RestController
@RequestMapping("/api/users")
@Validated  // ← Required at class level for method parameter validation
public class UserController {
    
    @GetMapping("/{id}")
    public User getUser(
            @PathVariable @Min(1) Long id) {  // Now validated!
        return userService.findById(id);
    }
    
    @GetMapping
    public List<User> getUsers(
            @RequestParam @Size(min = 2, max = 50) String name,
            @RequestParam @Min(0) int page) {
        return userService.findByName(name, page);
    }
}
```

**Validation groups — different rules for different operations:**

```java
// Define marker interfaces
public interface OnCreate {}
public interface OnUpdate {}

public class UserRequest {
    
    @Null(groups = OnCreate.class, message = "ID must not be provided for creation")
    @NotNull(groups = OnUpdate.class, message = "ID is required for update")
    private Long id;
    
    @NotBlank(groups = {OnCreate.class, OnUpdate.class})
    private String name;
    
    @NotBlank(groups = OnCreate.class, message = "Password required on creation")
    private String password;
    
    @Email(groups = {OnCreate.class, OnUpdate.class})
    private String email;
}

@RestController
@RequestMapping("/api/users")
public class UserController {
    
    @PostMapping
    public User create(
            @RequestBody @Validated(OnCreate.class) UserRequest request) {
        // id must be null, password required
        return userService.create(request);
    }
    
    @PutMapping("/{id}")
    public User update(
            @PathVariable Long id,
            @RequestBody @Validated(OnUpdate.class) UserRequest request) {
        // id must not be null, password not required
        return userService.update(id, request);
    }
}
```

### 2.5 Custom Validators

```java
// Step 1: Custom annotation
@Target({ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = ValidOrderStatusValidator.class)
public @interface ValidOrderStatus {
    String message() default "Invalid order status";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

// Step 2: Validator implementation
public class ValidOrderStatusValidator 
        implements ConstraintValidator<ValidOrderStatus, String> {
    
    private static final Set<String> VALID_STATUSES = 
        Set.of("PENDING", "CONFIRMED", "SHIPPED", "DELIVERED", "CANCELLED");
    
    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        if (value == null) return true;  // Let @NotNull handle null check
        return VALID_STATUSES.contains(value.toUpperCase());
    }
}

// Step 3: Usage
public class OrderUpdateRequest {
    @ValidOrderStatus
    private String status;
}
```

**Cross-field validation (class-level):**

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = DateRangeValidator.class)
public @interface ValidDateRange {
    String message() default "End date must be after start date";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

public class DateRangeValidator 
        implements ConstraintValidator<ValidDateRange, DateRangeRequest> {
    
    @Override
    public boolean isValid(DateRangeRequest request, ConstraintValidatorContext ctx) {
        if (request.getStartDate() == null || request.getEndDate() == null) return true;
        return request.getEndDate().isAfter(request.getStartDate());
    }
}

@ValidDateRange  // Class-level validation
public class ReportRequest {
    @NotNull private LocalDate startDate;
    @NotNull private LocalDate endDate;
}
```

### 2.6 Handling Validation Errors Consistently

```java
@RestControllerAdvice
public class ValidationExceptionHandler {
    
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ValidationErrorResponse> handleValidation(
            MethodArgumentNotValidException ex) {
        
        List<FieldError> fieldErrors = ex.getBindingResult()
            .getFieldErrors()
            .stream()
            .map(error -> new FieldError(
                error.getField(),
                error.getRejectedValue(),
                error.getDefaultMessage()))
            .toList();
        
        ValidationErrorResponse response = new ValidationErrorResponse(
            HttpStatus.BAD_REQUEST.value(),
            "Validation failed",
            fieldErrors,
            Instant.now()
        );
        
        return ResponseEntity.badRequest().body(response);
    }
    
    // For @Validated on path/query params
    @ExceptionHandler(ConstraintViolationException.class)
    public ResponseEntity<ValidationErrorResponse> handleConstraint(
            ConstraintViolationException ex) {
        
        List<FieldError> errors = ex.getConstraintViolations()
            .stream()
            .map(v -> new FieldError(
                v.getPropertyPath().toString(),
                v.getInvalidValue(),
                v.getMessage()))
            .toList();
        
        return ResponseEntity.badRequest().body(
            new ValidationErrorResponse(400, "Validation failed", errors, Instant.now()));
    }
    
    public record FieldError(String field, Object rejectedValue, String message) {}
    public record ValidationErrorResponse(
        int status, String message, List<FieldError> errors, Instant timestamp) {}
}
```

**Resulting JSON:**
```json
{
  "status": 400,
  "message": "Validation failed",
  "errors": [
    {
      "field": "customerName",
      "rejectedValue": "",
      "message": "Customer name is required"
    },
    {
      "field": "items",
      "rejectedValue": [],
      "message": "Order must contain at least one item"
    }
  ],
  "timestamp": "2026-03-08T10:30:00Z"
}
```

---

## 3. Pagination and Sorting

### 3.1 Spring Data's Pageable Support

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {
    
    private final OrderRepository orderRepository;
    
    @GetMapping
    public Page<Order> getOrders(
            @RequestParam(required = false) String status,
            Pageable pageable) {  // Auto-resolved from query params
        
        if (status != null) {
            return orderRepository.findByStatus(status, pageable);
        }
        return orderRepository.findAll(pageable);
    }
}
```

**Request:**
```
GET /api/orders?page=0&size=20&sort=createdAt,desc&sort=customerName,asc
```

**How Pageable is resolved:**
- `page=0` → page number (0-based)
- `size=20` → items per page
- `sort=createdAt,desc` → sort by createdAt descending
- Multiple `sort` params → multi-column sorting

### 3.2 Configuring Pagination Defaults

```yaml
spring:
  data:
    web:
      pageable:
        default-page-size: 20
        max-page-size: 100
        one-indexed-parameters: false  # true = page starts at 1 (not 0)
        page-parameter: page
        size-parameter: size
      sort:
        sort-parameter: sort
```

Or with `@PageableDefault`:
```java
@GetMapping
public Page<Order> getOrders(
        @PageableDefault(size = 25, sort = "createdAt", direction = Sort.Direction.DESC)
        Pageable pageable) {
    return orderRepository.findAll(pageable);
}
```

### 3.3 Page Response Structure

`Page<T>` serializes to:
```json
{
  "content": [
    { "id": 1, "customerName": "Alice", ... },
    { "id": 2, "customerName": "Bob", ... }
  ],
  "pageable": {
    "pageNumber": 0,
    "pageSize": 20,
    "sort": {
      "sorted": true,
      "orders": [{ "property": "createdAt", "direction": "DESC" }]
    }
  },
  "totalPages": 5,
  "totalElements": 100,
  "last": false,
  "first": true,
  "size": 20,
  "number": 0,
  "numberOfElements": 20,
  "empty": false
}
```

### 3.4 Custom Pagination Wrapper (For Cleaner APIs)

```java
public record PageResponse<T>(
    List<T> data,
    int page,
    int size,
    long totalElements,
    int totalPages,
    boolean hasNext,
    boolean hasPrevious
) {
    public static <T> PageResponse<T> from(Page<T> page) {
        return new PageResponse<>(
            page.getContent(),
            page.getNumber(),
            page.getSize(),
            page.getTotalElements(),
            page.getTotalPages(),
            page.hasNext(),
            page.hasPrevious()
        );
    }
}

@GetMapping
public PageResponse<OrderSummary> getOrders(Pageable pageable) {
    return PageResponse.from(orderRepository.findAll(pageable));
}
```

### 3.5 Cursor-Based Pagination (For Better Performance)

Offset-based (`page`/`size`) has problems with large datasets — skipping N rows is slow. Cursor-based pagination is more efficient:

```java
@GetMapping
public CursorPage<Order> getOrders(
        @RequestParam(required = false) String cursor,
        @RequestParam(defaultValue = "20") int limit) {
    
    Instant after = cursor != null 
        ? Instant.parse(new String(Base64.getDecoder().decode(cursor)))
        : Instant.MAX;
    
    List<Order> orders = orderRepository
        .findByCreatedAtBeforeOrderByCreatedAtDesc(after, PageRequest.of(0, limit + 1));
    
    boolean hasMore = orders.size() > limit;
    if (hasMore) orders = orders.subList(0, limit);
    
    String nextCursor = hasMore 
        ? Base64.getEncoder().encodeToString(
            orders.getLast().getCreatedAt().toString().getBytes())
        : null;
    
    return new CursorPage<>(orders, nextCursor, hasMore);
}

public record CursorPage<T>(List<T> data, String nextCursor, boolean hasMore) {}
```

---

## 4. API Versioning

### 4.1 Versioning Strategies

#### Strategy 1: URL Path Versioning (Most Common)

```java
@RestController
@RequestMapping("/api/v1/orders")
public class OrderControllerV1 {
    
    @GetMapping("/{id}")
    public OrderV1 getOrder(@PathVariable Long id) {
        return orderService.getOrderV1(id);
    }
}

@RestController
@RequestMapping("/api/v2/orders")
public class OrderControllerV2 {
    
    @GetMapping("/{id}")
    public OrderV2 getOrder(@PathVariable Long id) {
        // V2 returns a richer representation
        return orderService.getOrderV2(id);
    }
}
```

**Pros:** Simple, visible, cacheable, easy to route
**Cons:** URL changes, can lead to code duplication

#### Strategy 2: Header Versioning

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {
    
    @GetMapping(value = "/{id}", headers = "X-API-Version=1")
    public OrderV1 getOrderV1(@PathVariable Long id) {
        return orderService.getOrderV1(id);
    }
    
    @GetMapping(value = "/{id}", headers = "X-API-Version=2")
    public OrderV2 getOrderV2(@PathVariable Long id) {
        return orderService.getOrderV2(id);
    }
}
```

**Pros:** Clean URLs, no URL changes
**Cons:** Not visible in URL, harder to test in browser

#### Strategy 3: Media Type Versioning (Content Negotiation)

```java
@GetMapping(value = "/{id}", produces = "application/vnd.myapp.v1+json")
public OrderV1 getOrderV1(@PathVariable Long id) { }

@GetMapping(value = "/{id}", produces = "application/vnd.myapp.v2+json")
public OrderV2 getOrderV2(@PathVariable Long id) { }
```

Used by GitHub API. Cleanest but most complex.

#### Strategy 4: Request Parameter

```java
@GetMapping(value = "/{id}", params = "version=1")
public OrderV1 getOrderV1(@PathVariable Long id) { }

@GetMapping(value = "/{id}", params = "version=2")
public OrderV2 getOrderV2(@PathVariable Long id) { }
```

### 4.2 Practical Recommendation

**For most teams: URL path versioning.** It's the most widely understood, easiest to document, and works with API gateways and CDN caching out of the box.

**Version management tips:**
- Support at most **2 versions** simultaneously
- Communicate deprecation timelines clearly
- Use a shared service layer — only the DTO/response mapping differs between versions
- Return a `Deprecation` header for sunset versions: `Deprecation: true`

---

## 5. File Upload and Download

### 5.1 File Upload with MultipartFile

```java
@RestController
@RequestMapping("/api/files")
public class FileController {
    
    private final FileStorageService fileStorage;
    
    // Single file upload
    @PostMapping("/upload")
    public ResponseEntity<FileUploadResponse> uploadFile(
            @RequestParam("file") MultipartFile file) {
        
        if (file.isEmpty()) {
            throw new BadRequestException("File is empty");
        }
        
        // Validate file type
        String contentType = file.getContentType();
        if (!List.of("image/jpeg", "image/png", "application/pdf")
                .contains(contentType)) {
            throw new BadRequestException("Unsupported file type: " + contentType);
        }
        
        // Validate file size (also configurable in application.yml)
        if (file.getSize() > 10 * 1024 * 1024) {  // 10MB
            throw new BadRequestException("File too large. Max: 10MB");
        }
        
        String storedFileName = fileStorage.store(file);
        
        return ResponseEntity.ok(new FileUploadResponse(
            storedFileName,
            file.getOriginalFilename(),
            file.getSize(),
            contentType
        ));
    }
    
    // Multiple file upload
    @PostMapping("/upload/batch")
    public ResponseEntity<List<FileUploadResponse>> uploadFiles(
            @RequestParam("files") List<MultipartFile> files) {
        
        List<FileUploadResponse> responses = files.stream()
            .map(file -> {
                String storedName = fileStorage.store(file);
                return new FileUploadResponse(
                    storedName, file.getOriginalFilename(),
                    file.getSize(), file.getContentType());
            })
            .toList();
        
        return ResponseEntity.ok(responses);
    }
    
    // File with metadata (JSON + file)
    @PostMapping(value = "/upload/with-metadata", 
                 consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    public ResponseEntity<FileUploadResponse> uploadWithMetadata(
            @RequestPart("file") MultipartFile file,
            @RequestPart("metadata") @Valid FileMetadata metadata) {
        // @RequestPart allows mixing file + JSON in multipart request
        String storedName = fileStorage.store(file, metadata);
        return ResponseEntity.ok(new FileUploadResponse(storedName, 
            file.getOriginalFilename(), file.getSize(), file.getContentType()));
    }
}
```

**Configuration:**
```yaml
spring:
  servlet:
    multipart:
      max-file-size: 10MB          # Max single file size
      max-request-size: 50MB       # Max total request size
      file-size-threshold: 2KB     # When to write to disk instead of memory
      location: /tmp/uploads       # Temporary directory
      enabled: true
```

### 5.2 File Download

```java
@GetMapping("/download/{fileName}")
public ResponseEntity<Resource> downloadFile(@PathVariable String fileName) {
    Resource resource = fileStorage.loadAsResource(fileName);
    
    String contentType = determineContentType(fileName);
    
    return ResponseEntity.ok()
        .contentType(MediaType.parseMediaType(contentType))
        .header(HttpHeaders.CONTENT_DISPOSITION,
            "attachment; filename=\"" + resource.getFilename() + "\"")
        .body(resource);
}

// Streaming large files
@GetMapping("/download/stream/{fileName}")
public ResponseEntity<StreamingResponseBody> downloadLargeFile(
        @PathVariable String fileName) {
    
    Path filePath = fileStorage.getPath(fileName);
    
    StreamingResponseBody body = outputStream -> {
        try (InputStream inputStream = Files.newInputStream(filePath)) {
            inputStream.transferTo(outputStream);
        }
    };
    
    return ResponseEntity.ok()
        .header(HttpHeaders.CONTENT_DISPOSITION,
            "attachment; filename=\"" + fileName + "\"")
        .contentType(MediaType.APPLICATION_OCTET_STREAM)
        .body(body);
}
```

---

## 6. HATEOAS — Hypermedia as the Engine of Application State

### 6.1 What Is HATEOAS?

HATEOAS is a REST constraint where responses include **links** that tell the client what actions are available:

```json
{
  "id": 42,
  "customerName": "Alice",
  "status": "PENDING",
  "total": 129.99,
  "_links": {
    "self": { "href": "http://localhost:8080/api/orders/42" },
    "cancel": { "href": "http://localhost:8080/api/orders/42/cancel" },
    "payment": { "href": "http://localhost:8080/api/orders/42/payment" },
    "items": { "href": "http://localhost:8080/api/orders/42/items" },
    "customer": { "href": "http://localhost:8080/api/users/7" }
  }
}
```

The client doesn't need to hardcode URLs — it follows links from the response. Like browsing the web: you follow links on pages rather than typing URLs.

### 6.2 Spring HATEOAS Setup

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-hateoas</artifactId>
</dependency>
```

### 6.3 Using EntityModel and CollectionModel

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {
    
    @GetMapping("/{id}")
    public EntityModel<Order> getOrder(@PathVariable Long id) {
        Order order = orderService.findById(id);
        
        EntityModel<Order> model = EntityModel.of(order,
            // Self link
            linkTo(methodOn(OrderController.class).getOrder(id)).withSelfRel(),
            // Related links
            linkTo(methodOn(OrderController.class).getAll(null)).withRel("orders"),
            linkTo(methodOn(OrderController.class).getItems(id)).withRel("items")
        );
        
        // Conditional links based on state
        if (order.getStatus() == OrderStatus.PENDING) {
            model.add(linkTo(methodOn(OrderController.class).cancel(id)).withRel("cancel"));
            model.add(linkTo(methodOn(OrderController.class).pay(id, null)).withRel("pay"));
        }
        if (order.getStatus() == OrderStatus.SHIPPED) {
            model.add(linkTo(methodOn(OrderController.class).track(id)).withRel("track"));
        }
        
        return model;
    }
    
    @GetMapping
    public CollectionModel<EntityModel<Order>> getAll(Pageable pageable) {
        List<EntityModel<Order>> orders = orderService.findAll(pageable)
            .stream()
            .map(order -> EntityModel.of(order,
                linkTo(methodOn(OrderController.class).getOrder(order.getId())).withSelfRel()))
            .toList();
        
        return CollectionModel.of(orders,
            linkTo(methodOn(OrderController.class).getAll(null)).withSelfRel());
    }
}
```

### 6.4 RepresentationModelAssembler — Clean Link Building

```java
@Component
public class OrderModelAssembler 
        implements RepresentationModelAssembler<Order, EntityModel<Order>> {
    
    @Override
    public EntityModel<Order> toModel(Order order) {
        EntityModel<Order> model = EntityModel.of(order,
            linkTo(methodOn(OrderController.class).getOrder(order.getId())).withSelfRel(),
            linkTo(methodOn(OrderController.class).getAll(null)).withRel("orders"));
        
        // State-based links
        switch (order.getStatus()) {
            case PENDING -> {
                model.add(linkTo(methodOn(OrderController.class)
                    .cancel(order.getId())).withRel("cancel"));
                model.add(linkTo(methodOn(OrderController.class)
                    .pay(order.getId(), null)).withRel("pay"));
            }
            case SHIPPED -> model.add(linkTo(methodOn(OrderController.class)
                .track(order.getId())).withRel("track"));
        }
        
        return model;
    }
}

// Controller becomes cleaner
@RestController
@RequestMapping("/api/orders")
public class OrderController {
    
    private final OrderModelAssembler assembler;
    
    @GetMapping("/{id}")
    public EntityModel<Order> getOrder(@PathVariable Long id) {
        return assembler.toModel(orderService.findById(id));
    }
    
    @GetMapping
    public CollectionModel<EntityModel<Order>> getAll(Pageable pageable) {
        List<EntityModel<Order>> models = orderService.findAll(pageable)
            .stream()
            .map(assembler::toModel)
            .toList();
        return CollectionModel.of(models,
            linkTo(methodOn(OrderController.class).getAll(null)).withSelfRel());
    }
}
```

---

## 7. OpenAPI / Swagger Documentation

### 7.1 SpringDoc Setup (OpenAPI 3)

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.3.0</version>
</dependency>
```

Auto-generates documentation at:
- **Swagger UI:** `http://localhost:8080/swagger-ui.html`
- **OpenAPI JSON:** `http://localhost:8080/v3/api-docs`

### 7.2 Documenting Controllers

```java
@RestController
@RequestMapping("/api/orders")
@Tag(name = "Orders", description = "Order management operations")
public class OrderController {
    
    @Operation(
        summary = "Get order by ID",
        description = "Retrieves a specific order by its unique identifier"
    )
    @ApiResponses({
        @ApiResponse(responseCode = "200", description = "Order found",
            content = @Content(schema = @Schema(implementation = Order.class))),
        @ApiResponse(responseCode = "404", description = "Order not found",
            content = @Content(schema = @Schema(implementation = ProblemDetail.class)))
    })
    @GetMapping("/{id}")
    public Order getOrder(
            @Parameter(description = "Order ID", example = "42")
            @PathVariable Long id) {
        return orderService.findById(id);
    }
    
    @Operation(summary = "Create a new order")
    @ApiResponse(responseCode = "201", description = "Order created")
    @PostMapping
    public ResponseEntity<Order> createOrder(
            @io.swagger.v3.oas.annotations.parameters.RequestBody(
                description = "Order creation request",
                required = true,
                content = @Content(schema = @Schema(implementation = OrderCreateRequest.class)))
            @RequestBody @Valid OrderCreateRequest request) {
        Order order = orderService.create(request);
        return ResponseEntity.created(URI.create("/api/orders/" + order.getId())).body(order);
    }
    
    @Operation(summary = "Search orders")
    @GetMapping("/search")
    public Page<Order> searchOrders(
            @Parameter(description = "Order status filter", example = "PENDING")
            @RequestParam(required = false) String status,
            @Parameter(description = "Customer name (partial match)")
            @RequestParam(required = false) String customerName,
            @ParameterObject Pageable pageable) {
        return orderService.search(status, customerName, pageable);
    }
}
```

### 7.3 Global OpenAPI Configuration

```java
@Configuration
public class OpenApiConfig {
    
    @Bean
    public OpenAPI customOpenAPI() {
        return new OpenAPI()
            .info(new Info()
                .title("Order Management API")
                .version("2.0.0")
                .description("REST API for managing customer orders")
                .contact(new Contact()
                    .name("Platform Team")
                    .email("platform@example.com"))
                .license(new License()
                    .name("Apache 2.0")
                    .url("https://www.apache.org/licenses/LICENSE-2.0")))
            .addSecurityItem(new SecurityRequirement().addList("bearerAuth"))
            .components(new Components()
                .addSecuritySchemes("bearerAuth",
                    new SecurityScheme()
                        .type(SecurityScheme.Type.HTTP)
                        .scheme("bearer")
                        .bearerFormat("JWT")
                        .description("Enter JWT token")));
    }
}
```

### 7.4 Documenting DTOs with Schema

```java
@Schema(description = "Order creation request")
public class OrderCreateRequest {
    
    @Schema(description = "Customer's full name", example = "Alice Johnson", requiredMode = REQUIRED)
    @NotBlank
    private String customerName;
    
    @Schema(description = "Customer's email address", example = "alice@example.com", requiredMode = REQUIRED)
    @Email
    private String customerEmail;
    
    @Schema(description = "Order items (at least one required)", minLength = 1)
    @NotEmpty
    private List<OrderItemRequest> items;
    
    @Schema(description = "Requested delivery date", example = "2026-04-15")
    @FutureOrPresent
    private LocalDate deliveryDate;
}
```

---

## 8. API Response Envelope Pattern

### 8.1 Standardized Response Wrapper

```java
public record ApiResponse<T>(
    boolean success,
    T data,
    ErrorInfo error,
    Map<String, Object> meta
) {
    public static <T> ApiResponse<T> ok(T data) {
        return new ApiResponse<>(true, data, null, null);
    }
    
    public static <T> ApiResponse<T> ok(T data, Map<String, Object> meta) {
        return new ApiResponse<>(true, data, null, meta);
    }
    
    public static <T> ApiResponse<T> error(int code, String message) {
        return new ApiResponse<>(false, null, new ErrorInfo(code, message, null), null);
    }
    
    public static <T> ApiResponse<T> error(int code, String message, 
                                            List<FieldError> fieldErrors) {
        return new ApiResponse<>(false, null, new ErrorInfo(code, message, fieldErrors), null);
    }
    
    public record ErrorInfo(int code, String message, List<FieldError> fieldErrors) {}
    public record FieldError(String field, String message) {}
}
```

Usage:
```java
@GetMapping("/{id}")
public ApiResponse<Order> getOrder(@PathVariable Long id) {
    return ApiResponse.ok(orderService.findById(id));
}

@GetMapping
public ApiResponse<List<Order>> getOrders(Pageable pageable) {
    Page<Order> page = orderRepository.findAll(pageable);
    return ApiResponse.ok(page.getContent(), Map.of(
        "page", page.getNumber(),
        "size", page.getSize(),
        "totalElements", page.getTotalElements(),
        "totalPages", page.getTotalPages()
    ));
}
```

**Response format:**
```json
{
  "success": true,
  "data": { "id": 42, "customerName": "Alice", ... },
  "error": null,
  "meta": null
}
```

### 8.2 When to Use an Envelope vs When Not To

| Use Envelope | Don't Use Envelope |
|-------------|-------------------|
| Internal APIs with controlled clients | Public APIs following strict REST |
| Consistent error format needed | HATEOAS-based APIs |
| Client framework expects wrapper | When HTTP status codes are sufficient |
| Need metadata alongside data | Simple CRUD APIs |

**RFC 7807 ProblemDetail** (covered on Page 11) is an industry standard for error responses — consider using it instead of a custom envelope for errors.

---

## 9. ETags and Conditional Requests

### 9.1 Using ETags for Caching

```java
@GetMapping("/{id}")
public ResponseEntity<Order> getOrder(
        @PathVariable Long id,
        WebRequest request) {
    
    Order order = orderService.findById(id);
    
    // Generate ETag from order version/hash
    String etag = "\"" + order.getVersion() + "\"";  // or hash of content
    
    // Check If-None-Match header
    if (request.checkNotModified(etag)) {
        return null;  // Returns 304 Not Modified automatically
    }
    
    return ResponseEntity.ok()
        .eTag(etag)
        .cacheControl(CacheControl.maxAge(Duration.ofMinutes(5)))
        .body(order);
}
```

### 9.2 Using ETags for Optimistic Locking

```java
@PutMapping("/{id}")
public ResponseEntity<Order> updateOrder(
        @PathVariable Long id,
        @RequestBody @Valid OrderUpdateRequest request,
        @RequestHeader("If-Match") String ifMatch) {
    
    Order existing = orderService.findById(id);
    String currentEtag = "\"" + existing.getVersion() + "\"";
    
    if (!currentEtag.equals(ifMatch)) {
        throw new OptimisticLockException(
            "Order has been modified by another request. " +
            "Expected version: " + ifMatch + ", current: " + currentEtag);
    }
    
    Order updated = orderService.update(id, request);
    return ResponseEntity.ok()
        .eTag("\"" + updated.getVersion() + "\"")
        .body(updated);
}
```

---

## 10. Rate Limiting

### 10.1 Simple Rate Limiting with Bucket4j

```java
@RestController
@RequestMapping("/api")
public class RateLimitedController {
    
    private final Map<String, Bucket> buckets = new ConcurrentHashMap<>();
    
    @GetMapping("/data")
    public ResponseEntity<Data> getData(HttpServletRequest request) {
        String clientIp = request.getRemoteAddr();
        Bucket bucket = buckets.computeIfAbsent(clientIp, this::createBucket);
        
        ConsumptionProbe probe = bucket.tryConsumeAndReturnRemaining(1);
        
        if (probe.isConsumed()) {
            return ResponseEntity.ok()
                .header("X-Rate-Limit-Remaining", 
                    String.valueOf(probe.getRemainingTokens()))
                .body(dataService.getData());
        }
        
        return ResponseEntity.status(HttpStatus.TOO_MANY_REQUESTS)
            .header("Retry-After", 
                String.valueOf(probe.getNanosToWaitForRefill() / 1_000_000_000))
            .build();
    }
    
    private Bucket createBucket(String key) {
        return Bucket.builder()
            .addLimit(Bandwidth.classic(100, Refill.intervally(100, Duration.ofMinutes(1))))
            .build();
    }
}
```

---

## 11. Common Interview Questions — Page 12 Topics

| Question | What They're Testing |
|----------|---------------------|
| "How do you design RESTful API endpoints?" | Nouns not verbs, proper HTTP methods, nested resources for relationships, correct status codes |
| "How do you validate request bodies?" | `@Valid` + `@RequestBody`, JSR 380 annotations, `@Validated` for groups, custom validators |
| "PUT vs PATCH — what's the difference?" | PUT replaces entire resource (idempotent). PATCH applies partial updates |
| "How do you handle pagination?" | Spring Data `Pageable`, `Page<T>` response, cursor-based for large datasets |
| "How would you version an API?" | URL path (most common), header, media type, query param — tradeoffs of each |
| "How do you handle file uploads?" | `@RequestParam MultipartFile`, size limits, content type validation, `@RequestPart` for mixed content |
| "What is HATEOAS?" | Responses include links to related actions/resources; client discovers capabilities via links |
| "How do you document a REST API?" | SpringDoc/OpenAPI 3, `@Operation`, `@Schema`, `@ApiResponse` annotations |
| "What is idempotency and why does it matter?" | Same request multiple times = same result. Critical for retries, network failures |

---

## 12. What's Coming Next

Page 13 dives into **Filters, Interceptors & the Servlet Layer**:

- **Servlet Filter chain** — `OncePerRequestFilter`, `FilterRegistrationBean`, filter ordering
- **Spring Security filter chain** — `SecurityFilterChain`, the 15+ default security filters
- **CORS configuration** — `CorsFilter`, `@CrossOrigin`, global CORS config
- **Request/response wrapping** — `ContentCachingRequestWrapper`, reading body multiple times
- **Embedded server customization** — `WebServerFactoryCustomizer`, Tomcat/Jetty/Undertow tuning
- **Graceful shutdown** — draining connections, shutdown hooks

---

**Reply "Next" or "Continue" to generate Page 13.**
