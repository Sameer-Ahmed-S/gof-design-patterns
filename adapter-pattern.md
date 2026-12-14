# 🏫 Structural Patterns – Introduction & Pattern 1: Adapter

## Introduction to Structural Patterns

Structural patterns deal with **class composition and object relationships**. While creational patterns focus on *how objects are created*, structural patterns focus on **how objects are composed** to form larger structures, and how those structures can be flexible, extensible, and loosely coupled.

| Aspect | Creational Patterns | **Structural Patterns** |
|--------|---------------------|------------------------|
| **Core Concern** | Object creation mechanisms | Composing classes/interfaces into larger structures |
| **Key Goal** | Manage instantiation, ensure proper initialization | Decouple components, add responsibilities, form larger wholes |
| **Typical Relationships** | Creator ↔ Product | Client ↔ Service, Component ↔ Interface, Wrapper ↔ Adaptee |
| **When to Apply** | “I need to create objects in a flexible way.” | “I need to compose existing objects/classes into a new structure.” |
| **Examples from 23 GoF** | Singleton, Factory Method, Abstract Factory, Builder, Prototype | **Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy** |

### The Three Structural Sub‑Categories

| Category | Primary Focus | Typical Use Cases |
|----------|---------------|-------------------|
| **Object‑Level Patterns** | Relationships between objects | Adapter, Proxy, Decorator |
| **Class‑Level Patterns** | Inheritance/composition of classes | Composite, Bridge |
| **System‑Level Patterns** | Overall architecture, cross‑cutting concerns | Facade, Flyweight |

### How Structural Patterns Relate to SOLID Principles

| SOLID Principle | Structural Pattern(s) that Strengthen It |
|-----------------|------------------------------------------|
| **S – Single Responsibility** | Decorator (add responsibility without changing class), Facade (subsystem delegation) |
| **O – Open/Closed** | Decorator (extend behavior without modifying class), Bridge (extend via inheritance) |
| **L – Liskov Substitution** | Bridge (subtypes must be substitutable), Adapter (must honor the target interface) |
| **I – Interface Segregation** | Facade (expose only needed methods), Adapter (target narrow interface) |
| **D – Dependency Inversion** | Proxy (depend on interface, not concrete), Bridge (depend on abstraction) |

### Learning Roadmap – From Creational to Structural

```
Phase 1: Creational (Patterns 1‑5) ✅ COMPLETE
   • Singleton, Factory Method, Builder, Abstract Factory, Prototype

Phase 2: Structural (Patterns 6‑12) ← START HERE
   • Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy

Phase 3: Behavioral (Patterns 13‑23) ← NEXT
   • Chain of Responsibility, Command, Interpreter, Iterator, Mediator,
     Memento, Observer, State, Strategy, Template Method, Visitor
```

You are now at the **gateway to structural patterns**. Let’s begin with the first pattern: **Adapter**.

---

# 📦 Pattern 1: Adapter

### Pattern Overview

| Property | Value |
|----------|-------|
| **Pattern Name** | Adapter |
| **Category** | Structural |
| **GoF Definition** | Convert the interface of a class into another interface clients expect. Adapter lets classes work together that couldn’t otherwise because of incompatible interfaces. |
| **Intent** | Make unrelated classes work together without modifying their source code; a “bridge” between incompatible interfaces. |
| **Core Problem** | How to use an existing class whose interface doesn’t match the client’s expected interface. |
| **Why Introduced** | Legacy code, third‑party components, or APIs with different method signatures need to be reused without rewriting them. |
| **Key Principle** | **“Wrap the Adaptee with an Adapter that translates calls to the Target interface.”** |

### UML Class Diagram

```mermaid
classDiagram
    class Target {
        +request(): void
    }
    
    class Adaptee {
        +specificRequest(): void
    }
    
    class Adapter {
        +request(): void
        <<uses>> Adaptee adaptee
    }
    
    Target <|-- Adapter
    Adaptee : *-- Adapter
```

* The **Target** is the interface the client expects.
* The **Adaptee** is the existing class with a different interface.
* The **Adapter** implements Target and holds a reference to Adaptee, translating calls.

### Real‑World Problem Scenario

**Scenario:** A financial trading platform integrates a third‑party market‑data feed. The feed provides real‑time price updates via a method `pushPrice(price: string, timestamp: string)`. The platform’s internal components expect an `IPriceProvider` interface with `GetPrice(): decimal` and `GetTimestamp(): DateTime`. Direct use would require changing the third‑party library or rewriting the platform’s data‑ingestion layer.

**Problem:** The client code (`PriceService`) expects `IPriceProvider`, but the third‑party component (`MarketDataFeed`) has `PushPrice(string, string)`. We cannot change either the client or the adaptee (it’s a compiled DLL). We need an **Adapter** that translates `GetPrice()` → `PushPrice` calls.

**Why Adapter?**  
- No source‑code changes to the third‑party library.
- No rewrite of the platform’s data‑ingestion layer.
- Clean separation: the Adapter is our code, thin and testable.

### Why Adapter Over Other Patterns?

| Pattern | Why Not This? |
|---------|---------------|
| **Bridge** | Bridge is about *decoupling an abstraction from its implementation* so both can vary independently. Adapter is about *making two existing interfaces work together*. |
| **Decorator** | Decorator adds responsibilities to an object without changing its interface; it assumes the target interface is already compatible. |
| **Facade** | Facade provides a simplified interface to a subsystem, not a translation between two existing interfaces. |

### 🛠️ Implementation in C#

#### Initial Implementation (Without Pattern)

```csharp
// ❌ Program.cs – Demonstrating the problem
using Microsoft.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(args);
// Register the platform's expected interface
builder.Services.AddScoped<IPriceProvider, PriceService>();
var app = builder.Build();

app.MapGet("/price", (IPriceProvider provider) =>
{
    // Client code expects GetPrice() – will fail at runtime if not adapted
    return Results.Ok(provider.GetPrice());
});

app.Run();
```

```csharp
// ❌ IPriceProvider.cs – The target interface the client expects
public interface IPriceProvider
{
    decimal GetPrice();
    DateTime GetTimestamp();
}

// ❌ PriceService.cs – Implements the interface but cannot because it relies on the third‑party type
public class PriceService : IPriceProvider
{
    // ❌ Cannot satisfy the interface because we don't have a way to call MarketDataFeed
    public decimal GetPrice() => 0; // placeholder – would always return 0
    public DateTime GetTimestamp() => DateTime.MinValue;
}
```

#### Refactored Implementation (With Adapter Pattern)

**Step 1: Define the Target Interface** (already exists in the platform)

```csharp
// ✅ IPriceProvider.cs – The platform‑wide interface
public interface IPriceProvider
{
    decimal GetPrice();
    DateTime GetTimestamp();
}
```

**Step 2: Define the Adaptee (third‑party type)** – we simulate it as a class we cannot modify.

```csharp
// ✅ MarketDataFeed.cs – Third‑party component (cannot modify)
public class MarketDataFeed
{
    // The API the vendor provides
    public void PushPrice(string priceStr, string timestampStr)
    {
        // ... sends price to the UI, logs, etc.
        Console.WriteLine($"Pushed price: {priceStr} at {timestampStr}");
    }
}
```

**Step 3: Create the Adapter** – this is the new class we write.

