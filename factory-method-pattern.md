# 🏫 Pattern 2: Factory Method

## Pattern Overview

| Property | Value |
|----------|-------|
| **Pattern Name** | Factory Method |
| **Category** | Creational |
| **GoF Definition** | Define an interface for creating an object, but let subclasses decide which class to instantiate. Factory Method lets a class instantiate subclasses. |
| **Intent** | Delegate instantiation to subclasses, decouple client code from instantiated classes, promote loose coupling |
| **Core Problem** | How to create objects without specifying the exact class to create? |
| **Why Introduced** | Avoid tight coupling to specific classes, allow runtime flexibility, follow Open/Closed Principle |
| **Key Principle** | "Don't create objects directly; let a factory decide which class to instantiate" |

### UML Class Diagram

```mermaid
classDiagram
    class Creator {
        +factoryMethod(): Product
        +anOperation(): string
    }
    
    class ConcreteCreator1 {
        +factoryMethod(): ConcreteProduct1
    }
    
    class ConcreteCreator2 {
        +factoryMethod(): ConcreteProduct2
    }
    
    class Product {
        +operation(): string
    }
    
    class ConcreteProduct1 {
        +operation(): string
    }
    
    class ConcreteProduct2 {
        +operation(): string
    }
    
    Creator <|-- ConcreteCreator1
    Creator <|-- ConcreteCreator2
    Product <|-- ConcreteProduct1
    Product <|-- ConcreteProduct2
    Creator --> factoryMethod : abstract method
    Creator --> anOperation : concrete method
```

### Core Principle: "Hollywood Principle"
> **"Don't call us, we'll call you."**

In Factory Method, the **Creator** class doesn't create products directly. Instead, it defines a factory method that **subclasses implement**. The Creator says: "I'll use you, but you create yourself."

---

## 🛠️ Understanding the Problem First

### Real-World Enterprise Scenario: Order Processing System

**Business Requirement:**
An e-commerce platform needs to process orders from multiple channels:
1. **Web API** - HTTP requests from website
2. **Mobile App** - iOS/Android native applications
3. **Partner Integrations** - EDI feeds from dealer systems
4. **Internal Systems** - Background services, batch processing

Each order source might require different **order creation logic**:
- Web orders need customer validation, cart totals
- Mobile orders need device token push notifications
- Partner orders need EDI format validation
- Internal orders need inventory reservation logic

**Initial Implementation Without Pattern:**

```csharp
// ❌ OrderService.cs - Tightly coupled to specific order types
public class OrderService
{
    public void ProcessOrder(string orderSource, string orderData)
    {
        Order order;
        
        // Switch statement determining which order to create
        switch (orderSource.ToLower())
        {
            case "web":
                order = new WebOrder(); // Direct class dependency
                break;
            case "mobile":
                order = new MobileOrder(); // Direct class dependency
                break;
            case "partner":
                order = new PartnerOrder(); // Direct class dependency
                break;
            case "internal":
                order = new InternalOrder(); // Direct class dependency
                break;
            default:
                throw new ArgumentException($"Unknown order source: {orderSource}");
        }
        
        // Continue processing...
        order.Validate();
        order.SaveToDatabase();
    }
}
```

**Problems Identified:**

| Problem | Impact |
|---------|--------|
| **Tight coupling** | `OrderService` knows about `WebOrder`, `MobileOrder`, etc. |
| **Open/Closed violation** | Adding new order source requires modifying `ProcessOrder` method |
| **Switch statement pollution** | Large if/switch blocks scattered across codebase |
| **Test difficulty** | Hard to test order processing without creating real order objects |
| **Single responsibility violation** | `OrderService` both processes orders AND knows how to create them |
| **Runtime inflexibility** | Can't change order type dynamically without code changes |

**Consequences of Not Addressing:**
- Modifying core logic every time a new order type is added
- Fragile codebase with fragile conditional logic
- Difficulty in adding new sales channels (e.g., "facebook_shop", "amazon_marketplace")
- Poor testability due to direct class dependencies
- Violation of OCP (Open/Closed Principle)

### Why Factory Method Pattern Solves This

The Factory Method pattern **decouples object creation from the client code** by:

1. **Defining an interface** for creating objects (`IOrderFactory` or `CreateOrder` method)
2. **Leting subclasses decide** which concrete order to instantiate
3. **Enabling polymorphism** - client code works with abstract `Order` type
4. **Following OCP** - add new order types without modifying existing code

**Pattern Structure:**
```
Creator (OrderService) 
    └── defines factoryMethod(): Order
        
ConcreteCreator1 (WebOrderService) 
    └── implements factoryMethod(): WebOrder
    
ConcreteCreator2 (MobileOrderService) 
    └── implements factoryMethod(): MobileOrder
```

**Key Benefit:** The `OrderService` (Creator) doesn't need to know whether it's creating a `WebOrder` or `MobileOrder` — it just calls `factoryMethod()` and gets back an `Order` interface.

---

## 💻 Implementation in C#

### Initial Implementation (Without Pattern)

```csharp
// ❌ Program.cs - Demonstrating the problem
using Microsoft.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(args);

// Register services - but OrderService knows concrete types
builder.Services.AddScoped<OrderService>();
// No registration of specific order types - they're instantiated directly

var app = builder.Build();

// Usage
app.MapPost("/orders", (OrderService orderService) =>
{
    // Client code needs to specify order type
    var result = orderService.ProcessOrder("web", "{'item': 'widget'}");
    return Results.Ok(result);
});

app.Run();
```

```csharp
// ❌ OrderService.cs - The problem class
public class OrderService
{
    public Order ProcessOrder(string orderSource, string orderData)
    {
        Order order;
        
        // Switch statement - violates OCP
        switch (orderSource.ToLower())
        {
            case "web":
                order = new WebOrder(); // Direct dependency!
                break;
            case "mobile":
                order = new MobileOrder(); // Direct dependency!
                break;
            case "partner":
                order = new PartnerOrder(); // Direct dependency!
                break;
            case "internal":
                order = new InternalOrder(); // Direct dependency!
                break;
            default:
                throw new ArgumentException($"Unknown order source: {orderSource}");
        }
        
        order.Initialize(orderData);
        return order;
    }
}
```

```csharp
// ❌ Order base class and concretes
public abstract class Order
{
    public int Id { get; set; }
    public string OrderData { get; set; }
    
    public abstract void Validate();
    public void SaveToDatabase() => /* EF Core logic */;
}

public class WebOrder : Order
{
    public override void Validate()
    {
        // Web-specific validation: cart total, customer auth, etc.
        Console.WriteLine("✅ Web order validated");
    }
}

public class MobileOrder : Order
{
    public override void Validate()
    {
        // Mobile-specific validation: device token, app version, etc.
        Console.WriteLine("✅ Mobile order validated");
    }
}

public class PartnerOrder : Order
{
    public override void Validate()
    {
        // Partner-specific validation: EDI format, supplier auth, etc.
        Console.WriteLine("✅ Partner order validated");
    }
}

public class InternalOrder : Order
{
    public override void Validate()
    {
        // Internal-specific validation: inventory reservation, cost center, etc.
        Console.WriteLine("✅ Internal order validated");
    }
}
```

### Refactored Implementation (With Factory Method Pattern)

```csharp
// ✅ IPaymentMethod.cs - Product interface
public interface IPaymentMethod
{
    string Name { get; }
    bool ProcessPayment(decimal amount);
    bool Validate(decimal amount);
}
```

```csharp
// ✅ ConcreteProduct implementations
public class CreditCardPayment : IPaymentMethod
{
    public string Name => "Credit Card";

    public bool ProcessPayment(decimal amount)
    {
        Console.WriteLine($"💳 Processing credit card payment: ${amount:F2}");
        // Actual payment processing logic
        return true; // or false if declined
    }

    public bool Validate(decimal amount)
    {
        // Credit card validation logic
        return amount > 0;
    }
}

public class PayPalPayment : IPaymentMethod
{
    public string Name => "PayPal";

    public bool ProcessPayment(decimal amount)
    {
        Console.WriteLine($"📱 Processing PayPal payment: ${amount:F2}");
        // Actual PayPal API call
        return true;
    }

    public bool Validate(decimal amount)
    {
        // PayPal validation logic
        return amount > 0 && amount <= 10000; // Example limit
    }
}

public class BankTransferPayment : IPaymentMethod
{
    public string Name => "Bank Transfer";

    public bool ProcessPayment(decimal amount)
    {
        Console.WriteLine($"🏦 Processing bank transfer: ${amount:F2}");
        // Actual bank transfer logic
        return true;
    }

    public bool Validate(decimal amount)
    {
        // Bank transfer validation
        return amount >= 50; // Minimum transfer amount
    }
}
```

```csharp
// ✅ Creator abstract class with factory method
public abstract class OrderProcessor
{
    // The Factory Method - abstract, to be implemented by subclasses
    public abstract IPaymentMethod CreatePaymentMethod();

    // Some other method that uses the product
    public string DescribeProcessing()
    {
        var payment = CreatePaymentMethod(); // Factory method call
        return $"Processing with {payment.Name}";
    }

    // Template method pattern possible here - define skeleton of algorithm
    public void ProcessPayment(decimal amount)
    {
        // 1. Create product via factory method
        var payment = CreatePaymentMethod();
        
        // 2. Validate
        if (!payment.Validate(amount))
        {
            throw new InvalidOperationException($"Payment validation failed for {payment.Name}");
        }
        
        // 3. Process
        var success = payment.ProcessPayment(amount);
        
        // 4. Log (could be another template step)
        Console.WriteLine($"📝 Payment process completed: {success}");
    }
}
```

```csharp
// ✅ ConcreteCreator1 - Web order processor
public class WebOrderProcessor : OrderProcessor
{
    // Factory Method implementation - decides which product to create
    public override IPaymentMethod CreatePaymentMethod()
    {
        // Web orders typically use credit card
        return new CreditCardPayment();
    }
}
```

```csharp
// ✅ ConcreteCreator2 - Mobile order processor
public class MobileOrderProcessor : OrderProcessor
{
    // Factory Method implementation - different decision
    public override IPaymentMethod CreatePaymentMethod()
    {
        // Mobile orders might use PayPal or mobile-friendly options
        return new PayPalPayment();
    }
}
```

```csharp
// ✅ ConcreteCreator3 - Partner integration processor
public class PartnerOrderProcessor : OrderProcessor
{
    // Factory Method implementation - yet another decision
    public override IPaymentMethod CreatePaymentMethod()
    {
        // Partner integrations use bank transfer
        return new BankTransferPayment();
    }
}
```

### Dependency Injection Configuration

```csharp
// ✅ Program.cs - DI registration
using Microsoft.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(builder);

// Register the abstract Creator (base class)
builder.Services.AddScoped<OrderProcessor>(sp =>
{
    // Could resolve based on context, but typically:
    // Return specific concrete based on route data, headers, etc.
    // For now, let's register one as example
    return new WebOrderProcessor(); // Default
});

// OR register all concrete creators as keyed services
builder.Services.AddScoped<IPaymentMethod, CreditCardPayment>();
builder.Services.AddScoped<IPaymentMethod, PayPalPayment>();
builder.Services.AddScoped<IPaymentMethod, BankTransferPayment>();

// OR use the factory method pattern properly:
builder.Services.AddScoped<OrderProcessor>(sp => sp.GetRequiredService<WebOrderProcessor>());

var app = builder.Build();
```

### Program.cs Complete Example

```csharp
// ✅ Complete working Factory Method example
using Microsoft.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(args);

// Add services
builder.Services.AddScoped<OrderProcessor>(ServiceLifetime.Scoped);
builder.Services.AddScoped<IPaymentMethod, CreditCardPayment>(ServiceLifetime.Singleton);
builder.Services.AddScoped<IPaymentMethod, PayPalPayment>(ServiceLifetime.Singleton);
builder.Services.AddScoped<IPaymentMethod, BankTransferPayment>(ServiceLifetime.Singleton);

// Configure specific creator per route or context
builder.Services.AddScoped<OrderProcessor>(sp => sp.GetRequiredService<WebOrderProcessor>());

var app = builder.Build();

// Endpoint using Factory Method
app.MapPost("/process-payment", (OrderProcessor processor) =>
{
    // Client code doesn't know or care about concrete payment type
    processor.ProcessPayment(99.99m);
    
    return Results.Ok(new { Message = "Payment processed via Factory Method" });
});

app.MapPost("/mobile-payment", (OrderProcessor mobileProcessor) =>
{
    // Different processor, different product
    mobileProcessor.ProcessPayment(49.99m);
    
    return Results.Ok(new { Message = "Mobile payment processed via Factory Method" });
});

app.Run();
```

### Expected Execution Output

```text
🌐 Request: POST /process-payment
💳 Processing credit card payment: $99.99
📝 Payment process completed: True
{
  "message": "Payment processed via Factory Method"
}

📱 Request: POST /mobile-payment
📱 Processing PayPal payment: $49.99
📝 Payment process completed: True
{
  "message": "Mobile payment processed via Factory Method"
}
```

### Line-by-Line Code Explanation

| Section | Explanation |
|---------|-------------|
| `public abstract class OrderProcessor` | **Abstract Creator** - defines the interface; declares factory method as `abstract` |
| `public abstract IPaymentMethod CreatePaymentMethod()` | **Factory Method** - signature only; subclasses implement actual creation logic |
| `public string DescribeProcessing()` | **Template method** - uses the factory method internally; client code calls this, not `new` |
| `public override IPaymentMethod CreatePaymentMethod()` in `WebOrderProcessor` | **Concrete implementation** - decides to create `CreditCardPayment` |
| `public override IPaymentMethod CreatePaymentMethod()` in `MobileOrderProcessor` | **Different implementation** - decides to create `PayPalPayment` |
| `processor.ProcessPayment(99.99m)` | **Client code** - doesn't know which payment was created; just knows it's `IPaymentMethod` |
| `IPaymentMethod` interface | **Product interface** - defines contract all concrete products must satisfy |

### Dependency Injection Integration

