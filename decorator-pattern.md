# 🏫 Structural Pattern 4: Decorator

## Pattern Overview

| Property | Value |
|----------|-------|
| **Pattern Name** | Decorator |
| **Category** | Structural |
| **GoF Definition** | Attach additional responsibilities to an object dynamically. Decorators provide a flexible alternative to subclassing for extending functionality. |
| **Intent** | Add behavior to individual objects without affecting other objects of the same class; runtime extension of functionality. |
| **Core Problem** | How to add functionality to objects without permanent inheritance or modifying their source code. |
| **Key Principle** | **"Composition over Inheritance."** Behavior is added at runtime by wrapping objects with decorator classes. |

### UML Class Diagram

```mermaid
classDiagram
    class Component {
        +operation(): string
    }
    
    class ConcreteComponent {
        +operation(): string
    }
    
    class Decorator {
        +component: Component
        +operation(): string
    }
    
    class ConcreteDecoratorA {
        +operation(): string
    }
    
    class ConcreteDecoratorB {
        +operation(): string
    }
    
    Component <|-- ConcreteComponent
    Component <|-- Decorator
    Decorator ..|> ConcreteDecoratorA
    Decorator ..|> ConcreteDecoratorB
```

### Real-World Problem Scenario

**Scenario:** A logging system in an e-commerce platform needs to add flexible, composable logging behaviors (timestamp, correlation ID, request ID, performance monitoring) to API handlers. Different endpoints need different combinations of these behaviors, and new logging concerns may be added later without modifying existing handler code.

**Initial Implementation Without Pattern:**

```csharp
// ❌ Unmanaged logging – hardcoded, rigid
public class OrderService
{
    private readonly ILogger _logger;
    
    public OrderService(ILogger logger)
    {
        _logger = logger;
    }
    
    public IActionResult Create(OrderDto dto)
    {
        _logger.LogInformation("Order creation started");
        // ... business logic
        _logger.LogInformation("Order creation completed");
        return Results.Ok();
    }
}

// Multiple concrete logger classes needed for every combination:
// ConsoleLogger, TimestampLogger, CorrelationIdLogger, etc.
// Each combination requires a new class → explosion of types.
```

**Why Decorator Pattern Solves This**:

The Decorator pattern **adds responsibilities to objects dynamically** by wrapping them in decorator classes that implement the same interface. This allows **combinatorial behavior** without creating a class for every possible combination.

**Key Benefits**:
- ✅ Runtime composition of behaviors
- ✅ No subclass explosion
- ✅ Zero source-code changes to the wrapped object
- ✅ Testable via mocking the component interface
- ✅ Supports the **Single Responsibility Principle** – each decorator has one concern

---

## 🛠️ Understanding the Problem First

### Real‑World Enterprise Scenario: Request‑Level Enrichment Middleware

**Business Requirement**:
An ASP.NET Core Web API needs to enrich every outgoing HTTP response with:
- A **correlation ID** (for distributed tracing)
- **Execution‑time** metrics
- **Custom headers** (e.g., `X‑Rate‑Limit‑Remaining`)
- The combination of enrichments varies by endpoint: some need all three, some need only correlation ID, some need none.

**Initial Implementation Without Pattern**:

```csharp
// ❌ Middleware that hard‑codes all enrichments
public class ResponseEnrichmentMiddleware
{
    private readonly RequestDelegate _next;

    public ResponseEnforcementMiddleware(RequestDelegate next) => _next = next;

    public async Task InvokeAsync(HttpContext context)
    {
        var sw = Stopwatch.StartNew();
        await _next(context);
        sw.Stop();

        // Hard‑coded enrichment – cannot be selectively enabled/disabled
        context.Response.Headers["X-Correlation-Id"] = Guid.NewGuid().ToString();
        context.Response.Headers["X-Execution-Time"] = sw.ElapsedMilliseconds.ToString();
        context.Response.Headers["X-Rate-Limit-Remaining"] = "100";
    }
}
```

**Problems Identified**:

| Problem | Impact |
|---------|--------|
| **Rigid enrichment** – every endpoint gets all three enrichments, even if only one is needed. | Wasted bandwidth, increased payload size. |
| **No way to enable/disable enrichments per endpoint** | Tight coupling between enrichment logic and middleware. |
| **Hard to test** – middleware runs on every request; isolating the enrichment logic requires integration‑level tests. |
| **Violation of Single Responsibility** – the middleware both processes the request and enriches the response. |

**Why Decorator Pattern Solves This**:

The Decorator pattern lets us **wrap the response pipeline** with enrichment behavior **selectively**. Each enricher implements a common `IResponseEnricher` interface, and the middleware chain can be configured per endpoint to include only the desired decorators.

**Decorator vs. Inheritance**:
- **Inheritance**: Would require a new class for every combination of enrichments (e.g., `TimestampedCorrelatedRateLimitedHandler`, `JustCorrelatedHandler`, etc.).
- **Decorator**: One `IResponseEnricher` interface, multiple concrete decorators, and runtime selection of which to apply.