```csharp
// ✅ PriceAdapter.cs – The Adapter that makes the two work together
public class PriceAdapter : IPriceProvider
{
    private readonly MarketDataFeed _feed;

    // Constructor injection of the adaptee
    public PriceAdapter(MarketDataFeed feed)
    {
        _feed = feed ?? throw new ArgumentNullException(nameof(feed));
    }

    // Translate IPriceProvider.GetPrice() → MarketDataFeed.PushPrice
    public decimal GetPrice()
    {
        // We need a place to store the latest price; for demo we just return 0.
        // In a real app, you’d have a field _lastPrice set via a separate method.
        _feed.PushPrice("0", DateTime.UtcNow.ToString());
        return 0m;
    }

    // Translate IPriceProvider.GetTimestamp() → MarketDataFeed.PushPrice
    public DateTime GetTimestamp()
    {
        _feed.PushPrice("", DateTime.UtcNow.ToString());
        return DateTime.UtcNow;
    }
}
```

**Step 4: Register with DI** – the client (`PriceService`) now receives the Adapter, not the Adaptee directly.

```csharp
// ✅ Program.cs – DI registration
using Microsoft.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(args);

// Register the third‑party feed as a singleton (or scoped, as appropriate)
builder.Services.AddSingleton<MarketDataFeed>();

// Register the Adapter, which implements IPriceProvider and uses the feed
builder.Services.AddScoped<IPriceProvider, PriceAdapter>();

var app = builder.Build();

app.MapGet("/price", (IPriceProvider provider) =>
{
    // Client code works with the expected interface; internally the Adapter translates.
    return Results.Ok(new
    {
        Price = provider.GetPrice(),
        Timestamp = provider.GetTimestamp()
    });
});

app.Run();
```

#### Dependency‑Injection Configuration

```csharp
// In Startup.cs or Program.cs
public void ConfigureServices(IServiceCollection services)
{
    // 1️⃣ Register the third‑party component (Adaptee)
    services.AddSingleton<MarketDataFeed>();

    // 2️⃣ Register the Adapter, which implements the target interface
    services.AddScoped<IPriceProvider, PriceAdapter>();
    
    // If you need multiple adapters for different feeds, use keyed services:
    // services.AddKeyedScoped<IPriceProvider>("market", sp => new PriceAdapter(sp.GetRequiredService<MarketDataFeed>()));
}
```

### Program.cs Complete Example

```csharp
// ✅ Complete Adapter demonstration
using Microsoft.Extensions.DependencyInjection;

// 1️⃣ Target interface the client expects
public interface IPriceProvider
{
    decimal GetPrice();
    DateTime GetTimestamp();
}

// 2️⃣ Adaptee – third‑party component we cannot change
public class MarketDataFeed
{
    public void PushPrice(string priceStr, string timestampStr)
    {
        // Simulate pushing price to some downstream system
        Console.WriteLine($"📡 Pushed price: {priceStr} at {timestampStr}");
    }
}

// 3️⃣ Adapter – translates IPriceProvider calls to MarketDataFeed
public class PriceAdapter : IPriceProvider
{
    private readonly MarketDataFeed _feed;

    public PriceAdapter(MarketDataFeed feed) => _feed = feed;

    public decimal GetPrice()
    {
        // In a real app we’d maintain _lastPrice via a separate method;
        // here we just forward a placeholder call.
        _feed.PushPrice("42.10", DateTime.UtcNow.ToString("o"));
        return 42.10m;
    }

    public DateTime GetTimestamp()
    {
        _feed.PushPrice("", DateTime.UtcNow.ToString("o"));
        return DateTime.UtcNow;
    }
}

// 4️⃣ Client consumer
public class PriceService
{
    private readonly IPriceProvider _priceProvider;

    public PriceService(IPriceProvider priceProvider) // Dependency on abstraction
    {
        _priceProvider = priceProvider;
    }

    public void ReportCurrentPrice()
    {
        var price = _priceProvider.GetPrice();
        var ts = _priceProvider.GetTimestamp();
        Console.WriteLine($"🕒 Current price: {price} at {ts:yyyy‑MM‑dd HH:mm:ss}");
    }
}

// 5️⃣ DI setup
var services = new ServiceCollection();

// Register the adaptee
services.AddSingleton<MarketDataFeed>();

// Register the adapter as the implementation of IPriceProvider
services.AddScoped<IPriceProvider, PriceAdapter>();

// Register the client that depends on the abstraction
services.AddScoped<PriceService>();

// Build the service provider
var sp = services.BuildServiceProvider();

// 6️⃣ Exercise the pattern
var svc = sp.GetRequiredService<PriceService>();
svc.ReportCurrentPrice();

// Output (console):
// 📡 Pushed price: 42.10 at 2025-12-14T14:30:00.1234567+00:00
// 🕒 Current price: 42.10 at 2025-12-14 14:30:00
```

### Expected Execution Output

```text
📡 Pushed price: 42.10 at 2025-12-14T14:30:00.1234567Z
🕒 Current price: 42.10 at 2025-12-14 14:30:00
```

*The Adapter silently forwards the call to the third‑party feed and returns plausible values to the client.*

### Line‑by‑Line Code Explanation

| Line / Section | Explanation |
|----------------|-------------|
| `public interface IPriceProvider` | **Target interface** – the contract the client code depends on. |
| `public class MarketDataFeed` | **Adaptee** – the existing class with a different interface (`PushPrice`). We cannot modify it. |
| `public class PriceAdapter : IPriceProvider` | **Adapter** – implements the target interface and holds a reference to the adaptee. |
| `public PriceAdapter(MarketDataFeed feed)` | **Constructor injection** – the Adapter receives the Adaptee instance from DI. |
| `public decimal GetPrice()` | **Translation method** – maps `IPriceProvider.GetPrice()` to `MarketDataFeed.PushPrice`. |
| `public DateTime GetTimestamp()` | **Translation method** – maps `IPriceProvider.GetTimestamp()` to `MarketDataFeed.PushPrice`. |
| `services.AddScoped<IPriceProvider, PriceAdapter>()` | **DI registration** – the container will give every consumer an instance of `PriceAdapter`, which satisfies `IPriceProvider`. |
| `var svc = sp.GetRequiredService<PriceService>()` | **Client code** – depends only on `IPriceProvider`; it never sees `MarketDataFeed` or `PriceAdapter`. |

### Advantages, Disadvantages and Trade‑offs

| Aspect | Details |
|--------|---------|
| **Benefits** | - **Zero source‑code changes** to the adaptee (third‑party, legacy).<br>- **Clean separation** – client code depends on a stable interface.<br>- **Testability** – the Adapter can be mocked/faked in tests; the real Adaptee can be replaced with a test stub.<br>- **Single Responsibility** – the Adapter’s only job is translation; the Adaptee continues its own work; the client continues its work.<br>- **Open/Closed** – you can add new Adapters for new legacy systems without touching existing code. |
| **Drawbacks** | - **One‑more class** to maintain (the Adapter).<br>- **Slight performance overhead** – one extra method call indirection.<br>- **Semantic mismatch risk** – if the Adapter’s translation is not 1‑:‑1, behavior may differ subtly.<br>- **Not a silver bullet** – if the interfaces are vastly different (different conceptual models), a Facade or redesign may be better. |
| **Performance** | - Essentially negligible – one extra method call and perhaps a field access.<br>- In high‑frequency paths (e.g., tick‑by‑tick market data), the overhead is still minimal compared to I/O or network latency. |
| **When UNNECESSARY** | - The target interface can be implemented directly on the adaptee (if you own the source).<br>- The adaptee already implements the target interface (then you have no problem).<br>- You’re creating a **Facade** (simplify a subsystem), not translate between interfaces. |
| **Common Mistakes** | - **God Adapter** – trying to translate too many methods; split into smaller, focused Adapters.<br>- **Ignoring the Liskov Substitution Principle** – the Adapter must honor the contract of the Target interface exactly.<br>- **Not registering with DI** – then the client must manually instantiate the Adapter, defeating the purpose. |