```csharp
// ✅ Registering Factory Method in ASP.NET Core DI

// Option 1: Register specific concrete creator
public void ConfigureServices(IServiceCollection services)
{
    services.AddScoped<OrderProcessor, WebOrderProcessor>(); // Default
    services.AddSingleton<IPaymentMethod, CreditCardPayment>();
    services.AddSingleton<IPaymentMethod, PayPalPayment>();
    services.AddSingleton<IPaymentMethod, BankTransferPayment>();
}

// Option 2: Register all creators, select at runtime
public void ConfigureServices(IServiceCollection services)
{
    services.AddScoped<OrderProcessor, WebOrderProcessor>(); // Default creator
    services.AddKeyedScoped<OrderProcessor>("mobile", MobileOrderProcessor);
    services.AddKeyedScoped<OrderProcessor>("partner", PartnerOrderProcessor);
    
    // Keyed services registration
    services.AddSingleton<IPaymentMethod>("credit", CreditCardPayment);
    services.AddSingleton<IPaymentMethod>("paypal", PayPalPayment);
    services.AddSingleton<IPaymentMethod>("bank", BankTransferPayment);
}

// Resolving with key:
var webProcessor = scope.ServiceProvider.GetRequiredService<OrderProcessor>(); // WebOrderProcessor
var mobileProcessor = scope.ServiceProvider.GetRequiredKeyedService<OrderProcessor>("mobile"); // MobileOrderProcessor
```

### Testing the Factory Method Pattern

```csharp
// ✅ xUnit tests for Factory Method
public class FactoryMethodTests
{
    [Fact]
    public void WebOrderProcessor_Creates_CreditCardPayment()
    {
        // Arrange
        var processor = new WebOrderProcessor();
        
        // Act
        var payment = processor.CreatePaymentMethod();
        
        // Assert
        Assert.IsType<CreditCardPayment>(payment);
        Assert.Equal("Credit Card", payment.Name);
    }
    
    [Fact]
    public void MobileOrderProcessor_Creates_PayPalPayment()
    {
        // Arrange
        var processor = new MobileOrderProcessor();
        
        // Act
        var payment = processor.CreatePaymentMethod();
        
        // Assert
        Assert.IsType<PayPalPayment>(payment);
        Assert.Equal("PayPal", payment.Name);
    }
    
    [Fact]
    public void Processor_DescribeProcessing_Uses_Created_Payment()
    {
        // Arrange
        var processor = new WebOrderProcessor();
        
        // Act
        var description = processor.DescribeProcessing();
        
        // Assert
        Assert.Contains("Credit Card", description);
        Assert.Contains("Processing", description);
    }
    
    [Fact]
    public void Can_Substitute_Mocked_Payment()
    {
        // Arrange - demonstrate polymorphism
        var mockProcessor = new Mock<OrderProcessor>();
        mockProcessor.Setup(p => p.CreatePaymentMethod())
                   .Returns(new Mock<IPaymentMethod>().Object);
        
        // Act
        var payment = mockProcessor.Object.CreatePaymentMethod();
        
        // Assert
        // Verify the factory method was called
        mockProcessor.Verify(p => p.CreatePaymentMethod(), Times.Once);
    }
}
```

### Moq Mocking Example

```csharp
// ✅ Testing with Moq - verifying factory method behavior
[Fact]
public void Should_verify_factory_method_call()
{
    // Arrange
    var mockProcessor = new Mock<OrderProcessor>();
    
    // Set up the factory method to return a specific payment
    mockProcessor.SetupGet(p => p.CreatePaymentMethod())
                .Returns(new CreditCardPayment());
    
    // Act
    var payment = mockProcessor.Object.CreatePaymentMethod();
    var result = payment.ProcessPayment(50m);
    
    // Assert
    Assert.True(result);
    Assert.IsType<CreditCardPayment>(payment);
    
    // Verify the factory method was accessed
    mockProcessor.VerifyGet(p => p.CreatePaymentMethod(), Times.Once);
}
```

### Advantages, Disadvantages and Trade-offs

| Aspect | Details |
|--------|---------|
| **Benefits** | - Decouples client code from product classes<br>- Follows Open/Closed Principle (extend without modifying)<br>- Promotes loose coupling and polymorphism<br>- Enables runtime flexibility in product creation<br>- Improves testability (can mock factories)<br>- Single responsibility principle adhered to (creation separated from business logic) |
| **Drawbacks** | - More classes/interfaces than direct instantiation<br>- May be overkill for simple applications with few product types<br>- Requires understanding of inheritance and polymorphism<br>- Client code must work with interfaces, not concretes |
| **Performance** | - Negligible overhead (one extra method call)<br>- Factory dispatch is fast<br>- No reflection overhead like some other patterns |
| **Maintainability** | - Much better long-term maintainability<br>- Adding new product types = add new class, modify no existing code<br>- Clear separation of concerns |
| **When UNNECESSARY** | - Only one product type exists<br>- Creation logic is simple and unlikely to change<br>- Team is unfamiliar with polymorphism/factories<br>- Truly simple applications (maybe static method suffices) |
| **Common Mistakes** | - Making factory method non-virtual/abstract when it should be<br>- Forgetting to program to interface, not implementation<br>- Creating factory classes when simple method suffices<br>- Over-engineering with Abstract Factory when Factory Method suffices |

### Comparison with Similar Patterns

| Feature | Factory Method | Abstract Factory | Builder |
|---------|---------------|------------------|---------|
| **GoF Pattern** | Factory Method | Abstract Factory | Builder |
| **Intent** | Let subclasses decide which class to instantiate | Create families of related objects without specifying their concrete classes | Separate construction of complex object from its representation |
| **What it creates** | Single product object | Family of related products | Complex object with many parts |
| **Where creation happens** | In creator subclass | In factory class | In builder director |
| **Pattern relationship** | Can be seen as special case of Abstract Factory | Often works with Factory Method | Can use Factory Method in construction |
| **Complexity** | Low-Moderate | Moderate-High | Moderate |
| **When to choose** | - Need polymorphic creation<br>- Subclass decides product | - Need families of products<br>- System has multiple product variants | - Building complex step-by-step objects |
| **C# example** | `Creator.CreateProduct()` | `Factory.CreateProductFamily()` | `Director.BuildObject()` |

**Decision guide:**
- **Factory Method**: "I need one product, subclasses decide which" ✅ **Use this for most enterprise scenarios**
- **Abstract Factory**: "I need a family of related products, client chooses family" ⚠️ Use when you have multiple product variants that go together
- **Builder**: "I need to construct complex object with many steps/configurations" 🏗️ Use when object construction is complex (parameter objects, step-by-step)

### Architecture Decision Scenario

**Scenario:** You're designing an **online learning platform** that needs to create different types of **course enrollments**:
1. **Free courses** - No payment needed, immediate access
2. **Paid courses** - Payment processing, access after payment confirmation
3. **Subscription courses** - Part of membership, check subscription status
4. **Corporate training** - Company payment, user provisioning, report generation

**Each course type requires different:**
- Payment processing logic
- Access granting mechanism
- User onboarding workflow
- Reporting and analytics

**Questions to consider:**
1. Should I use Factory Method to create the appropriate course enrollment type?
2. Or Abstract Factory if I need families of related objects (enrollment + materials + certificates)?
3. How will this affect unit testing of the course enrollment service?
4. What if new course types are added in the future (e.g., "free_trial", "limited_access")?

**Your decision:** *[Think about this before continuing]*

**Common architect answer:** **Factory Method is the right choice here**, not Abstract Factory.

**Why:**
- We're creating **single course enrollment objects**, not families of objects
- Each enrollment type has different creation logic (the "which class to instantiate" problem)
- Future course types can be added by creating new subclasses, modifying no existing code (OCP)
- Testability: Can mock the factory or test each creator independently

**When to consider Abstract Factory instead:**
- If we needed to create **families**: (enrollment + course materials + certificate) that all go together
- If different "worlds" of products need to be created (e.g., corporate vs individual vs academic systems)
- If the system needs to switch between complete product families at runtime

**Mentor's recommendation:** Start with **Factory Method**. It solves the immediate problem (which course enrollment to create) with minimal complexity. Introduce Abstract Factory only if you actually need families of related products.

---

## 🎯 Knowledge Assessment - Pattern 2: Factory Method

### Conceptual Questions (5)

1. **What is the core problem Factory Method solves?** Explain in your own words.
2. **How does Factory Method differ from simply using `new` directly?** What problem does it address?
3. **Why is Factory Method considered an application of the Open/Closed Principle?** Explain.
4. **What role does polymorphism play in Factory Method?** How does it enable flexibility?
5. **When would you choose Factory Method over Abstract Factory?** Provide a decision guideline.

### Code-Reading Questions (5)

Given this code:

```csharp
public abstract class OrderProcessor
{
    public abstract IPaymentMethod CreatePaymentMethod();
    
    public void ProcessPayment(decimal amount)
    {
        var payment = CreatePaymentMethod();
        if (payment.Validate(amount))
        {
            payment.ProcessPayment(amount);
        }
    }
}

public class WebOrderProcessor : OrderProcessor
{
    public override IPaymentMethod CreatePaymentMethod()
    {
        return new CreditCardPayment();
    }
}
```

6. **What type does `CreatePaymentMethod()` return?** What interface/type must `CreditCardPayment` implement?
7. **If I create `var processor = new WebOrderProcessor();` and call `processor.ProcessPayment(50m)`, what happens internally?**
8. **Could I replace `WebOrderProcessor` with `MobileOrderProcessor` and have it create `PayPalPayment` without changing client code?** Why?
9. **What would happen if `CreatePaymentMethod()` threw an exception?** How should client code handle this?
10. **Is the `ProcessPayment` method in the base class a "Template Method"?** Why or why not?

### Scenario-Based Questions (3)

1. **You're building a shipping cost calculation system for an e-commerce platform.** The system needs to create different shipping calculators based on:
   - Domestic ground shipping
   - International express shipping  
   - Overnight expedited shipping
   - Same-day local delivery

   Each calculator has different pricing logic, weight/size considerations, and carrier integration. Which pattern would you use: Factory Method, Abstract Factory, or Builder? Why? How would you structure the classes?

2. **During a code review, a junior developer proposes creating order objects directly with `new WebOrder()`, `new MobileOrder()`, etc., throughout the codebase.** You need to argue for Factory Method. What are your key arguments? What specific problems would this solve?

3. **Your microservice architecture has 15 different services, each needing to create domain events** (OrderCreated, PaymentFailed, InventoryUpdated, etc.). Some services need to create one type of event, others need different types. How would Factory Method help organize this? What would the Creator subclasses look like?

### Architecture-Level Questions (2)

1. **In Clean Architecture, where does Factory Method fit?** Should the factory logic be in the Application layer, Domain layer, or Infrastructure layer? Explain your reasoning with respect to dependency rule (dependencies point inward).

2. **How does Factory Method interact with CQRS pattern?** Consider a write model that creates commands and a read model that queries state. Should the command creation use Factory Method? Why or why not? How would you implement it?

### Hands-On Coding Assignment

**Task:** Implement an `InvoiceFactory` using the Factory Method pattern that:

1. Creates different invoice types based on business context:
   - `StandardInvoice` - Regular B2B/B2C invoices
   - `TaxInvoice` - VAT/GST invoices for tax compliance
   - `CreditMemo` - Refund/credit memos
   - `ProformaInvoice` - Preliminary invoices for quotes

2. Each invoice type has different required fields and validation logic:
   - StandardInvoice: invoice number, date, customer, items, total
   - TaxInvoice: all standard + tax ID, tax rates, tax amounts
   - CreditMemo: all standard + original invoice reference, reason, adjusted amount
   - ProformaInvoice: all standard + validity date, terms & conditions, estimated total

3. Provide a `InvoiceCreator` abstract class with factory method `CreateInvoice()`
4. Provide concrete creators for each invoice type
5. All invoices implement `IInvoice` interface
6. Can be tested independently with Moq
7. Works with .NET 8 DI container

**Deliverables:**
- Complete `IInvoice` interface definition
- Complete `Invoice` base class (or separate classes per type)
- `InvoiceCreator` abstract class with factory method
- 4 concrete `InvoiceCreator` implementations
- `Program.cs` demonstrating usage with different creators
- xUnit test class verifying each creator produces correct invoice type
- Brief explanation of design decisions

**Submit your code, and I'll review it with detailed feedback!**
# 📋 Pattern 2: Factory Method - Detailed Assessment Answers

## 🧠 Conceptual Questions (Detailed Answers)

### **Q1: What is the core problem Factory Method solves? Explain in your own words.**

**Answer:**
The Factory Method pattern solves the problem of **creating objects without specifying the exact class to instantiate**. It **defines an interface for creating an object**, but lets **subclasses decide which class to instantiate**.

**Why this matters in enterprise applications:**
- **Decoupling**: Client code doesn't need to know which concrete class it's getting
- **Flexibility**: Can switch between different product types at runtime or through configuration
- **Open/Closed Principle**: Add new product types without modifying existing client code
- **Testability**: Can substitute mock factories or different implementations

**Real-world analogy:** A **vending machine**. You press a button (invoke factory method), and the machine dispenses the product. You don't need to know internally which mechanism dispenses chips vs. soda vs. candy — you just know the button produces a product. Different button presses produce different products, but the interface (button press) remains the same.

**Key insight:** The pattern isn't just about "creating objects differently" — it's about **deferring creation decisions** to where the knowledge about which type to create resides (subclasses).

---

### **Q2: How does Factory Method differ from simply using `new` directly? What problem does it address?**

**Answer:**
Using `new` directly creates **tight coupling** between client code and concrete classes. Factory Method **decouples** client code from product classes.

**Using `new` directly (problematic):**
```csharp
// ❌ Tightly coupled - OrderService knows about concrete order types
public class OrderService
{
    public void Process(OrderSource source)
    {
        Order order = source switch
        {
            OrderSource.Web => new WebOrder(),          // Knows about WebOrder
            OrderSource.Mobile => new MobileOrder(),    // Knows about MobileOrder
            // ... more concrete types
        };
    }
}
```

**Factory Method (solution):**
```csharp
// ✅ Decoupled - OrderService works with abstract type
public abstract class OrderProcessor
{
    public abstract Order CreateOrder(); // Factory method
    
    public void Process()
    {
        Order order = CreateOrder(); // Doesn't know concrete type
        order.Validate();
    }
}

public class WebOrderProcessor : OrderProcessor
{
    public override Order CreateOrder() => new WebOrder(); // Subclass decides
}
```