---

## 💻 Implementation in C#

### Initial Implementation (Without Pattern)

```csharp
// ❌ Program.cs – Demonstrating the problem
using Microsoft.Extensions.Divery;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddScoped<IResponseHandler, DefaultResponseHandler>();
var app = builder.Build();

app.MapGet("/orders", (IResponseHandler handler) =>
{
    // Handler must know all enrichment logic internally
    return Results.Ok(handler.Execute());
});

app.Run();
```

```csharp
// ❌ IResponseHandler interface
public interface IResponseHandler
{
    object Execute();
}

// ❌ DefaultResponseHandler – tries to do everything at once
public class DefaultResponseHandler : IResponseHandler
{
    public object Execute()
    {
        // Bloated method with all enrichment logic hard‑coded
        var result = new { Data = "Order data", CorrelationId = Guid.NewGuid(), Elapsed = 0 };
        return result;
    }
}
```

### Refactored Implementation (With Decorator Pattern)

**Step 1: Define the component interface**

```csharp
// ✅ IResponseHandler interface – the component target
public interface IResponseHandler
{
    object Execute();
}
```

**Step 2: Create the concrete component**

```csharp
// ✅ DefaultResponseHandler – the core object being decorated
public class DefaultResponseHandler : IResponseHandler
{
    public object Execute()
    {
        // Base business logic only
        return new { Data = "Order data" };
    }
}
```

**Step 3: Create the decorator base**

```csharp
// ✅ AbstractDecorator – provides a default implementation that delegates to the wrapped handler
public abstract class ResponseHandlerDecorator : IResponseHandler
{
    protected readonly IResponseHandler _inner;

    protected ResponseHandlerDecorator(IResponseHandler inner) => _inner = inner;

    public abstract object Execute();
}
```

**Step 4: Create concrete decorators**

```csharp
// ✅ ConcreteDecoratorA – adds correlation ID
public class CorrelationIdDecorator : ResponseHandlerDecorator
{
    private readonly IHttpContextAccessor _httpContext;

    public CorrelationIdDecorator(IResponseHandler inner, IHttpContextAccessor httpContext)
        : base(inner) => _httpContext = httpContext;

    public override object Execute()
    {
        var correlationId = Guid.NewGuid().ToString();
        var baseResult = _inner.Execute();
        // Anonymous type is fine for demo; in real code use a proper DTO or expand the model
        return new { CorrelationId = correlationId, Data = ((dynamic)baseResult).Data };
    }
}

// ✅ ConcreteDecoratorB – adds execution‑time
public class ExecutionTimeDecorator : ResponseHandlerDecorator
{
    public ExecutionTimeDecorator(IResponseHandler inner) : base(inner) { }

    public override object Execute()
    {
        var stopwatch = Stopwatch.StartNew();
        var baseResult = _inner.Execute();
        stopwatch.Stop();
        var obj = (dynamic)baseResult;
        obj.ElapsedMilliseconds = stopwatch.ElapsedMilliseconds;
        return obj;
    }
}

// ✅ ConcreteDecoratorC – adds custom header data
public class RateLimitDecorator : ResponseHandlerDecorator
{
    public RateLimitDecorator(IResponseHandler inner) : base(inner) { }

    public override object Execute()
    {
        var baseResult = _inner.Execute();
        var obj = (dynamic)baseResult;
        obj.RateLimitRemaining = 100;
        return obj;
    }
}
```

**Step 5: DI registration & middleware usage**

```csharp
// ✅ Program.cs – DI setup
var builder = WebApplication.CreateBuilder(builder);

builder.Services.AddScoped<IResponseHandler, DefaultResponseHandler>();
builder.Services.AddScoped<IHttpContextAccessor>();

// Decorators are stacked: decorator → inner handler → next decorator → final result
builder.Services.Decorate<IResponseHandler, CorrelationIdDecorator>();
builder.Services.Decorate<IResponseHandler, ExecutionTimeDecorator>();
builder.Services.Decorate<IResponseHandler, RateLimitDecorator>();

var app = builder.Build();

app.MapGet("/orders", (IResponseHandler handler) =>
{
    // Handler now automatically includes all stacked decorators
    return Results.Ok(handler.Execute());
});

app.Run();
```

### Dependency‑Injection Configuration (Stacking Decorators)

```csharp
// In .NET 8, Decorate() stacks automatically when multiple Decorate calls use the same service type.
// The order of Decorate calls determines the wrapping order (last‑registered runs first).
public void ConfigureServices(IServiceCollection services)
{
    // Base handler
    services.AddScoped<IResponseHandler, DefaultResponseHandler>();

    // Decorators – order matters: first registered = outermost wrapper
    services.Decorate<IResponseHandler, CorrelationIdDecorator>();
    services.Decorate<IResponseHandler, ExecutionTimeDecorator>();
    services.Decorate<IResponseHandler, RateLimitDecorator>();
}
```

### Program.cs Complete Example