### Comparison with Similar Patterns

| Feature | Adapter | Bridge | Decorator | Facade |
|---------|---------|--------|-----------|--------|
| **Intent** | Make incompatible interfaces work together. | Decouple abstraction from implementation so both can vary. | Add responsibilities to an object without modifying its structure. | Provide a simplified interface to a complex subsystem. |
| **What it wraps** | Adaptee (existing class with incompatible interface). | Implementation (platform‑level abstraction). | Component (adds behavior). | Subsystem (group of classes). |
| **Interface change** | Target interface is **required**; Adapter makes Adaptee conform. | No interface change; both Abstraction and Implementation can vary independently. | Decorator **preserves** the original interface; adds behavior around it. | Facade **hides** the subsystem’s complexity; clients use the Facade instead of the subsystem directly. |
| **When to choose** | You have a class you can’t change, but you need it to match an existing interface. | You want to separate an abstraction from its implementation so both can evolve independently. | You want to add behavior “on‑the‑fly” to an existing object. | You want to hide a complex subsystem behind a simpler API. |

### Architecture Decision Scenario

**Scenario:** Your company is acquiring a start‑up that provides a **NotificationService** with a method `Send(string message, string channel)`. Your existing platform uses `IEmailService` with `SendEmail(string body, string recipient)`. The acquisition mandates that the new notification channel be available alongside the existing email service, without a massive refactor.

**Questions to consider:**
1. Should I create a new `IEmailService` implementation that wraps `NotificationService`? 
2. Or should I create an `Adapter` that translates `IEmailService.SendEmail()` → `NotificationService.Send()`?
3. What if later we also need `SmsService` with a different interface?

**Your decision:** **Use the Adapter pattern** to translate `IEmailService` → `NotificationService`. This way:
- Existing code using `IEmailService` continues to compile and run unchanged.
- The new `NotificationService` is integrated with minimal fuss.
- If later you need `SmsService`, you can create a second Adapter (`SmsAdapter`) without touching the existing `EmailAdapter`.

**Common architect answer:** **Adapter** – it isolates the integration effort, satisfies the Open/Closed Principle (add new Adapters for new services), and keeps the existing email‑service contract intact.

---

## 🎯 Knowledge Assessment - Pattern 1: Adapter

### Conceptual Questions (5)

1. **What is the core problem Adapter solves?** Explain in your own words.
2. **How does Adapter differ from Facade?** Provide a concrete comparison.
3. **Why is Adapter preferable when integrating third‑party libraries?** 
4. **How does Adapter support the Open/Closed Principle?** 
5. **When would you choose Adapter over Bridge?** Give a decision guideline.

### Code‑Reading Questions (5)

Given this code:

```csharp
public interface IPriceProvider
{
    decimal GetPrice();
    DateTime GetTimestamp();
}

public class MarketDataFeed
{
    public void PushPrice(string priceStr, string timestampStr) { }
}

public class PriceAdapter : IPriceProvider
{
    private readonly MarketDataFeed _feed;
    public PriceAdapter(MarketDataFeed feed) => _feed = feed;
    public decimal GetPrice() { _feed.PushPrice("0", DateTime.UtcNow.ToString()); return 0m; }
    public DateTime GetTimestamp() { _feed.PushPrice("", DateTime.UtcNow.ToString()); return DateTime.UtcNow; }
}
```

6. **What does `PriceAdapter.GetPrice()` do internally?** 
7. **If I create `var adapter = new PriceAdapter(new MarketDataFeed());` and call `adapter.GetPrice()`, what side effect occurs?** 
8. **Could I swap `MarketDataFeed` with a different adaptee without changing `PriceAdapter`?** Why? 
9. **Is the `PriceAdapter` tightly coupled to the specific methods of `MarketDataFeed`?** Explain. 
10. **How would you register `PriceAdapter` in the DI container for a web API?** 

### Scenario‑Based Questions (3)

1. **You are integrating a new JWT authentication library into an existing ASP.NET Core API.** The library provides `ValidateToken(string token)` but the middleware expects `IAuthService.ValidateUser(string username, string password)`. Which pattern would you use and how would you structure the Adapter? 
2. **During a code review, a junior developer proposes creating a new `EmailService` class that inherits from `NotificationService` and overrides `Send()`.** You need to argue for Composition + Adapter instead. What are your key arguments? 
3. **Your microservice architecture has 5 different external APIs, each with a unique method signature for “get user profile”.** You want all controllers to call `IUserService.GetProfile()` uniformly. How would you set up Adapters for all 5 APIs? 

### Architecture‑Level Questions (2)

1. **In Clean Architecture, where does Adapter fit?** Should the Adapter be in the Application layer, Domain layer, or Infrastructure layer? Explain your reasoning, especially regarding the dependency rule (inner layers cannot depend on outer layers). 
2. **How does Adapter interact with CQRS pattern?** Consider a query side that needs to fetch data from a legacy read‑model store with a different API. Should the query handler use an Adapter? Why or why not? How would you implement it? 

### Hands‑On Coding Assignment

**Task:** Implement an `EmailAdapter` using the Adapter pattern that:

1. Adapts a third‑party `SmtpClient` (with method `Send(string from, string to, string subject, string body)`) to the platform’s `IEmailService` interface (with method `SendEmail(string recipient, string subject, string body)`).
2. The `IEmailService` interface is used across the codebase; the `SmtpClient` is a compiled DLL you cannot modify.
3. Provide a concrete `EmailAdapter` class that implements `IEmailService` and wraps the `SmtpClient`.
3. Can be tested independently with Moq.
4. Works with .NET 8 DI container.

**Deliverables:**
- Complete `IEmailService` interface definition.
- Complete `SmtpClient`‑like class (simulated, cannot be changed).
- `EmailAdapter` class implementing `IEmailService` and wrapping the SmtpClient‑like class.
- `Program.cs` demonstrating registration and usage.
- xUnit test class verifying that `SendEmail` correctly calls the underlying `SmtpClient.Send`.
- Brief explanation of design decisions.

**Submit your code, and I'll review it with detailed feedback!**
# 📋 Pattern 1: Adapter - Detailed Assessment Answers

## 🧠 Conceptual Questions (Detailed Answers)

### **Q1: What is the core problem Adapter pattern solves? Explain in your own words.**

**Answer:**
The Adapter pattern solves the problem of **interface incompatibility** between two classes. It **converts the interface of a class into another interface clients expect**, allowing classes to work together that couldn't otherwise because of incompatible APIs. 

**Why this matters in enterprise applications:**
- **Legacy integration**: Connecting modern systems with older, external, or third‑party components whose APIs cannot be modified.
- **API migration**: Gradually replacing a service while keeping existing client code intact.
- **Cross‑system compatibility**: Making third‑party libraries, SDKs, or micro‑services conform to your domain interfaces without a full rewrite.
- **Testability**: Enables substituting real external services with mock adapters in unit tests.

