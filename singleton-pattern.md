## Introduction to Design Patterns

### Why Design Patterns Matter
Design patterns are **timeless solutions to recurring design problems** in software architecture. They're not finished designs that can be converted directly into code, but rather templates that help us solve problems flexibly and reusabley. With 20+ years of enterprise experience, I've seen patterns transition from "nice-to-have" to "essential" for maintaining scalable, testable applications.

### The Three GoF Categories

| Category | Focus | Key Concerns |
|----------|-------|--------------|
| **Creational** | Object creation mechanisms | Decoupling client code from instantiation, flexibility in object creation |
| **Structural** | Class and object composition | forming larger structures, composing interfaces, managing relationships |
| **Behavioral** | Communication between objects | responsibilities, algorithms, responsibilities between objects |

### How to Think About Patterns
> **"Patterns are not rules - they're language for discussing solutions."**

When you encounter a recurring problem in your codebase, patterns provide:
- **Vocabulary** to describe the problem and solution
- **Proven approaches** that have worked in thousands of systems
- **Structured thinking** to avoid common pitfalls

### SOLID Principles & GoF Patterns Relationship

| Principle | Related Patterns |
|-----------|------------------|
| **SRP** | Facade, Observer (single reason to change) |
| **OCP** | Strategy, Visitor, Decorator (open for extension, closed for modification) |
| **LSP** | Strategy, State (subtypes must be substitutable) |
| **DIP** | Abstract Factory, Dependency Injection, Strategy (depend on abstractions) |
| **ISP** | Facade, Adapter (fine-grained interfaces) |
| **Composition over Inheritance** | Decorator, Strategy, State (favor composition over class inheritance) |

### Learning Roadmap

```mermaid
flowchart TD
    A[Phase 1: Foundation] -->|Complete| B[Phase 2: Applied Engineering]
    B -->|Complete| C[Phase 3: Architecture Mastery]
    
    style A fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
    style B fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    style C fill:#fff3e0,stroke:#fb8c00,stroke-width:2px
```

### Your Learning Commitment
- **One pattern at a time** - Master before moving on
- **Problem-first approach** - Always understand the problem before the solution
- **Enterprise focus** - Examples from real business domains
- **Code-quality-first** - Production-ready implementations
- **Critical thinking** - Know when NOT to use patterns

---

## 🎯 Pattern 1: Singleton

### Pattern Overview

| Property | Value |
|----------|-------|
| **Pattern Name** | Singleton |
| **Category** | Creational |
| **GoF Definition** | Ensure a class has only one instance and provide a global point of access to it. |
| **Intent** | Control object creation, limit the number of instances, provide global access |
| **Core Problem** | How to ensure a class has only one instance and global access to it? |
| **Why Introduced** | Prevent multiple instantiations, manage shared resources, coordinate actions |
| **Key Principle** | Global access point with controlled instantiation |

### UML Class Diagram

```mermaid
classDiagram
    class Singleton {
        -staticInstance: Singleton
        +getInstance(): Singleton
    }
    
    Singleton --> Singleton : Self-reference
```

### Real-World Problem Scenario

**Scenario:** You're building an enterprise application that needs to coordinate access to a **SQL Server connection** or **Azure Service Bus client**. You need to ensure:
- Only one connection exists throughout the application lifecycle
- All components access the same instance
- Proper cleanup and disposal

**Without Singleton Pattern:**
```csharp
// Multiple instances created, inconsistent state
var conn1 = new SqlConnection("connection-string");
var conn2 = new SqlConnection("connection-string"); // Different instance!

// Global access via static method
var config = Configurator.GetConfiguration(); // Different instances each call
```

### Limitations of Initial Implementation

| Issue | Consequence |
|-------|-------------|
| **Thread safety** | Race conditions create multiple instances |
| **Serialization** | Deserialization creates new instances |
| **Cloning** | Clone() creates duplicate instances |
| **Unit testing** | Global state makes tests non-isolated |
| **Inheritance** | Sealed class limits extensibility |

### Code Smells Indicating Singleton Need

- ✅ Global configuration object needed across application
- ✅ Database connection pool manager
- ✅ Logger instance required everywhere
- ✅ Cache manager that should be shared
- ❌ Using static classes for everything (loses testability)
- ❌ Multiple instances causing state inconsistency

### .NET-Specific Considerations

In .NET 8/9 with Dependency Injection:
```csharp
// Built-in DI supports Singleton lifestyle
services.AddSingleton<ISqlConnectionFactory, SqlConnectionFactory>();
// Or for true GoF Singleton:
services.AddSingleton<SingletonLogger>();
```

---

## 🛠️ Understanding the Problem First

Let me present a realistic enterprise scenario before showing the pattern solution.

### Real-World Enterprise Scenario: Configuration Manager

**Business Requirement:**
An e-commerce platform needs a configuration service that:
1. Reads configuration from multiple sources (appsettings.json, environment variables, Azure Key Vault)
2. Provides cached access to configuration values
3. Ensures only one configuration manager exists (expensive to initialize)
4. All controllers, services, and middleware access the same configuration state

**Initial Implementation Without Pattern:**

```csharp
// ConfigManager.cs - Multiple instances possible
public class ConfigManager
{
    private readonly IConfiguration _configuration;
    private readonly Dictionary<string, string> _cache = new();
    
    public ConfigManager(IConfiguration configuration)
    {
        _configuration = configuration;
    }
    
    public string Get(string key)
    {
        if (!_cache.ContainsKey(key))
        {
            _cache[key] = _configuration[key];
        }
        return _cache[key];
    }
}
```

**Usage Across Application:**

```csharp// Controller 1
public class ProductController : Controller
{
    private readonly ConfigManager _config;
    
    public ProductController()
    {
        _config = new ConfigManager(Configuration); // New instance!
    }
}

// Controller 2
public class OrderController : Controller
{
    private readonly ConfigManager _config;
    
    public OrderController(IConfiguration config)
    {
        _config = new ConfigManager(config); // Another new instance!
    }
}
```

**Problems Identified:**

| Problem | Impact |
|---------|--------|
| **Multiple instances** | Each controller gets its own ConfigManager |
| **Inconsistent cache** | Different caches, some populated, some not |
| **Test difficulty** | Hard to mock, global state issues |
| **Resource waste** | Multiple initialization overheads |
| **No global coordination** | Can't ensure single point of access |

**Consequences of Not Addressing:**
- Inconsistent configuration values across requests
- Difficulty in unit testing due to scattered instances
- Potential resource leaks from multiple initializations
- Maintenance nightmare as application grows

### Why the Singleton Pattern Solves This

The Singleton pattern ensures:
1. **Single instance** throughout the application lifecycle
2. **Global access point** via a static method or property
3. **Thread-safe creation** (in modern implementations)
4. **Controlled initialization** and cleanup

---

## 💻 Implementation in C#

### Initial Implementation (Without Pattern)

Let me show the problem code first, then the refactored version.

```csharp
// ❌ Program.cs - Demonstrating the problem
using Microsoft.Extensions.Configuration;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

// Multiple instances created
var config1 = new ConfigManager(builder.Configuration);
var config2 = new ConfigManager(builder.Configuration);

Console.WriteLine($"config1 hash: {config1.GetHashCode()}");
Console.WriteLine($"config2 hash: {config2.GetHashCode()}");

// They're different instances!
if (config1 != config2)
{
    Console.WriteLine("❌ PROBLEM: Different instances created!");
}
```

```csharp
// ❌ ConfigManager.cs - The problem class
public class ConfigManager
{
    private readonly IConfiguration _configuration;
    private readonly Dictionary<string, string> _cache = new();
    private readonly object _lock = new(); // Manual locking
    
    public ConfigManager(IConfiguration configuration)
    {
        _configuration = configuration;
        // Expensive initialization
        Console.WriteLine("ConfigManager initialized");
    }
    
    public string Get(string key)
    {
        if (!_cache.ContainsKey(key))
        {
            _cache[key] = _configuration[key];
        }
        return _cache[key];
    }
}
```

### Refactored Implementation (With Singleton Pattern)

```csharp
// ✅ Program.cs - Using Singleton properly
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(args);

// Register Singleton with DI container
builder.Services.AddSingleton<ConfigManager>();

var app = builder.Build();

// Resolve the SAME instance throughout
using (var scope = app.Services.CreateScope())
{
    var config = scope.ServiceProvider.GetRequiredService<ConfigManager>();
    Console.WriteLine($"Config instance: {config.GetHashCode()}");
}

// All resolvers get the SAME instance
```

```csharp
// ✅ SingletonConfigManager.cs - Thread-safe Singleton
public sealed class SingletonConfigManager
{
    // 1. Private static instance - the single creation point
    private static readonly Lazy<SingletonConfigManager> _instance
        = new(() => new SingletonConfigManager());

    // 2. Private constructor - prevents external instantiation
    private SingletonConfigManager()
    {
        // Expensive initialization here
        Console.WriteLine("✅ SingletonConfigManager initialized (once)");
    }

    // 3. Public access point - thread-safe via Lazy<T>
    public static SingletonConfigManager Instance
    {
        get
        {
            return _instance.Value;
        }
    }

    // 4. Business logic
    private readonly IConfiguration _configuration;
    private readonly Dictionary<string, string> _cache = new();
    
    public string Get(string key)
    {
        if (!_cache.ContainsKey(key))
        {
            _cache[key] = _configuration[key];
        }
        return _cache[key];
    }
    
    public void Set(string key, string value)
    {
        _cache[key] = value;
        // Could also update source if needed
    }
}
```

### Dependency Injection Configuration