```csharp
// ✅ Complete Decorator demonstration
using Microsoft.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(args);

// 1️⃣ Register the core handler
builder.Services.AddScoped<IResponseHandler, DefaultResponseHandler>();

// 2️⃣ Register cross‑cutting enrichments as decorators
builder.Services.AddScoped<IHttpContextAccessor>();
builder.Services.Decorate<IResponseHandler, CorrelationIdDecorator>();
builder.Services.Decorate<IResponseHandler, ExecutionTimeDecorator>();
builder.Services.Decorate<IResponseHandler, RateLimitDecorator>();

var app = builder.Build();

app.MapGet("/orders", (IResponseHandler handler) =>
{
    // All three enrichments are applied automatically via the decorator stack
    return Results.Ok(handler.Execute());
});

app.Run();
```

### Expected Execution Output

```text
🌐 Request: GET /orders
{
  "CorrelationId": "d4e5f6a7-b8c9-1d2e-3f4a-5b6c7d8e9f0a",
  "Data": "Order data",
  "ElapsedMilliseconds": 12,
  "RateLimitRemaining": 100
}
```

### Line‑by‑Line Code Explanation

| Section | Explanation |
|---------|-------------|
| `public interface IResponseHandler` | **Component interface** – the contract all handlers must satisfy. |
| `public abstract class ResponseHandlerDecorator : IResponseHandler` | **Decorator base** – holds a reference to the wrapped `IResponseHandler` and provides a skeletal implementation of `Execute()`. |
| `public override object Execute()` | **Concrete decorator** – each decorator overrides `Execute()`, calls `_inner.Execute()` for the core logic, and adds its own responsibility (correlation ID, timing, rate limit). |
| `services.Decorate<IResponseHandler, CorrelationIdDecorator>()` | **DI stacking** – each call wraps the current service. The order of `Decorate` calls determines the wrapping order (last‑registered = outermost). |
| `handler.Execute()` | **Client code** – completely unaware of decorators; just calls the interface method, and the decorator stack handles the rest. |

### Advantages, Disadvantages and Trade‑offs

| Aspect | Details |
|--------|---------|
| **Benefits** | - **Flexible composition** – add/remove responsibilities at runtime.<br>- **Open/Closed compliant** – add new decorators without touching existing code.<br>- **Single Responsibility** – each decorator handles one concern.<br>- **Testability** – decorators can be unit‑tested in isolation; the core handler can be tested without enrichment.<br>- **No source‑code changes** to the wrapped class. |
| **Drawbacks** | - **Debugging complexity** – call stacks become deeper; easier to trace with proper logging.<br>- **Performance overhead** – each decorator adds a method call; negligible for most APIs.<br>- **Interface stability** – the component interface must remain stable; adding new methods requires updating all decorators.<br>- **Decorator order matters** – the sequence of `Decorate` calls changes behavior; unclear ordering can cause bugs. |
| **Performance** | - Essentially one extra method call per decorator; negligible for HTTP‑level enrichments.<br>- In high‑throughput scenarios, consider compiling‑time code generation or source‑generation source‑generators as alternatives. |
| **When UNNECESSARY** | - The object already has a stable, small set of behaviors; inheritance may be simpler.<br>- The enrichment logic is always the same and never needs to be toggled per request. |
| **Common Mistakes** | - **Forgetting to call `_inner.Execute()`** – leads to missing the core logic.<br>- **Circular decoration** – registering the same type twice or creating cycles.<br>- **Not registering the base handler** before decorators; the DI container may throw. |

### Comparison with Similar Patterns

| Feature | Decorator | Adapter | Facade | Proxy |
|---------|-----------|---------|--------|-------|
| **GoF Pattern** | Decorator | Adapter | Facade | Proxy |
| **Intent** | Add responsibilities dynamically. | Make incompatible interfaces work together. | Provide a simplified interface to a subsystem. | Surrogate or placeholder for another object. |
| **What it wraps** | The same type it decorates (same interface). | Adaptee (different interface). | Subsystem classes (various interfaces). | Subject (same interface, additional control). |
| **Interface change** | No – preserves the component’s interface. | Yes – converts one interface to another. | Yes – hides subsystem complexity. | May expand, shrink, or keep the same interface. |
| **When to choose** | You need to add behavior to existing objects without subclassing. | You have a third‑party library with a mismatched interface. | You want to hide a complex subsystem behind a simple API. | You need lazy loading, access control, or logging around an object. |

**Decision guide**:
- **Decorator**: “I need to add behavior to an existing object without subclassing.”
- **Adapter**: “I have a third‑party class that doesn’t match my interface.”
- **Facade**: “I want to hide a complex subsystem behind a simple API.”
- **Proxy**: “I need to add control logic (caching, lazy loading, access checking) around an object.”

---

## 🎯 Knowledge Assessment - Pattern 4: Decorator

### Conceptual Questions (5)