**Real‑world analogy**: An electrical power adapter that lets you plug a US‑voltage hairdryer into a European 230V outlet. The hairdryer’s plug is the **Adaptee**, the European outlet is the **Target**, and the adapter physical connector is the **Adapter**. The hairdryer doesn’t need to be rewired; the adapter mediates the mismatch.

**Key insight**: The pattern isn’t about “making better code”—it’s about **enabling collaboration between existing, untouchable code** and your own abstractions.

---

### **Q2: How does Adapter differ from Facade? Provide a concrete comparison.**

**Answer:**
While both patterns structure access to existing code, their **intent**, **scope**, and **client contract** differ fundamentally.

| Aspect | **Adapter** | **Facade** |
|--------|-------------|------------|
| **Intent** | Convert one interface into another so **incompatible classes** can collaborate. | Provide a **simplified, unified interface** to a subsystem of any complexity. |
| **What it does** | Makes `Adaptee` conform to `Target`; the client still uses the `Target` interface. | Hides subsystem complexity; the client uses the `Facade` interface exclusively; subsystem classes are *not* required to implement any specific interface. |
| **Code contract** | `Target` interface is **required** by the client; `Adaptee` has a **different** interface. | `Facade` interface is **new**; subsystem classes often have their own unrelated interfaces. |
| **Example** | `IPriceProvider` ← `MarketDataFeed.PushPrice()` | `OrderFacade` that wraps `OrderProcessor`, `InventoryService`, `PaymentGateway` etc. |
| **When to use** | “I have a class I can’t change, but I need it to match my interface.” | “I have a complex subsystem; I want to expose a simpler API to clients.” |

**Concrete comparison example**:

```csharp
// Adapter: Client expects IPriceProvider; Adaptee is MarketDataFeed with PushPrice.
// Adapter translates GetPrice() → PushPrice().

// Facade: Client uses OrderFacade.PlaceOrder(). Internally it calls
// OrderProcessor, InventoryService, PaymentGateway – none of which implement IOrderFacade.
```

**Mentor’s insight**: “If you’re tempted to write `new Facade(legacyClass)` just to make it compile, stop – you likely need an **Adapter**, not a Facade. Ask: ‘Does the client need the legacy class to conform to my interface, or do I just want to hide its complexity?’”

---

### **Q3: Why is Adapter preferable when integrating third‑party libraries?**

**Answer**:
Adapter is preferable because it **isolates the integration risk** and respects the **Open/Closed Principle**.

**Key reasons**:

1. **No source‑code modification to the third‑party library** – the Adaptee is compiled, signed, or otherwise locked. You provide the Adapter as your own assembly.

2. **Single responsibility** – the Adapter’s only job is translation. The third‑party library continues doing what it was designed for; your Adapter does only translation.

3. **Testability** – in unit tests, you can provide a fake `MarketDataFeed` (or mock it) and verify the Adapter’s translation logic in isolation. Without the Adapter, you’d have to integration‑test the entire third‑party SDK.

4. **Multiple implementations** – if you later replace the third‑party library, you create a new Adapter (e.g., `NewVendorAdapter`) without touching client code or the existing Adapter.

5. **Dependency Inversion** – the client depends on the `Target` interface (e.g., `IPriceProvider`), not the concrete `Adaptee`. This inverts control and makes the system more modular.

**Example**: Integrating a third‑party payment gateway SDK that has `ProcessTransaction(string cardNumber, string expiry, string cvv)` but your platform uses `IPaymentService.Authorize(AuthorizationRequest request)`. You write `PaymentGatewayAdapter : IPaymentService` that converts the request/response formats. The rest of your platform never knows the SDK exists.

---

### **Q4: How does Adapter support the Open/Closed Principle?**

**Answer**:
The Open/Closed Principle (OCP) states: “Software entities should be **open for extension**, but **closed for modification**.”

Adapter supports OCP in two ways:

1. **Extension without modification**: To support a new third‑party service, you **create a new Adapter class**. You do **not** modify existing Adapters or the client code that uses the `Target` interface.

2. **Stable abstraction**: The client code depends on the `Target` interface (e.g., `IPriceProvider`). As long as new Adapters satisfy that same interface, the client code **does not need to change**.

**Code demonstration**:

```csharp
// Client code – closed for modification
public class PriceService
{
    private readonly IPriceProvider _priceProvider;
    public PriceService(IPriceProvider priceProvider) => _priceProvider = priceProvider;

    public decimal GetCurrentPrice() => _priceProvider.GetPrice();
}

// Adding a new third‑party vendor – open for extension, closed for modification
public class VendorAAdapter : IPriceProvider { /* ... */ }
public class VendorBAdapter : IPriceProvider { /* ... */ }

// Registration (DI)
services.AddScoped<IPriceProvider, VendorAAdapter>(); // Switch at runtime, no code change
```

**If we didn’t use Adapter**: Every new vendor would require modifying `PriceService` (adding a new case in a switch, changing method signatures, etc.) – a direct OCP violation.

---

### **Q5: When would you choose Adapter over Bridge? Provide a decision guideline.**

**Answer**:
The choice hinges on whether you’re **matching incompatible interfaces** (Adapter) or **decoupling an abstraction from its implementation** so both can vary independently (Bridge).

| Choose **Adapter** When... | Choose **Bridge** When... |
|----------------------------|---------------------------|
| You have a **class you cannot modify** (third‑party, legacy, compiled DLL) that needs to work with your interface. | You **own both** the abstraction and implementation and want to separate their lifecycles. |
| The goal is **interface compatibility** – making two existing types work together. | The goal is **runtime variability** – you need to swap implementations or abstractions without recompiling/redeploying the whole system. |
| You have **one specific incompatibility** to resolve (e.g., one method signature mismatch). | You have **multiple dimensions of variation** (e.g., different UI themes + different database back‑ends, each needing independent extension). |
| You need a **thin translation layer** with minimal architectural impact. | You are designing a framework or library where both the "domain" and "platform" dimensions need to evolve separately. |

**Decision guideline**:  
> “If you’re ** importing** something that can’t change → **Adapter**. If you’re ** architecting** something from scratch where abstraction and implementation should evolve independently → **Bridge**.”

**Mentor’s rule of thumb**: “Start with Adapter if you’re integrating existing code. Use Bridge only if you’re designing a new framework where both dimensions are under your control from the outset.”

---

## 🔍 Code-Reading Questions (Detailed Analysis)

### **Q6: What does `PriceAdapter.GetPrice()` do internally?**

**Answer**:
`PriceAdapter.GetPrice()` internally calls `_feed.PushPrice("0", DateTime.UtcNow.ToString())` and returns a hard‑coded `0m`. 

In a real‑world scenario, the Adapter would typically maintain state (e.g., a `_lastPrice` field) that gets updated via a separate method, or it would parse the price from the Adaptee’s response. In the assessment code, it’s a **placeholder translation** that demonstrates the mechanism: the Adapter fulfills the `IPriceProvider` contract by delegating to the Adaptee’s method, even though the Adaptee’s method signature (`PushPrice`) doesn’t match the expected one (`GetPrice`).

**Code flow**:
```
PriceAdapter.GetPrice()
  → _feed.PushPrice("0", "2025-12-14T14:30:00.1234567Z")
  → returns 0m
```

---

### **Q7: If I create `var adapter = new PriceAdapter(new MarketDataFeed());` and call `adapter.GetPrice()`, what side effect occurs?**