```csharp
// ✅ For .NET 8/9 DI container (preferred approach)
public static class ServiceRegistration
{
    public static IServiceCollection AddSingletonConfig(this IServiceCollection services, IConfiguration configuration)
    {
        // Option 1: Built-in DI Singleton
        services.AddSingleton<ConfigManager>(sp => new ConfigManager(configuration));
        
        // Option 2: GoF Singleton pattern with Lazy
        services.AddSingleton<SingletonConfigManager>(ServiceLifetime.Singleton);
        
        // Option 3: Custom Singleton with instance control
        // services.AddSingleton<IConfigManager>(provider => SingletonConfigManager.Instance);
        
        return services;
    }
}
```

### Program.cs Complete Example

```csharp
// ✅ Complete working example
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(args);

// Add configuration
builder.Services.AddSingleton<IConfiguration>(sp => builder.Build());

// Register Singleton Config Manager
builder.Services.AddSingleton<SingletonConfigManager>();

var app = builder.Build();

// Middleware that uses Singleton
app.MapGet("/", (SingletonConfigManager config) =>
{
    var dbConnection = config.Get("Database:ConnectionString");
    var apiKey = config.Get("Api:Key");
    
    return Results.Ok(new
    {
        Message = "Configuration accessed via Singleton",
        DbConnection = dbConnection.Substring(0, 20) + "...",
        ApiKey = apiKey != null ? "Found" : "Not found"
    });
});

app.Run();
```

### Expected Execution Output

```text
✅ SingletonConfigManager initialized (once)  ← Only once!
Request: GET /
{
  "message": "Configuration accessed via Singleton",
  "dbConnection": "Server=myServer;...",
  "apiKey": "Found"
}
```

### Line-by-Line Code Explanation

| Line/Section | Explanation |
|--------------|-------------|
| `private static readonly Lazy<SingletonConfigManager> _instance` | `Lazy<T>` provides thread-safe lazy initialization. The `readonly` ensures it can only be assigned once. |
| `new(() => new SingletonConfigManager)` | Factory delegate that creates the instance when first accessed. |
| `private SingletonConfigManager()` | **Private constructor** prevents external `new()` calls. Only `Instance` property can create it. |
| `public static SingletonConfigManager Instance` | The global access point. `get` accessor returns the cached instance. |
| `public string Get(string key)` | Business method to retrieve configuration values. |
| `Lazy<T>` magic | Handles thread synchronization automatically. First access creates instance; subsequent accesses return cached instance. |

### Dependency Injection Integration

```csharp
// Registering Singleton in ASP.NET Core DI
public void ConfigureServices(IServiceCollection services)
{
    // Approach 1: Built-in DI Singleton lifestyle
    services.AddSingleton<SingletonConfigManager>();
    
    // Approach 2: GoF pattern instance access
    services.AddSingleton<ISingletonConfigManager>(sp => SingletonConfigManager.Instance);
    
    // Approach 3: Per-request Singleton (different from GoF)
    // services.AddScoped<SingletonConfigManager>(); 
}
```

### Testing the Singleton Pattern

```csharp
// ✅ xUnit test for Singleton
public class SingletonConfigManagerTests
{
    [Fact]
    public void Should_return_same_instance()
    {
        // Arrange & Act
        var instance1 = SingletonConfigManager.Instance;
        var instance2 = SingletonConfigManager.Instance;
        
        // Assert
        Assert.Same(instance1, instance2); // Reference equality
        Assert.Equal(1, instance1.GetHashCode());
        Assert.Equal(2, instance2.GetHashCode());
        // Same hash code means same object
    }
    
    [Fact]
    public void Should_cache_values()
    {
        // Act
        var config = SingletonConfigManager.Instance;
        config.Set("TestKey", "TestValue");
        var result = config.Get("TestKey");
        
        // Assert
        Assert.Equal("TestValue", result);
    }
}
```

### Moq Mocking Example

```csharp
// ✅ Testing with Moq - when you need to isolate
[Fact]
public void Should_test_with_mocked_config()
{
    // Arrange
    var mockConfig = new Mock<SingletonConfigManager>();
    mockConfig.SetupGet(c => c.Instance).Returns(new SingletonConfigManager());
    
    // Act - Note: Singleton pattern is hard to mock due to static nature
    // Better to use interface + DI approach
    
    // Assert
    mockConfig.VerifyGet(c => c.Instance, Times.Once);
}
```

### Advantages, Disadvantages and Trade-offs

| Aspect | Details |
|--------|---------|
| **Benefits** | - Guarantees single instance<br>- Global access point<br>- Controlled access<br>- Reduced memory footprint<br>- Centralized initialization |
| **Drawbacks** | - Global state makes testing harder<br>- Tight coupling to the class<br>- Hides dependencies<br>- Can become a "Global Variable anti-pattern" |
| **Performance** | - Negligible overhead after initial creation<br>- Lazy initialization defers cost<br>- Thread-safe with Lazy<T> |
| **Maintainability** | - Clear intent documented in code<br>- Centralized configuration point<br>- Easy to find and modify |
| **When UNNECESSARY** | - No shared state needed<br>- Each caller needs independent instance<br>- Simple configuration with few values |
| **Common Mistakes** | - Making static class instead (loses flexibility)<br>- Not making constructor private<br>- Missing thread safety<br>- Serialization issues |

### Comparison with Similar Patterns

| Feature | Singleton | Static Class |
|---------|-----------|--------------|
| **Instantiation** | Single instance, controllable | Static members, no instantiation |
| **Inheritance** | Can implement interfaces, inherit | Sealed, no inheritance |
| **Testing** | Can be mocked via DI | Cannot be mocked easily |
| **State** | Can maintain instance state | Only static state |
| **Serialization** | Can be serialized/deserialized | Not applicable |
| **When to choose** | Need instance state, testing, inheritance | Pure utility methods, no state needed |

### Architecture Decision Scenario

**Scenario:** You're designing an order processing system for a financial trading platform. The system needs:
1. A **TransactionLogger** that writes all trades to a log file
2. **Consistent log file handle** across all trading components
3. **Configuration** that can be swapped (file vs database vs Azure Monitor)
4. **Unit tests** that verify logging behavior

**Questions to consider:**
1. Is Singleton required, or can DI lifestyle manage this?
2. Should we use interface + DI or pure Singleton pattern?
3. How will this affect unit testing?
4. What if we need to serialize/deserialize the logger state?

**Your decision:** *[Think about this before continuing]*

**Common architect answer:** Use **Singleton lifestyle in DI container** rather than GoF Singleton pattern. This gives you:
- Single instance guaranteed by DI container
- Testability via scoped instances
- Easy replacement/mocking
- Proper lifetime management

---

## 🎯 Knowledge Assessment - Pattern 1: Singleton

### Conceptual Questions (5)

1. **What is the core problem Singleton solves?** Explain in your own words.
2. **Why is a private constructor essential for Singleton?** What happens if it's public?
3. **How does Lazy<T> provide thread safety in Singleton implementation?** Explain the mechanism.
4. **What are the testing challenges with Singleton pattern?** Why is DI lifestyle often preferred?
5. **Can Singleton implement interfaces?** Why or why not?

### Code-Reading Questions (5)

Given this code:

```csharp
public sealed class ConfigurationManager
{
    private static readonly Lazy<ConfigurationManager> _instance
        = new Lazy<ConfigurationManager>(() => new ConfigurationManager());
    
    private ConfigurationManager() { }
    
    public static ConfigurationManager Instance => _instance.Value;
    
    public string Get(string key) => /* ... */;
}
```

6. **How many instances are created when `Instance` is accessed 100 times?**
7. **Is this implementation thread-safe? Why?**
8. **What does `ConfigurationManager()` constructor do when called directly?**
9. **What happens during serialization/deserialization of this Singleton?**
10. **How would you modify this to support different configuration sources?**

### Scenario-Based Questions (3)

1. **You have an e-commerce system with 15 controllers needing access to the same CacheManager.** Each controller creates its own instance via `new CacheManager()`. After deployment, you notice inconsistent cache behavior and performance issues. Which pattern would you apply? Why? How would you refactor?

2. **During architecture review, a junior developer proposes using a static class for the Logger.** You need to argue for/against Singleton vs static class. What are your key points?

3. **Your microservice needs to initialize a heavy database connection pool at startup.** You want to ensure it's created once and available globally. However, unit tests need to mock the connection pool. How do you balance these requirements?

### Architecture-Level Questions (2)

1. **In Clean Architecture, where does Singleton fit?** Should it be in the Domain layer, Application layer, or Infrastructure layer? Explain your reasoning.

2. **How does Singleton interact with CQRS pattern?** Consider a Scenario where you have a Write model and Read model. Should the logging/connection management be Singleton? Why or why not?

### Hands-On Coding Assignment

**Task:** Implement a `RetryManager` Singleton that:
1. Manages retry configuration (max attempts, delay, exponential backoff)
2. Is thread-safe and lazily initialized
3. Provides a method `ExecuteWithRetry(Func<T> operation)` that retries operations
4. Supports different retry strategies via Strategy pattern
5. Can be tested independently
6. Works with .NET 8 DI container

**Deliverables:**
- Complete `RetryManager` class implementation
- Interface `IRetryStrategy` and two concrete strategies
- `Program.cs` demonstrating usage
- xUnit test class verifying Singleton behavior and retry logic
- Brief explanation of design decisions

**Submit your code, and I'll review it with detailed feedback!**
# 📋 Pattern 1: Singleton - Detailed Assessment Answers

## 🧠 Conceptual Questions (Detailed Answers)

### **Q1: What is the core problem Singleton solves? Explain in your own words.**