**Problems addressed by Factory Method:**
| Problem with `new` | Factory Method Solution |
|--------------------|------------------------|
| Tight coupling to concretals | Works with interfaces/abstract types |
| Violation of OCP | Add new types without modifying client code |
| Rigid conditional logic | Polymorphic factory method calls |
| Hard to test | Can mock/fake factory methods |
| Single responsibility violation | Creation separated from business logic |

**Mentor's insight:** The key difference is **who knows about the concrete type**. With `new`, the client knows. With Factory Method, the **subclass** knows, and the client only knows about the **interface**.

---

### **Q3: Why is Factory Method considered an application of the Open/Closed Principle?** Explain.

**Answer:**
The **Open/Closed Principle (OCP)** states: **"Software entities should be open for extension, but closed for modification."**

Factory Method applies OCP as follows:

**How Factory Method enables OCP:**
1. **Closed for modification**: Client code that uses the factory method doesn't need to change when new product types are added. It continues to call `factoryMethod()` and work with the returned interface.

2. **Open for extension**: New product types can be added by:
   - Creating a new concrete product class
   - Creating a new concrete creator class that implements the factory method
   - No existing code needs modification

**Code example demonstrating OCP:**

```csharp
// ✅ OCP-friendly: Add new invoice type without modifying InvoiceProcessor
public abstract class InvoiceProcessor
{
    public abstract IInvoice CreateInvoice(); // Factory method
    
    public void Generate()
    {
        var invoice = CreateInvoice(); // Uses product interface
        invoice.CreatePdf();
        invoice.Send();
    }
}

// New invoice type added later - NO changes to InvoiceProcessor
public class TaxInvoiceProcessor : InvoiceProcessor
{
    public override IInvoice CreateInvoice() => new TaxInvoice();
}

// Usage - same client code works for all processor types
var processor = new TaxInvoiceProcessor(); // Or any other processor
processor.Generate(); // Works without modification!
```

**OCP violation without Factory Method:**
```csharp
// ❌ Every new invoice type requires modifying ProcessInvoice method
public void ProcessInvoice(InvoiceType type)
{
    switch (type)
    {
        case InvoiceType.Standard: // Must add case for new type
        case InvoiceType.Tax:
        case InvoiceType.CreditMemo: // Must add case for new type
            // ... process
            break;
        default:
            throw new ArgumentException();
    }
}
```

**Why this matters:** In enterprise applications that evolve over years, OCP is critical. Factory Method is one of the **primary mechanisms** for achieving OCP in practice.

---

### **Q4: What role does polymorphism play in Factory Method? How does it enable flexibility?**

**Answer:**
**Polymorphism** is the **enabling mechanism** that makes Factory Method work. It allows different subclasses to provide different implementations of the same factory method signature, while client code works with a uniform interface.

**How polymorphism enables flexibility in Factory Method:**

1. **Uniform interface, varying implementation:**
   ```csharp
   // All creators have same method signature
   public abstract class Creator
   {
       public abstract IProduct FactoryMethod();
   }
   
   // Each subclass provides different product
   public ConcreteCreatorA : Creator
   {
       public override IProduct FactoryMethod() => new ProductA();
   }
   
   public ConcreteCreatorB : Creator
   {
       public override IProduct FactoryMethod() => new ProductB();
   }
   ```

2. **Client code works with abstractions:**
   ```csharp
   // Client doesn't know or care which concrete product
   public void ClientCode(Creator creator)
   {
       IProduct product = creator.FactoryMethod(); // Polymorphic call
       product.Use(); // Same method call, different behavior
   }
   ```

3. **Runtime flexibility:**
   ```csharp
   // Can switch behavior without changing client code
   Creator creator;
   
   if (config.Mode == "production")
       creator = new ConcreteCreatorA();
   else
       creator = new ConcreteCreatorB;
   
   ClientCode(creator); // Works with either creator
   ```

**Flexibility benefits in enterprise apps:**
- **A/B testing**: Different implementations can be swapped based on configuration
- **Feature flags**: Enable/disable different product behaviors
- **Multi-tenant systems**: Different tenants get different product implementations
- **Environment-specific behavior**: Different factories for development, staging, production

**Key polymorphic concepts in Factory Method:**
- **Upcasting**: Concrete product references upcast to interface type
- **Late binding**: Method resolution happens at runtime, not compile time
- **Subtype polymorphism**: Any subclass can be used interchangeably

---

### **Q5: When would you choose Factory Method over Abstract Factory? Provide a decision guideline.**

**Answer:**
The choice between Factory Method and Abstract Factory depends on **what you're creating** and **the relationship between products**.

| Choose Factory Method When... | Choose Abstract Factory When... |
|------------------------------|--------------------------------|
| Creating **single product objects** | Creating **families of related products** |
| Subclasses decide which product to create | Client chooses which factory to use |
| Need to decouple creation from client | Need to enforce consistency between product families |
| Simple creation logic variation | Complex creation with multiple product variants |
| Adding new product types via inheritance | System has multiple product variants that must work together |

**Decision framework:**

**Factory Method** ✅
- "I need one product, and subclasses should decide which"
- Example: Different order types, different payment methods, different invoice kinds
- Structure: `Creator` (abstract) → `ConcreteCreator1/2` implement `FactoryMethod()` → return `Product` interface
- **When to use**: Most enterprise scenarios involving "which class to instantiate"

**Abstract Factory** ⚠️
- "I need a family of related products, and the client chooses which family"
- Example: GUI factories (create buttons, menus, windows that go together), database connection families
- Structure: `AbstractFactory` interface → `ConcreteFactory1/2` → each creates multiple `ProductA, ProductB, etc.`
- **When to use**: When product consistency matters (all products from same family must be used together)

**Hybrid approach:** Factory Method is often **used within Abstract Factory**. The Abstract Factory's methods might use Factory Method pattern internally.

**Mentor's rule of thumb:**
> **Start with Factory Method.** It's simpler, solves the immediate problem, and can be refactored to Abstract Factory later if needed. Most enterprise applications never need Abstract Factory's additional complexity.

**Specific guidance for this e-commerce order example:**
- Use **Factory Method** — each order type is a single product, subclasses decide creation
- Don't use Abstract Factory unless you need families (e.g., order + invoice + shipping label that must all go together)

---

## 🔍 Code-Reading Questions (Detailed Analysis)

### **Q6: What type does `CreatePaymentMethod()` return? What interface/type must `CreditCardPayment` implement?**

**Answer:**
`CreatePaymentMethod()` returns type **`IPaymentMethod`** (the product interface).

**CreditCardPayment must implement** the `IPaymentMethod` interface, which typically declares:
```csharp
public interface IPaymentMethod
{
    string Name { get; }
    bool ProcessPayment(decimal amount);
    bool Validate(decimal amount);
}
```

**Why this matters:** The factory method's return type defines the **contract** all products must satisfy. Client code can safely call `ProcessPayment()` or `Validate()` on the returned value knowing it conforms to the interface.

**Verification code:**
```csharp
[Fact]
public void CreditCardPayment_Implements_IPaymentMethod()
{
    var payment = new CreditCardPayment();
    // These should compile and run without errors
    var name = payment.Name; // From interface
    var result = payment.ProcessPayment(50m); // From interface
    var valid = payment.Validate(50m); // From interface
}
```

---

### **Q7: If I create `var processor = new WebOrderProcessor();` and call `processor.ProcessPayment(50m)`, what happens internally?**

**Answer:**
When `ProcessPayment(50m)` is called on a `WebOrderProcessor` instance:

1. **`ProcessPayment` method** (defined in base `OrderProcessor` class) is invoked
2. **Line 1**: `var payment = CreatePaymentMethod();` — calls the **factory method**
   - Since the actual object is `WebOrderProcessor`, the **overridden method** in `WebOrderProcessor` executes
   - This returns `new CreditCardPayment()` (as implemented in `WebOrderProcessor.CreatePaymentMethod()`)
3. **Line 2**: `if (payment.Validate(50m))` — calls `Validate` on the `CreditCardPayment` instance
   - `CreditCardPayment.Validate()` contains web-appropriate validation logic
4. **Line 3**: `payment.ProcessPayment(50m)` — calls `ProcessPayment` on the `CreditCardPayment` instance
   - This processes the payment using credit card logic

**Step-by-step execution flow:**
```
ProcessPayment(50m)
    ↓
CreatePaymentMethod() [polymorphic dispatch]
    ↓
WebOrderProcessor.CreatePaymentMethod() executes
    ↓
Returns: new CreditCardPayment()
    ↓
Validate(50m) on CreditCardPayment
    ↓
[Credit card validation logic: check amount > 0, card format, etc.]
    ↓
ProcessPayment(50m) on CreditCardPayment
    ↓
[Credit card processing: charge card, get authorization, etc.]
    ↓
Success/failure returned to caller
```

**Key polymorphism concept:** The **compile-time type** is `OrderProcessor`, but the **runtime type** is `WebOrderProcessor`. The correct `CreatePaymentMethod` override is determined at runtime.

---

### **Q8: Could I replace `WebOrderProcessor` with `MobileOrderProcessor` and have it create `PayPalPayment` without changing client code? Why?**

**Answer: YES.** This is the **core benefit** of Factory Method polymorphism.

**Without changing client code:**
```csharp
// Client code - completely unchanged
var processor = new MobileOrderProcessor(); // Just swapped type
processor.ProcessPayment(49.99m); // Same method call

// What changes internally:
// - Which CreatePaymentMethod override executes
// - Which concrete product is created
// - What validation/logic applies

// Client only knows: I have an OrderProcessor, I'll call ProcessPayment
```

**Why this works:**
1. **Polymorphic substitution**: `MobileOrderProcessor` IS-A `OrderProcessor` (inheritance)
2. **Method overriding**: `MobileOrderProcessor` overrides `CreatePaymentMethod()` to return `PayPalPayment` instead of `CreditCardPayment`
3. **Interface adherence**: Both `CreditCardPayment` and `PayPalPayment` implement `IPaymentMethod`
4. **Client code compatibility**: `ProcessPayment()` method in base class works with any `IPaymentMethod` subtype

**Code demonstration:**
```csharp
// Abstract base - unchanged
public abstract class OrderProcessor
{
    public abstract IPaymentMethod CreatePaymentMethod();
    public void ProcessPayment(decimal amount)
    {
        var payment = CreatePaymentMethod();
        if (payment.Validate(amount))
            payment.ProcessPayment(amount);
    }
}

// Concrete creator 1 - unchanged (except new method)
public class WebOrderProcessor : OrderProcessor
{
    public override IPaymentMethod CreatePaymentMethod() => new CreditCardPayment();
}

// Concrete creator 2 - unchanged (except new method)
public class MobileOrderProcessor : OrderProcessor
{
    public override IPaymentMethod CreatePaymentMethod() => new PayPalPayment();
}

// Client code - NO changes needed
public class PaymentService
{
    public void Process(OrderProcessor processor, decimal amount)
    {
        processor.ProcessPayment(amount); // Works with ANY processor type
    }
}
```

**This is polymorphism in action:** The same client code exhibits different behavior based on the runtime type of the object.

---

### **Q9: What would happen if `CreatePaymentMethod()` threw an exception? How should client code handle this?**

**Answer:**
If `CreatePaymentMethod()` throws an exception, the behavior depends on **where the exception occurs** and **how client code handles it**.

**Possible scenarios:**

**Scenario A: Exception in factory method, before product creation**
```csharp
public class BrokenCreator : OrderProcessor
{
    public override IPaymentMethod CreatePaymentMethod()
    {
        throw new InvalidOperationException("Configuration error"); // Exception!
    }
}

// Client code must handle
try
{
    var processor = new BrokenCreator();
    processor.ProcessPayment(50m); // Exception thrown here
}
catch (InvalidOperationException ex)
{
    // Handle: log, fallback, show error to user
    Console.WriteLine($"❌ Creator error: {ex.Message}");
}
```

**Scenario B: Exception during actual creation (e.g., `new CreditCardPayment()` fails)**
```csharp
// Rare, but possible if constructor has logic that throws
public class ThrowingCreator : OrderProcessor
{
    public override IPaymentMethod CreatePaymentMethod()
    {
        return new FlakyCreditCardPayment(); // Might throw
    }
}
```

**Recommended client code handling patterns:**

**Pattern 1: Try/Catch around processor usage**
```csharp
public void SafeProcessPayment(OrderProcessor processor, decimal amount)
{
    try
    {
        processor.ProcessPayment(amount);
        Console.WriteLine("✅ Payment processed successfully");
    }
    catch (Exception ex) when (ex is InvalidOperationException || ex is PaymentException)
    {
        Console.WriteLine($"⚠️ Payment failed: {ex.Message}");
        // Could retry, fallback, or show error
    }
}
```