**Answer**:
The side effect is that **`MarketDataFeed.PushPrice` is invoked**. In the example, it outputs `📡 Pushed price: 0 at 2025‑12‑14T14:30:00.1234567Z` to the console (or whichever Trace/Listener is active). 

In a real application, `PushPrice` might:
- Send the price to a UI component, message queue, or monitoring system.
- Update a database table of price feeds.
- Trigger analytics events.

The **key takeaway**: The Adapter’s translation method **induces the Adaptee’s behavior** as a side effect of fulfilling the Target interface contract.

---

### **Q8: Could I swap `MarketDataFeed` with a different adaptee without changing `PriceAdapter`?** Why?

**Answer**:
**No**. `PriceAdapter` is **tightly coupled** to `MarketDataFeed`’s method signature `PushPrice(string, string)`. If you tried to pass a different class that doesn’t have `PushPrice(string, string)`, the code wouldn’t compile (or would throw `MissingMethodException` at runtime). 

To swap adaptees, you would need to:
- Create a **new Adapter class** (e.g., `CsvFeedAdapter : IPriceProvider`) that implements the translation for the new class’s interface.
- Or **refactor `PriceAdapter`** to depend on an `IMarketDataFeed` abstraction, but that moves you toward the **Bridge** pattern.

**Lesson**: The Adapter pattern preserves the Adaptee’s interface inside the Adapter; it doesn’t abstract the Adaptee away entirely unless you add another layer of abstraction.

---

### **Q9: Is the `PriceAdapter` tightly coupled to the specific methods of `MarketDataFeed`?** Explain.

**Answer**:
**Yes**. `PriceAdapter` directly invokes `_feed.PushPrice(string, string)`. If `MarketDataFeed` were to:
- Rename the method to `SendPrice(string, string)`,
- Change the parameter types (e.g., `decimal` instead of `string`),
- Remove the method entirely,

the `PriceAdapter` would break (compile error or runtime exception). 

**Why this is often acceptable**: The Adapter’s purpose is to translate **between two specific interfaces**. If the Adaptee’s interface changes, the Adapter needs a small update—a minor cost for the benefit of not rewriting the entire client system. This is why the Adapter is best suited for **stable, versioned third‑party APIs**, or for Adaptees you control (e.g., internal legacy code you’ve marked as `[Obsolete]` but still need to support).

**Contrast with Bridge**: Bridge uses **abstraction** and **implementation** interfaces, so either side can vary independently without breaking the other. Adapter does not provide that level of decoupling; it’s a “one‑way translation.”

---

### **Q10: How would you register `PriceAdapter` in the DI container for a web API?** 

**Answer**:
In ASP.NET Core (minimal API or Controller‑based), register the Adapter as a scoped (or singleton, depending on state) service that implements the target interface:

```csharp
// In Program.cs or Startup.cs
var builder = WebApplication.CreateBuilder(builder);

// 1️⃣ Register the Adaptee (third‑party component)
builder.Services.AddSingleton<MarketDataFeed>();

// 2️⃣ Register the Adapter as the implementation of the target interface
builder.Services.AddScoped<IPriceProvider, PriceAdapter>(); // per‑request lifetime is typical

// Or, if the Adapter has no per‑request state, you could use AddSingleton:
// builder.Services.AddSingleton<IPriceProvider, PriceAdapter>();

// Usage in a minimal API endpoint:
app.MapGet("/price", (IPriceProvider priceProvider) =>
{
    var price = priceProvider.GetPrice();
    var ts = priceProvider.GetTimestamp();
    return Results.Ok(new { Price = price, Timestamp = ts });
});
```

**Lifetime considerations**:
- **Scoped** (default): A new `PriceAdapter` instance per HTTP request. Good if the Adapter holds any request‑scoped state (e.g., a database connection, activity span).
- **Singleton**: The same Adapter instance serves all requests. Only okay if the Adapter is **stateless** (pure translation, no caching, no EF Core DbContext, etc.).
- **Transient**: A new instance every time it’s resolved. Overkill for most Adapters; usually reserved for stateless utility classes.

**Additional tip**: If you need to swap Adapters at runtime (e.g., feature‑flag between VendorA and VendorB), you can use **keyed services**:

```csharp
builder.Services.AddScoped<IPriceProvider>("vendorA", sp => new VendorAAdapter());
builder.Services.AddScoped<IPriceProvider>("vendorB", sp => new VendorBAdapter());

// Resolve: var adapter = sp.GetRequiredKeyedService<IPriceProvider>("vendorA");
```

---

## 🎯 Scenario-Based Questions (Detailed Solutions)

### **Q1: Integrating JWT authentication library into ASP.NET Core middleware**

**Scenario**: New JWT auth library provides `ValidateToken(string token)` but middleware expects `IAuthService.ValidateUser(string username, string password)`. Which pattern and how?

**Answer: Adapter pattern**.

**Structure**:

```csharp
// Target interface expected by the middleware
public interface IAuthService
{
    bool ValidateUser(string username, string password);
}

// Third‑party library (cannot modify)
public class JwtAuthLibrary
{
    public bool ValidateToken(string token) { /* ... */ }
}

// Adapter – the glue
public class JwtAuthAdapter : IAuthService
{
    private readonly JwtAuthLibrary _library;
    private readonly IConfiguration _config;

    public JwtAuthAdapter(JwtAuthLibrary library, IConfiguration config)
    {
        _library = library;
        _config = config;
    }

    public bool ValidateUser(string username, string password)
    {
        // The library only validates a token; we map username/password to a token
        var token = _config["Jwt:DefaultToken"] ?? GenerateFallbackToken(username, password);
        return _library.ValidateToken(token);
    }

    private string GenerateFallbackToken(string username, string password)
    {
        // Simplified: create a token string from credentials (real impl would use JWT spec)
        return $"header.{Convert.ToBase64String(Encoding.UTF8.GetBytes($"{username}:{password}"))}.signature";
    }
}
```

**DI registration**:

```csharp
builder.Services.AddSingleton<JwtAuthLibrary>();
builder.Services.AddSingleton<IAuthService, JwtAuthAdapter>();
```

**Middleware usage**:

```csharp
app.Use(async (context, next) =>
{
    var auth = context.RequestServices.GetRequiredService<IAuthService>();
    var token = context.Request.Headers["Authorization"].FirstOrDefault()?.Split(" ").Last();
    if (await auth.ValidateUser("anonymous", "password")) // or extract user/pass from credentials
    {
        await next(context);
    }
    else
    {
        context.Response.StatusCode = 401;
    }
});
```

**Why Adapter?**  
- The library can’t change (compiled DLL).  
- The middleware contract is fixed.  
- The Adapter mediates, letting both evolve independently.  
- Testable: `JwtAuthAdapter` can be unit‑tested with mock `JwtAuthLibrary`.

---

### **Q2: Against junior developer’s `NotificationService` inheritance proposal**

**Scenario**: Junior dev proposes `class EmailService : NotificationService { override Send() { } }`. You argue for **Composition + Adapter**.

**Key arguments against inheritance**:

1. **Rigid hierarchy** – `EmailService` can never be a `SmsService`, `PushService`, `WebhookService` simultaneously. Inheritance creates a combinatorial explosion.
2. **Violates Single Responsibility** – `NotificationService` would need to know about all channel types (email, SMS, push, etc.), bloating the base class.
3. **Fragile base class** – Any change to `NotificationService.Send()` ripple‑effects all subclasses, even if they don’t use that method.
4. **Testing difficulty** – Inheritance ties tests to the base class implementation; composition allows injecting mocks/stubs for each channel independently.