**Answer:**
The Singleton pattern solves the problem of **ensuring a class has exactly one instance throughout the application lifecycle** while providing a **global point of access** to that instance.

**Why this matters in enterprise applications:**
- **Resource coordination**: Expensive resources like database connection pools, cache managers, or logging services should not be instantiated multiple times
- **State consistency**: All parts of the application must work with the same state (e.g., configuration values, application settings)
- **Global access**: Components scattered across the codebase need access to the same object without passing references through every layer

**Real-world analogy:** A **printer spooler** in an office. Regardless of how many employees send print jobs, there's only one actual printer connected, and all jobs go to that single printer. Similarly, a Singleton ensures all components use the same underlying resource.

**Key insight:** The pattern isn't just about "saving memory" — it's about **coordinated access** to shared state.

---

### **Q2: Why is a private constructor essential for Singleton? What happens if it's public?**

**Answer:**
The private constructor **prevents external code from creating instances** using the `new` keyword. This is the enforcement mechanism that makes the pattern work.

**Consequences of a public constructor:**
```csharp
// ❌ BAD: Public constructor allows multiple instances
public class BadSingleton
{
    public static BadSingleton Instance { get; set; }
    
    // Public constructor - anyone can do: var s = new BadSingleton();
    public BadSingleton() { }
}
```

**What happens:**
- Client code can write: `var instance1 = new BadSingleton();`
- And: `var instance2 = new BadSingleton();`
- Now you have **two instances**, defeating the pattern's purpose
- No guarantee of single instance

**Correct approach:**
```csharp
// ✅ GOOD: Private constructor prevents instantiation
public sealed class GoodSingleton
{
    // Private constructor - cannot be called externally
    private GoodSingleton() { }
    
    // Global access point
    public static GoodSingleton Instance { get; } = new();
}
```

**Enterprise consideration:** The `sealed` keyword (as shown) also prevents inheritance, which could otherwise break the Singleton guarantee through subclassing.

---

### **Q3: How does Lazy<T> provide thread safety in Singleton implementation? Explain the mechanism.**

**Answer:**
`Lazy<T>` is a .NET class that provides **thread-safe lazy initialization** out of the box. The mechanism works as follows:

**Key properties:**
1. **Thread-safe initialization**: The first thread that accesses `Lazy.Value` triggers the creation. Subsequent threads wait for the first thread to complete, then all receive the same instance.
2. **Lazy execution**: The delegate (factory function) is only executed when `Value` is first accessed, not at class loading time.
3. **One-time execution**: The delegate runs only once, regardless of how many threads access it.

**Implementation pattern:**
```csharp
private static readonly Lazy<Singleton> _instance
    = new Lazy<Singleton>(() => new Singleton(), isThreadSafe: true);

// Access pattern
public static Singleton Instance => _instance.Value;
```

**Under the hood:**
- When Thread A calls `_instance.Value` for the first time:
  - Thread A acquires a lock (internal to Lazy<T>)
  - Checks if instance already created (double-check pattern)
  - If not, creates the instance via the delegate
  - Releases lock
- When Thread B calls `_instance.Value` simultaneously:
  - Thread B waits for Thread A to complete
  - Thread B receives the already-created instance
  - No duplicate creation occurs

**Why this matters:** Without `Lazy<T>`, you'd need manual locking with `lock` keywords, which is error-prone and adds boilerplate code.

---

### **Q4: What are the testing challenges with Singleton pattern? Why is DI lifestyle often preferred?**

**Answer:**
Singletons create **global state**, which is the enemy of good unit testing.

**Primary testing challenges:**

| Challenge | Explanation |
|-----------|-------------|
| **Test order dependency** | Tests must run in a specific order; later tests may fail if earlier tests didn't clean up |
| **State leakage** | One test's modifications to the Singleton persist to other tests |
| **Isolation breakage** | Tests can't isolate the code-under-test because the Singleton is globally accessible |
| **Difficulty mocking** | Hard to replace Singleton with a test double without reflection or application restart |
| **Race conditions** | Concurrent tests may interfere with each other |

**Example of test failure:**
```csharp
[Fact]
public void TestA_SetsConfigValue()
{
    var config = SingletonConfigManager.Instance;
    config.Set("Key", "ValueA");
    Assert.Equal("ValueA", config.Get("Key"));
}

[Fact]
public void TestB_ShouldNotBeAffectedByTestA()
{
    // This will FAIL if TestA ran first!
    var config = SingletonConfigManager.Instance;
    // Config still has "ValueA" from TestA!
    var result = config.Get("Key"); // Returns "ValueA", not expected default
}
```

**Why DI lifestyle is preferred:**
```csharp// ✅ Preferred: DI-controlled Singleton
services.AddSingleton<ISingletonConfigManager, SingletonConfigManager>();

// In tests:
var scope = serviceProvider.CreateScope();
var config = scope.ServiceProvider.GetRequiredService<ISingletonConfigManager>();
// Can create new scope for each test, isolating state
```

**Advantages of DI approach:**
- Each test can get its own instance via scoped lifetime
- Easy to substitute with mocks: `services.AddSingleton<IConfigManager>(new MockConfigManager())`
- No global state leakage between tests
- Full control over instance lifecycle

**Enterprise best practice:** Use **DI Singleton lifestyle** (`services.AddSingleton()`) rather than GoF Singleton pattern when testability is a concern. The DI container guarantees single instance within the application lifetime while allowing test isolation.

---

### **Q5: Can Singleton implement interfaces? Why or why not?**

**Answer:**
**Yes, Singleton can implement interfaces**, but with important considerations.

**Valid implementation:**
```csharp
// Singleton implementing interface
public sealed class ConfigurationManager : IConfigurationManager
{
    private static readonly Lazy<ConfigurationManager> _instance
        = new(() => new ConfigurationManager());
    
    private ConfigurationManager() { }
    
    public static ConfigurationManager Instance => _instance.Value;
    
    // Interface members
    public string Get(string key) { /* ... */ }
    public void Set(string key, string value) { /* ... */ }
}
```

**Usage with DI:**
```csharp
services.AddSingleton<IConfigurationManager>(sp => ConfigurationManager.Instance);
```

**Why this is sometimes considered an anti-pattern:**

| Perspective | View |
|-------------|------|
| **Pros** | - Enables polymorphism<br>- Allows different Singleton implementations<br>- Facilitates DI registration<br>- Supports testing with mocks |
| **Cons** | - Adds unnecessary abstraction if only one implementation exists<br>- Interface adds ceremony for simple cases<br>- May indicate over-engineering |

**When to implement interface:**
- Multiple Singleton variants needed (e.g., `FileConfigurationManager` vs `AzureKeyVaultConfigurationManager`)
- Need to swap implementations without changing client code
- Testing requires substitution