1. **What is the core problem Decorator pattern solves?** Explain in your own words.
2. **How does Decorator differ from inheritance?** What problem does it specifically address?
3. **Why is Decorator considered a way to achieve the Open/Closed Principle?** Explain.
4. **How does Decorator support the Single Responsibility Principle?** Explain.
5. **When would you choose Decorator over Factory Method?** Provide a decision guideline.

### Code-Reading Questions (5)

Given this code:

```csharp
public interface IResponseHandler
{
    object Execute();
}

public abstract class ResponseHandlerDecorator : IResponseHandler
{
    protected readonly IResponseHandler _inner;
    protected ResponseHandlerDecorator(IResponseHandler inner) => _inner = inner;
    public abstract object Execute();
}

public class CorrelationIdDecorator : ResponseHandlerDecorator
{
    private readonly IHttpContextAccessor _httpContext;
    public CorrelationIdDecorator(IResponseHandler inner, IHttpContextAccessor httpContext)
        : base(inner) => _httpContext = httpContext;
    public override object Execute()
    {
        var correlationId = Guid.NewGuid().ToString();
        var baseResult = _inner.Execute();
        return new { CorrelationId = correlationId, Data = ((dynamic)baseResult).Data };
    }
}
```

6. **What does the `base(inner)` call in `CorrelationIdDecorator` constructor do?** 
7. **If I create a `CorrelationIdDecorator(new DefaultResponseHandler())` and call `Execute()`, what gets returned?** 
8. **Could I stack three decorators on top of each other?** Why or why not? 
9. **Is the `IResponseHandler` interface tightly coupled to the decorators?** Explain. 
10. **How would I remove a specific decorator from the stack without affecting the others?** 

### Scenario‑Based Questions (3)

1. **You are building an ASP.NET Core API that needs to add request‑id, timing, and rate‑limit headers to some endpoints, but not others.** Which pattern would you use: Decorator, Strategy, or Middleware? Why? How would you structure the enrichers?
2. **During a code review, a senior developer proposes creating a separate `IResponseHandler` implementation for every possible combination of enrichments** (e.g., `TimedCorrelatedHandler`, `JustTimedHandler`, `JustCorrelatedHandler`). You need to argue for Decorator. What are your key arguments? What problems would this solve?
3. **Your application has 20 endpoints, and 12 of them need the same three enrichments (correlation ID, timing, rate limit).** How would you configure the Decorator pattern so that only those 12 endpoints get the enrichments, while the remaining 8 endpoints receive plain responses? 

### Architecture‑Level Questions (2)

1. **In Clean Architecture, where does Decorator fit?** Should the decorator logic be in the Application layer, Domain layer, or Infrastructure layer? Explain your reasoning, especially regarding the dependency rule (inner layers cannot depend on outer layers) and whether the decorator should be a transient, scoped, or singleton service.
2. **How does Decorator interact with the middleware pipeline in ASP.NET Core?** Explain how the `services.Decorate()` method relates to the request pipeline, and whether decorators should also be applied within middleware itself.

### Hands‑On Coding Assignment (Outline)

**Task:** Implement a `LoggerDecorator` using the Decorator pattern that:

1. Wraps an `ILogger` service to add contextual information (correlation ID, timestamp) to every log message.
2. Provides an `ILogger` interface and a `ConsoleLogger` base implementation.
3. Provides a `LoggerDecorator` class that wraps `ILogger` and enriches log output.
4. Can be tested independently with Moq.
5. Works with .NET 8 DI container.

**Deliverables:**
- Complete `ILogger` interface definition.
- `ConsoleLogger` class base implementation.
- `LoggerDecorator` class implementing the decorator pattern.
- `Program.cs` demonstrating registration and usage.
- xUnit test class verifying that logged messages include the enriched context.
- Brief explanation of design decisions.

**Submit your code, and I'll review it with detailed feedback!**
# 📋 Pattern 4: Decorator - Detailed Assessment Answers

## 🧠 Conceptual Questions (Detailed Answers)

### **Q1: What is the core problem Decorator pattern solves? Explain in your own words.**

**Answer:**
The Decorator pattern solves the problem of **adding responsibilities to objects dynamically** without modifying their structure or requiring subclassing. It **attaches additional responsibilities to an object** either statically or dynamically, providing a flexible alternative to subclassing for extending functionality.