**Arguments for Composition + Adapter**:

1. **Loose coupling** – Each channel gets its own `INotifier` implementation (`EmailNotifier`, `SmsNotifier`, etc.).
2. **Open/Closed Principle** – Add new channels (e.g., `WhatsAppNotifier`) by creating a new class, no modification to existing code.
3. **Test isolation** – Each notifier can be mocked/stubbed independently in tests.
4. **Flexibility at runtime** – Inject the desired notifier via constructor injection; the caller doesn’t need to know the concrete type.

**Adapter structure**:

```csharp
// Target interface
public interface INotifier
{
    Task SendAsync(string message, string recipient);
}

// Adaptee – third‑party or legacy notification system
public class LegacyNotificationSystem
{
    public void Send(string message, string recipient) { /* ... */ }
}

// Adapter
public class LegacyNotifier : INotifier
{
    private readonly LegacyNotificationSystem _legacy;
    public LegacyNotifier(LegacyNotificationSystem legacy) => _legacy = legacy;
    public Task SendAsync(string message, string recipient)
    {
        _legacy.Send(message, recipient);
        return Task.CompletedTask;
    }
}
```

**DI registration**:

```csharp
builder.Services.AddSingleton<INotifier, LegacyNotifier>();
// Or, per‑channel:
builder.Services.AddScoped<INotifier>(sp => 
    sp.GetRequiredService<INotifier>()); // or keyed services for Email/Sms/Push
```

**Mentor’s take**: “Inheritance is an ‘is‑a’ relationship. If an `EmailService` *is a* `NotificationService` only in the narrow sense of ‘can send notifications,’ but must also be a `DocumentFormatter`, `UserAuthenticator`, etc., inheritance breaks down. **Composition + Adapter** is the robust, scalable answer.”

---

### **Q3: 5 external APIs, each unique “get user profile” signature. Uniform `IUserService.GetProfile()`.**

**Answer**: Create **5 Adapters**, each implementing `IUserService` and wrapping its respective API.

**Interface**:

```csharp
public interface IUserService
{
    Task<UserDto> GetProfile(string userId);
    // other common methods...
}
```

**Adapter examples**:

```csharp
public class ApiOneUserService : IUserService
{
    private readonly HttpClient _http;
    public ApiOneUserService(IHttpClientFactory http) => _http = http.CreateClient("ApiOne");
    public async Task<UserDto> GetProfile(string userId) 
    { 
        var resp = await _http.GetAsync($"/users/{userId}");
        return await resp.Content.ReadFromJsonAsync<UserDto>(); 
    }
}

public class ApiTwoUserService : IUserService
{
    private readonly Dapper _dapper;
    public ApiTwoUserService(IConnectionStringProvider cs) => _dapper = new Dapper(cs.GetConnectionString("ApiTwo"));
    public async Task<UserDto> GetProfile(string userId) 
    { 
        return await _dapper.QueryFirstAsync<UserDto>("SELECT * FROM users WHERE id = @id", new { id = userId }); 
    }
}

// ... ApiThreeUserService, ApiFourUserService, ApiFiveUserService

// DI registration (using keyed services or a factory)
builder.Services.AddScoped<IUserService>(sp => 
    sp.GetRequiredService<IUserService>()); // depends on how you resolve

// Or, with keyed services (if you need to select at runtime):
builder.Services.AddScoped<IUserService>(sp => 
{
    var apiName = sp.GetService<IConfiguration>()["UserApi:Name"] ?? "ApiOne";
    return sp.GetRequiredKeyedService<IUserService>(apiName);
});
```

**Usage in controller**:

```csharp
[ApiController]
[Route("[controller]")]
public class UserController : ControllerBase
{
    private readonly IUserService _userService;
    public UserController(IUserService userService) => _userService = userService;

    [HttpGet("{id}")]
    public async Task<IActionResult> Get(string id) => 
        Ok(await _userService.GetProfile(id));
```

**Why Adapters?**  
- Each API’s quirks (different JSON fields, auth headers, pagination) are encapsulated in its own Adapter.  
- The rest of the system programs to `IUserService` – totally unaware of the 5 underlying APIs.  
- Adding a 6th API = new Adapter class, no changes to controllers or other Adapters.  
- Test each Adapter in isolation; mock the HttpClient/Dapper, etc.

**Mentor’s insight**: “This is a classic **Strategie**/Adapter hybrid scenario. Each Adapter is a ‘strategy’ for fetching user data, and the `IUserService` is the context that uses the strategy. You get the best of both worlds: uniform client code, plus isolated, testable implementations.”

---

## 🏛️ Architecture-Level Questions (Detailed Answers)

### **Q1: In Clean Architecture, where does Adapter fit?** Should the Adapter be in the Application layer, Domain layer, or Infrastructure layer? Explain your reasoning, especially regarding the dependency rule (inner layers cannot depend on outer layers).

**Answer**:
The placement of an Adapter depends on **what** is being adapted and **which direction** the dependency flows. There are three common scenarios:

**Scenario A: Adapter adapts an Infrastructure external service → Adapter in Infrastructure layer, Target interface in Application layer**

```
┌─────────────────────────────────────┐
│          PRESENTATION                │  uses IExternalService (abstraction)
├─────────────────────────────────────┤
│          APPLICATION                 │  ┌─────────────────────┐
│  depends on:                         │  │       INFRASTRUCTURE │
│  - IExternalService (abstraction)    │  │  ExternalService    │
│  - Application services              │  │  (Adaptee)          │
│  └──────────────────────────────────┘  ↑ dependencies point inward
│                                             
├─────────────────────────────────────┤
│          INFRASTRUCTURE               │  implements IExternalService
│  (Adapter implements the interface) │  (Adaptee – third‑party SDK, DB driver)
│                                             
└─────────────────────────────────────┘
```

**How it works**:  
- The **Application layer** defines `IExternalService` (e.g., `IUserRepository`, `IPaymentGateway`).  
- The **Infrastructure layer** contains the Adaptee (e.g., Entity Framework DbContext, AWS SDK, legacy SOAP API) **and** the Adapter class that implements `IExternalService` by wrapping the Adaptee.  
- The **Domain/Presentation layers** depend only on the abstraction `IExternalService` – they never see the Adaptee or the Adapter directly.  
- **Dependency rule compliance**: Inner layers depend on interfaces; the outer layer (Infrastructure) implements those interfaces. This is allowed because the dependency *points inward* (Application → Infrastructure depends on the interface, not the reverse).

**Scenario B: Adapter adapts a Domain entity for an external API** → Adapter in Application layer

```
┌─────────────────────────────────────┐
│          PRESENTATION                │  uses DTO/ApiModel
├─────────────────────────────────────┤
│          APPLICATION                 │  ┌─────────────────────┐
│  depends on:                         │  │       DOMAIN        │
│  - IAdaptedEntity (abstraction)      │  │  Entity, ValueObject │
│  - Application services              │  │  Business rules     │
│  └──────────────────────────────────┘  ↑ dependencies point inward
│                                             
├─────────────────────────────────────┤
│          DOMAIN                      │  
│                                             
├─────────────────────────────────────┤
│          INFRASTRUCTURE               │  (usually no Adapter needed here)
│                                             
└─────────────────────────────────────┘
```