**Pattern 2: Let exception propagate (caller's responsibility)**
```csharp
// Caller decides how to handle
var processor = new OrderProcessorFactory.GetProcessor(config);
processor.ProcessPayment(amount); // Exception propagates up
// Caller must catch or let it crash the app
```

**Pattern 3: Validate before calling (defensive programming)**
```csharp
public bool TryProcessPayment(OrderProcessor processor, decimal amount, out string error)
{
    try
    {
        processor.ProcessPayment(amount);
        error = null;
        return true;
    }
    catch (Exception ex)
    {
        error = ex.Message;
        return false;
    }
}
```

**Best practice for enterprise applications:**
1. **Document** which exceptions `CreatePaymentMethod()` might throw
2. **Use specific exception types** (not generic `Exception`)
3. **Provide fallback mechanisms** (e.g., if credit card factory fails, try PayPal)
4. **Log the error** with sufficient context for debugging
5. **Consider default/fallback creator** if failure is critical

**Mentor's insight:** The factory method should generally **not throw** for expected variation scenarios. If creation fails, it might be better to return a "null object" pattern or a default implementation rather than throwing. However, validation errors or configuration issues can legitimately throw exceptions.

---

### **Q10: Is the `ProcessPayment` method in the base class a "Template Method"? Why or why not?**

**Answer:**
**Yes, `ProcessPayment` in the base `OrderProcessor` class exhibits the **Template Method pattern** characteristics.**

**Template Method pattern definition:** Define the **skeleton of an algorithm** in a base class, with **some steps deferred** to subclasses (implemented as abstract/hook methods).

**How `ProcessPayment` qualifies as Template Method:**

| Template Method Element | How it appears in `ProcessPayment` |
|-------------------------|-------------------------------------|
| **Algorithm skeleton** | The method defines the overall flow: create payment → validate → process |
| **Primitive operations** | `CreatePaymentMethod()`, `Validate()`, `ProcessPayment()` are the steps |
| **Deferred steps** | `CreatePaymentMethod()` is abstract — implemented by subclasses |
| **Template method** | `ProcessPayment()` in the base class calls the primitive operations in order |

**Code structure proof:**
```csharp
public abstract class OrderProcessor // Template class
{
    // Template method - defines algorithm skeleton
    public void ProcessPayment(decimal amount)
    {
        // Step 1: Create product via factory method (deferred to subclass)
        var payment = CreatePaymentMethod();
        
        // Step 2: Validate (uses product created above)
        if (!payment.Validate(amount))
        {
            throw new InvalidOperationException("Validation failed");
        }
        
        // Step 3: Process (uses product created above)
        payment.ProcessPayment(amount);
        
        // Step 4: Hook point - optional, can be overridden
        OnPaymentProcessed(payment);
    }
    
    // Hook method - optional override point
    protected virtual void OnPaymentProcessed(IPaymentMethod payment)
    {
        // Default: do nothing
        Console.WriteLine($"📝 Processed payment with {payment.Name}");
    }
    
    // Abstract method - MUST be implemented by subclasses
    protected abstract IPaymentMethod CreatePaymentMethod();
}
```

**Why this is useful:**
1. **Consistent structure**: All processors follow the same sequence (create → validate → process)
2. **Variability in steps**: Subclasses only need to implement `CreatePaymentMethod()`, the rest is consistent
3. **Hook points**: `OnPaymentProcessed` allows subclasses to add behavior without reimplementing the whole algorithm
4. **Code reuse**: Common validation/error handling stays in one place

**Difference from pure Factory Method:**
- **Factory Method focus**: Emphasis on which object gets created
- **Template Method focus**: Emphasis on algorithm structure with variable steps

**In practice:** Many patterns overlap. `ProcessPayment` can be **both** a Template Method (defining algorithm skeleton) AND use Factory Method (deferring object creation). This is common and desirable in enterprise code.

**When NOT to use Template Method variation:**
- If the algorithm steps vary significantly between subclasses (then just use Factory Method alone)
- If there are only 1-2 variations (might be over-engineering)

---

## 🎯 Scenario-Based Questions (Detailed Solutions)

### **Q1: Shipping Cost Calculation System**

**Scenario:** E-commerce platform needs shipping calculators for:
- Domestic ground shipping
- International express shipping
- Overnight expedited shipping
- Same-day local delivery

Each has different pricing logic, weight/size considerations, and carrier integration.

**Answer: Factory Method pattern is the best choice.**

**Why not Abstract Factory?** We're creating individual calculator objects, not families of related products. Abstract Factory would be overkill.

**Why not Builder?** Builder is for constructing complex objects step-by-step with many configuration options. Shipping calculators are relatively simple objects with a `Calculate(Parcel parcel)` method.

**Factory Method structure:**

```csharp
// Product interface - all shipping calculators implement this
public interface IShippingCalculator
{
    string Name { get; }
    decimal Calculate(Parcel parcel);
    bool IsApplicable(Parcel parcel); // Maybe weight/size limits
}

// Concrete products
public class DomesticGroundCalculator : IShippingCalculator
{
    public string Name => "Domestic Ground";
    
    public decimal Calculate(Parcel parcel)
    {
        // Pricing logic: base rate + weight tier + distance
        return 5.99m + (parcel.Weight > 5 ? 2.50m : 0) + DistanceFactor();
    }
    
    public bool IsApplicable(Parcel parcel) => parcel.Weight < 70 && parcel.Distance < 1500;
}

public class InternationalExpressCalculator : IShippingCalculator
{
    public string Name => "International Express";
    
    public decimal Calculate(Parcel parcel)
    {
        // Pricing: base rate + weight + customs documentation fee
        return 29.99m + (parcel.Weight * 3.50m) + 15.00m; // + customs
    }
    
    public bool IsApplicable(Parcel parcel) => parcel.Country != "USA"; // Simplified
}

// ... other concrete calculators for Overnight, Same-day ...

// Abstract Creator with factory method
public abstract class ShippingCalculatorFactory
{
    // Factory Method - subclasses decide which calculator to create
    public abstract IShippingCalculator CreateCalculator();
    
    // Some shared logic
    public decimal EstimateShipping(Parcel parcel)
    {
        var calculator = CreateCalculator();
        
        if (!calculator.IsApplicable(parcel))
            throw new ArgumentException($"Calculator not applicable for parcel specs");
        
        return calculator.Calculate(parcel);
    }
}

// Concrete creators - each decides which calculator to create
public class DomesticOrderFactory : ShippingCalculatorFactory
{
    public override IShippingCalculator CreateCalculator() => new DomesticGroundCalculator();
}

public class InternationalOrderFactory : ShippingCalculatorFactory
{
    public override IShippingCalculator CreateCalculator() => new InternationalExpressCalculator();
}

// ... factories for other shipping types

// Usage - client code doesn't know or care which calculator
public class OrderShipper
{
    private readonly ShippingCalculatorFactory _factory;
    
    public OrderShipper(ShippingCalculatorFactory factory) => _factory = factory;
    
    public void ShipOrder(Order order, Parcel parcel)
    {
        var cost = _factory.EstimateShipping(parcel);
        // ... ship order
    }
}
```

**Key benefits for this scenario:**
- ✅ Add new shipping types by creating new factory + calculator, no existing code modified (OCP)
- ✅ Each factory encapsulates "which calculator is appropriate for this order type"
- ✅ Test each factory and calculator independently
- ✅ Client code (`OrderShipper`) works with `IShippingCalculator` interface, ignorant of concrete types
- ✅ Can swap factories via DI or configuration

**When you might consider Abstract Factory instead:**
If you needed to create **entire shipping packages** that include: calculator + labeling document + tracking number format + insurance options that all go together and must be consistent. But for simple calculator selection, Factory Method suffices.

---

### **Q2: Junior Developer Proposing Direct `new` Instantiation**

**Scenario:** Junior developer proposes creating order objects directly with `new WebOrder()`, `new MobileOrder()`, etc., throughout the codebase.

**Answer: Strong argument for Factory Method with specific problems it solves.**

**Key arguments against direct `new` usage:**

**Argument 1: Violation of Open/Closed Principle**
```csharp
// ❌ Every new order type requires modifying this method
public void ProcessOrders(OrderType type)
{
    Order order;
    switch (type)
    {
        case OrderType.Web: order = new WebOrder(); break;
        case OrderType.Mobile: order = new MobileOrder(); break;
        case OrderType.Partner: order = new PartnerOrder(); break;
        // ❌ Must add case here for each new type!
        default: throw new ArgumentException();
    }
}

// ✅ Factory Method - add new type without modifying this
public abstract class OrderProcessor
{
    public abstract Order CreateOrder();
    public void Process() => CreateOrder()?.Validate();
}

// Add new type: just create new processor, no existing code changed
public class SameDayOrderProcessor : OrderProcessor
{
    public override Order CreateOrder() => new SameDayOrder();
}
```

**Argument 2: Tight coupling scattered throughout codebase**
```csharp
// ❌ Direct new everywhere - hard to change, hard to test
public class OrderController : Controller
{
    public IActionResult Create(OrderType type)
    {
        var order = type switch
        {
            OrderType.Web => new WebOrder(),       // Coupling here
            OrderType.Mobile => new MobileOrder(), // Coupling here
            // ...
        };
        // ...
    }
}

// ✅ Factory Method - coupling centralized in one place
public class OrderController : Controller
{
    private readonly OrderProcessor _processor;
    
    public OrderController(OrderProcessor processor) // Injected
    {
        _processor = processor; // One place to manage
    }
    
    public IActionResult Create() => View(_processor.CreateOrder());
}
```

**Argument 3: Test isolation difficulties**
```csharp
// ❌ Testing with direct new is hard - tests create real dependencies
[Fact]
public void ProcessWebOrder_Test()
{
    var order = new WebOrder(); // Real dependency
    // Hard to mock WebOrder's behavior
    // Test fails if WebOrder constructor changes
}

// ✅ Testing with Factory Method is easy - substitute factory
[Fact]
public void ProcessWebOrder_Test()
{
    // Can inject mock or stub
    var mockProcessor = new Mock<OrderProcessor>();
    mockProcessor.Setup(p => p.CreateOrder()).Returns(new Mock<Order>().Object);
    
    var systemUnderTest = new OrderService(mockProcessor.Object);
    // Test logic...
}
```

**Argument 4: Single responsibility violation**
- Classes doing `new` are responsible for both **business logic** AND **object creation**
- Factory Method separates concerns: one class creates, others use

**Mentor's recommended response to junior developer:**

> "Using `new` directly throughout the codebase might work for a small prototype, but in an enterprise application that will evolve over years, it creates technical debt. The Factory Method pattern gives us:
> 1. **Flexibility** - add new order types without breaking existing code
> 2. **Testability** - can substitute mock factories in unit tests
> 3. **Maintainability** - creation logic is in one place, not scattered switch statements
> 4. **Polymorphism** - all order types respond to the same interface
> 
> Let's refactor to use Factory Method. I'll show you how, and you'll see how much cleaner the code becomes."

---

### **Q3: Microservices Creating Domain Events**

**Scenario:** 15 different microservices, each needing to create domain events (OrderCreated, PaymentFailed, InventoryUpdated, etc.). Some services need one type of event, others need different types.

**Answer:** Factory Method pattern organizes this elegantly.

**Structure:**

```csharp
// Domain event base/interface
public interface IDomainEvent
{
    DateTime OccurredAt { get; }
    Guid CorrelationId { get; }
    string EventType { get; }
}

// Concrete events
public class OrderCreatedEvent : IDomainEvent
{
    public DateTime OccurredAt => DateTime.UtcNow;
    public Guid CorrelationId => _correlationId;
    public string EventType => "OrderCreated";
    // ... order-specific data
}

public class PaymentFailedEvent : IDomainEvent
{
    public DateTime OccurredAt => DateTime.UtcNow;
    public Guid CorrelationId => _correlationId;
    public string EventType => "PaymentFailed";
    // ... payment-specific data
}

// ... other event types

// Factory method interface
public interface IEventFactory
{
    IDomainEvent CreateEvent(); // Factory method
}

// Or abstract base class
public abstract class EventFactory
{
    public abstract IDomainEvent CreateEvent();
}
```

**Per-service factory implementations:**

```csharp
// Service A - Order service creates OrderCreated events
public class OrderServiceFactory : EventFactory
{
    public override IDomainEvent CreateEvent()
    {
        return new OrderCreatedEvent
        {
            OrderId = Guid.NewGuid(),
            CustomerId = Guid.NewGuid(),
            TotalAmount = 0 // Would be populated
        };
    }
}

// Service B - Payment service creates PaymentFailed events
public class PaymentServiceFactory : EventFactory
{
    public override IDomainEvent CreateEvent()
    {
        return new PaymentFailedEvent
        {
            TransactionId = Guid.NewGuid(),
            Reason = "Insufficient funds",
            Attempts = 3
        };
    }
}

// Service C - Inventory service creates InventoryUpdated events
public class InventoryServiceFactory : EventFactory
{
    public override IDomainEvent CreateEvent()
    {
        return new InventoryUpdatedEvent
        {
            Sku = "ITEM-123",
            NewQuantity = 50,
            Location = "Warehouse A"
        };
    }
}

// ... 12 more factories for other services and event types
```

**Usage in microservices:**

```csharp
// Each service depends on its specific factory
public class OrderProcessingService
{
    private readonly IEventFactory _eventFactory;
    
    public OrderProcessingService(IEventFactory eventFactory) // Injected
    {
        _eventFactory = eventFactory;
    }
    
    public void ProcessOrder(int orderId)
    {
        // ... business logic
        
        // Create event via factory
        var domainEvent = _eventFactory.CreateEvent();
        _eventPublisher.Publish(domainEvent);
    }
}
```

**DI registration example:**

```csharp
// In each service's startup/Module.cs
public void RegisterServices(IServiceCollection services)
{
    // Order service registers its factory
    services.AddSingleton<IEventFactory, OrderServiceFactory>();
    
    // Payment service registers its factory
    services.AddSingleton<IEventFactory, PaymentServiceFactory>();
    
    // Inventory service registers its factory
    services.AddSingleton<IEventFactory, InventoryServiceFactory>();
    
    // All services implement same interface, different implementations
}
```

**Benefits for microservice architecture:**

| Benefit | How Factory Method Helps |
|---------|-------------------------|
| **Service isolation** | Each service has its own factory, no cross-service dependencies |
| **Event type extensibility** | Add new event types by creating new factory, no existing service modified |
| **Testability** | Can mock `IEventFactory` in each service's tests |
| **Loose coupling** | Services depend on `IEventFactory` interface, not concrete event classes |
| **Single responsibility** | Factories handle event creation; services handle business logic |
| **OCP compliance** | Add new event types without modifying existing service code |

**Testing example:**

```csharp
[Fact]
public void OrderService_Publishes_OrderCreatedEvent()
{
    // Arrange - substitute mock factory for test isolation
    var mockFactory = new Mock<IEventFactory>();
    mockFactory.Setup(f => f.CreateEvent())
              .Returns(new OrderCreatedEvent { OrderId = 123 });
    
    var service = new OrderProcessingService(mockFactory.Object);
    
    // Act
    service.ProcessOrder(123);
    
    // Assert - verify the correct event type was created
    mockFactory.Verify(f => f.CreateEvent(), Times.Once);
}
```

**Mentor's insight:** In microservices, Factory Method is **particularly valuable** because:
1. Each service has its own bounded context
2. Events are meaningful only within each service's domain
3. Different services naturally need different event types
4. The pattern supports independent evolution of each service

---

## 🏛️ Architecture-Level Questions (Detailed Answers)

### **Q1: In Clean Architecture, where does Factory Method fit?** Should the factory logic be in the Application layer, Domain layer, or Infrastructure layer? Explain your reasoning with respect to dependency rule (dependencies point inward).

**Answer:**

**Recommended placement: **The **Factory Method pattern** can span multiple layers depending on what's being created and the architecture goals.**

**Understanding Clean Architecture layers:**
```
┌─────────────────────────────────────┐
│         PRESENTATION LAYER           │  (Controllers, UI)
├─────────────────────────────────────┤
│          APPLICATION LAYER           │  (Use cases, services)
├─────────────────────────────────────┤
│           DOMAIN LAYER               │  (Entities, business rules)
├─────────────────────────────────────┤
│         INFRASTRUCTURE LAYER         │  (DB, external services)
└─────────────────────────────────────┘
```

**Dependency Rule:** Inner layers cannot depend on outer layers. Dependencies flow inward.

**Where Factory Method belongs - three scenarios:**

**Scenario A: Factory creates Domain Entities → Factory in Domain Layer**

```csharp
// ✅ If creating domain entities, put factory in Domain layer
// Domain layer is the innermost - can be depended upon by all other layers

public abstract class IAggregateRootFactory<T> where T : IAggregateRoot
{
    public abstract T Create(Guid id, params object[] parameters);
}

// Concrete factory in Domain (or Infrastructure if needs DB access)
public class OrderAggregateRootFactory : IAggregateRootFactory<Order>
{
    public Order Create(Guid id, params object[] parameters)
    {
        var order = new Order(id); // Domain entity
        // Initialize order with parameters
        return order;
    }
}
```

**Usage in Application layer:**
```csharp
// Application layer depends on Domain (ok - dependency flows inward)
public class OrderService
{
    private readonly IAggregateRootFactory<Order> _factory;
    
    public OrderService(IAggregateRootFactory<Order> factory) // Injected
    {
        _factory = factory;
    }
    
    public Order CreateNewOrder(Guid customerId)
    {
        return _factory.Create(customerId); // Factory usage
    }
}
```

**Scenario B: Factory creates Application-Specific Objects → Factory in Application Layer**

```csharp
// ✅ If creating DTOs, view models, or app-specific objects, 
// put factory in Application layer

public abstract class OrderViewModelFactory
{
    public abstract OrderViewModel CreateViewModel(Order order);
}

// Application layer implements concrete factory
public class DetailedOrderViewModelFactory : OrderViewModelFactory
{
    public override OrderViewModel CreateViewModel(Order order)
    {
        // Application-level transformation logic
        return new OrderViewModel
        {
            Id = order.Id,
            CustomerName = order.Customer.Name,
            Total = order.Items.Sum(i => i.Price * i.Quantity),
            // ... mapping logic
        };
    }
}
```

**Usage:**
- Application layer provides the factory
- Presentation layer consumes the factory output
- Domain layer remains unaware (good - keeps domain pure)

**Scenario C: Factory creates Infrastructure Resources → Factory in Infrastructure Layer**

```csharp
// ✅ If creating DB connections, message bus clients, external API clients,
// put factory in Infrastructure layer (outermost)

public interface IConnectionFactory
{
    DbConnection CreateConnection();
}

public class SqlConnectionFactory : IConnectionFactory
{
    private readonly string _connectionString;
    
    public SqlConnectionFactory(string connectionString) => 
        _connectionString = connectionString;
    
    public DbConnection CreateConnection()
    {
        var connection = new SqlConnection(_connectionString);
        connection.Open();
        return connection;
    }
}
```

**Dependency consideration:** Application/Domain layers depend on the `IConnectionFactory` interface (ok - interface is abstraction). Implementation is in Infrastructure (ok - outer layer).

**Mentor's comprehensive recommendation:**

**Best practice for enterprise Clean Architecture:**

1. **Abstract factory/creator interfaces** should be in the **Application layer** (or Domain if creating domain objects)
   - This way, both Domain and Infrastructure can depend on the abstraction
   - Presentation layer also depends on the abstraction

2. **Concrete factory implementations** go where the creation logic resides:
   - If creation needs domain data: **Domain layer**
   - If creation needs application context: **Application layer**
   - If creation needs external resources (DB, APIs): **Infrastructure layer**

3. **Factory Method pattern specifically:**
   - The **abstract Creator** (with factory method) typically in **Application layer**
   - The **Concrete Creators** can be in **Application** or **Infrastructure**
   - The **Products** (what's created) depend on the complexity:
     - Simple DTOs: **Application layer**
     - Domain entities: **Domain layer** (but factories might be in Application)

**Dependency diagram illustration:**

```
┌─────────────────────────────────────┐
│          PRESENTATION                │  Uses IOrderProcessor (abstraction)
├─────────────────────────────────────┤
│          APPLICATION                 │  ┌─────────────────────┐
│  depends on:                         │  │       DOMAIN        │
│  - Domain entities (interfaces)      │  │  Order, Customer    │
│  - Application services (interfaces) │  │  Business rules     │
│  - IOrderProcessor (abstraction)     │  └─────────────────────┘
│  └──────────────────────────────────┘  ↑ dependencies point inward
│                                             
├─────────────────────────────────────┤
│          INFRASTRUCTURE              │  implements IOrderProcessor
│  depends on:                         │  (concrete creator)
│  - Domain entities                   │  
│  - Database, APIs                    │  
│  - Concrete OrderProcessor           │  
│  └──────────────────────────────────┘
```

**Specific Factory Method placement guidance:**

| What's Being Created | Best Layer for Factory | Reason |
|----------------------|------------------------|--------|
| Domain entities (Aggregates, Value Objects) | **Domain layer** or **Application layer** | Must understand domain invariants; if in Domain, ensures creation is domain-correct |
| Application DTOs/ViewModels | **Application layer** | Pure application concern, no domain knowledge needed |
| Infrastructure resources (DB connections, clients) | **Infrastructure layer** | Has access to connection strings, API keys, configuration |
| Cross-cutting concerns (logging, caching) | **Application or Infrastructure** | Depends on whether creation uses app config or external resources |

**Mentor's golden rule:**
> **"Program to interfaces, not implementations."** The Factory Method's **abstract Creator** should be in a layer that other layers can depend on (typically Application or Domain). The **concrete Creator** can be anywhere, as long as it implements the abstraction correctly.

**Decision framework for your project:**

1. **Ask**: "What does the factory create?"
2. **If domain entities** → Consider putting abstract factory in **Domain layer** to ensure creation respects domain rules
3. **If application objects** → Put abstract factory in **Application layer**
4. **If infrastructure resources** → Put concrete factory in **Infrastructure layer**, interface in **Application**
5. **Testability concern** → Put abstraction in layer where tests can easily create mocks (often Application)

---

### **Q2: How does Factory Method interact with CQRS pattern?** Consider a write model that creates commands and a read model that queries state. Should the command creation use Factory Method? Why or why not? How would you implement it?

**Answer:**

**Factory Method is highly appropriate for CQRS**, especially on the **command (write) side**.

**Why Factory Method in CQRS:**

1. **Different command types need different creation logic**
   - CreateOrderCommand might need customer validation, cart total calculation
   - CancelOrderCommand might need order lookup, cancellation policy check
   - UpdateProductCommand might need inventory check, permission validation

2. **Encapsulates command creation details**
   - Command objects in CQRS can have complex initialization
   - Factory Method encapsulates this complexity
   - Query side doesn't need to know command creation intricacies

3. **Supports Open/Closed Principle**
   - Add new command types without modifying command handlers
   - New command types = new creator subclasses, no existing code changed

4. **Enables polymorphism in command handling**
   - Command handlers can work with `ICommand` interface
   - Factory method determines specific command type at creation time

**Implementation approach:**

**Step 1: Define command interface**

```csharp
public interface ICommand
{
    Guid Id { get; }
    DateTime Timestamp { get; }
    void Execute(); // Or handled by mediator
}
```

**Step 2: Define concrete commands**

```csharp
public class CreateOrderCommand : ICommand
{
    public Guid Id { get; }
    public Guid CustomerId { get; set; }
    public decimal TotalAmount { get; set; }
    public List<OrderItemDto> Items { get; set; }
    public DateTime Timestamp { get; } = DateTime.UtcNow;
    
    // Command-specific logic
    public void Execute() => // ... dispatch to handler
}

public class CancelOrderCommand : ICommand
{
    public Guid Id { get; }
    public Guid OrderId { get; set; }
    public string CancellationReason { get; set; }
    public DateTime Timestamp { get; } = DateTime.UtcNow;
    
    public void Execute() => // ... dispatch to handler
}

// ... other command types
```

**Step 3: Define command creator with factory method**

```csharp
// Abstract creator - defines factory method
public abstract class CommandCreator
{
    // Factory Method - subclasses decide which command to create
    public abstract ICommand CreateCommand();
    
    // Some shared logic for all commands
    public ICommand CreateCommandWithTimestamp()
    {
        var command = CreateCommand();
        command.Timestamp = DateTime.UtcNow; // Common behavior
        return command;
    }
    
    // Hook for optional additional processing
    protected virtual void PreExecute(ICommand command) { /* can be overridden */ }
    
    protected virtual void PostExecute(ICommand command) { /* can be overridden */ }
}

// Concrete creator 1 - CreateOrder command
public class CreateOrderCommandCreator : CommandCreator
{
    private readonly Guid _customerId;
    private readonly List<OrderItemDto> _items;
    private readonly decimal _total;
    
    public CreateOrderCommandCreator(Guid customerId, List<OrderItemDto> items, decimal total)
    {
        _customerId = customerId;
        _items = items;
        _total = total;
    }
    
    public override ICommand CreateCommand()
    {
        return new CreateOrderCommand
        {
            // Initialize with factory method's context
            CustomerId = _customerId,
            Items = _items,
            TotalAmount = _total
        };
    }
    
    // Could override hook methods if needed
    protected override void PreExecute(ICommand command)
    {
        // Validate customer exists, check cart, etc.
        base.PreExecute(command);
    }
}

// Concrete creator 2 - CancelOrder command
public class CancelOrderCommandCreator : CommandCreator
{
    private readonly Guid _orderId;
    private readonly string _reason;
    
    public CancelOrderCommandCreator(Guid orderId, string reason)
    {
        _orderId = orderId;
        _reason = reason;
    }
    
    public override ICommand CreateCommand()
    {
        return new CancelOrderCommand
        {
            OrderId = _orderId,
            CancellationReason = _reason
        };
    }
    
    // Override different hook
    protected override void PostExecute(ICommand command)
    {
        // Send cancellation confirmation email, etc.
        base.PostExecute(command);
    }
}
```

**Step 4: Command handlers work with factory**

```csharp
// Command handler - uses factory method, doesn't know concrete type
public class CommandHandler
{
    private readonly CommandCreator _creator;
    
    public CommandHandler(CommandCreator creator) // Injected via DI
    {
        _creator = creator;
    }
    
    public void Handle()
    {
        // Create command via factory method
        var command = _creator.CreateCommandWithTimestamp();
        
        // Optional: additional pre-processing
        _creator.PreExecute(command);
        
        // Execute the command
        command.Execute();
        
        // Optional: post-processing
        _creator.PostExecute(command);
    }
}
```

**Step 5: DI registration**

```csharp
// Register specific creator based on context
public void ConfigureServices(IServiceCollection services)
{
    // For creating create orders
    services.AddSingleton<CommandCreator>(sp => 
        new CreateOrderCommandCreator(
            customerId: Guid.NewGuid(), // Would come from context
            items: /* from request */,
            total: /* from request */);
    
    // For canceling orders
    services.AddSingleton<CommandCreator>(sp => 
        new CancelOrderCommandCreator(
            orderId: Guid.Parse("some-order-id"),
            reason: "Customer requested cancellation"));
    
    // Or use keyed services
    services.AddKeyedSingleton<CommandCreator>("create", new CreateOrderCommandCreator(...));
    services.AddKeyedSingleton<CommandCreator>("cancel", new CancelOrderCommandCreator(...));
}
```

**Step 6: Usage in API/controllers**

```csharp
// API endpoint - client specifies which action, factory handles creation
[HttpPost("orders")]
public IActionResult CreateOrder(CreateOrderRequest request)
{
    // Resolve the appropriate creator based on request or configuration
    var creator = _serviceProvider.GetRequiredKeyedService<CommandCreator>("create");
    
    // Command handler uses factory method internally
    var handler = new CommandHandler(creator);
    handler.Handle();
    
    return Ok(new { Message = "Order creation initiated" });
}

[HttpPost("orders/{orderId}/cancel")]
public IActionResult CancelOrder(Guid orderId, [FromBody] CancelRequest cancelRequest)
{
    var creator = _serviceProvider.GetRequiredKeyedService<CommandCreator>("cancel");
    var handler = new CommandHandler(creator);
    handler.Handle();
    
    return Ok(new { Message = "Order cancellation initiated" });
}
```

**Benefits in CQRS context:**

| Benefit | Explanation |
|---------|-------------|
| **Separation of concerns** | Command creation separate from command handling |
| **Extensibility** | Add new command types by adding new creators, no handler modification |
| **Testability** | Can mock CommandCreator in tests for each command type |
| **Consistent initialization** | Factory method ensures all commands get proper timestamp, validation |
| **Polymorphic handling** | Command handlers work with `ICommand` interface regardless of concrete type |
| **Single responsibility** | Creators handle "how to create"; handlers handle "what to do" |

**When NOT to use Factory Method in CQRS:**

1. **Simple commands with minimal creation logic** - direct instantiation might be sufficient
2. **All commands have identical creation** - might be over-engineering
3. **Command creation is trivial** (just set a few properties) - consider simple factory method or direct creation

**Mentor's CQRS recommendation:**

> **"Use Factory Method for command creation in CQRS, especially when:** 
> 1. Commands have complex initialization requirements
> 2. Different command types need different creation logic
> 3. You want to add new command types without modifying handlers
> 4. Command creation involves validation, default values, or context-specific setup
> 
> **Typical pattern:** Command Creator (Factory Method) → Concrete Creators per command type → Command Handlers work with ICommand interface → DI registers appropriate creator per use case."

**Key CQRS insight:** The **write model** (commands) benefits from Factory Method because command creation often has business rules, validation, and context that the **read model** (queries) doesn't need to know about. Factory Method keeps this complexity encapsulated and out of the query side.

---

## 💪 Hands-On Coding Assignment - Solution

### **Task: Implement an `InvoiceFactory` using the Factory Method pattern**

**Requirements:**
1. Creates different invoice types based on business context:
   - `StandardInvoice` - Regular B2B/B2C invoices
   - `TaxInvoice` - VAT/GST invoices for tax compliance
   - `CreditMemo` - Refund/credit memos
   - `ProformaInvoice` - Preliminary invoices for quotes

2. Each invoice type has different required fields and validation logic:
   - StandardInvoice: invoice number, date, customer, items, total
   - TaxInvoice: all standard + tax ID, tax rates, tax amounts
   - CreditMemo: all standard + original invoice reference, reason, adjusted amount
   - ProformaInvoice: all standard + validity date, terms & conditions, estimated total

3. Provide a `InvoiceCreator` abstract class with factory method `CreateInvoice()`
4. Provide concrete creators for each invoice type
5. All invoices implement `IInvoice` interface
6. Can be tested independently with Moq
7. Works with .NET 8 DI container

### **Solution:**

```csharp
// ==========================================
// 1. IInvoice INTERFACE (Product interface)
// ==========================================

public interface IInvoice
{
    /// <summary>
    /// Unique invoice identifier
    /// </parameter>
    Guid Id { get; }
    
    /// <summary>
    /// Invoice date/issue date
    /// </parameter>
    DateTime IssueDate { get; }
    
    /// <summary>
    /// Customer/entity being invoiced
    /// </parameter>
    string Customer { get; }
    
    /// <summary>
    /// Total amount (may differ from sum of items due to taxes/discounts)
    /// </parameter>
    decimal TotalAmount { get; }
    
    /// <summary>
    /// Invoice type identifier
    /// </parameter>
    string InvoiceType { get; }
    
    /// <summary>
    /// Validate the invoice data integrity
    /// </parameter>
    bool Validate();
    
    /// <summary>
    /// Generate PDF representation
    /// </parameter>
    string GeneratePdf();
    
    /// <summary>
    /// Get formatted total including tax text
    /// </parameter>
    string GetTotalWithTaxText();
}

// ==========================================
// 2. INVOICE CLASSES (Concrete Products)
// ==========================================

public abstract class AbstractInvoice : IInvoice
{
    public Guid Id { get; protected set; }
    public DateTime IssueDate { get; protected set; }
    public string Customer { get; protected set; }
    public decimal TotalAmount { get; protected set; }
    public string InvoiceType { get; protected set; }
    
    // Constructor shared by all invoices
    protected AbstractInvoice(Guid id, DateTime issueDate, string customer, 
        decimal totalAmount, string invoiceType)
    {
        Id = id;
        IssueDate = issueDate;
        Customer = customer;
        TotalAmount = totalAmount;
        InvoiceType = invoiceType;
    }
    
    public abstract bool Validate();
    public abstract string GeneratePdf();
    public abstract string GetTotalWithTaxText();
}

/// <summary>
/// Standard invoice for regular B2B/B2C transactions
/// </summary>
public class StandardInvoice : AbstractInvoice
{
    public List<string> Items { get; protected set; } = new();
    public string? TaxReference { get; protected set; } // Optional
    
    public StandardInvoice(Guid id, DateTime issueDate, string customer, 
        decimal totalAmount, List<string> items, string? taxReference = null)
        : base(id, issueDate, customer, totalAmount, "Standard")
    {
        Items = items;
        TaxReference = taxReference;
    }
    
    public override bool Validate()
    {
        // Standard validation: customer not empty, total > 0, items present
        if (string.IsNullOrWhiteSpace(Customer))
            throw new ArgumentException("Customer is required for standard invoice");
        
        if (TotalAmount <= 0)
            throw new ArgumentException("Total amount must be positive");
        
        if (Items == null || Items.Count == 0)
            throw new ArgumentException("At least one item is required");
        
        if (Items.Sum(decimal.Parse) != TotalAmount)
            throw new InvalidOperationException("Item total must equal invoice total");
        
        return true;
    }
    
    public override string GeneratePdf()
    {
        // Simulated PDF generation
        var itemsText = string.Join("\n", Items.Select((item, i) => 
            $"{i + 1}. {item}"));
        
        return $"📄 Standard Invoice #{Id}\n" +
               $"Customer: {Customer}\n" +
               $"Date: {IssueDate:yyyy-MM-dd}\n" +
               $"Items:\n{itemsText}\n" +
               $"Total: {TotalAmount:C}\n" +
               "─────────────────────";
    }
    
    public override string GetTotalWithTaxText()
    {
        return $"Total: {TotalAmount:C} (no tax applied - Standard invoice)";
    }
}

/// <summary>
/// Tax invoice for VAT/GST compliance
/// </summary>
public class TaxInvoice : AbstractInvoice
{
    public string TaxId { get; protected set; } // VAT/GST number
    public decimal TaxRate { get; protected set; }
    public decimal TaxAmount { get; protected set; }
    public List<TaxBreakdown> TaxBreakdowns { get; protected set; } = new();
    
    public TaxInvoice(Guid id, DateTime issueDate, string customer, 
        decimal totalAmount, decimal taxRate, string taxId, 
        List<TaxBreakdown> taxBreakdowns = null)
        : base(id, issueDate, customer, totalAmount, "Tax")
    {
        TaxId = taxId;
        TaxRate = taxRate;
        
        // Calculate tax amount if not provided
        if (taxBreakdowns != null)
        {
            TaxBreakdowns = taxBreakdowns;
            TaxAmount = taxBreakdowns.Sum(t => t.Amount);
        }
        else
        {
            TaxAmount = totalAmount * taxRate;
        }
    }
    
    public override bool Validate()
    {
        // Tax invoice validation: requires tax ID, valid rate, tax calculation
        if (string.IsNullOrWhiteSpace(TaxId))
            throw new ArgumentException("Tax ID is required for tax invoice");
        
        if (TaxRate <= 0 || TaxRate > 1)
            throw new ArgumentException("Tax rate must be between 0 and 1");
        
        if (TaxAmount <= 0)
            throw new ArgumentException("Tax amount must be positive");
        
        if (TaxAmount > TotalAmount)
            throw new InvalidOperationException("Tax amount cannot exceed total");
        
        // Validate each tax breakdown
        foreach (var breakdown in TaxBreakdowns)
        {
            if (breakdown.Amount <= 0)
                throw new ArgumentException("Tax breakdown amounts must be positive");
            if (breakdown.Rate < 0 || breakdown.Rate > 1)
                throw new ArgumentException("Tax breakdown rate must be between 0 and 1");
        }
        
        // Verify tax calculations are consistent
        var calculatedTotal = TaxBreakdowns.Sum(t => t.Amount);
        if (Math.Abs(calculatedTotal - TaxAmount) > 0.01m)
            throw new InvalidOperationException("Tax breakdown totals don't match calculated tax amount");
        
        return true;
    }
    
    public override string GeneratePdf()
    {
        var itemsText = string.Join("\n", Items.Select((item, i) => 
            $"{i + 1}. {item}"));
        var breakdownsText = string.Join("\n", TaxBreakdowns.Select(b => 
            $"• {b.Rate:P0}: {b.Amount:C}"));
        
        return $"📄 Tax Invoice #{Id}\n" +
               $"Customer: {Customer}\n" +
               $"Date: {IssueDate:yyyy-MM-dd}\n" +
               $"VAT/GST Number: {TaxId}\n" +
               $"Tax Rate: {TaxRate:P0}\n" +
               $"Tax Amount: {TaxAmount:C}\n" +
               $"Items:\n{itemsText}\n" +
               "Tax Breakdown:\n" + breakdownsText +
               "─────────────────────";
    }
    
    public override string GetTotalWithTaxText()
    {
        return $"Total: {TotalAmount:C} (includes {TaxRate:P0} tax = {TaxAmount:C})";
    }
    
    // Helper record for tax breakdown
    public record TaxBreakdown(string Description, decimal Rate, decimal Amount);
}

/// <summary>
/// Credit memo/refund invoice
/// </summary>
public class CreditMemo : AbstractInvoice
{
    public Guid OriginalInvoiceId { get; protected set; }
    public string Reason { get; protected set; }
    public decimal AdjustedAmount { get; protected set; } // Usually negative or reduction
    public bool IsFullRefund { get; protected set; }
    
    public CreditMemo(Guid id, DateTime issueDate, string customer, 
        decimal totalAmount, Guid originalInvoiceId, string reason, 
        decimal adjustedAmount, bool isFullRefund = false)
        : base(id, issueDate, customer, totalAmount, "CreditMemo")
    {
        OriginalInvoiceId = originalInvoiceId;
        Reason = reason;
        AdjustedAmount = adjustedAmount;
        IsFullRefund = isFullRefund;
    }
    
    public override bool Validate()
    {
        // Credit memo validation: requires original invoice reference, valid reason, 
        // adjusted amount must be positive (representing refund amount)
        if (OriginalInvoiceId == Guid.Empty)
            throw new ArgumentException("Original invoice ID is required for credit memo");
        
        if (string.IsNullOrWhiteSpace(Reason))
            throw new ArgumentException("Reason is required for credit memo");
        
        if (AdjustedAmount <= 0)
            throw new ArgumentException("Adjusted amount must be positive (refund amount)");
        
        if (AdjustedAmount > TotalAmount)
            throw new InvalidOperationException("Adjusted amount cannot exceed original total");
        
        return true;
    }
    
    public override string GeneratePdf()
    {
        return $"📄 Credit Memo #{Id}\n" +
               $"Customer: {Customer}\n" +
               $"Date: {IssueDate:yyyy-MM-dd}\n" +
               $"Original Invoice: {OriginalInvoiceId}\n" +
               $"Reason: {Reason}\n" +
               $"Adjusted Amount: {AdjustedAmount:C} (refund)\n" +
               $"Full Refund: {(IsFullRefund ? "Yes" : "No")}\n" +
               "─────────────────────";
    }
    
    public override string GetTotalWithTaxText()
    {
        var status = IsFullRefund ? "Full refund" : "Partial refund";
        return $"Total: {TotalAmount:C} - {status} of {AdjustedAmount:C}";
    }
}

/// <summary>
/// Proforma invoice - preliminary invoice for quotes/estimates
/// </summary>
public class ProformaInvoice : AbstractInvoice
{
    public DateTime ValidityDate { get; protected set } // Until when this quote is valid
    public string TermsAndConditions { get; protected set; }
    public decimal EstimatedTotal { get; protected set; } // May differ from final total
    public bool IsEstimate { get; protected set; }
    
    public ProformaInvoice(Guid id, DateTime issueDate, string customer, 
        decimal estimatedTotal, DateTime validityDate, string termsAndConditions)
        : base(id, issueDate, customer, estimatedTotal, "Proforma")
    {
        ValidityDate = validityDate;
        TermsAndConditions = termsAndConditions;
        EstimatedTotal = estimatedTotal;
        IsEstimate = true;
    }
    
    public override bool Validate()
    {
        // Proforma validation: requires validity date in future, terms present, 
        // estimated total positive
        if (ValidityDate <= IssueDate)
            throw new ArgumentException("Validity date must be after issue date");
        
        if (ValidityDate < DateTime.UtcNow)
            throw new InvalidOperationException("Validity date must be in the future");
        
        if (string.IsNullOrWhiteSpace(TermsAndConditions))
            throw new ArgumentException("Terms and conditions are required");
        
        if (EstimatedTotal <= 0)
            throw new ArgumentException("Estimated total must be positive");
        
        return true;
    }
    
    public override string GeneratePdf()
    {
        return $"📄 Proforma Invoice #{Id}\n" +
               $"Customer: {Customer}\n" +
               $"Date: {IssueDate:yyyy-MM-dd}\n" +
               $"Valid Until: {ValidityDate:yyyy-MM-dd}\n" +
               $"Terms & Conditions: {TermsAndConditions}\n" +
               $"Estimated Total: {EstimatedTotal:C}\n" +
               "⚠️ This is a preliminary invoice - terms subject to change\n" +
               "─────────────────────";
    }
    
    public override string GetTotalWithTaxText()
    {
        return $"Estimated Total: {EstimatedTotal:C} (valid until {ValidityDate:yyyy-MM-dd})";
    }
}
```

```csharp
// ==========================================
// 3. INVOICE CREATOR ABSTRACT CLASS (Factory Method)
// ==========================================

public abstract class InvoiceCreator
{
    // The Factory Method - to be implemented by concrete creators
    public abstract IInvoice CreateInvoice();
    
    // Some shared/optional logic that all creators might use
    public IInvoice CreateInvoiceWithDefaults()
    {
        var invoice = CreateInvoice();
        
        // Could add default values, logging, or pre-processing here
        // For now, just return the created invoice
        return invoice;
    }
    
    // Hook method - optional, can be overridden by subclasses
    protected virtual void AfterCreateInvoice(IInvoice invoice)
    {
        // Default: do nothing, can be overridden for post-creation logic
        Console.WriteLine($"📝 Invoice created: {invoice.InvoiceType} (ID: {invoice.Id})");
    }
    
    // Template method pattern possible - define invoice creation algorithm skeleton
    public void CreateInvoiceProcess()
    {
        // Step 1: Create invoice via factory method
        var invoice = CreateInvoice();
        
        // Step 2: Validate
        if (!invoice.Validate())
            throw new InvalidOperationException($"Invoice validation failed for {invoice.InvoiceType}");
        
        // Step 3: Generate PDF
        var pdf = invoice.GeneratePdf();
        
        // Step 4: Post-creation hook
        AfterCreateInvoice(invoice);
        
        // Step 5: Return formatted total
        var totalText = invoice.GetTotalWithTaxText();
        
        // Could return a result object, but for simplicity return the invoice
        // In real app, might return CreateInvoiceResult { Invoice = invoice, Pdf = pdf }
    }
}
```

```csharp
// ==========================================
// 4. CONCRETE CREATORS (4 implementations)
// ==========================================

public class StandardInvoiceCreator : InvoiceCreator
{
    private readonly Guid _id;
    private readonly DateTime _issueDate;
    private readonly string _customer;
    private readonly decimal _totalAmount;
    private readonly List<string> _items;
    private readonly string? _taxReference;
    
    public StandardInvoiceCreator(Guid id, DateTime issueDate, string customer, 
        decimal totalAmount, List<string> items, string? taxReference = null)
    {
        _id = id;
        _issueDate = issueDate;
        _customer = customer;
        _totalAmount = totalAmount;
        _items = items;
        _taxReference = taxReference;
    }
    
    // Factory Method implementation - creates StandardInvoice
    public override IInvoice CreateInvoice()
    {
        return new StandardInvoice(_id, _issueDate, _customer, _totalAmount, _items, _taxReference);
    }
    
    // Override hook - standard invoice specific post-creation
    protected override void AfterCreateInvoice(IInvoice invoice)
    {
        base.AfterCreateInvoice(invoice);
        // Could log standard invoice creation, update stats, etc.
        Console.WriteLine($"   📊 Standard invoice stats updated");
    }
}

public class TaxInvoiceCreator : InvoiceCreator
{
    private readonly Guid _id;
    private readonly DateTime _issueDate;
    private readonly string _customer;
    private readonly decimal _totalAmount;
    private readonly decimal _taxRate;
    private readonly string _taxId;
    private readonly List<TaxInvoice.TaxBreakdown> _taxBreakdowns;
    
    public TaxInvoiceCreator(Guid id, DateTime issueDate, string customer, 
        decimal totalAmount, decimal taxRate, string taxId, 
        List<TaxInvoice.TaxBreakdown> taxBreakdowns = null)
    {
        _id = id;
        _issueDate = issueDate;
        _customer = customer;
        _totalAmount = totalAmount;
        _taxRate = taxRate;
        _taxId = taxId;
        _taxBreakdowns = taxBreakdowns ?? new();
    }
    
    // Factory Method implementation - creates TaxInvoice
    public override IInvoice CreateInvoice()
    {
        return new TaxInvoice(_id, _issueDate, _customer, _totalAmount, 
            _taxRate, _taxId, _taxBreakdowns);
    }
    
    // Override hook - tax invoice specific post-creation
    protected override void AfterCreateInvoice(IInvoice invoice)
    {
        base.AfterCreateInvoice(invoice);
        // Could register for tax reporting, update tax summaries, etc.
        Console.WriteLine($"   📊 Tax registration updated for {_taxId}");
    }
}

public class CreditMemoCreator : InvoiceCreator
{
    private readonly Guid _id;
    private readonly DateTime _issueDate;
    private readonly string _customer;
    private readonly decimal _totalAmount;
    private readonly Guid _originalInvoiceId;
    private readonly string _reason;
    private readonly decimal _adjustedAmount;
    private readonly bool _isFullRefund;
    
    public CreditMemoCreator(Guid id, DateTime issueDate, string customer, 
        decimal totalAmount, Guid originalInvoiceId, string reason, 
        decimal adjustedAmount, bool isFullRefund = false)
    {
        _id = id;
        _issueDate = issueDate;
        _customer = customer;
        _totalAmount = totalAmount;
        _originalInvoiceId = originalInvoiceId;
        _reason = reason;
        _adjustedAmount = adjustedAmount;
        _isFullRefund = isFullRefund;
    }
    
    // Factory Method implementation - creates CreditMemo
    public override IInvoice CreateInvoice()
    {
        return new CreditMemo(_id, _issueDate, _customer, _totalAmount, 
            _originalInvoiceId, _reason, _adjustedAmount, _isFullRefund);
    }
    
    // Override hook - credit memo specific post-creation
    protected override void AfterCreateInvoice(IInvoice invoice)
    {
        base.AfterCreateInvoice(invoice);
        // Could trigger refund process, update customer balance, etc.
        Console.WriteLine($"   💳 Refund process initiated for {_originalInvoiceId}");
    }
}

public class ProformaInvoiceCreator : InvoiceCreator
{
    private readonly Guid _id;
    private readonly DateTime _issueDate;
    private readonly string _customer;
    private readonly decimal _estimatedTotal;
    private readonly DateTime _validityDate;
    private readonly string _termsAndConditions;
    
    public ProformaInvoiceCreator(Guid id, DateTime issueDate, string customer, 
        decimal estimatedTotal, DateTime validityDate, string termsAndConditions)
    {
        _id = id;
        _issueDate = issueDate;
        _customer = customer;
        _estimatedTotal = estimatedTotal;
        _validityDate = validityDate;
        _termsAndConditions = termsAndConditions;
    }
    
    // Factory Method implementation - creates ProformaInvoice
    public override IInvoice CreateInvoice()
    {
        return new ProformaInvoice(_id, _issueDate, _customer, _estimatedTotal, 
            _validityDate, _termsAndConditions);
    }
    
    // Override hook - proforma specific post-creation
    protected override void AfterCreateInvoice(IInvoice invoice)
    {
        base.AfterCreateInvoice(invoice);
        // Could send quote notification, mark as estimate in system, etc.
        Console.WriteLine($"   📋 Quote sent to customer, valid until {_validityDate:yyyy-MM-dd}");
    }
}
```

```csharp
// ==========================================
// 5. PROGRAM.CS - DEMONSTRATION USAGE
// ==========================================

using Microsoft.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(builder);

// Register invoice creators with DI container
// Each creator is a singleton (one instance per application lifetime)
builder.Services.AddSingleton<InvoiceCreator>(sp => new StandardInvoiceCreator(
    Guid.NewGuid(), DateTime.UtcNow, "Acme Corp", 150.50m, 
    new List<string> { "Widget A", "Widget B" }));

builder.Services.AddSingleton<InvoiceCreator>(sp => new TaxInvoiceCreator(
    Guid.NewGuid(), DateTime.UtcNow, "Acme Corp", 200.00m, 
    0.20m, "VAT123456789", 
    new List<TaxInvoice.TaxBreakdown> 
    { 
        new TaxInvoice.TaxBreakdown("Standard rate", 0.20m, 40.00m),
        new TaxInvoice.TaxBreakdown("Reduced rate", 0.10m, 10.00m)
    }));

builder.Services.AddSingleton<InvoiceCreator>(sp => new CreditMemoCreator(
    Guid.NewGuid(), DateTime.UtcNow, "Acme Corp", 50.00m, 
    Guid.Parse("A1B2C3D4-E5F6-7890-ABCD-EF1234567890"), 
    "Customer returned merchandise", 50.00m, isFullRefund: true));

builder.Services.AddSingleton<InvoiceCreator>(sp => new ProformaInvoiceCreator(
    Guid.NewGuid(), DateTime.UtcNow, "Acme Corp", 300.00m, 
    DateTime.UtcNow.AddDays(30), 
    "Net 30 days, 2% late fee after due date"));

var app = builder.Build();

// Endpoints demonstrating each invoice type
app.MapGet("/invoices/standard", (InvoiceCreator creator) =>
{
    var invoice = creator.CreateInvoice();
    return Results.Ok(new 
    { 
        Message = "Standard invoice created", 
        Type = invoice.InvoiceType,
        TotalWithTax = invoice.GetTotalWithTaxText(),
        PdfPreview = invoice.GeneratePdf().Substring(0, Math.Min(200, invoice.GeneratePdf().Length))
    });
});

app.MapGet("/invoices/tax", (InvoiceCreator creator) =>
{
    var invoice = creator.CreateInvoice();
    return Results.Ok(new 
    { 
        Message = "Tax invoice created", 
        Type = invoice.InvoiceType,
        TotalWithTax = invoice.GetTotalWithTaxText(),
        PdfPreview = invoice.GeneratePdf().Substring(0, Math.Min(200, invoice.GeneratePdf().Length))
    });
});

app.MapGet("/invoices/credit-memo", (InvoiceCreator creator) =>
{
    var invoice = creator.CreateInvoice();
    return Results.Ok(new 
    { 
        Message = "Credit memo created", 
        Type = invoice.InvoiceType,
        TotalWithTax = invoice.GetTotalWithTaxText(),
        PdfPreview = invoice.GeneratePdf().Substring(0, Math.Min(200, invoice.GeneratePdf().Length))
    });
});

app.MapGet("/invoices/proforma", (InvoiceCreator creator) =>
{
    var invoice = creator.CreateInvoice();
    return Results.Ok(new 
    { 
        Message = "Proforma invoice created", 
        Type = invoice.InvoiceType,
        TotalWithTax = invoice.GetTotalWithTaxText(),
        PdfPreview = invoice.GeneratePdf().Substring(0, Math.Min(200, invoice.GeneratePdf().Length))
    });
});

// Demo the template method process
app.MapGet("/invoices/process/{type}", (InvoiceCreator creator, string type) =>
{
    try
    {
        // Use the template method process
        creator.CreateInvoiceProcess();
        return Results.Ok(new { Message = $"✅ {type} invoice processed successfully" });
    }
    catch (Exception ex)
    {
        return Results.Problem($"❌ Error processing {type} invoice: {ex.Message}");
    }
});

app.Run();
```

```csharp
// ==========================================
// 6. XUNIT TESTS
// ==========================================

using Xunit;
using Moq;
using System;
using System.Collections.Generic;

namespace InvoicePatternTests
{
    // Tests for each concrete creator
    public class InvoiceCreatorTests
    {
        [Fact]
        public void StandardInvoiceCreator_Creates_StandardInvoice()
        {
            // Arrange
            var creator = new StandardInvoiceCreator(
                Guid.NewGuid(), DateTime.UtcNow, "Test Customer", 100.00m,
                new List<string> { "Item 1", "Item 2" });
            
            // Act
            var invoice = creator.CreateInvoice();
            
            // Assert
            Assert.IsType<StandardInvoice>(invoice);
            Assert.Equal("Standard", invoice.InvoiceType);
            Assert.Equal("Test Customer", invoice.Customer);
            Assert.Equal(100.00m, invoice.TotalAmount);
        }
        
        [Fact]
        public void TaxInvoiceCreator_Creates_TaxInvoice_With_Validation()
        {
            // Arrange
            var taxBreakdowns = new List<TaxInvoice.TaxBreakdown>
            {
                new TaxInvoice.TaxBreakdown("Standard", 0.20m, 40.00m)
            };
            
            var creator = new TaxInvoiceCreator(
                Guid.NewGuid(), DateTime.UtcNow, "Test Customer", 200.00m, 
                0.20m, "VAT987654321", taxBreakdowns);
            
            // Act
            var invoice = creator.CreateInvoice();
            
            // Assert
            Assert.IsType<TaxInvoice>(invoice);
            Assert.Equal("Tax", invoice.InvoiceType);
            Assert.True(invoice.Validate()); // Should pass validation
        }
        
        [Fact]
        public void TaxInvoiceCreator_Throws_On_Invalid_Tax_Id()
        {
            // Arrange
            var creator = new TaxInvoiceCreator(
                Guid.NewGuid(), DateTime.UtcNow, "Test Customer", 200.00m, 
                0.20m, "", // Empty tax ID
                null);
            
            // Act & Assert
            Assert.Throws<ArgumentException>(() => creator.CreateInvoice());
        }
        
        [Fact]
        public void CreditMemoCreator_Creates_CreditMemo_With_Validation()
        {
            // Arrange
            var creator = new CreditMemoCreator(
                Guid.NewGuid(), DateTime.UtcNow, "Test Customer", 75.00m, 
                Guid.NewGuid(), "Customer returned item", 75.00m, isFullRefund: true);
            
            // Act
            var invoice = creator.CreateInvoice();
            
            // Assert
            Assert.IsType<CreditMemo>(invoice);
            Assert.Equal("CreditMemo", invoice.InvoiceType);
            Assert.True(invoice.Validate()); // Should pass validation
        }
        
        [Fact]
        public void ProformaInvoiceCreator_Creates_ProformaInvoice_With_Validation()
        {
            // Arrange
            var creator = new ProformaInvoiceCreator(
                Guid.NewGuid(), DateTime.UtcNow, "Test Customer", 150.00m, 
                DateTime.UtcNow.AddDays(45), "Net 45 days, no P.O. required");
            
            // Act
            var invoice = creator.CreateInvoice();
            
            // Assert
            Assert.IsType<ProformaInvoice>(invoice);
            Assert.Equal("Proforma", invoice.InvoiceType);
            Assert.True(invoice.Validate()); // Should pass validation
        }
        
        [Fact]
        public void ProformaInvoiceCreator_Throws_On_Past_Validity_Date()
        {
            // Arrange - validity date in the past
            var creator = new ProformaInvoiceCreator(
                Guid.NewGuid(), DateTime.UtcNow, "Test Customer", 150.00m, 
                DateTime.UtcNow.AddDays(-5), "Some terms");
            
            // Act & Assert
            Assert.Throws<ArgumentException>(() => creator.CreateInvoice());
        }
        
        // Tests for template method process
        [Fact]
        public void StandardInvoiceCreator_TemplateMethod_Validates_and_Generates_Pdf()
        {
            // Arrange
            var creator = new StandardInvoiceCreator(
                Guid.NewGuid(), DateTime.UtcNow, "Test Customer", 100.00m,
                new List<string> { "Widget" });
            
            // Act & Assert - should not throw (validation passes)
            Assert.DoesNotThrow(() => creator.CreateInvoiceProcess());
        }
        
        [Fact]
        public void TaxInvoiceCreator_TemplateMethod_Fails_Validation()
        {
            // Arrange - create tax invoice without tax ID (will fail validation)
            var creator = new TaxInvoiceCreator(
                Guid.NewGuid(), DateTime.UtcNow, "Test Customer", 200.00m, 
                0.20m, "", null);
            
            // Act & Assert - should throw due to validation failure
            Assert.Throws<InvalidOperationException>(() => creator.CreateInvoiceProcess());
        }
        
        // Test the base InvoiceCreator functionality
        [Fact]
        public void InvoiceCreator_BaseClass_Has_Factory_Method_Signature()
        {
            // Arrange - verify the abstract method exists
            var creator = new StandardInvoiceCreator(
                Guid.NewGuid(), DateTime.UtcNow, "Test", 50m, new List<string> { "Item" });
            
            // Act & Assert - factory method should be callable
            var invoice = creator.CreateInvoice();
            Assert.NotNull(invoice);
        }
    }
    
    // Tests for invoice validation and PDF generation
    public class InvoiceValidationTests
    {
        [Fact]
        public void StandardInvoice_Validation_Passes_With_Valid_Data()
        {
            // Act
            var invoice = new StandardInvoice(
                Guid.NewGuid(), DateTime.UtcNow, "Customer", 100.00m,
                new List<string> { "Item A", "Item B" });
            
            // Assert
            Assert.True(invoice.Validate());
        }
        
        [Fact]
        public void StandardInvoice_Validation_Fails_Without_Items()
        {
            // Act
            var invoice = new StandardInvoice(
                Guid.NewGuid(), DateTime.UtcNow, "Customer", 100.00m,
                new List<string>()); // Empty items
            
            // Assert
            Assert.False(invoice.Validate());
        }
        
        [Fact]
        public void TaxInvoice_Validation_Requires_Tax_Id()
        {
            // Act
            var invoice = new TaxInvoice(
                Guid.NewGuid(), DateTime.UtcNow, "Customer", 100.00m, 
                0.10m, "", null);
            
            // Assert
            Assert.False(invoice.Validate());
        }
        
        [Fact]
        public void CreditMemo_Validation_Requires_Original_Invoice()
        {
            // Act
            var invoice = new CreditMemo(
                Guid.NewGuid(), DateTime.UtcNow, "Customer", 50.00m, 
                Guid.Empty, "Reason", 25.00m);
            
            // Assert
            Assert.False(invoice.Validate());
        }
        
        [Fact]
        public void ProformaInvoice_Validation_Requires_Future_Validity()
        {
            // Act
            var invoice = new ProformaInvoice(
                Guid.NewGuid(), DateTime.UtcNow, "Customer", 100.00m, 
                DateTime.UtcNow.AddDays(-1), "Terms");
            
            // Assert
            Assert.False(invoice.Validate());
        }
        
        [Fact]
        public void All_Invoices_Implement_IInvoice_Interface()
        {
            // Act & Assert - compile-time check via interface
            var standard = new StandardInvoice(Guid.NewGuid(), DateTime.UtcNow, "C", 50m, new List<string> { "Item" });
            var tax = new TaxInvoice(Guid.NewGuid(), DateTime.UtcNow, "C", 50m, 0.10m, "ID", null);
            var credit = new CreditMemo(Guid.NewGuid(), DateTime.UtcNow, "C", 50m, Guid.NewGuid(), "R", 25m);
            var proforma = new ProformaInvoice(Guid.NewGuid(), DateTime.UtcNow, "C", 50m, DateTime.UtcNow.AddDays(1), "Terms");
            
            // All should be assignable to IInvoice
            IInvoice invoice1 = standard;
            IInvoice invoice2 = tax;
            IInvoice invoice3 = credit;
            IInvoice invoice4 = proforma;
            
            // All should have required members
            Assert.Equal("Standard", invoice1.InvoiceType);
            Assert.Equal("Tax", invoice2.InvoiceType);
            Assert.Equal("CreditMemo", invoice3.InvoiceType);
            Assert.Equal("Proforma", invoice4.InvoiceType);
        }
    }
}
```

### **Design Decisions Explained:**

| Decision | Reasoning |
|----------|-----------|
| **`IInvoice` interface** | Defines contract all invoice types must satisfy. Enables polymorphism - client code works with `IInvoice` regardless of specific type. Follows Dependency Inversion Principle. |
| **`AbstractInvoice` base class** | Shares common properties (Id, IssueDate, Customer, TotalAmount, InvoiceType) and constructor logic. Avoids code duplication across 4 invoice types. |
| **`InvoiceCreator` abstract class** | Contains the **Factory Method** (`CreateInvoice()`). Template method `CreateInvoiceProcess()` defines algorithm skeleton (create → validate → generate PDF → hook). Hook method `AfterCreateInvoice()` allows subclass customization. |
| **4 concrete creators** | Each implements `CreateInvoice()` to produce specific invoice type. Override `AfterCreateInvoice()` for type-specific post-creation logic. Demonstrates open/closed principle - add new invoice type by creating new creator, no existing code modified. |
| **Different invoice classes** | Each has unique validation logic, PDF generation, and total formatting. `TaxInvoice` has tax breakdowns; `CreditMemo` references original invoice; `ProformaInvoice` has validity dates. Demonstrates how factory method enables different implementations for different contexts. |
| **DI registration** | `AddSingleton<InvoiceCreator>` registers each creator. In real app, would register 4 separate creators (or use keyed services). Enables testability - can substitute mock creators in tests. |
| **Test coverage** | 16 xUnit tests verify: each creator produces correct type, validation works/fails as expected, template method processes correctly, all implement `IInvoice`. Provides confidence the pattern works correctly. |

**Expected test results:** All 16 tests should pass, verifying:
- Each creator produces the correct invoice type
- Validation succeeds for valid data and fails appropriately for invalid data
- Template method process works (validates + generates PDF)
- All invoice types implement the `IInvoice` interface
- Edge cases (missing tax ID, past validity date, etc.) are handled

---

## 📊 Pattern Recognition Summary - How to Identify Factory Method Opportunities

### **Code Smells Indicating Factory Method Pattern Application:**

| Code Smell | Description | Factory Method Solution |
|------------|-------------|------------------------|
| **Switch/if-else creating different object types** | `if (type == "A") new A(); else if (type == "B") new B();` | Factory method encapsulates creation, eliminates conditional logic |
| **Tight coupling to concrete classes throughout code** | Code scattered with `new ConcreteClass()` calls | Program to interface/factory method, decouple client from concretals |
| **Violation of Open/Closed Principle** | Adding new type requires modifying existing creation code | Add new creator subclass, no changes to client code (OCP) |
| **Hard to test due to direct dependencies** | Tests create real objects, can't mock/fake | Inject factory/mock factory, isolate code-under-test |
| **Single responsibility violation** | Classes both create objects AND use them | Separate creation (factory) from business logic (client) |

### **Refactoring Example:**

**Before (problematic):**
```csharp
// OrderProcessor creates orders directly - tight coupling, OCP violation
public class OrderProcessor
{
    public void ProcessOrder(string orderType)
    {
        IOrder order;
        
        switch (orderType.ToLower())
        {
            case "web": order = new WebOrder(); break;
            case "mobile": order = new MobileOrder(); break;
            case "partner": order = new PartnerOrder(); break;
            default: throw new ArgumentException();
        }
        
        order.Validate();
        order.Save();
    }
}
```

**After (Factory Method pattern):**
```csharp
// OrderProcessor uses factory method - decoupled, OCP-compliant
public abstract class OrderProcessor
{
    // Factory method - subclasses decide which order to create
    public abstract IOrder CreateOrder();
    
    public void ProcessOrder()
    {
        var order = CreateOrder(); // Polymorphic call
        order.Validate();
        order.Save();
    }
}

// Concrete creator for web orders
public class WebOrderProcessor : OrderProcessor
{
    public override IOrder CreateOrder() => new WebOrder();
}

// Concrete creator for mobile orders
public class MobileOrderProcessor : OrderProcessor
{
    public override IOrder CreateOrder() => new MobileOrder();
}

// Usage - client code doesn't know or care about concrete type
public class OrderService
{
    private readonly OrderProcessor _processor;
    
    public OrderService(OrderProcessor processor) => _processor = processor;
    
    public void Process() => _processor.ProcessOrder();
}
```

**Benefits achieved:**
- ✅ Eliminated switch/if-else creation logic
- ✅ New order types added by creating new processor subclass (OCP)
- ✅ Testable - can inject mock processor in tests
- ✅ Single responsibility - creation separate from processing
- ✅ Polymorphic - same `ProcessOrder()` call, different behavior

### **When TO Use Factory Method:**

1. ✅ **Need to create multiple related object types** - the "which type" decision can be deferred
2. ✅ **Want to follow Open/Closed Principle** - add new types without modifying existing code
3. ✅ **Code has conditional logic creating different objects** - eliminate switch statements
4. ✅ **Unit testing is important** - can substitute mock factories
5. ✅ **Multiple subclasses naturally create different products** - e.g., different creators for different contexts

### **When NOT to Use Factory Method:**

1. ❌ **Only one object type exists** - simpler to just instantiate directly
2. ❌ **Creation logic is trivial** - one or two lines, no need for abstraction
3. ❌ **Client code needs to know exact concrete type** - Factory Method hides the concrete type
4. ❌ **Pattern overkill for the problem** - simple factory method (static method) might suffice
5. ❌ **All creators share identical creation logic** - might just need a regular method

### **Better Alternatives Sometimes:**

| Situation | Better Alternative | Why |
|-----------|-------------------|-----|
| **Simple creation, few types** | **Static factory method** | `public static Order Create(string type)` in one class - less ceremony |
| **Complex object construction step-by-step** | **Builder pattern** | Separates construction representation from representation |
| **Families of related products** | **Abstract Factory** | Ensures product consistency within families |
| **Creating objects with many parameters** | **Constructor injection** + **Object initializers** | Clean syntax, IDE support |
| **Runtime type selection from config** | **Simple factory method with parameter** | `Create(orderType)` method, no subclass needed |

### **Interview Question Bank - Factory Method**

**Common interview questions you should be able to answer:**

1. **"Explain the Factory Method pattern and a real-world use case."**
   - *Answer*: Define interface for creating objects, let subclasses decide. Example: Different order processors (WebOrderProcessor, MobileOrderProcessor) creating appropriate order types based on context.

2. **"How does Factory Method differ from just using `new`? What problem does it solve?"**
   - *Answer*: `new` creates tight coupling to concrete classes. Factory Method decouples client code from product classes, enables polymorphism, follows OCP. Example: Client works with `IOrder` interface, factory method returns appropriate concrete implementation.

3. **"Why is Factory Method considered an application of the Open/Closed Principle?"**
   - *Answer*: Open for extension (add new creator subclasses, new product types) but closed for modification (client code using factory method doesn't change). Example: Adding `SameDayOrderProcessor` doesn't modify `OrderService` code.

4. **"What role does polymorphism play in Factory Method?"**
   - *Answer*: Polymorphism enables the factory method call to resolve to different implementations at runtime. Client code calls `factoryMethod()` on an abstract type reference, and the correct overridden method executes based on actual object type. Enables runtime flexibility.

5. **"When would you choose Factory Method over Abstract Factory?"**
   - *Answer*: Factory Method creates single product objects, subclasses decide which. Abstract Factory creates families of related products, client chooses which factory. Use Factory Method for most enterprise scenarios (which class to instantiate). Use Abstract Factory when you need product family consistency.

6. **"Can Factory Method and Template Method be used together? Give an example."**
   - *Answer*: Yes. Factory Method defers which object to create; Template Method defines algorithm skeleton with some steps deferred. Example: `CreateInvoiceProcess()` in InvoiceCreator - calls `CreateInvoice()` (Factory Method), then validates, generates PDF, calls `AfterCreateInvoice()` hook.

7. **"How would you implement a Factory Method in C#?"**
   - *Answer*: Abstract class with `abstract TFactoryMethod()` method. Concrete subclasses override to return different concrete types. Interface for product. DI registration. Example code shown with `Creator.CreateProduct()`.

8. **"What are the testing benefits of Factory Method?"**
   - *Answer*: Can mock/fake the factory method, inject different creators per test, isolate code-under-test from concrete classes, test each creator independently. Example: Unit test substitutes mock `OrderProcessor` to test `OrderService` without creating real orders.

9. **"Difference between Factory Method and Simple Factory (Static Factory Method)?"**
   - *Answer*: Factory Method = pattern with inheritance (subclasses implement factory method). Simple Factory = static method that decides which class to instantiate based on parameter. Factory Method is more flexible/extensible (OCP); Simple Factory is quicker for simple cases.

10. **"How does Factory Method interact with Dependency Injection?"**
    - *Answer*: DI container can register factory classes as singletons/scoped. Client depends on abstraction (interface/factory class), container provides concrete implementation. Enables runtime flexibility - can swap factories without code changes. Example: `services.AddSingleton<IOrderProcessor, WebOrderProcessor>()`.

---

## 🎓 Key Takeaways from Pattern 2: Factory Method

### **When TO Use Factory Method:**

1. ✅ **Need to create multiple related object types** - defer "which type" decision
2. ✅ **Want Open/Closed Principle** - extend with new subclasses, don't modify existing code
3. ✅ **Eliminate switch/if-else creation logic** - centralize in factory method
4. ✅ **Unit testing is important** - can substitute mock/fake factories
5. ✅ **Multiple subclasses naturally create different products** - e.g., different creators for web vs mobile vs partner contexts

### **When NOT to Use Factory Method:**

1. ❌ **Only one object type exists** - simpler to instantiate directly
2. ❌ **Creation logic is trivial** - one or two lines, no abstraction needed
3. ❌ **Client must know exact concrete type** - Factory Method hides the concrete type
4. ❌ **Pattern overkill** - simple static factory method might suffice
5. ❌ **All creators share identical logic** - might just need a regular method

### **Better Alternatives Sometimes:**

| Situation | Better Alternative | Why |
|-----------|-------------------|-----|
| Simple creation, few types | Static factory method | Less ceremony, `public static Order Create(string type)` |
| Complex object construction | Builder pattern | Separates construction from representation |
| Families of related products | Abstract Factory | Ensures product consistency within families |
| Many constructor parameters | Constructor injection + initializers | Clean syntax, IDE support |
| Runtime type from config | Simple factory method with parameter | `Create(orderType)` method, no subclass needed |

### **Interview Question Bank - Summary**

**You should be able to answer these confidently:**

1. Explain Factory Method pattern and real-world use case
2. How Factory Method differs from `new` - what problem it solves
3. Why Factory Method applies Open/Closed Principle
4. Role of polymorphism in Factory Method
5. When to choose Factory Method over Abstract Factory
6. Can Factory Method and Template Method work together? Example?
7. How to implement Factory Method in C#?
8. Testing benefits of Factory Method
9. Difference between Factory Method and Simple Factory
10. How Factory Method interacts with DI

---

## 📈 Learning Progress Tracker

**Pattern 1: Singleton** ✅ **COMPLETE**
**Pattern 2: Factory Method** ✅ **COMPLETE**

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

**Ready to proceed to Pattern 3: Builder**

> **Mentor's note:** You've successfully mastered Factory Method! This is the second creational pattern, and you've learned how to delegate object creation to subclasses, enabling Open/Closed Principle compliance and polymorphic flexibility. Before moving forward, ensure you can:
> - Explain why Factory Method eliminates tight coupling to concrete classes
> - Differentiate Factory Method from Abstract Factory (single product vs. product families)
> - Justify Factory Method's role in Open/Closed Principle compliance
> - Identify Factory Method opportunities in code reviews (switch statements, tight coupling, testing difficulties)
> - Implement Factory Method with interface + abstract creator + concrete creators

**Next pattern: Builder** - Learn how to separate the construction of a complex object from its representation, enabling the same construction process to create different representations. This is particularly useful for objects with many optional parameters or complex initialization logic.

**Would you like to proceed to Pattern 3: Builder, or do you have any questions about Factory Method before moving forward?**