**Why this matters in enterprise applications:**
- **Runtime composition**: Behaviors can be added or removed at runtime without changing the core object.
- **Avoids class explosion**: Instead of creating a new class for every possible combination of features (e.g., `TimedCorrelatedHandler`, `JustTimedHandler`, `JustCorrelatedHandler`), decorators allow any combination by stacking them.
- **Open/Closed Principle**: The core object is "closed" for modification (you don't change its code), but "open" for extension (you add new decorators).
- **Testability**: Decorators can be unit-tested in isolation, and the core object can be tested without its decorations.

**Real-world analogy**: Adding features to a car. You don't need a new car model for every combination of features (sunroof, leather seats, navigation). Instead, you start with a base car and add accessories (decorators) at purchase or later: a sunroof decorator, a leather seat decorator, a navigation system decorator. Each accessory adds its functionality without altering the base car's fundamental operation.

**Key insight**: The pattern isn't just about "wrapping objects"—it's about **dynamic, composable behavior** that keeps the core object focused on its primary responsibility.

---

### **Q2: How does Decorator differ from inheritance? What specific problem does it address?**

**Answer**:
The **inheritance approach** creates a "combinatorial explosion" of classes, while the **Decorator approach** uses composition to add behavior flexibly.

| Aspect | **Inheritance** | **Decorator** |
|--------|----------------|---------------|
| **Class count** | `n` features → `2ⁿ` or more classes (every combination needs its own class) | One base class + any number of decorators; stacking is achieved by composition |
| **Runtime flexibility** | Static; the type is determined at compile time | Dynamic; decorators can be added/removed at runtime |
| **Code duplication** | Common code duplicated across many subclasses | Common behavior centralized in the component, decorations are separate |
| **Single Responsibility** | Violated – each subclass may have to implement all features, even those it doesn't use | Supported – each decorator has one responsibility |

**Problem addressed by Decorator**:  
When you have `n` optional features, inheritance requires `O(2ⁿ)` classes. Decorator reduces this to `n` decorator classes + 1 base class, and any combination is achieved by stacking.

**Mentor's insight**: "Inheritance is 'is-a' relationship; Decorator is 'has-a' with behavior addition. Use inheritance when the type itself changes; use Decorator when behavior changes."

---

### **Q3: Why is Decorator considered a way to achieve the Open/Closed Principle?**

**Answer**:
The **Open/Closed Principle (OCP)** states: "Software entities should be **open for extension**, but **closed for modification**."

Decorator supports OCP as follows:

1. **Closed for modification**: Client code that uses the component interface (`IResponseHandler`, `ILogger`, etc.) doesn't need to change when new decorators are added. It continues to call the same method (`Execute()`, `Log()`, etc.).

2. **Open for extension**: New behavior is added by creating **new decorator classes**, without touching existing code.

**Code demonstration**:

```csharp
// Client code – closed for modification
public class LoggingService
{
    private readonly ILogger _logger;
    public LoggingService(ILogger logger) => _logger = logger;

    public void Write(string message) => _logger.Log(message);
}

// Adding a new decorator – open for extension, no code change below
public class TimestampDecorator : ILogger { /* ... */ }
public class CorrelationIdDecorator : ILogger { /* ... */ }

// Usage – same client code works with any combination
var svc = new LoggingService(new TimestampDecorator(
    new CorrelationIdDecorator(
        new ConsoleLogger())));
svc.Write("Hello"); // Works perfectly
```

**Why this matters**: In a logging or middleware pipeline, new concerns (audit tracing, rate limiting, request ID correlation) can be added by simply decorating the base logger/handler. No existing code is touched.

---

### **Q4: How does Decorator support the Single Responsibility Principle?**

**Answer**:
The **Single Responsibility Principle (SRP)** states that a class should have only one reason to change. Decorator supports SRP by **separating each concern into its own decorator class**.

**How it works**:

- **Core component** has one responsibility: its primary business logic.
- **Each decorator** has one responsibility: one cross-cutting concern (logging, timing, authentication, caching, etc.).
- **No class** bears the burden of multiple cross-cutting concerns.

**Example**:

```csharp
// Single responsibility per class
public class OrderService { /* just business logic */ } // SRP: order processing

public class LoggingDecorator : IServiceDecorator { /* just logging */ } // SRP: logging
public class TimingDecorator : IServiceDecorator { /* just timing */ } // SRP: timing
public class CachingDecorator : IServiceDecorator { /* just caching */ } // SRP: caching

// Client composes as needed
var service = new CachingDecorator(
    new TimingDecorator(
        new LoggingDecorator(
            new OrderService())));
```

**Why this matters**: If you need to remove logging, you strip off the `LoggingDecorator`. If you want to add caching later, you wrap with `CachingDecorator` – no class modification required. Each concern is isolated and independently testable.

---

### **Q5: When would you choose Decorator over Factory Method?** Provide a decision guideline.

**Answer**:
The choice depends on whether you're **creating objects** (Factory Method) or **adding responsibilities** (Decorator).

| Choose **Factory Method** When... | Choose **Decorator** When... |
|-----------------------------------|---------------------------|
| You need to **create instances** of different product types | You need to **add responsibilities** to existing objects |
| Subclasses decide which product to instantiate | Behavior needs to be added/removed at runtime |
| Example: Creating different order types (WebOrder, MobileOrder) | Example: Adding logging, timing, caching to a service |
| Focus: **Creational** – "Which class should be instantiated?" | Focus: **Structural** – "What responsibilities does this object have?" |

**Decision guideline**:  
> "Use **Factory Method** when you're **selecting a type** of object to create. Use **Decorator** when you're **adding behavior** to an existing object without subclassing."

**Mentor's rule of thumb**: "If you're asking 'What type of object should I create?' → Factory Method. If you're asking 'What responsibilities does this object have?' → Decorator."

---

## 🔍 Code-Reading Questions (Detailed Answers)

### **Q6: What does the `base(inner)` call in `CorrelationIdDecorator` constructor do?**

**Answer**:
`base(inner)` calls the constructor of the **abstract base class** `ResponseHandlerDecorator`, which assigns the `_inner` field:

```csharp
protected readonly IResponseHandler _inner;
protected ResponseHandlerDecorator(IResponseHandler inner) => _inner = inner;
```

This establishes the **reference to the wrapped component**, enabling the decorator to delegate to it. Without this call, `_inner` would be `null`, and calling `_inner.Execute()` would throw a `NullReferenceException`.

---

### **Q7: If I create `CorrelationIdDecorator(new DefaultResponseHandler())` and call `Execute()`, what gets returned?**

**Answer**:
An anonymous/expando type object with two properties:

- `CorrelationId`: a new `Guid` as a string (e.g., `"d4e5f6a7-b8c9-1d2e-3f4a-5b6c7d8e9f0a"`)
- `Data`: the `Data` property from the inner `DefaultResponseHandler.Execute()` result

**Execution flow**:
1. `CorrelationIdDecorator.Execute()` runs
2. Generates `correlationId = Guid.NewGuid().ToString()`
3. Calls `_inner.Execute()` → `DefaultResponseHandler.Execute()` → returns `{ Data = "Order data" }`
4. Casts baseResult to `dynamic`, sets `Data = correlationId` over the original `Data`, returns the combined object

**Result**: `{ CorrelationId = "d4e5f6a7-...", Data = "Order data" }`

---

### **Q8: Could I stack three decorators on top of each other?** Why or why not?

**Answer**:
**Yes**, you can stack decorators arbitrarily deep. Each decorator wraps the previous one, forming a **decorator chain**. The order of stacking determines which responsibilities are applied first.

**Example stack**:
```csharp
var handler = new CorrelationIdDecorator(
    new ExecutionTimeDecorator(
        new RateLimitDecorator(
            new DefaultResponseHandler())));
```

**Execution order** (innermost to outermost):
1. `DefaultResponseHandler.Execute()` → produces base result
2. `RateLimitDecorator.Execute()` → adds `RateLimitRemaining` → passes to `ExecutionTimeDecorator`
3. `ExecutionTimeDecorator.Execute()` → measures elapsed time → passes to `CorrelationIdDecorator`
4. `CorrelationIdDecorator.Execute()` → adds `CorrelationId` → returns final result

**Stacking is valid** as long as each decorator implements the same interface (`IResponseHandler`) and correctly calls `_inner.Execute()`.

---

### **Q9: Is the `IResponseHandler` interface tightly coupled to the decorators?** Explain.

**Answer**:
**No**, the `IResponseHandler` interface is **loosely coupled** to the decorators. This is the pattern's key strength:

- The interface defines the **contract** (`Execute()`).
- Decorators **implement** that contract while adding behavior.
- The **client** depends only on the interface, not on any concrete decorator.
- New decorators can be added without changing the interface or client code.

**Loose coupling enables**:
- Swapping decorators at runtime via DI.
- Testing the core handler independently.
- Adding new decorators without touching existing code (OCP).

---

### **Q10: How would I remove a specific decorator from the stack without affecting the others?**

**Answer**:
In .NET's DI container, you typically **can't easily remove a single decorator from a stacked chain** because decorators wrap each other. The typical approaches are:

1. **Redo the stack without the unwanted decorator**:
   ```csharp
   services.Decorate<IResponseHandler, CorrelationIdDecorator>();
   services.Decorate<IResponseHandler, ExecutionTimeDecorator>(); // Remove RateLimitDecorator
   // Re-register or rebuild the container
   ```

2. **Use conditional decoration** (less common): Have the decorator check a flag or configuration, and decide whether to apply its behavior:
   ```csharp
   public override object Execute()
   {
       if (!shouldApplyEnrichment) return _inner.Execute();
       // ... apply enrichment
   }
   ```

3. **Use a different pattern** (e.g., Middleware with feature flags) for per-endpoint control.

**Practical approach**: In ASP.NET Core, you typically **re-register the service stack** when configuration changes, or use **keyed services** to select specific decorator combinations per endpoint.

---

## 🎯 Scenario-Based Questions (Detailed Solutions)

### **Q1: ASP.NET Core API needing selective enrichments**

**Scenario**: API needs correlation ID, timing, and rate-limit headers on some endpoints, but not others.

**Answer: Decorator pattern with per-endpoint DI configuration**.

**Structure**:

```csharp
// Interfaces & base (as before)
public interface IResponseHandler { object Execute(); }
public abstract class ResponseHandlerDecorator : IResponseHandler { /* ... */ }

// Concrete decorators (as before)
public class CorrelationIdDecorator : ResponseHandlerDecorator { /* ... */ }
public class ExecutionTimeDecorator : ResponseHandlerDecorator { /* ... */ }
public class RateLimitDecorator : ResponseHandlerDecorator { /* ... */ }

// Endpoint-specific configuration
public class OrdersController : ControllerBase
{
    private readonly IResponseHandler _handler;

    public OrdersController(IResponseHandler handler)
    {
        // Only apply the enrichments needed for this endpoint
        _handler = new CorrelationIdDecorator(
            new ExecutionTimeDecorator(
                new DefaultResponseHandler()));
    }

    [HttpPost]
    public IActionResult Create() => Ok(_handler.Execute());
}

public class ProductsController : ControllerBase
{
    private readonly IResponseHandler _handler;

    public ProductsController(IResponseHandler handler)
    {
        // No enrichments for this endpoint
        _handler = new DefaultResponseHandler();
    }

    [HttpGet]
    public IActionResult List() => Ok(_handler.Execute());
}
```

**DI registration** (per-endpoint or via middleware):

```csharp
// Per-endpoint injection (manual stacking)
services.AddScoped<IResponseHandler>(sp =>
    new CorrelationIdDecorator(
        new ExecutionTimeDecorator(
            new DefaultResponseHandler())));

services.AddScoped<IResponseHandler>(sp => new DefaultResponseHandler()); // plain for other endpoints
```

**Alternative**: Use a **Middleware** approach for global enrichments, and **Decorators** for endpoint-specific ones.

**Mentor's take**: "Decorator gives you fine-grained control. For 12/20 endpoints needing the same three enrichments, stack them once globally, and for the remaining 8, register the bare handler. Or use a single decorator that checks an endpoint feature flag."

---

### **Q2: Against separate `IResponseHandler` impl for every combination**

**Key arguments against the junior developer's proposal**:

1. **Class explosion**: 7 enrichments → 2¹²⁰ possible combinations (prohibitive).
2. **Violates OCP**: Every new enrichment requires modifying/creating new handler classes.
3. **Testing burden**: Each combination needs its own test suite.
4. **Violates Single Responsibility**: Each handler class would need to know about all possible enrichments, even if it doesn't use them.
5. **Runtime inflexibility**: Can't enable/disable enrichments per request without redeploying.

**Arguments for Decorator**:

1. **One decorator per concern** → 3 decorators for 3 enrichments.
2. **Stackable at runtime** → enable/disable per request via DI configuration or middleware.
3. **Open/Closed** → add new enrichments without touching existing code.
4. **Testability** → test each decorator in isolation, then test the stack once.
5. **Real-world fit** → exactly the scenario decorators were designed for.

**Mentor's take**: "The junior developer's proposal is a **maintenance nightmare**. Decorator is not just 'nice to have'—it's the pattern specifically designed for this scenario. Anything else is technical debt waiting to happen."

---

### **Q3: 20 endpoints, 12 need same three enrichments**

**Answer**: Configure the decorator stack globally for all endpoints, but use **per-endpoint DI registration** to control which endpoints receive the enriched handler.

**Approach 1: Global stack, selective override**

```csharp
// Global stack – all endpoints get enrichments unless overridden
services.Decorate<IResponseHandler, CorrelationIdDecorator>();
services.Decorate<IResponseHandler, ExecutionTimeDecorator>();
services.Decorate<IResponseHandler, RateLimitDecorator>();

// Override for specific endpoints
services.AddScoped<IResponseHandler>(sp => new DefaultResponseHandler()); // plain for 8 endpoints
// The 12 endpoints inject the decorated handler via their constructor
```

**Approach 2: Keyed services**

```csharp
services.AddScoped<IResponseHandler>(sp => 
    sp.GetRequiredService<CorrelationIdDecorator>(
        sp.GetRequiredService<ExecutionTimeDecorator>(
            sp.GetRequiredService<RateLimitDecorator>(
                sp.GetRequiredService<DefaultResponseHandler>()))));

// Mark endpoints with a feature attribute, then resolve the appropriate service
```

**Approach 3: Middleware + Decorator hybrid**

```csharp
// Middleware adds enrichments globally, but endpoint controllers can inject
// the base handler if they don't want them.
```

**Mentor's take**: "The cleanest approach: register the decorated handler globally, but register the bare handler as well. Controllers that need enrichments inject the decorated one; those that don't, inject the plain one. DI handles the branching."

---

## 🏛️ Architecture-Level Questions (Detailed Answers)

### **Q1: In Clean Architecture, where does Decorator fit?**

**Answer**:
Decorator typically belongs in the **Application layer** or **Infrastructure layer**, depending on what's being decorated.

**Scenario A: Decorator for application-level cross-cutting concerns** → **Application layer**

```csharp
// Application layer – defines the interface and decorators
public interface IResponseHandler { /* ... */ }
public class CorrelationIdDecorator : IResponseHandler { /* ... */ }
public class ExecutionTimeDecorator : IResponseHandler { /* ... */ }
```

**Usage**: Application services depend on `IResponseHandler`; DI provides the decorated version.

**Scenario B: Decorator for infrastructure concerns** → **Infrastructure layer**

```csharp
// Infrastructure layer – decorators for DB, file, API access
public class RetryDecorator : ICommandHandler { /* retries on DB failures */ }
public class CacheDecorator : IQueryHandler { /* caches results */ }
```

**Why**: The Infrastructure layer deals with external systems (DB, file systems, APIs). Decorators here add retries, caching, retries, without the Domain or Application layers knowing about these cross-cutting concerns.

**Mentor's guidance**: "The decorator's location depends on **what's being decorated**. If it's application logic → Application layer. If it's infrastructure integration → Infrastructure layer. The interface always lives in a layer inner to the decorator's implementation."

**Dependency rule compliance**: Inner layers depend on the interface; outer layers implement it. This is valid because dependencies point **inward**, and the interface lives in the inner layer.

---

### **Q2: How does Decorator interact with the middleware pipeline in ASP.NET Core?**

**Answer**:
The `services.Decorate()` method **relates to the DI container**, not directly to the middleware pipeline. However, the two can work together:

**`services.Decorate()` effect**:
- Registers decorator chains in the DI container.
- Each request resolves the outermost decorator, which delegates inward.
- The middleware pipeline receives the **final decorated handler**.

**Middleware vs. Decorator**:

| Aspect | **Middleware** | **Decorator** |
|--------|--------------|---------------|
| **Scope** | Entire request pipeline | Specific service/handler |
| **Timing** | Before/after middleware pipeline | During service resolution |
| **Scope** | Global (all requests) | Per-service or per-request |
| **Composition** | Can be combined with decorators | Decorators can be stacked in DI |

**Typical ASP.NET Core setup**:

```csharp
// DI container: decorator stack
builder.Services.AddScoped<IResponseHandler, DefaultResponseHandler>();
builder.Services.Decorate<IResponseHandler, CorrelationIdDecorator>();
builder.Services.Decorate<IResponseHandler, ExecutionTimeDecorator>();

// Middleware pipeline ( separate concern )
app.Use(async (context, next) =>
{
    // Middleware can also enrich, but it's separate from DI decorators
    await next(context);
});
```

**Key insight**: Decorators **decorate the service**, not the HTTP pipeline. They're ideal for enriching handler results, while middleware enriches the request/response pipeline. They can coexist.

**Mentor's insight**: "Use decorators for **handler-level** enrichment (what the API action returns). Use middleware for **pipeline-level** enrichment (request logging, authentication, throttling). They're complementary, not competing."

---

## 💪 Hands-On Coding Assignment – Solution Outline (Decorator)

Since you've now seen the assessment answers, let me quickly outline the coding assignment solution so you have a complete picture:

**Task**: Implement a `LoggerDecorator` using the Decorator pattern.

**Deliverables**:

1. **`ILogger` interface**:
   ```csharp
   public interface ILogger
   {
       void Log(string message);
   }
   ```

2. **`ConsoleLogger` base implementation**:
   ```csharp
   public class ConsoleLogger : ILogger
   {
       public void Log(string message) => Console.WriteLine($"[LOG] {message}");
   }
   ```

3. **`LoggerDecorator` class**:
   ```csharp
   public class LoggerDecorator : ILogger
   {
       private readonly ILogger _decorated;
       private readonly string _correlationId;
       
       public LoggerDecorator(ILogger decorated, string correlationId)
       {
           _decorated = decorated;
           _correlationId = correlationId;
       }
       
       public void Log(string message)
       {
           _decorated.Log($"[CorrelationId: {_correlationId}] {message}");
       }
   }
   ```

4. **`Program.cs` demonstration**:
   ```csharp
   var services = new ServiceCollection();
   services.AddScoped<ILogger, ConsoleLogger>();
   services.AddDecorator<ILogger, LoggerDecorator>(sp => 
       sp.GetRequiredService<ILogger>(), 
       "correlation-12345");
   
   var serviceProvider = services.BuildServiceProvider();
   var logger = serviceProvider.GetRequiredService<ILogger>();
   logger.Log("Test message");
   // Output: [LOG] [CorrelationId: correlation-12345] Test message
   
5. **xUnit test class**:
   ```csharp
   [Fact]
   public void Log_Captures_CorrelationId()
   {
       var mockInner = new Mock<ILogger>();
       var decorator = new LoggerDecorator(mockInner.Object, "test-123");
       decorator.Log("test");
       mockInner.Verify(l => l.Log(It.Is<string>(s => s.Contains("correlation-123"))));
   }
   
6. **Design decisions explained**:
   - Decorator wraps the base logger, adds contextual info
   - Constructor injection of both the decorated service and the enrichment data
   - Enables runtime swapping of enrichment strategies
   - Keeps the base logger focused on its single responsibility (writing logs)

That completes the Decorator pattern coverage. You now have all 5 creational patterns + 4 structural patterns (Adapter, Bridge, Composite, Decorator) thoroughly covered with code, tests, architecture, and assessment answers.

Would you like me to provide the comprehensive summary and pattern selection matrix now, or do you have any remaining questions about Decorator or any previous pattern?