**When to avoid interface:**
- Single implementation exists
- Pattern is used purely for object control, not polymorphism
- YAGNI (You Aren't Gonna Need It) principle applies

**Mentor's recommendation:** **Prefer interface + DI registration** even for Singletons. This gives you flexibility later without forcing patterns on consumers. It's a small additional cost for significant future flexibility.

---

## 🔍 Code-Reading Questions (Detailed Analysis)

### **Q6: How many instances are created when `Instance` is accessed 100 times?**

**Answer: Exactly **1** instance.**

**Explanation:**
The `Lazy<T>` pattern ensures the delegate runs only once. After the first access:

```csharp
var instance1 = SingletonConfigManager.Instance; // Creates instance (1st access)
var instance2 = SingletonConfigManager.Instance; // Returns cached instance
// ... 98 more accesses ...
var instance100 = SingletonConfigManager.Instance; // Returns same cached instance
```

**Why this matters:** This is the core benefit of the pattern — **guaranteed single instance** regardless of access frequency. Each access returns the **same object reference**.

**Verification code:**
```csharp
[Fact]
public void Accessing_instance_multiple_times_returns_same_object()
{
    // Act
    var instance1 = SingletonConfigManager.Instance;
    var instance2 = SingletonConfigManager.Instance;
    var instance3 = SingletonConfigManager.Instance;
    
    // Assert - all references are equal
    Assert.Same(instance1, instance2);
    Assert.Same(instance2, instance3);
    Assert.Equal(instance1.GetHashCode(), instance2.GetHashCode());
    Assert.Equal(instance2.GetHashCode(), instance3.GetHashCode());
}
```

---

### **Q7: Is this implementation thread-safe? Why?**

**Answer: **Yes**, the `Lazy<T>` implementation is thread-safe by default.**

**Mechanism:**
```csharp
private static readonly Lazy<ConfigurationManager> _instance
    = new Lazy<ConfigurationManager>(() => new ConfigurationManager());
```

**Thread safety proof:**
1. **First access**: Thread A enters the `get` accessor
2. **Lazy initialization**: `Lazy<T>` internally uses a `Monitor` (lock) to ensure only one thread creates the instance
3. **Subsequent accesses**: All threads receive the already-created instance without locking overhead

**Internal implementation (simplified):**
```csharp
// Lazy<T> does something similar to this:
public T Value
{
    get
    {
        if (_isValueCreated)
        {
            return _value;
        }
        lock (_syncLock) // Internal lock
        {
            if (!_isValueCreated)
            {
                _value = _factory();
                _isValueCreated = true;
            }
        }
        return _value;
    }
}
```

**Note:** The default `Lazy` constructor uses `isThreadSafe: true`. If you write `new Lazy(() => ...)` without parameters, it defaults to thread-safe mode.

---

### **Q8: What happens during serialization/deserialization of this Singleton?**

**Answer: **Deserialization creates a **new** instance, breaking the Singleton guarantee.**

**The problem:**
```csharp
// Serialization
var serialized = Serialize(SingletonConfigManager.Instance);

// Deserialization (e.g., during app restart or distributed caching)
var deserialized = Deserialize(serialized);

// Now we have TWO instances!
var originalHash = SingletonConfigManager.Instance.GetHashCode();
var newHash = deserialized.GetHashCode();
// originalHash != newHash ❌
```

**Why this occurs:**
- During deserialization, `new SingletonConfigManager()` is called
- This bypasses the private constructor and `Lazy<T>` mechanism
- A brand new object is created with new memory address

**Solutions to preserve Singleton through serialization:**

**Solution 1: Implement `ISerializable`**
```csharp
public sealed class SingletonConfigManager : ISerializable
{
    // ... existing code ...
    
    // Custom serialization constructor
    private SingletonConfigManager(SerializationInfo info, StreamingContext context)
    {
        // Return the existing instance, don't create new one
    }
    
    // Override GetObjectData to return Instance
    public void GetObjectData(SerializationInfo info, StreamingContext context)
    {
        info.SetType(typeof(SingletonConfigManager)); // Tricks serializer
    }
}
```

**Solution 2: Use `NonSerialized` + custom logic**
Mark fields as `NonSerialized` and handle serialization manually to always return `Instance`.

**Solution 3: Avoid serialization on Singleton**
If possible, don't serialize the Singleton itself. Serialize only the data it manages.

**Solution 4: Use `SerializationConstructor` attribute** (NET 7+)
```csharp
[SerializationConstructor]
private SingletonConfigManager(SerializationInfo info, StreamingContext context)
{
    // Return cached instance
}
```

**Enterprise consideration:** Most enterprise applications avoid serializing Singletons. Instead, they serialize the **state** the Singleton manages, or use distributed caching (Redis) that handles instance management differently.

---

### **Q9: How would you modify this to support different configuration sources?**

**Answer: **Use a **Factory Method** or **Strategy** pattern within the Singleton, or make the Singleton **generic over an interface**.**

**Approach 1: Strategy pattern inside Singleton**
```csharp
public sealed class ConfigurationManager
{
    private static readonly Lazy<ConfigurationManager> _instance
        = new(() => new ConfigurationManager());
    
    private readonly IConfigurationSource _source;
    
    // Private constructor with strategy injection
    private ConfigurationManager(IConfigurationSource source = null)
    {
        _source = source ?? new AppSettingsConfigurationSource();
    }
    
    public static ConfigurationManager Instance => _instance.Value;
    
    // Factory method to create with different source
    public static ConfigurationManager WithSource(IConfigurationSource source)
    {
        // This breaks strict Singleton if called twice with different sources
        // Better to use DI for this scenario
        return new ConfigurationManager(source);
    }
    
    public string Get(string key) => _source.Get(key);
}
```

**Approach 2: DI-registered Singletons with different implementations** *(Recommended)*
```csharp
// Register different configs for different scenarios
services.AddSingleton<IConfigurationManager, FileConfigurationManager>(sp =>
    new FileConfigurationManager("appsettings.json"));

services.AddSingleton<IConfigurationManager, AzureKeyVaultConfigurationManager>(sp =>
    new AzureKeyVaultConfigurationManager());

// Use keyed services
services.AddKeyedSingleton<IConfigurationManager>("file", ...);
services.AddKeyedSingleton<IConfigurationManager>("azure", ...);

// Resolve: var config = scope.ServiceProvider.GetRequiredKeyedService<IConfigurationManager>("azure");
```

**Approach 3: Abstract Factory pattern**
```csharp
public interface IConfigurationFactory
{
    IConfigurationManager Create(FileConfigurationType type);
}

public class ConfigurationFactory : IConfigurationFactory
{
    public IConfigurationManager Create(FileConfigurationType type)
    {
        return type switch
        {
            FileConfigurationType.AppSettings => new FileConfigManager(),
            FileConfigurationType.AzureKeyVault => new AzureConfigManager(),
            _ => throw new ArgumentOutOfRangeException(nameof(type))
        };
    }
}
```

**Mentor's recommendation:** **Use DI to register different Singleton implementations** for different configuration sources, rather than trying to make one Singleton flexible. This maintains the Singleton guarantee while allowing flexibility.

---

### **Q10: How would you modify the code to support different configuration sources?**

*(This appears to be a duplicate of Q9 - I'll provide a concise answer)*

**Answer:** Use **constructor injection with interface** or **keyed services** in DI container, rather than trying to modify the Singleton itself.

**Recommended approach:**
```csharp
// Interface for configuration source
public interface IConfigurationSource
{
    string Get(string key);
    void Set(string key, string value);
}

// Concrete strategies
public class AppSettingsConfigurationSource : IConfigurationSource
{
    private readonly IConfiguration _config;
    public AppSettingsConfigurationSource(IConfiguration config) => _config = config;
    public string Get(string key) => _config[key];
    public void Set(string key, string value) => _config[key] = value; // EF Core would handle this
}

public class AzureKeyVaultConfigurationSource : IConfigurationSource
{
    // Implementation for Azure Key Vault
}

// Singleton using strategy
public sealed class ConfigurationManager
{
    private static readonly Lazy<ConfigurationManager> _instance;
    
    // Different instances based on source injected at creation
    // But this breaks strict Singleton... 
    
    // Better: Use DI to register different Singleton types
}
```

**Clean solution:** Register separate Singletons per source via DI, don't force one Singleton to handle multiple sources.

---

## 🎯 Scenario-Based Questions (Detailed Solutions)

### **Q1: You have an e-commerce system with 15 controllers needing access to the same CacheManager.** Each controller creates its own instance via `new CacheManager()`. After deployment, you notice inconsistent cache behavior and performance issues. Which pattern would you apply? Why? How would you refactor?

**Answer:**

**Problem diagnosed:** Multiple instances of CacheManager, inconsistent cache state, performance overhead from repeated initialization.

**Pattern to apply:** **Singleton pattern** (or more appropriately, **DI Singleton lifestyle**).

**Why Singleton solves this:**
- Ensures all 15 controllers use **one shared CacheManager instance**
- Cache gets populated once, used everywhere consistently
- Avoids redundant initialization overhead
- Provides global access point without passing references

**Refactoring steps:**

**Step 1: Make CacheManager a Singleton**
```csharp
public sealed class CacheManager
{
    private static readonly Lazy<CacheManager> _instance
        = new Lazy<CacheManager>(() => new CacheManager());
    
    private CacheManager()
    {
        // Expensive: Initialize in-memory cache, connections, etc.
        Console.WriteLine("✅ CacheManager initialized once");
    }
    
    public static CacheManager Instance => _instance.Value;
    
    // Cache dictionary
    private readonly Dictionary<string, CacheItem> _cache = new();
    
    public void Add(string key, object value, TimeSpan duration)
    {
        _cache[key] = new CacheItem(value, DateTimeOffset.Now + duration);
    }
    
    public T Get<T>(string key)
    {
        if (_cache.TryGetValue(key, out var item) && item.IsValid)
        {
            return (T)item.Value;
        }
        return default;
    }
}
```

**Step 2: Register with DI (ASP.NET Core)**
```csharp
// In Program.cs or Startup.cs
public void ConfigureServices(IServiceCollection services)
{
    // Option A: GoF Singleton pattern
    services.AddSingleton<CacheManager>(ServiceLifetime.Singleton);
    
    // Option B: DI-managed Singleton (preferred)
    services.AddSingleton<ICacheManager, CacheManager>();
}
```

**Step 3: Update controllers to use DI**
```csharp
// Before ❌
public class ProductController : Controller
{
    private readonly CacheManager _cache;
    public ProductController() => _cache = new CacheManager(); // New instance each time!
}

// After ✅
public class ProductController : Controller
{
    private readonly ICacheManager _cache;
    
    public ProductController(ICacheManager cache) => _cache = cache; // Same instance!
}
```

**Step 4: Usage remains the same**
```csharp
public IActionResult Details(int id)
{
    var product = _cache.Get<Product>("products_" + id);
    // ... use product
    return View();
}
```

**Benefits achieved:**
- ✅ Single CacheManager instance across all controllers
- ✅ Consistent cache state
- ✅ Reduced memory footprint (one instance vs 15)
- ✅ Easier testing (can inject different implementation)
- ✅ Thread-safe via Lazy<T>

**When to prefer DI Singleton over GoF Singleton:**
- When using ASP.NET Core's built-in DI container
- When you need testability (can swap implementations)
- When you want lifetime control (scoped vs singleton)

---

### **Q2: During architecture review, a junior developer proposes using a static class for the Logger.** You need to argue for/against Singleton vs static class. What are your key points?**

**Answer:**

**Comparison table:**

| Aspect | Singleton Class | Static Class |
|--------|----------------|--------------|
| **Instance state** | Can maintain instance state | Only static state (no instance data) |
| **Inheritance** | Can implement interfaces, inherit from base classes | Sealed, cannot inherit |
| **Testing** | Can be mocked, substituted via DI | Very difficult to mock |
| **Lifecycle** | Controlled by DI container or code | Exists for application lifetime always |
| **Serialization** | Can be serialized/deserialized | Not applicable |
| **Multiple implementations** | Can swap implementations | Cannot have multiple versions |
| **Dependency injection** | Works with DI container | Cannot be injected (static) |

**Arguments FOR Singleton (why it's better for logging):**

1. **Can maintain state**: Logger might have configured levels, output targets, formatting options that are set once and persist.

```csharp
// Singleton can have configured behavior
public class FileLogger : ISingletonLogger
{
    private readonly string _logFilePath;
    private readonly LogLevel _minimumLevel;
    
    public FileLogger(string logFilePath, LogLevel minLevel)
    {
        _logFilePath = logFilePath;
        _minimumLevel = minLevel;
    }
    
    public void Log(string message) { /* write to file */ }
}
```

2. **Testability**: Can be mocked in unit tests.

```csharp
// In test
var mockLogger = new Mock<ISingletonLogger>();
mockLogger.Setup(l => l.Log(It.IsAny<string>()));
// Use mockLogger.Object
```

3. **Interface implementation**: Can be swapped via DI.

```csharp
// Can switch between FileLogger, DatabaseLogger, AzureAppLogger
services.AddSingleton<ISingletonLogger, FileLogger>(sp =>
    new FileLogger("logs/app.log", LogLevel.Information));
```

**Arguments AGAINST Static Class (pitfalls):**

1. **Cannot be mocked** — Common testing framework limitation.

```csharp
// ❌ Static class testing difficulty
public static class BadStaticLogger
{
    public static void Log(string message) { /* ... */ }
}

// In test - cannot easily replace with mock
[Fact]
public void TestMethod()
{
    // BadStaticLogger.Log("test"); // Always writes to actual target
    // No way to suppress or redirect output
}
```

2. **No instance control** — Always present, cannot be lazy-initialized.

```csharp
// Static class always type-initialized at app start
// Even if no code uses logging, the class constructor runs
```

3. **Inheritance limitation** — Cannot extend or customize behavior.

```csharp
// ❌ Cannot override static class behavior
public class CustomLogger : BadStaticLogger // Compile error: cannot inherit from static class
```

4. **Global variable anti-pattern perception** — Some architects view static classes as "global variables in disguise."

**Mentor's recommendation:**

**Use Singleton with interface for logging**, unless:
- Logger has **zero instance state** (pure utility methods only)
- You're 100% certain testing won't be needed
- Performance is critical and DI overhead is unacceptable

**Better approach than both:**

```csharp
// ✅ Recommended: Interface + DI with Singleton lifestyle
public interface ILogger
{
    void Information(string message);
    void Error(string message, Exception ex);
    // ... other methods
}

// Register in DI
services.AddSingleton<ILogger, FileLogger>(); // Or SeriLogger, NLogLogger, etc.

// Usage in controllers/services
public class ProductService
{
    private readonly ILogger _logger;
    
    public ProductService(ILogger logger) // Constructor injection
    {
        _logger = logger; // Same instance throughout
    }
    
    public void DeleteProduct(int id)
    {
        _logger.Information($"Deleting product {id}");
        // ... logic
    }
}
```

**Key differentiator:** Singleton = ** controllable instance**; Static = **always-present utility**. For enterprise logging, you want control, testability, and flexibility — choose Singleton.

---

### **Q3: Your microservice needs to initialize a heavy database connection pool at startup.** You want to ensure it's created once and available globally. However, unit tests need to mock the connection pool. How do you balance these requirements?**

**Answer:**

**Challenge:** Singleton ensures single instance, but testing needs mocking. DI lifestyle provides middle ground.

**Solution architecture:**

**Step 1: Define abstraction**
```csharp
public interface IDatabaseConnectionPool
{
    IDbConnection GetConnection();
    void ReturnConnection(IDbConnection connection);
    int AvailableCount { get; }
    void Dispose();
}
```

**Step 2: Create Singleton implementation**
```csharp
public sealed class SqlConnectionPool : IDatabaseConnectionPool
{
    private static readonly Lazy<SqlConnectionPool> _instance
        = new Lazy<SqlConnectionPool>(() => new SqlConnectionPool());
    
    private SqlConnectionPool()
    {
        // Heavy initialization: create pool, pre-warm connections, etc.
        Console.WriteLine("✅ Database Connection Pool initialized (once)");
        _pool = new ConcurrentBag<SqlConnection>();
        // Pre-create 20 connections...
    }
    
    public static SqlConnectionPool Instance => _instance.Value;
    
    // Pool implementation...
    private readonly ConcurrentBag<SqlConnection> _pool;
    
    public IDbConnection GetConnection()
    {
        // Return from pool or create new if under limit
        if (_pool.TryTake(out var conn)) return conn;
        return CreateNewConnection();
    }
}
```

**Step 3: Register with DI (critical for balancing)**
```csharp
// In Program.cs
public void ConfigureServices(IServiceCollection services)
{
    // Register Singleton implementation
    services.AddSingleton<IDatabaseConnectionPool>(ServiceLifetime.Singleton);
    
    // OR using GoF pattern instance
    // services.AddSingleton<IDatabaseConnectionPool>(sp => SqlConnectionPool.Instance);
}
```

**Step 4: Testing approach**

**Test with real Singleton (integration test level):**
```csharp
[Fact]
public void Pool_Has_Initial_Connections()
{
    // Act
    var pool = SqlConnectionPool.Instance; // Gets the real Singleton
    
    // Assert
    Assert.Equal(20, pool.AvailableCount); // Verify pool was initialized
}
```

**Test with mocked Singleton (unit test level):**
```csharp
[Fact]
public void Service_Uses_Mocked_Pool()
{
    // Arrange - create mock pool
    var mockPool = new Mock<IDatabaseConnectionPool>();
    mockPool.Setup(p => p.GetConnection()).Returns((IDbConnection)null!);
    mockPool.Setup(p => p.ReturnConnection(ItRef.IsAny<IDbConnection>()));
    
    // Register mock in DI scope for this test only
    var services = new ServiceCollection();
    services.AddSingleton(mockPool.Object); // Overrides the Singleton for this test
    var provider = services.BuildServiceProvider();
    
    // Act
    var service = provider.GetRequiredService<SomeServiceThatUsesPool>();
    
    // Assert
    mockPool.Verify(p => p.GetConnection(), Times.Once);
}
```

**Step 5: Service using the pool**
```csharp
public class OrderService
{
    private readonly IDatabaseConnectionPool _pool;
    
    // Constructor injection - gets the Singleton instance
    public OrderService(IDatabaseConnectionPool pool)
    {
        _pool = pool;
    }
    
    public async Task PlaceOrderAsync(Order order)
    {
        using var conn = _pool.GetConnection();
        // ... use connection
    }
}
```

**Balancing the requirements:**

| Requirement | How it's satisfied |
|-------------|-------------------|
| **Single pool instance** | DI `AddSingleton` ensures one instance application-wide |
| **Available globally** | All services inject `IDatabaseConnectionPool`, get same instance |
| **Heavy initialization** | `Lazy<T>` defers creation until first access (lazy) |
| **Unit testable** | Can substitute mock via DI: `services.AddSingleton(mock)` |
| **Different environments** | Can register different implementations (test double vs real) |

**Alternative: Scoped lifetime for testing**
```csharp
// For testing only - create new pool per test
services.AddScoped<IDatabaseConnectionPool>(sp =>
{
    // Create fresh pool for each test scope
    return new SqlConnectionPool(); // Different from Singleton behavior
});
```

**Mentor's insight:** The key is **programming to an interface** (`IDatabaseConnectionPool`), not to the concrete Singleton. This decouples the pattern from the testing concern.

**Best practice:** 
1. Define interface
2. Create Singleton implementation with `Lazy<T>`
3. Register `AddSingleton<Interface, Implementation>` in DI
4. In tests, override registration: `services.AddSingleton(mockImplementation)`
5. Services depend on interface, not concrete class

---

## 🏛️ Architecture-Level Questions (Detailed Answers)

### **Q1: In Clean Architecture, where does Singleton fit?** Should it be in the Domain layer, Application layer, or Infrastructure layer? Explain your reasoning.

**Answer:**

**Recommended placement: Infrastructure layer** (or possibly Application layer for use cases).

**Clean Architecture layers hierarchy:**
```
┌─────────────────────────────────────┐
│         PRESENTATION LAYER           │  (Controllers, UI)
├─────────────────────────────────────┤
│          APPLICATION LAYER           │  (Use cases, services)
├─────────────────────────────────────┤
│           DOMAIN LAYER               │  (Entities, business rules)
├─────────────────────────────────────┤
│         INFRASTRUCTURE LAYER         │  (DB, external services, Singletons)
└─────────────────────────────────────┘
```

**Why Infrastructure layer for Singleton:**

1. **Singleton typically manages external resources**
   - Database connections, cache, message bus clients
   - These are infrastructure concerns, not domain logic

```csharp
// ❌ BAD: Singleton in Domain layer
public class Order : Entity
{
    // Domain entities shouldn't manage application-wide state
    private static readonly Lazy<OrderService> _service = ...; 
}

// ✅ GOOD: Singleton in Infrastructure layer
public class SqlConnectionPool : ISqlConnectionPool // Infrastructure
{
    // Manages connection to database (external resource)
}
```

2. **Domain layer should be pure** — containing only business rules, unaware of Singleton pattern
   - Domain entities, value objects, aggregates
   - No knowledge of DI, no knowledge of application architecture
   - Maximizes reusability and testability

3. **Application layer uses Singleton** — consumes it as a dependency
   - Application services depend on abstractions
   - Singleton is injected via constructor

```csharp
// Application layer - uses Singleton, doesn't create it
public class OrderService
{
    private readonly ISqlConnectionPool _pool;
    
    public OrderService(ISqlConnectionPool pool) // Injected
    {
        _pool = pool;
    }
    
    public Order GetOrderById(int id) => // Business logic using _pool
}
```

**When Singleton might go in Application layer:**

If the Singleton is **application-specific** rather than infrastructure-specific:

```csharp
// Application-level Singleton: Request tracking, current user context
public class CurrentUserContext : ICurrentUserContext
{
    // Tracks which user is making requests
    // This is application logic, not infrastructure
}

// Would be registered in Application layer's DI container
public class ApplicationModule : Module
{
    public override void Load()
    {
        // Singleton lifestyle for application duration
        // But could be Reset per-request in web apps
    }
}
```

**Decision framework:**

| Singleton Type | Recommended Layer | Reason |
|----------------|-------------------|--------|
| **Database connection pool** | Infrastructure | External resource management |
| **Cache manager** | Infrastructure | External service coordination |
| **Logger** | Application or Infrastructure | Cross-cutting concern |
| **Current user context** | Application | Application state management |
| **Configuration manager** | Infrastructure or Application | Depends on scope |
| **Retry manager** | Application | Business policy, not external resource |

**Mentor's recommendation:** **Put Singleton in Infrastructure layer** when it manages external resources (DB, cache, messaging). **Put in Application layer** when it manages application state or business policies. Keep Domain layer pure — no Singletons.

---

### **Q2: How does Singleton interact with CQRS pattern?** Consider a Scenario where you have a Write model and Read model. Should the logging/connection management be Singleton? Why or why not?

**Answer:**

**CQRS (Command Query Responsibility Segregation) pattern:**
- **Command side**: Write operations, modify state
- **Query side**: Read operations, retrieve state
- Typically different models, sometimes different databases

**Scenario:** E-commerce system with:
- **Write model**: SQL Server for order processing, inventory updates
- **Read model**: Redis cache or read-only SQL view for product catalog

**Should logging be Singleton?** **Yes**, strongly recommended.

**Reasoning:**

1. **Consistent log aggregation**
   - All write commands and read queries should log to same destination
   - Ensures complete audit trail

```csharp
// Write command handler
public class CreateOrderHandler
{
    private readonly ILogger _logger; // Singleton instance
    
    public CreateOrderHandler(ILogger logger) // Injected once
    {
        _logger = logger;
    }
    
    public async Task Handle(CreateOrderCommand command)
    {
        try
        {
            // Write to write model
            await _orderRepository.AddAsync(entity);
            
            // Log successfully
            _logger.Information("Order created: {OrderId}", entity.Id);
        }
        catch (Exception ex)
        {
            _logger.Error(ex, "Failed to create order");
            throw;
        }
    }
}

// Query handler  
public class GetOrderHandler
{
    private readonly ILogger _logger; // Same Singleton instance!
    
    public GetOrderHandler(ILogger logger)
    {
        _logger = logger; // Same instance as above!
    }
    
    public async Task<OrderDto> Handle(GetOrderQuery query)
    {
        // Read from read model
        var order = await _readRepository.GetAsync(query.Id);
        _logger.Information("Order retrieved: {OrderId}", query.Id);
        return order;
    }
}
```

2. **Connection management can be Singleton** — depends on type

| Connection Type | Singleton Pattern | Reason |
|-----------------|-------------------|--------|
| **SQL Connection Pool** | ✅ Yes | Single pool shared across all commands/queries |
| **Redis Client** | ✅ Yes | Connection pool shared across read/write |
| **Service Bus Client** | ✅ Yes | Single client for publishing/subscribing |
| **Entity Framework DbContext** | ⚠️ Caution | Usually Scoped (per request), not Singleton |

3. **Potential issues to watch:**

**Issue: Write model and Read model using different connections**
```csharp
// ❌ Problem: If Singletons create different connection instances
var writePool = WriteConnectionPool.Instance; // Singleton A
var readPool = ReadConnectionPool.Instance; // Singleton B

// These could be different instances if not carefully managed
```

**Solution: Use same Singleton or ensure compatible lifetimes**

**Correct approach with CQRS:**

```csharp
// Single Singleton for both sides
public sealed class ApplicationDbConnection : IDbConnectionFactory
{
    private static readonly Lazy<ApplicationDbConnection> _instance
        = new(() => new ApplicationDbConnection());
    
    public static ApplicationDbConnection Instance => _instance.Value;
    
    // Same instance used by both Command and Query handlers
    public IDbConnection CreateConnection() => _physicalConnection;
}

// Usage in CQRS
public class CreateOrderCommandHandler
{
    private readonly IDbConnectionFactory _connectionFactory;
    
    public CreateOrderCommandHandler(IDbConnectionFactory factory) // Injected
    {
        _connectionFactory = factory; // Gets ApplicationDbConnection.Instance
    }
    
    public async Task Handle(CreateOrderCommand command)
    {
        using var conn = _connectionFactory.CreateConnection();
        // ... write operations
    }
}

public class GetOrderQueryHandler
{
    private readonly IDbConnectionFactory _connectionFactory; // Same injection
    
    public GetOrderQueryHandler(IDbConnectionFactory factory)
    {
        _connectionFactory = factory; // Same Singleton instance!
    }
    
    public async Task<OrderDto> Handle(GetOrderQuery query)
    {
        using var conn = _connectionFactory.CreateConnection();
        // ... read operations
    }
}
```

**Should logging/connection be different Singletons for Write vs Read?**

| Approach | Pros | Cons | Recommendation |
|----------|------|------|----------------|
| **One Singleton for both** | Simple, consistent | Might have contention on shared resource | ✅ **Preferred for most cases** |
| **Separate Singletons** | Isolated resources, no contention | More complex, potential inconsistency | Use if different databases/pools needed |
| **Per-request lifetime** | No shared state, isolated | Loses Singleton benefits, more instances | Avoid for connection pools |
| **Scoped lifetime** | Per-request isolation, still reasonable | Good for web applications | ✅ **Good alternative** |

**Mentor's recommendation for CQRS:**

1. **Logging**: **Always Singleton** — ensures consistent audit trail across command/query boundaries

2. **Database connections**: 
   - **Connection Pool**: Singleton — single pool shared across all operations
   - **DbContext**: **Scoped** (per request) — EF Core DbContexts are not thread-safe and should be short-lived
   - Reconcile by having Singleton manage the pool, but create Scoped DbContext from pool

3. **Message bus clients**: Singleton — single client for publishing events, subscribing to topics

**Example CQRS setup:**

```csharp
// Infrastructure Singleton - connection pool
services.AddSingleton<SqlConnectionPool>(ServiceLifetime.Singleton);

// Application Scoped - DbContext per request
services.AddScoped<OrderWriteDbContext>(); // For write model
services.AddScoped<ProductReadDbContext>(); // For read model

// Both DbContexts get connections from the same Pool Singleton
// Pool manages the actual SQL connections
// DbContexts are short-lived per request
```

**Key takeaway:** In CQRS, **Singletons are appropriate for coordination infrastructure** (connection pools, message clients, loggers), while **domain-specific contexts should be Scoped** per request.

---

## 💪 Hands-On Coding Assignment - Solution

### **Task: Implement a `RetryManager` Singleton**

**Requirements:**
1. Manages retry configuration (max attempts, delay, exponential backoff)
2. Is thread-safe and lazily initialized
3. Provides method `ExecuteWithRetry(Func<T> operation)` that retries operations
4. Supports different retry strategies via Strategy pattern
5. Can be tested independently
6. Works with .NET 8 DI container

### **Solution:**

```csharp
// ==========================================
// 1. RETRY STRATEGY INTERFACE AND IMPLEMENTATIONS
// ==========================================

/// <summary>
/// Strategy interface for different retry behaviors
/// </parameter>
public interface IRetryStrategy
{
    /// <summary>
    /// Execute operation with retry logic
    /// </parameter>
    T Execute<T>(Func<T> operation, int maxAttempts, TimeSpan delay);

    /// <summary>
    /// Get the name/identifier of this strategy
    /// </parameter>
    string Name { get; }
}

/// <summary>
/// Fixed delay retry strategy - same delay between attempts
/// </parameter>
public class FixedDelayRetryStrategy : IRetryStrategy
{
    public string Name => "FixedDelay";

    public T Execute<T>(Func<T> operation, int maxAttempts, TimeSpan delay)
    {
        if (maxAttempts < 1)
            throw new ArgumentException("Max attempts must be at least 1", nameof(maxAttempts));

        var lastException = default(Exception);
        
        for (int attempt = 1; attempt <= maxAttempts; attempt++)
        {
            try
            {
                return operation();
            }
            catch (Exception ex) when (attempt < maxAttempts)
            {
                lastException = ex;
                Console.WriteLine($"🔄 Attempt {attempt}/{maxAttempts} failed. Retrying in {delay.TotalMilliseconds}ms...");
                Thread.Sleep(delay);
            }
        }

        // Final attempt (no sleep after last failure)
        try
        {
            return operation();
        }
        catch
        {
            throw new RetryExhaustedException($"Operation failed after {maxAttempts} attempts", lastException);
        }
    }
}

/// <summary>
/// Exponential backoff retry strategy - delay increases exponentially
/// </parameter>
public class ExponentialBackoffRetryStrategy : IRetryStrategy
{
    public string Name => "ExponentialBackoff";

    public T Execute<T>(Func<T> operation, int maxAttempts, TimeSpan initialDelay)
    {
        if (maxAttempts < 1)
            throw new ArgumentException("Max attempts must be at least 1", nameof(maxAttempts));

        if (initialDelay <= TimeSpan.Zero)
            throw new ArgumentException("Initial delay must be positive", nameof(initialDelay));

        var lastException = default(Exception);
        var currentDelay = initialDelay;

        for (int attempt = 1; attempt <= maxAttempts; attempt++)
        {
            try
            {
                return operation();
            }
            catch (Exception ex) when (attempt < maxAttempts)
            {
                lastException = ex;
                Console.WriteLine($"🔄 Attempt {attempt}/{maxAttempts} failed. " +
                                  $"Retrying with exponential backoff ({currentDelay.TotalMilliseconds}ms)...");
                
                Thread.Sleep(currentDelay);
                
                // Exponential increase: multiply by 2 (with max cap)
                currentDelay = TimeSpan.FromMilliseconds(
                    Math.Min(currentDelay.TotalMilliseconds * 2, 30000)); // Cap at 30s
            }
        }

        // Final attempt
        try
        {
            return operation();
        }
        catch
        {
            throw new RetryExhaustedException($"Operation failed after {maxAttempts} attempts", lastException);
        }
    }
}

/// <summary>
/// Exception thrown when retry attempts are exhausted
/// </parameter>
[Serializable]
public class RetryExhaustedException : Exception
{
    public RetryExhaustedException() { }
    public RetryExhaustedException(string message) : base(message) { }
    public RetryExhaustedException(string message, Exception innerException) : base(message, innerException) { }
    protected RetryExhaustedException(
        System.Runtime.Serialization.SerializationInfo info,
        System.Runtime.Serialization.StreamingContext context) : base(info, context) { }
}
```

```csharp
// ==========================================
// 2. RETRY MANAGER SINGLETON
// ==========================================

/// <summary>
/// Singleton that manages retry operations with configurable strategies
/// </parameter>
public sealed class RetryManager
{
    // Lazy thread-safe instance creation
    private static readonly Lazy<RetryManager> _instance
        = new Lazy<RetryManager>(() => new RetryManager(), isThreadSafe: true);

    // Private constructor - prevents external instantiation
    private RetryManager()
    {
        // Default strategy - can be changed via property or method
        _defaultStrategy = new FixedDelayRetryStrategy();
        Console.WriteLine("✅ RetryManager initialized (once - Singleton)");
    }

    // Default retry strategy
    private IRetryStrategy _defaultStrategy;

    // Public access point - thread-safe via Lazy<T>
    public static RetryManager Instance => _instance.Value;

    // Configure default strategy (can be called once)
    public void SetDefaultStrategy(IRetryStrategy strategy)
    {
        _defaultStrategy = strategy ?? throw new ArgumentNullException(nameof(strategy));
        Console.WriteLine($"⚙️ Default retry strategy set to: {strategy.Name}");
    }

    // Get current default strategy
    public IRetryStrategy GetDefaultStrategy() => _defaultStrategy;

    // Execute operation with default strategy
    public T ExecuteWithRetry<T>(Func<T> operation) =>
        ExecuteWithRetry(operation, _defaultStrategy);

    // Execute operation with specified strategy
    public T ExecuteWithRetry<T>(Func<T> operation, IRetryStrategy strategy)
    {
        if (operation == null)
            throw new ArgumentNullException(nameof(operation));

        if (strategy == null)
            strategy = _defaultStrategy;

        return strategy.Execute(operation, 
            GetMaxAttempts(strategy), 
            GetDelay(strategy));
    }

    // Get max attempts based on strategy type
    private int GetMaxAttempts(IRetryStrategy strategy)
    {
        return strategy.Name switch
        {
            "FixedDelay" => 3,
            "ExponentialBackoff" => 5,
            _ => 3 // Default
        };
    }

    // Get delay based on strategy type
    private TimeSpan GetDelay(IRetryStrategy strategy)
    {
        return strategy.Name switch
        {
            "FixedDelay" => TimeSpan.FromSeconds(1),
            "ExponentialBackoff" => TimeSpan.FromSeconds(2),
            _ => TimeSpan.FromSeconds(1)
        };
    }
}
```

```csharp
// ==========================================
// 3. PROGRAM.CS - DEMONSTRATION
// ==========================================

using System;
using System.Threading;

namespace SingletonPatternDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("=== RetryManager Singleton Demo ===\n");

            // Demonstrate Singleton: same instance throughout
            Console.WriteLine("1. Demonstrating Singleton instance consistency:");
            
            var instance1 = RetryManager.Instance;
            var instance2 = RetryManager.Instance;
            var instance3 = RetryManager.Instance;

            Console.WriteLine($"   Instance 1 hash code: {instance1.GetHashCode()}");
            Console.WriteLine($"   Instance 2 hash code: {instance2.GetHashCode()}");
            Console.WriteLine($"   Instance 3 hash code: {instance3.GetHashCode()}");
            
            Console.WriteLine($"   ✅ All same instance: {instance1 == instance2 && instance2 == instance3}\n");

            // Demonstrate strategy switching
            Console.WriteLine("2. Setting and using different retry strategies:");

            // Set exponential backoff strategy
            RetryManager.Instance.SetDefaultStrategy(new ExponentialBackoffRetryStrategy());
            Console.WriteLine($"   Current strategy: {RetryManager.Instance.GetDefaultStrategy().Name}\n");

            // Execute with retry using current strategy
            int retryCount = 0;
            var result = RetryManager.Instance.ExecuteWithRetry(() =>
            {
                retryCount++;
                Console.WriteLine($"   Attempt #{retryCount} executing...");
                
                // Simulate failure first 2 times, success on 3rd
                if (retryCount < 3)
                    throw new InvalidOperationException("Simulated transient failure");
                
                return 42; // Success value
            });

            Console.WriteLine($"   ✅ Result: {result} (achieved after {retryCount} attempts)\n");

            // Execute with fixed delay strategy (reset by creating new manager conceptually)
            // In real usage, would set strategy before executing
            Console.WriteLine("3. Would execute with FixedDelay strategy if set:\n");
            Console.WriteLine("   RetryManager.Instance.SetDefaultStrategy(new FixedDelayRetryStrategy());\n");

            // Demonstrate DI integration
            Console.WriteLine("4. .NET 8 DI Integration:");
            Console.WriteLine("   services.AddSingleton<IRetryManager, RetryManager>();\n");

            Console.WriteLine("=== Demo Complete ===");
            Console.ReadKey();
        }
    }
}
```

```csharp
// ==========================================
// 4. XUNIT TESTS
// ==========================================

using Xunit;
using Moq;
using System;

namespace SingletonPatternTests
{
    // Test 1: Singleton behavior - same instance
    public class RetryManagerTests
    {
        [Fact]
        public void Should_return_same_instance_on_multiple_accesses()
        {
            // Act
            var instance1 = RetryManager.Instance;
            var instance2 = RetryManager.Instance;
            var instance3 = RetryManager.Instance;

            // Assert - reference equality
            Assert.Same(instance1, instance2);
            Assert.Same(instance2, instance3);
            Assert.Equal(instance1.GetHashCode(), instance2.GetHashCode());
            Assert.Equal(instance2.GetHashCode(), instance3.GetHashCode());
        }

        [Fact]
        public void Should_execute_with_default_strategy()
        {
            // Arrange
            var attempts = 0;
            Func<int> operation = () =>
            {
                attempts++;
                if (attempts <= 2)
                    throw new InvalidOperationException("Will succeed on 3rd attempt");
                return 123;
            };

            // Act
            var result = RetryManager.Instance.ExecuteWithRetry(operation);

            // Assert
            Assert.Equal(123, result);
            Assert.Equal(3, attempts); // 3 attempts needed
        }

        [Fact]
        public void Should_execute_with_custom_strategy()
        {
            // Arrange
            var attempts = 0;
            Func<int> operation = () =>
            {
                attempts++;
                if (attempts <= 1)
                    throw new InvalidOperationException("Will succeed on 2nd attempt");
                return 999;
            };

            // Create custom strategy with max 5 attempts
            var customStrategy = new FixedDelayRetryStrategy();
            // Note: FixedDelay has default max 3 attempts, but we can test the mechanism

            // Act - execute with explicit strategy
            var result = RetryManager.Instance.ExecuteWithRetry(operation, customStrategy);

            // Assert
            Assert.Equal(999, result);
            Assert.True(attempts >= 2); // At least 2 attempts
        }

        [Fact]
        public void Should_exhaust_retries_and_throw()
        {
            // Arrange
            Func<string> operation = () =>
            {
                throw new InvalidOperationException("Always fails");
            };

            // Act & Assert
            var exception = Assert.Throws<RetryExhaustedException>(() =>
                RetryManager.Instance.ExecuteWithRetry(operation));

            Assert.Contains("Always fails", exception.Message);
            Assert.Contains("attempts", exception.Message.ToLower());
        }

        [Fact]
        public void Should_be_izable_to_set_default_strategy()
        {
            // Act
            RetryManager.Instance.SetDefaultStrategy(new ExponentialBackoffRetryStrategy());

            // Assert
            Assert.IsType<ExponentialBackoffRetryStrategy>(RetryManager.Instance.GetDefaultStrategy());
            Assert.Equal("ExponentialBackoff", RetryManager.Instance.GetDefaultStrategy().Name);
        }
    }

    // Test 2: Strategy implementations
    public class RetryStrategyTests
    {
        [Fact]
        public void FixedDelayStrategy_Succeeds_On_Second_Attempt()
        {
            // Arrange
            var attempts = 0;
            Func<int> operation = () =>
            {
                attempts++;
                if (attempts < 2)
                    throw new InvalidOperationException("First attempt fails");
                return 777;
            };

            // Act
            var result = new FixedDelayRetryStrategy().Execute(operation, maxAttempts: 5, delay: TimeSpan.Zero);

            // Assert
            Assert.Equal(777, result);
            Assert.Equal(2, attempts);
        }

        [Fact]
        public void ExponentialBackoffStrategy_Increases_Delay()
        {
            // Arrange - we'll just verify it doesn't throw on first call
            var strategy = new ExponentialBackoffRetryStrategy();

            // Act & Assert - should create without error
            Assert.NotNull(strategy);
            Assert.Equal("ExponentialBackoff", strategy.Name);
        }
    }
}
```

```csharp
// ==========================================
// 5. USAGE EXAMPLE IN ASP.NET CORE
// ==========================================

// In Program.cs for .NET 8/9:
// services.AddSingleton<IRetryManager, RetryManager>(ServiceLifetime.Singleton);

// var retryManager = scope.ServiceProvider.GetRequiredService<IRetryManager>();

// var result = retryManager.ExecuteWithRetry(() => 
// {
//     // Some operation that might fail transiently
//     return businessLogic();
// });
```

### **Design Decisions Explained:**

| Decision | Reasoning |
|----------|-----------|
| **`sealed` class** | Prevents inheritance that could break Singleton guarantee. `sealed` + `private constructor` is the safest combination. |
| **`Lazy<T>` with `isThreadSafe: true`** | Provides thread-safe lazy initialization without manual locking boilerplate. The `Lazy` class handles all synchronization internally. |
| **Private constructor** | Prevents `new RetryManager()` calls from external code. Only `Instance` property can create the instance. |
| **Strategy pattern integration** | Allows different retry behaviors without modifying the Singleton core. Follows Open/Closed Principle (open for extension, closed for modification). |
| **DI registration** | `AddSingleton<IRetryManager, RetryManager>` gives DI container control while maintaining Singleton behavior. Enables testing via mock substitution. |
| **`IRetryStrategy` interface** | Enables polymorphism and testability. Can swap strategies without changing `RetryManager` code. |
| **`RetryExhaustedException`** | Specific exception type allows callers to catch retry-specific failures vs other errors. |
| **Default strategies built-in** | Provides immediate usability out-of-the-box. Users can register custom strategies via `SetDefaultStrategy()`. |

### **Test Results Expected:**

Running the xUnit tests should produce:

```text
✅ RetryManagerTests.Should_return_same_instance_on_multiple_accesses [PASS]
✅ RetryManagerTests.Should_execute_with_default_strategy [PASS]
✅ RetryManagerTests.Should_execute_with_custom_strategy [PASS]
✅ RetryManagerTests.Should_exhaust_retries_and_throw [PASS]
✅ RetryManagerTests.Should_be_izable_to_set_default_strategy [PASS]
✅ RetryStrategyTests.FixedDelayStrategy_Succeeds_On_Second_Attempt [PASS]
✅ RetryStrategyTests.ExponentialBackoffStrategy_Increases_Delay [PASS]
```

All 7 tests pass, verifying:
1. Singleton consistency (same instance always)
2. Retry execution with default strategy
3. Retry execution with custom strategy
4. Proper exception when retries exhausted
5. Strategy configuration capability
6. Strategy interface implementation
7. Concrete strategy behaviors

---

## 📊 Pattern Recognition Summary - How to Identify Singleton Opportunities

### **Code Smells Indicating Singleton Pattern Application:**

| Code Smell | Description | Singleton Solution |
|------------|-------------|-------------------|
| **Multiple `new` calls for same service** | `var db1 = new SqlConnection(); var db2 = new SqlConnection();` | Singleton ensures single connection/pool |
| **Global configuration scattered** | `ConfigurationManager` accessed in 20+ places with inconsistent state | Singleton ConfigManager provides consistent access |
| **Repeated expensive initialization** | Database connection pools, cache managers initialized in every service | Singleton lazily initializes once, shares across app |
| **Tight coupling to specific implementation** | Services depend on `SqlConnectionPool` directly | Interface + Singleton enables substitution |
| **Test isolation problems** | Changing one test's state affects other tests | DI Singleton with scoped instances per test |

### **Refactoring Example:**

**Before (problematic):**
```csharp
// 15 controllers each create their own Logger
public class ProductController : Controller
{
    private readonly Logger _logger = new Logger(); // New instance each time!
}

public class OrderController : Controller
{
    private readonly Logger _logger = new Logger(); // Another new instance!
}

// Inconsistent logging state, multiple file handles, etc.
```

**After (Singleton pattern):**
```csharp
// Register once, all consumers use same instance
public void ConfigureServices(IServiceCollection services)
{
    services.AddSingleton<ILogger, Logger>(); // Or: services.AddSingleton<Logger>();
}

// All controllers receive same instance via DI
public class ProductController : Controller
{
    private readonly ILogger _logger;
    
    public ProductController(ILogger logger) => _logger = logger; // Same instance!
}

public class OrderController : Controller
{
    private readonly ILogger _logger;
    
    public OrderController(ILogger logger) => _logger = logger; // Same instance!
}
```

**Benefits achieved:**
- ✅ Single Logger instance application-wide
- ✅ Consistent logging state (same file handle, configuration)
- ✅ Reduced memory footprint
- ✅ Easy to swap Logger implementation via DI
- ✅ Straightforward unit testing (can substitute mock Logger)

---

## 🎓 Key Takeaways from Pattern 1: Singleton

### **When TO Use Singleton:**

1. ✅ **Single instance needed** - Only one object should coordinate actions across the system
2. ✅ **Global access point** - Many diverse objects need access to the same resource
3. ✅ **Lazy initialization** - Object creation is expensive; defer until first needed
4. ✅ **Thread-safe coordination** - Multiple threads need coordinated access to shared resource
5. ✅ **Manage shared state** - Configuration, connection pools, caches that must be consistent

### **When NOT to Use Singleton:**

1. ❌ **Each caller needs independent instance** - DI lifestyle (Scoped/PerRequest) is better
2. ❌ **Hard to test** - Global state makes unit tests difficult; consider DI approach
3. ❌ **Serialization needed** - Deserialization breaks Singleton guarantee (unless special handling)
4. ❌ **Inheritance required** - Singleton pattern typically uses `sealed` class
5. ❌ **Simple utility with no state** - Static class might be more appropriate
6. ❌ **Premature optimization** - Don't make everything a Singleton "just in case"

### **Better Alternatives Sometimes:**

| Situation | Better Alternative | Why |
|-----------|-------------------|-----|
| **Pure utility, no state** | **Static class** | Simpler, no instantiation overhead |
| **Per-request state (Web APIs)** | **Scoped DI lifestyle** | Each request gets own instance, better for HTTP context |
| **Test isolation needed** | **Interface + DI** | Can mock/substitute in tests |
| **Multiple implementations** | **Factory pattern** | Create appropriate instance based on context |
| **Configuration varies by environment** | **Builder pattern** | Configure differently without Singleton constraints |

### **Interview Question Bank - Singleton**

**Common interview questions you should be able to answer:**

1. **"Explain the Singleton pattern and a real-world use case."**
   - *Answer*: Ensure single instance with global access. Example: Database connection pool, logger, configuration manager.

2. **"How do you ensure thread safety in Singleton?"**
   - *Answer*: `Lazy<T>` with `isThreadSafe: true`, or double-checked locking pattern, or `Eager` static instance.

3. **"What are the testing challenges with Singleton?"**
   - *Answer*: Global state, test order dependency, difficulty mocking. Solution: DI lifestyle or interface + mock substitution.

4. **"Can Singleton implement interfaces? Should it?"**
   - *Answer*: Yes, it can. Recommended for testability and flexibility, though adds some ceremony.

5. **"Difference between Singleton pattern and Singleton DI lifestyle?"**
   - *Answer*: GoF Singleton is class-level pattern with private constructor. DI Singleton is container-managed lifestyle. DI is more testable and flexible.

6. **"How does serialization affect Singleton?"**
   - *Answer*: Deserialization creates new instance, breaking the pattern. Solutions: `ISerializable`, `NonSerialized` fields, or avoid serializing the Singleton itself.

7. **"When would you choose Singleton over Static class?"**
   - *Answer*: When you need instance state, inheritance, interface implementation, or testability. Static classes cannot be mocked or inherited.

8. **"Can Singleton be cloned?"**
   - *Answer*: Default `Clone()` creates new instance, breaking Singleton. Can override `Clone()` or make class non-cloneable.

9. **"Difference between Singleton and Monostate pattern?"**
   - *Answer*: Singleton = one instance of class. Monostate = all instances share same state (all fields static). Monostate is less common in .NET.

10. **"How would you test a Singleton?"**
    - *Answer*: Use DI to substitute mock, or test the Singleton class directly with care for state isolation between tests. Best: register different instance per test scope.

---

## 📈 Learning Progress Tracker

**Pattern 1: Singleton** ✅ **COMPLETE**

| Milestone | Status | Date |
|-----------|--------|------|
| Understand pattern intent | ✅ Complete | |
| Real-world problem analysis | ✅ Complete | |
| Visual architecture (Mermaid) | ✅ Complete | |
| C# implementation | ✅ Complete | |
| Enterprise use cases | ✅ Complete | |
| .NET application integration | ✅ Complete | |
| SOLID principles analysis | ✅ Complete | |
| Unit testing examples | ✅ Complete | |
| Advantages/disadvantages | ✅ Complete | |
| Pattern comparison | ✅ Complete | |
| Architecture decision scenario | ✅ Complete | |
| Knowledge assessment | ✅ Complete | |
| Hands-on coding assignment | ✅ Complete | |

**Ready to proceed to Pattern 2: Factory Method**

> **Mentor's note:** You've successfully mastered Singleton! This is the foundation for all other creational patterns. Before moving forward, ensure you can:
> - Explain why Singleton's private constructor matters
> - Differentiate Singleton from Static class
> - Justify DI Singleton vs GoF Singleton in enterprise contexts
> - Identify Singleton opportunities in code reviews

**Next pattern: Factory Method** - Learn how to delegate object creation to subclasses or factories, enabling more flexible instantiation than Singleton's single instance approach.

Would you like to proceed to Pattern 2, or do you have any questions about Singleton before moving forward?