**How it works**:  
- The **Domain layer** defines entities and business rules.  
- The **Application layer** may need to expose those entities to an external API (e.g., a REST endpoint, a message queue).  
- An **Adapter** in the Application layer takes `Domain Entity` → `External DTO/ApiModel`.  
- The Adapter ensures the Domain layer remains pure (no knowledge of JSON, XML, HTTP contracts).  
- The **Infrastructure layer** might still be involved for serialization (System.Text.Json, XML Serializer), but the *business* adaptation lives in Application.

**Scenario C: Adapter adapts a legacy Domain model for new Core model** → Adapter in Domain layer

```
┌─────────────────────────────────────┐
│          PRESENTATION                │  uses NewDto
├─────────────────────────────────────┤
│          APPLICATION                 │  ┌─────────────────────┐
│  depends on:                         │  │       DOMAIN        │
│  - IAdaptedEntity (abstraction)      │  │  OldEntity, NewEntity │
│  - Application services              │  │  Business rules     │
│  └──────────────────────────────────┘  ↑ dependencies point inward
│                                             
├─────────────────────────────────────┤
│          DOMAIN                      │  has Adapter class
│  (OldEntity ←→ NewEntity Adapter)   │
│                                             
├─────────────────────────────────────┤
│          INFRASTRUCTURE               │  (no Adapter needed)
│                                             
└─────────────────────────────────────┘
```

**How it works**:  
- The **Domain layer** contains both the old entity (legacy system) and the new entity (greenfield redesign).  
- An **Adapter class** within the Domain layer translates between them, perhaps mapping fields, normalizing enums, or converting data types.  
- Both the old and new entities can coexist, and the Adapter is the *only* code that knows how to move data between them.  
- No Infrastructure involvement required unless serialization or persistence is concerned.

**Mentor’s definitive guidance**:  

> **“The Adapter’s location is determined by the **direction of the dependency** and the **reason for adaptation**.  
> 
> 1. **If the Adaptee is in Infrastructure** (external SDK, DB driver) → Put the Adapter in **Infrastructure**, implementing the interface the Application layer depends on.  
> 
> 2. **If the Adaptee is a Domain entity** being transformed for Application/Domain use → Put the Adapter in **Application** (or Domain, if it’s pure domain logic).  
> 
> 3. **If the client code (Application/Presentation) depends on a stable interface**, and the Adaptee lives in a different assembly/project → Put the Adapter in **Infrastructure**, implementing the client‑facing interface.  
> 
> **Golden rule**: The **Target interface** (what the client depends on) must always reside in a layer **inner** to the Adapter’s implementation. The Adapter lives in an outer layer, *implementing* the inner interface."

---

### **Q2: How does Adapter interact with CQRS pattern?** Consider a query side that needs to fetch data from a legacy read‑model store with a different API. Should the query handler use an Adapter? Why or why not? How would you implement it?

**Answer**:
**Yes**, the Adapter pattern is **highly appropriate** for the CQRS query side, especially when integrating with legacy read models, external databases, or third‑party analytics services.

**Why use Adapter in CQRS?**

1. **Query handlers should depend on abstractions**, not on the logistics of how data is fetched.  
2. **Legacy read models** often have different schemas, column names, or API contracts. An Adapter isolates those details.  
3. **Future‑proofing**: If you migrate to a new read‑model store, you create a new Adapter; the query handler code stays unchanged.  
4. **Testability**: Query handlers can be tested with a fake Adapter that returns deterministic data, without needing the real legacy store running.

**Implementation example**:

**Target interface** (in the Query side):

```csharp
public interface IUserReadModelGateway
{
    Task<UserDto> GetProfileAsync(string userId);
    Task<IEnumerable<UserDto>> ListActiveUsersAsync();
}
```

**Legacy read‑model store** (the Adaptee – could be a legacy ASP.NET Web API, an old ODBC driver, a stored‑procedure‑only system):

```csharp
// The legacy system – cannot be changed easily
public class LegacyUserReadStore
{
    private readonly string _connectionString;
    public LegacyUserReadStore(string conn) => _connectionString = conn;
    // Legacy method names, odd column names, custom XML format, etc.
    public DataSet GetUserProfile(string userId) { /* ... legacy XML … */ }
    public IList<string> ListActiveEmails() { /* ... */ }
}
```

**Adapter implementation**:

```csharp
public class LegacyUserReadModelGateway : IUserReadModelGateway
{
    private readonly LegacyUserReadStore _legacy;

    public LegacyUserReadModelGateway(LegacyUserReadStore legacy) => _legacy = legacy;

    public async Task<UserDto> GetProfileAsync(string userId)
    {
        // Translate legacy XML/DB result → UserDto
        var ds = _legacy.GetUserProfile(userId);
        var row = ds.Tables[0].Rows[0];
        return new UserDto
        {
            Id = userId,
            Name = row["full_name"].ToString(),   // legacy column name
            Email = row["email_addr"].ToString(), // legacy column name
            IsActive = (bool)row["status_flag"]
        };
    }

    public async Task<IEnumerable<UserDto>> ListActiveUsersAsync()
    {
        var list = new List<UserDto>();
        var ds = _legacy.ListActiveEmails(); // returns DataSet or similar
        foreach (DataRow row in ds.Tables[0].Rows)
        {
            list.Add(new UserDto
            {
                Id = /* derive from row */,
                Name = row["full_name"].ToString(),
                IsActive = true
            });
        }
        return list;
    }
}
```

**Query handler** (clean, dependency‑injected):

```csharp
public class GetUserProfileQueryHandler
{
    private readonly IUserReadModelGateway _gateway;

    public GetUserProfileQueryHandler(IUserReadModelGateway gateway) => _gateway = gateway;

    public async Task<UserDto> Handle(GetUserProfileQuery query)
    {
        return await _gateway.GetProfileAsync(query.UserId);
    }
}
```

**DI registration**:

```csharp
builder.Services.AddScoped<IUserReadModelGateway, LegacyUserReadModelGateway>();
// Or, if you might swap read‑model stores later:
// builder.Services.AddScoped<IUserReadModelGateway>(sp =>
//     sp.GetRequiredService<LegacyUserReadModelGateway>()); // or keyed services
```

**Benefits in CQRS**:

- **Handler purity**: The query handler doesn’t contain SQL, XML parsing, or column‑name strings. It just calls `gateway.GetProfileAsync()`.
- **Single point of change**: If the legacy store’s schema changes, you modify only the Adapter, not all query handlers.
- **Testability**: In unit tests, provide a `FakeUserReadModelGateway` that returns hard‑coded `UserDto` objects; the handler code stays identical.
- **Portability**: If you later migrate to a new read‑model database or Elasticsearch, you create `ElasticsearchUserReadModelGateway : IUserReadModelGateway` and swap the DI registration – handlers remain untouched.

**Mentor’s CQRS insight**:  
> “The query side of CQRS is all about **projection** – transforming source data into the shape the UI or downstream systems need. The Adapter pattern is the natural vehicle for that transformation, especially when the source data lives in a legacy system that you can’t (or shouldn’t) modify directly.”

---

## 💪 Hands‑On Coding Assignment - Solution (Outline)

**Task**: Implement an `EmailAdapter` using the Adapter pattern.

**Solution structure**:

1. **IEmailService interface** (Target):
   ```csharp
   public interface IEmailService
   {
       Task SendEmail(string recipient, string subject, string body);
   }
   ```

2. **SmtpClient‑like class** (Adaptee – compiled DLL, cannot modify):
   ```csharp
   public class SmtpClient
   {
       public void Send(string from, string to, string subject, string body)
       {
           // Simulate sending email
           Console.WriteLine($"📧 Sent from {from} to {to}: {subject}");
       }
   }
   ```

3. **EmailAdapter class** (Adapter):
   ```csharp
   public class EmailAdapter : IEmailService
   {
       private readonly SmtpClient _smtp;
       
       public EmailAdapter(SmtpClient smtp) => _smtp = smtp;
       
       public async Task SendEmail(string recipient, string subject, string body)
       {
           // Translate interface contract to Adaptee contract
           _smtp.Send("no-reply@myapp.com", recipient, subject, body);
       }
   }
   ```

4. **Program.cs** (DI + demonstration):
   ```csharp
   var builder = WebApplication.CreateBuilder();
   builder.Services.AddSingleton<SmtpClient>(s => new SmtpClient()); // or configured via config
   builder.Services.AddScoped<IEmailService, EmailAdapter>();
   
   var app = builder.Build();
   app.MapPost("/email", (IEmailService emailService) =>
   {
       return Results.Ok(new { Message = "Email queued for sending" });
   });
   app.Run();
   ```

5. **xUnit test class**:
   ```csharp
   public class EmailAdapterTests
   {
       [Fact]
       public async Task SendEmail_Forwards_To_SmtpClient()
       {
           // Arrange
           var smtp = new SmtpClient(); // tracks calls via a list or flag
           var adapter = new EmailAdapter(smtp);
           
           // Act
           await adapter.SendEmail("user@example.com", "Hello", "World");
           
           // Assert
           // Verify smtp.Send was called with expected args
           // (In a real test, use a fake SmtpClient that records the call)
       }
   }
   ```

**Design decisions explained**:
- The Adapter’s sole responsibility is **translation** – no business logic, no caching, no persistence.
- It uses **constructor injection** to receive the Adaptee, making it trivially mockable.
- The `IEmailService` interface is the **stable contract** the rest of the codebase depends on.
- The `SmtpClient` remains **untouched** (compiled DLL constraint), which is the primary reason the pattern is needed.

**Submission**: Code + brief explanation of design decisions (as outlined above).
# 📦 Pattern 1: Adapter – Code + Design Decisions

## 1. `IEmailService` Interface (Target)
```csharp
public interface IEmailService
{
    /// <summary>
    /// Sends an email asynchronously to the specified recipient.
    /// </summary>
    Task SendEmail(string recipient, string subject, string body);
}
```
*Defines the contract all email clients depend on. The Adapter will satisfy this interface.*

## 2. `SmtpClient`-like Class (Adaptee – compiled DLL, read‑only)
```csharp
/// <summary>
/// Simulates a third‑party SMTP client whose source we cannot modify.
/// </summary>
public class SmtpClient
{
    /// <summary>
    /// Sends an email message. In a real system this would connect to an SMTP server.
    /// </summary>
    public void Send(string from, string to, string subject, string body)
    {
        // Simulated – no actual mail sent in this demo.
    }
}
```
*This class represents the external dependency we must wrap. Its signature (`Send(string,string,string,string)`) is incompatible with `IEmailService`, so we need an Adapter.*

## 3. `EmailAdapter` Class (Adapter)
```csharp
public class EmailAdapter : IEmailService
{
    private readonly SmtpClient _smtp;

    public EmailAdapter(SmtpClient smtp) => _smtp = smtp;

    public async Task SendEmail(string recipient, string subject, string body)
    {
        // Translate the Target interface contract to the Adaptee's contract.
        // The Adaptee's Send is synchronous; we wrap it in Task.Run to satisfy the async interface.
        await Task.Run(() => _smtp.Send(
            from: "no-reply@myapp.com",
            to: recipient,
            subject: subject,
            body: body));
    }
}
```
*The Adapter's sole responsibility is **translation**. It knows about both interfaces and delegates appropriately. Constructor injection of `SmtpClient` enables DI and testability.*

## 4. `Program.cs` – DI Registration & Usage
```csharp
using Microsoft.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(args);

// 1️⃣ Register the Adaptee (third‑party/compiled component)
builder.Services.AddSingleton<SmtpClient>(_ => new SmtpClient());

// 2️⃣ Register the Adapter as the implementation of the target interface
builder.Services.AddScoped<IEmailService, EmailAdapter>();

var app = builder.Build();

app.MapPost("/send-email", (IEmailService emailService) =>
{
    // Client code depends only on IEmailService – totally unaware of SmtpClient.
    _ = emailService.SendEmail("user@example.com", "Hello", "World");
    return Results.Ok(new { Message = "Email queued for sending" });
});

app.Run();
```

## 4. xUnit Test Class – Verifying Adapter Delegation
```csharp
using Xunit;
using Moq;

public class EmailAdapterTests
{
    [Fact]
    public async Task SendEmail_ForwardsCallToSmtpClient()
    {
        // Arrange
        var mockSmtp = new Mock<SmtpClient>();
        var adapter = new EmailAdapter(mockSmtp.Object);

        // Act
        await adapter.SendEmail("user@example.com", "Test Subject", "Hello World");

        // Assert
        mockSmtp.Verify(
            s => s.Send(
                from: "no-reply@myapp.com",
                to: "user@example.com",
                subject: "Test Subject",
                body: "Hello World"),
            Times.Once);
    }
}
```
*Uses Moq to verify that `EmailAdapter.SendEmail` correctly delegates `Send` to the underlying `SmtpClient` with the expected arguments. This proves the Adapter pattern is working and the real third‑party SDK can be mocked in tests.*

## 5. Brief Explanation of Design Decisions

- **Adapter Pattern Intent**: The core problem was “incompatible interfaces – the platform expects `IEmailService`, but the third‑party SMTP SDK provides `Send(string,string,string,string)`.” The Adapter resolves this without modifying the SDK.
- **Interface Inversion (Dependency Inversion)**: The application layer depends on the stable abstraction `IEmailService`, not on the concrete `SmtpClient`. This makes the system more modular and testable.
- **Constructor Injection**: `EmailAdapter` receives `SmtpClient` via its constructor. This is the standard DI pattern: the dependency is provided by the container, not hard‑coded, and can be swapped (e.g., for a test mock or a different mail service) without changing client code.
- **Async/Wrapping**: The Adaptee’s `Send` is synchronous, but the platform interface `IEmailService` is `async Task`. The Adapter uses `await Task.Run(() => _smtp.Send(...))` to bridge the two worlds cleanly, avoiding blocking threads while preserving the Adaptee’s behavior.
- **Single Responsibility**: The Adapter does one thing – translate calls. It does not perform business logic, logging, or caching. Those concerns can be added later via Decorator or Middleware without touching the Adapter.
- **Testability**: Because the Adaptee is injected, the Adapter can be unit‑tested in isolation using Moq (as demonstrated). The real `SmtpClient` can be replaced with a mock, making integration tests fast and deterministic.
- **DI Lifestyle**: `SmtpClient` is registered as `Singleton` (one instance for the app’s lifetime, typical for connection‑pooled SMTP clients). `EmailAdapter` is `Scoped` (one instance per request), which is appropriate for web APIs where each inbound email request gets its own adapter instance.

*Together, these pieces demonstrate the Adapter pattern’s purpose: enabling collaboration between existing, untouchable code and your own evolving abstractions, while keeping the codebase maintainable, testable, and open/closed compliant.*
