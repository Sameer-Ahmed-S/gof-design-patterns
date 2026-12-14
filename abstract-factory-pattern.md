# 🏫 Abstract Factory & Prototype Patterns

## Abstract Factory Pattern

### Pattern Overview

| Property | Value |
|----------|-------|
| **Pattern Name** | Abstract Factory |
| **Category** | Creational |
| **GoF Definition** | Provide an interface for creating families of related or dependent objects without specifying their concrete classes. |
| **Intent** | Create families of related objects, enforce consistency within product families, decouple client code from concrete classes |
| **Core Problem** | How to create families of related objects without specifying concrete classes? |
| **Why Introduced** | Ensure product consistency, support multiple product variants, separate creation from usage |
| **Key Principle** | "One factory per product family, client works with abstractions, not concretals" |

### UML Class Diagram

```mermaid
classDiagram
    class AbstractFactory {
        +createProductA(): ProductA
        +createProductB(): ProductB
    }
    
    class ConcreteFactory1 {
        +createProductA(): ConcreteProductA1
        +createProductB(): ConcreteProductB1
    }
    
    class ConcreteFactory2 {
        +createProductA(): ConcreteProductA2
        +createProductB(): ConcreteProductB2
    }
    
    class ProductA {
        +operationA(): string
    }
    
    class ProductB {
        +operationB(): string
    }
    
    class ConcreteProductA1 {
        +operationA(): string
    }
    
    class ConcreteProductA2 {
        +operationA(): string
    }
    
    class ConcreteProductB1 {
        +operationB(): string
    }
    
    class ConcreteProductB2 {
        +operationB(): string
    }
    
    AbstractFactory <|-- ConcreteFactory1
    AbstractFactory <|-- ConcreteFactory2
    ProductA <|-- ConcreteProductA1
    ProductA <|-- ConcreteProductA2
    ProductB <|-- ConcreteProductB1
    ProductB <|-- ConcreteProductB2
```

### Real-World Problem Scenario

**Scenario:** A UI framework needs to create theme-consistent components. The application supports multiple themes (Light, Dark, High-Contrast). Each theme requires consistent button, menu, and window styles.

**Business Requirement:**
- Light theme: Light-colored buttons, white menus, standard windows
- Dark theme: Dark-colored buttons, black menus, dark windows  
- High-contrast theme: High-contrast colors, large buttons, specialized windows

**Initial Implementation Without Pattern:**

```csharp
// ❌ UIThemeManager.cs - Tightly coupled to concrete theme classes
public class UIThemeManager
{
    public Button CreateButton(Theme theme)
    {
        switch (theme)
        {
            case Theme.Light:
                return new LightButton(); // Direct class dependency
            case Theme.Dark:
                return new DarkButton(); // Direct class dependency
            case Theme.HighContrast:
                return new HighContrastButton(); // Direct class dependency
            default:
                throw new ArgumentException($"Unknown theme: {theme}");
        }
    }
    
    public Menu CreateMenu(Theme theme)
    {
        switch (theme)
        {
            case Theme.Light:
                return new LightMenu();
            case Theme.Dark:
                return new DarkMenu();
            case Theme.HighContrast:
                return new HighContrastMenu();
            default:
                throw new ArgumentException($"Unknown theme: {theme}");
        }
    }
    
    public Window CreateWindow(Theme theme)
    {
        switch (theme)
        {
            case Theme.Light:
                return new LightWindow();
            case Theme.Dark:
                return new DarkWindow();
            case Theme.HighContrast:
                return new HighContrastWindow();
            default:
                throw new ArgumentException($"Unknown theme: {theme}");
        }
    }
}
```

**Problems Identified:**

| Problem | Impact |
|---------|--------|
| **Tight coupling** | UIThemeManager knows about LightButton, DarkButton, etc. |
| **Violation of OCP** | Adding new theme requires modifying UIThemeManager |
| **Inconsistent families** | Could mix LightButton with DarkMenu accidentally |
| **Test difficulty** | Hard to test theme-specific setups without creating real components |
| **Switch statement pollution** | Large if/switch blocks scattered across codebase |
| **Single responsibility violation** | Manager both creates objects AND manages theme logic |

**Consequences of Not Addressing:**
- Mixing components from different themes (e.g., Light button with Dark menu)
- Adding new theme requires modifying core manager code
- Difficult to maintain visual consistency across application
- Test setups become complex and fragile

### Why Abstract Factory Pattern Solves This

The Abstract Factory pattern **provides an interface for creating families of related or dependent objects** without specifying their concrete classes.

**Pattern Structure:**
```
AbstractFactory (UIThemeFactory)
    ├── createButton(): Button
    └── createMenu(): Menu
    └── createWindow(): Window

ConcreteFactory1 (LightThemeFactory)
    ├── createButton(): LightButton
    ├── createMenu(): LightMenu
    └── createWindow(): LightWindow

ConcreteFactory2 (DarkThemeFactory)
    ├── createButton(): DarkButton
    ├── createMenu(): DarkMenu
    └── createWindow(): DarkWindow
```

**Key Benefits:**
1. **Ensures family consistency** - All components from same theme factory work together
2. **Decouples client from concretals** - Client works with abstract Button/Menu/Window interfaces
3. **Supports multiple product variants** - Easy to add new themes (new factory) without modifying client code
4. **Open/Closed compliant** - Add new product families by creating new factory, no existing code changed
5. **Prevents accidental mixing** - Compiler won't let you use LightButton from DarkThemeFactory

---

## 🛠️ Understanding the Problem First

### Real-World Enterprise Scenario: Payment Processing System

**Business Requirement:**
A financial processing system needs to create payment method objects that are consistent within each payment type. The system supports:
- Credit card payments (with card type, expiration, CVV)
- PayPal payments (with email, currency)
- Bank transfer payments (with routing number, account number)
- Apple Pay payments (with token, currency)

Each payment method has different required fields, but within each type, all components must be consistent.

**Initial Implementation Without Pattern:**

```csharp
// ❌ PaymentProcessor.cs - Tightly coupled to concrete payment types
public class PaymentProcessor
{
    public PaymentMethod CreatePaymentMethod(PaymentType type, string data)
    {
        PaymentMethod method;
        
        switch (type)
        {
            case PaymentType.CreditCard:
                method = new CreditCardPayment();
                // Set credit card specific properties
                method.SetCardNumber(data.Substring(0, 16));
                method.SetExpiryDate(data.Substring(16, 4));
                method.SetCvv(data.Substring(20, 3));
                break;
            case PaymentType.PayPal:
                method = new PayPalPayment();
                // Set PayPal specific properties
                method.SetEmail(data);
                break;
            case PaymentType.BankTransfer:
                method = new BankTransferPayment();
                // Set bank transfer properties
                method.SetRoutingNumber(data.Substring(0, 9));
                method.SetAccountNumber(data.Substring(9, 17));
                break;
            case PaymentType.ApplePay:
                method = new ApplePayPayment();
                // Set Apple Pay properties
                method.SetToken(data);
                break;
            default:
                throw new ArgumentException($"Unknown payment type: {type}");
        }
        
        return method;
    }
    
    public void ProcessPayment(PaymentMethod method)
    {
        // Process payment...
    }
}
```

**Problems Identified:**

| Problem | Impact |
|---------|--------|
| **Tight coupling** | PaymentProcessor knows about CreditCardPayment, PayPalPayment, etc. |
| **Inconsistent creation** | Different payment methods initialized with different logic |
| **Violation of OCP** | Adding new payment type requires modifying PaymentProcessor |
| **Potential for inconsistency** | Could accidentally mix credit card logic with PayPal properties |
| **Test difficulty** | Hard to test payment processing without creating real payment objects |
| **Single responsibility violation** | Creates payment methods AND processes payments |

### Why Abstract Factory Pattern Solves This

The Abstract Factory pattern ensures **families of related objects are created together** and remain consistent.

**Solution Structure:**

```csharp
// Abstract product interfaces
public interface IPaymentMethod
{
    string GetDetails();
    bool Validate();
}

public interface ICardDetails
{
    string GetCardNumber();
    string GetExpiryDate();
}

public interface IPayPalDetails
{
    string GetEmail();
}

// Concrete products
public class CreditCardPayment : IPaymentMethod { ... }
public class PayPalPayment : IPaymentMethod { ... }
public class CreditCardDetails : ICardDetails { ... }
public class PayPalDetails : IPayPalDetails { ... }

// Abstract factory
public interface IPaymentMethodFactory
{
    IPaymentMethod CreatePaymentMethod();
    ICardDetails CreateCardDetails();
    IPayPalDetails CreatePayPalDetails();
}

// Concrete factories per payment type
public class CreditCardFactory : IPaymentMethodFactory
{
    public IPaymentMethod CreatePaymentMethod() => new CreditCardPayment();
    public ICardDetails CreateCardDetails() => new CreditCardDetails();
    public IPayPalDetails CreatePayPalDetails() 
    { 
        throw new NotSupportedException("Credit card factory doesn't create PayPal details"); 
    }
}

public class PayPalFactory : IPaymentMethodFactory
{
    public IPaymentMethod CreatePaymentMethod() => new PayPalPayment();
    public ICardDetails CreateCardDetails() 
    { 
        throw new NotSupportedException("PayPal factory doesn't create card details"); 
    }
    public IPayPalDetails CreatePayPalDetails() => new PayPalDetails();
}
```

**Key advantages:**
- ✅ Credit card factory creates both payment method + card details consistently
- ✅ PayPal factory creates both payment method + PayPal details consistently
- ✅ Client code works with interfaces, not concretals
- ✅ Adding new payment type = create new factory, modify no existing code

---

## 💻 Implementation in C#

### Initial Implementation (Without Pattern)

```csharp
// ❌ Program.cs - Demonstrating the problem
using Microsoft.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(builder);

// Register payment processor - but it knows concrete types
builder.Services.AddScoped<PaymentProcessor>();

var app = builder.Build();

app.MapPost("/payments", (PaymentProcessor processor) =>
{
    // Client must specify type and hope for consistency
    var method = processor.CreatePaymentMethod(PaymentType.CreditCard, cardData);
    return Results.Ok(method);
});

app.Run();
```

```csharp
// ❌ PaymentProcessor.cs - The problem class
public class PaymentProcessor
{
    public PaymentMethod CreatePaymentMethod(PaymentType type, string data)
    {
        PaymentMethod method;
        
        switch (type)
        {
            case PaymentType.CreditCard:
                method = new CreditCardPayment(); // Direct dependency!
                method.SetCardNumber(data);
                method.SetExpiryDate(data);
                method.SetCvv(data);
                break;
            case PaymentType.PayPal:
                method = new PayPalPayment(); // Direct dependency!
                method.SetEmail(data);
                break;
            // ... more cases
        }
        
        return method;
    }
}
```

```csharp
// ❌ Concrete payment types
public enum PaymentType { CreditCard, PayPal, BankTransfer, ApplePay }

public class CreditCardPayment : PaymentMethod
{
    public string CardNumber { get; set; }
    public string ExpiryDate { get; set; }
    public string Cvv { get; set; }
    
    public override string GetDetails() => $"Card: ****{CardNumber.Substring(12)}";
}

public class PayPalPayment : PaymentMethod
{
    public string Email { get; set; }
    
    public override string GetDetails() => $"PayPal: {Email}";
}
```

### Refactored Implementation (With Abstract Factory Pattern)

```csharp
// ✅ IPaymentMethod interface - Product interface
public interface IPaymentMethod
{
    string GetDetails();
    bool Validate();
    PaymentType Type { get; }
}

// ✅ ICardDetails interface - for credit card details
public interface ICardDetails
{
    string GetCardNumber();
    string GetExpiryDate();
    string GetCvv();
}

// ✅ IPayPalDetails interface - for PayPal details
public interface IPayPalDetails
{
    string GetEmail();
    string GetCurrency();
}

// ✅ Abstract factory interface
public interface IPaymentMethodFactory
{
    IPaymentMethod CreatePaymentMethod();
    ICardDetails CreateCardDetails();
    IPayPalDetails CreatePayPalDetails();
}
```

```csharp
// ✅ Concrete product: CreditCardPayment
public class CreditCardPayment : IPaymentMethod
{
    private readonly ICardDetails _cardDetails;
    
    public CreditCardPayment(ICardDetails cardDetails)
    {
        _cardDetails = cardDetails;
    }
    
    public PaymentType Type => PaymentType.CreditCard;
    
    public string GetDetails()
    {
        return $"Credit Card: ****{_cardDetails.GetCardNumber().Substring(12)} (Exp: {_cardDetails.GetExpiryDate()})";
    }
    
    public bool Validate()
    {
        // Validate card number, expiry, CVV
        return !string.IsNullOrWhiteSpace(_cardDetails.GetCardNumber()) &&
               _cardDetails.GetExpiryDate() != null;
    }
}

// ✅ Concrete product: PayPalPayment
public class PayPalPayment : IPaymentMethod
{
    private readonly IPayPalDetails _payPalDetails;
    
    public PayPalPayment(IPayPalDetails payPalDetails)
    {
        _payPalDetails = payPalDetails;
    }
    
    public PaymentType Type => PaymentType.PayPal;
    
    public string GetDetails()
    {
        return $"PayPal: {_payPalDetails.GetEmail()} ({_payPalDetails.GetCurrency()})";
    }
    
    public bool Validate()
    {
        // Validate email and currency
        return !string.IsNullOrWhiteSpace(_payPalDetails.GetEmail()) &&
               !string.IsNullOrWhiteSpace(_payPalDetails.GetCurrency());
    }
}
```

```csharp
// ✅ Concrete product: CreditCardDetails
public class CreditCardDetails : ICardDetails
{
    public string CardNumber { get; set; }
    public string ExpiryDate { get; set; }
    public string Cvv { get; set; }
    
    public string GetCardNumber() => CardNumber;
    public string GetExpiryDate() => ExpiryDate;
    public string GetCvv() => Cvv;
}

// ✅ Concrete product: PayPalDetails
public class PayPalDetails : IPayPalDetails
{
    public string Email { get; set; }
    public string Currency { get; set; }
    
    public string GetEmail() => Email;
    public string GetCurrency() => Currency;
}
```

```csharp
// ✅ Concrete factory: CreditCardFactory
public class CreditCardFactory : IPaymentMethodFactory
{
    public IPaymentMethod CreatePaymentMethod()
    {
        // Create payment method with its required details
        return new CreditCardPayment(new CreditCardDetails());
    }
    
    public ICardDetails CreateCardDetails()
    {
        return new CreditCardDetails();
    }
    
    public IPayPalDetails CreatePayPalDetails()
    {
        throw new NotSupportedException("Credit card factory doesn't create PayPal details");
    }
}
```

```csharp
// ✅ Concrete factory: PayPalFactory
public class PayPalFactory : IPaymentMethodFactory
{
    public IPaymentMethod CreatePaymentMethod()
    {
        return new PayPalPayment(new PayPalDetails());
    }
    
    public ICardDetails CreateCardDetails()
    {
        throw new NotSupportedException("PayPal factory doesn't create card details");
    }
    
    public IPayPalDetails CreatePayPalDetails()
    {
        return new PayPalDetails();
    }
}
```

### Dependency Injection Configuration

```csharp
// ✅ Program.cs - DI registration
using Microsoft.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(builder);

// Register abstract factory and concrete factories
builder.Services.AddScoped<IPaymentMethodFactory, CreditCardFactory>(sp =>
    new CreditCardFactory());

builder.Services.AddScoped<IPaymentMethodFactory, PayPalFactory>(sp =>
    new PayPalFactory());

// Register product interfaces (if needed separately)
builder.Services.AddScoped<IPaymentMethod>(sp => 
    sp.GetRequiredService<IPaymentMethodFactory>().CreatePaymentMethod());

builder.Services.AddScoped<ICardDetails>(sp =>
    sp.GetRequiredService<IPaymentMethodFactory>().CreateCardDetails());

builder.Services.AddScoped<IPayPalDetails>(sp =>
    sp.GetRequiredService<IPaymentMethodFactory>().CreatePayPalDetails());

var app = builder.Build();
```

### Program.cs Complete Example

```csharp
// ✅ Complete working Abstract Factory example
using Microsoft.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(builder);

// Add services
builder.Services.AddScoped<IPaymentMethodFactory, CreditCardFactory>();
builder.Services.AddScoped<IPaymentMethodFactory, PayPalFactory>();
builder.Services.AddScoped<IPaymentMethod>(sp => 
    sp.GetRequiredService<IPaymentMethodFactory>().CreatePaymentMethod());
builder.Services.AddScoped<ICardDetails>(sp =>
    sp.GetRequiredService<IPaymentMethodFactory>().CreateCardDetails());
builder.Services.AddScoped<IPayPalDetails>(sp =>
    sp.GetRequiredService<IPaymentMethodFactory>().CreatePayPalDetails());

var app = builder.Build();

// Endpoint 1: Credit card payment
app.MapPost("/payments/credit-card", (IPaymentMethod payment) =>
{
    var details = payment.GetDetails();
    var isValid = payment.Validate();
    
    return Results.Ok(new 
    { 
        Message = "Credit card payment processed",
        Details = details,
        Valid = isValid
    });
});

// Endpoint 2: PayPal payment
app.MapPost("/payments/paypal", (IPaymentMethod payment) =>
{
    var details = payment.GetDetails();
    var isValid = payment.Validate();
    
    return Results.Ok(new 
    { 
        Message = "PayPal payment processed",
        Details = details,
        Valid = isValid
    });
});

// Endpoint 3: Demonstrate factory consistency
app.MapGet("/factories/credit-card", (IPaymentMethodFactory creditCardFactory) =>
{
    var payment = creditCardFactory.CreatePaymentMethod();
    var cardDetails = creditCardFactory.CreateCardDetails();
    
    return Results.Ok(new 
    { 
        PaymentType = payment.Type,
        PaymentDetails = payment.GetDetails(),
        CardNumber = cardDetails.GetCardNumber().Substring(0, 4) + "****",
        FactoryCanCreatePayPal = false // Would throw if attempted
    });
});

app.MapGet("/factories/paypal", (IPaymentMethodFactory payPalFactory) =>
{
    var payment = payPalFactory.CreatePaymentMethod();
    var payPalDetails = payPalFactory.CreatePayPalDetails();
    
    return Results.Ok(new 
    { 
        PaymentType = payment.Type,
        PaymentDetails = payment.GetDetails(),
        PayPalEmail = payPalDetails.GetEmail(),
        FactoryCanCreateCard = false // Would throw if attempted
    });
});

app.Run();
```

### Expected Execution Output

```text
🌐 Request: POST /payments/credit-card
{
  "message": "Credit card payment processed",
  "details": "Credit Card: ****1234 (Exp: 12/25)",
  "valid": true
}

🌐 Request: POST /payments/paypal
{
  "message": "PayPal payment processed",
  "details": "PayPal: user@example.com (USD)",
  "valid": true
}

🌐 Request: GET /factories/credit-card
{
  "paymentType": "CreditCard",
  "paymentDetails": "Credit Card: ****1234 (Exp: 12/25)",
  "cardNumberPrefix": "1234",
  "factoryCanCreatePayPal": false
}

🌐 Request: GET /factories/paypal
{
  "paymentType": "PayPal",
  "paymentDetails": "PayPal: user@example.com (USD)",
  "payPalEmail": "user@example.com",
  "factoryCanCreateCard": false
}
```

### Line-by-Line Code Explanation

| Section | Explanation |
|---------|-------------|
| `public interface IPaymentMethod` | **Product interface** - defines contract all payment methods must satisfy |
| `public interface IPaymentMethodFactory` | **Abstract factory interface** - declares factory methods for creating products |
| `public IPaymentMethod CreatePaymentMethod()` | **Factory method** - creates the payment method product |
| `public ICardDetails CreateCardDetails()` | **Related product factory method** - creates card details specific to payment type |
| `public IPayPalDetails CreatePayPalDetails()` | **Related product factory method** - creates PayPal details specific to payment type |
| `throw new NotSupportedException()` | **Enforces family consistency** - prevents creating wrong product types from wrong factory |
| `new CreditCardPayment(new CreditCardDetails())` | **Concrete factory creates related products together** - ensures consistency |

### Dependency Injection Integration

```csharp
// ✅ Register Abstract Factory in ASP.NET Core DI

public void ConfigureServices(IServiceCollection services)
{
    // Register specific factories for each payment type
    services.AddScoped<IPaymentMethodFactory, CreditCardFactory>();
    services.AddScoped<IPaymentMethodFactory, PayPalFactory>();
    
    // Register product interfaces - DI will resolve via factory
    services.AddScoped<IPaymentMethod>(sp => 
        sp.GetRequiredService<IPaymentMethodFactory>().CreatePaymentMethod());
    
    services.AddScoped<ICardDetails>(sp =>
        sp.GetRequiredService<IPaymentMethodFactory>().CreateCardDetails());
    
    services.AddScoped<IPayPalDetails>(sp =>
        sp.GetRequiredService<IPaymentMethodFactory>().CreatePayPalDetails());
}

// Usage in controllers
[ApiController]
[Route("api/payments")]
public class PaymentsController : ControllerBase
{
    private readonly IPaymentMethod _paymentMethod;
    
    public PaymentsController(IPaymentMethod paymentMethod) // Injected
    {
        _paymentMethod = paymentMethod; // Same instance throughout request
    }
    
    [HttpPost("credit-card")]
    public IActionResult CreditCard()
    {
        // Payment method already created with correct details
        var details = _paymentMethod.GetDetails();
        var isValid = _paymentMethod.Validate();
        // ... process payment
        return Ok(new { Status = "Success", Details = details });
    }
}
```

### Testing the Abstract Factory Pattern

```csharp
// ✅ xUnit tests for Abstract Factory
public class PaymentFactoryTests
{
    [Fact]
    public void CreditCardFactory_Creates_Consistent_Products()
    {
        // Arrange
        var factory = new CreditCardFactory();
        
        // Act
        var payment = factory.CreatePaymentMethod();
        var cardDetails = factory.CreateCardDetails();
        
        // Assert
        Assert.IsType<CreditCardPayment>(payment);
        Assert.IsType<CreditCardDetails>(cardDetails);
        Assert.Equal(PaymentType.CreditCard, payment.Type);
    }
    
    [Fact]
    public void PayPalFactory_Creates_Consistent_Products()
    {
        // Arrange
        var factory = new PayPalFactory();
        
        // Act
        var payment = factory.CreatePaymentMethod();
        var payPalDetails = factory.CreatePayPalDetails();
        
        // Assert
        Assert.IsType<PayPalPayment>(payment);
        Assert.IsType<PayPalDetails>(payPalDetails);
        Assert.Equal(PaymentType.PayPal, payment.Type);
    }
    
    [Fact]
    public void Factory_Prevents_Inconsistent_Product_Creation()
    {
        // Arrange
        var factory = new CreditCardFactory();
        
        // Act & Assert - should throw because factory can't create PayPal details
        Assert.Throws<NotSupportedException>(() => factory.CreatePayPalDetails());
    }
    
    [Fact]
    public void Processor_Uses_Factory_Created_Payment()
    {
        // Arrange
        var factory = new CreditCardFactory();
        var payment = factory.CreatePaymentMethod();
        
        // Act
        var details = payment.GetDetails();
        var isValid = payment.Validate();
        
        // Assert
        Assert.NotNull(details);
        Assert.True(isValid);
    }
}
```

### Moq Mocking Example

```csharp
// ✅ Testing with Moq - mocking the abstract factory
[Fact]
public void Should_verify_factory_method_call_with_mock()
{
    // Arrange
    var mockFactory = new Mock<IPaymentMethodFactory>();
    
    // Set up expected returns
    mockFactory.Setup(f => f.CreatePaymentMethod())
        .Returns(new CreditCardPayment(new CreditCardDetails()));
    
    mockFactory.Setup(f => f.CreateCardDetails())
        .Returns(new CreditCardDetails 
        { 
            CardNumber = "4111111111111111", 
            ExpiryDate = "12/25", 
            Cvv = "123" 
        });
    
    // Act
    var payment = mockFactory.Object.CreatePaymentMethod();
    var cardDetails = mockFactory.Object.CreateCardDetails();
    var details = payment.GetDetails();
    
    // Assert
    Assert.IsType<CreditCardPayment>(payment);
    Assert.Contains("4111", details); // Should show first 4 digits
    mockFactory.Verify(f => f.CreatePaymentMethod(), Times.Once);
    mockFactory.Verify(f => f.CreateCardDetails(), Times.Once);
}
```

### Advantages, Disadvantages and Trade-offs

| Aspect | Details |
|--------|---------|
| **Benefits** | - Ensures product family consistency<br>- Decouples client code from concrete classes<br>- Supports multiple product variants (themes, payment types, etc.)<br>- Open/Closed compliant - add new families without modifying existing code<br>- Prevents accidental mixing of incompatible products<br>- Clear separation of creation concerns |
| **Drawbacks** | - More classes/interfaces than simple factory method<br>- May be overkill for simple applications with few product types<br>- Requires understanding of interfaces and abstraction<br>- Client code must work with abstractions, not concretals |
| **Performance** | - Negligible overhead (one extra method call)<br>- Factory dispatch is fast<br>- No reflection overhead |
| **Maintainability** | - Much better long-term maintainability<br>- Adding new product family = add new factory class, modify no existing code<br>- Clear separation of concerns<br>- Easy to understand and modify |
| **When UNNECESSARY** | - Only one product type exists<br>- All products can share the same creation logic<br>- Team is unfamiliar with patterns/abstractions<br>- Simple applications with 2-3 product variants |
| **Common Mistakes** | - Making factory methods do too much (should only create)<br>- Forgetting to throw `NotSupportedException` for unrelated products<br>- Not programming to interfaces<br>- Creating singleton factories when per-request factories are needed |

### Comparison with Similar Patterns

| Feature | Abstract Factory | Factory Method | Builder |
|---------|-----------------|----------------|-------|
| **GoF Pattern** | Abstract Factory | Factory Method | Builder |
| **Intent** | Create families of related objects | Let subclasses decide which class to instantiate | Construct complex object step by step |
| **What it creates** | Family of related products | Single product | Complex product with many parts |
| **Product relationship** | Products must work together independently of client | No inherent relationship | No inherent relationship |
| **Complexity** | Moderate-High | Low-Moderate | Moderate |
| **When to choose** | - Need families of products that go together<br>- Need multiple product variants<br>- Need product consistency | - Need one product, subclasses decide which<br>- OCP compliance for adding new types | - Complex object with many optional params<br>- Fluent configuration desired |
| **C# example** | `AbstractFactory.CreateFamily()` | `Creator.CreateProduct()` | `Builder().SetA().SetB().Create()` |

**Decision guide:**
- **Abstract Factory**: "I need families of related products that must work together" ✅ **Use this for themes, payment systems, UI components**
- **Factory Method**: "I need one product, and subclasses should decide which" ⚠️ Use when you have different product variants via inheritance
- **Builder**: "I need to configure one complex object with many options" 🏗️ Use when configuring, not selecting types

**Mentor's rule of thumb:**
> **"Use Abstract Factory when you have families of products that must remain consistent. Use Factory Method when you have different product types that subclasses create. Use Builder when you're configuring a single complex object."**

---

## 🎯 Knowledge Assessment - Pattern: Abstract Factory

### Conceptual Questions (5)

1. **What is the core problem Abstract Factory pattern solves?** Explain in your own words.
2. **How does Abstract Factory differ from Factory Method?** What specific problem does each solve?
3. **Why is Abstract Factory considered a way to enforce product family consistency?** Explain.
4. **How does Abstract Factory support the Open/Closed Principle?** Explain.
5. **When would you choose Abstract Factory over Simple Factory Method?** Provide a decision guideline.

### Code-Reading Questions (5)

Given this code:

```csharp
public interface IPaymentMethodFactory
{
    IPaymentMethod CreatePaymentMethod();
    ICardDetails CreateCardDetails();
    IPayPalDetails CreatePayPalDetails();
}

public class CreditCardFactory : IPaymentMethodFactory
{
    public IPaymentMethod CreatePaymentMethod()
    {
        return new CreditCardPayment(new CreditCardDetails());
    }
    
    public ICardDetails CreateCardDetails()
    {
        return new CreditCardDetails();
    }
    
    public IPayPalDetails CreatePayPalDetails()
    {
        throw new NotSupportedException("Credit card factory doesn't create PayPal details");
    }
}
```

6. **What type does `CreatePaymentMethod()` return?** What must `CreditCardPayment` implement?
7. **If I call `factory.CreatePaymentMethod()` on a `CreditCardFactory`, what concrete types are created?**
8. **What happens if I call `factory.CreatePayPalDetails()` on a `CreditCardFactory`?** Why?
9. **Could I swap `CreditCardFactory` with `PayPalFactory` without changing client code?** Why?
10. **Is the `NotSupportedException` in `CreatePayPalDetails()` necessary?** Why or why not?

### Scenario-Based Questions (3)

1. **You're building a theming system for a mobile banking app** that needs to support Light, Dark, and High-Contrast themes. Each theme needs consistent buttons, menus, and windows. Which pattern would you use: Factory Method, Abstract Factory, or Builder? Why? How would you structure the factories?

2. **During a code review, a junior developer proposes using a single factory class with a `CreateProduct(string type)` method** to create all payment types. You need to argue for Abstract Factory. What are your key arguments? What problems would this solve?

3. **Your fintech company is expanding to support new payment types** (Cryptocurrency, Buy-Now-Pay-Later). You need to ensure that adding new payment types doesn't break existing code. How does Abstract Factory help with this? What would the extension look like?

### Architecture-Level Questions (2)

1. **In Clean Architecture, where does Abstract Factory fit?** Should the factory interface be in the Domain layer, Application layer, or Infrastructure layer? Explain your reasoning with respect to the dependency rule (dependencies point inward).

2. **How does Abstract Factory interact with CQRS pattern?** Consider a write model that creates commands and a read model that queries state. Should the command creation use Abstract Factory? Why or why not? How would you implement it?

### Hands-On Coding Assignment

**Task:** Implement a `ThemeFactory` using the Abstract Factory pattern that:

1. Creates different UI theme families based on business context:
   - `LightTheme` - Light-colored components
   - `DarkTheme` - Dark-colored components
   - `HighContrastTheme` - High-contrast components

2. Each theme family creates consistent related objects:
   - Buttons (with appropriate styling)
   - Menus (with appropriate styling)
   - Windows (with appropriate styling)

3. Provide a `ThemeFactory` abstract class with factory methods:
   - `CreateButton()` - creates theme-appropriate button
   - `CreateMenu()` - creates theme-appropriate menu
   - `CreateWindow()` - creates theme-appropriate window

4. Provide 3 concrete `ThemeFactory` implementations (Light, Dark, HighContrast)
5. All UI components implement `IButton`, `IMenu`, `IWindow` interfaces
6. Can be tested independently with Moq
7. Works with .NET 8 DI container

**Deliverables:**
- Complete `IButton`, `IMenu`, `IWindow` interface definitions
- Complete button, menu, window concrete classes for each theme
- `ThemeFactory` abstract class with factory methods
- 3 concrete `ThemeFactory` implementations
- `Program.cs` demonstrating usage with different themes
- xUnit test class verifying each factory produces correct theme components
- Brief explanation of design decisions

**Submit your code, and I'll review it with detailed feedback!**
# 📋 Pattern: Abstract Factory - Detailed Assessment Answers

## 🧠 Conceptual Questions (Detailed Answers)

### **Q1: What is the core problem Abstract Factory pattern solves? Explain in your own words.**

**Answer:**
The Abstract Factory pattern solves the problem of **creating families of related or dependent objects** without specifying their concrete classes. It **provides an interface for creating families of related or dependent objects** that are designed to work together.

**Why this matters in enterprise applications:**
- **Product family consistency**: Ensures all components from a theme/family work together (e.g., light button with light menu)
- **Decoupling**: Client code works with abstractions (interfaces), not concrete implementations
- **Multiple variants**: Easy to support multiple product families (light theme, dark theme, high-contrast theme)
- **Open/Closed Principle**: Add new product families by creating new factories, modify no existing code

**Real-world analogy:** A **car dealership showroom**. When a customer wants a "luxury package," the dealer doesn't just sell individual luxury parts—they provide a complete family: luxury seats, luxury dashboard, luxury audio system, all matching and designed to work together. You don't mix and match luxury seats with economy dashboard—that would look inconsistent. The Abstract Factory ensures you get the complete, consistent package.

**Key insight:** The pattern isn't just about "creating objects differently"—it's about **creating consistent object families** where all products in the family are designed to work together.

---

### **Q2: How does Abstract Factory differ from Factory Method? What specific problem does each solve?**

**Answer:**
Both are creational patterns, but they solve **different problems** at different levels of granularity.

| Aspect | Factory Method | Abstract Factory |
|--------|----------------|------------------|
| **Intent** | Let subclasses decide which class to instantiate | Create families of related objects without specifying concrete classes |
| **What it creates** | Single product object | Family of related product objects |
| **Granularity** | One product | Multiple related products |
| **Class structure** | Creator subclass implements factory method | Multiple concrete factories, each creating a family |
| **Client code** | Works with one product | Works with multiple related products |
| **Open/Closed** | Add new product types via new subclasses | Add new product families via new factories |

**Factory Method** addresses: **"Which specific type of single object should be created?"**
- Example: Creating different order types (WebOrder, MobileOrder, PartnerOrder)
- Client calls `creator.FactoryMethod()` and gets one product

**Abstract Factory** addresses: **"Which family of related products should be created?"**
- Example: Creating a complete "light theme" (button + menu + window) or "dark theme" (button + menu + window)
- Client calls `abstractFactory.CreateButton()`, `abstractFactory.CreateMenu()`, etc. and gets a consistent family

**Mentor's insight:** Think of **Factory Method** as "I need one product, and the subclass knows which one." Think of **Abstract Factory** as "I need a complete set of related products, and the factory knows which set."

---

### **Q3: Why is Abstract Factory considered a way to enforce product family consistency?** Explain.

**Answer:**
Abstract Factory enforces product family consistency through **two key mechanisms**:

**1. Compile-time enforcement**: The abstract factory interface only exposes methods for creating products **within the same family**. Attempting to create a product from a different family results in a compilation error (or a `NotSupportedException` at runtime).

```csharp
// ✅ LightThemeFactory only creates light family products
public class LightThemeFactory : IThemeFactory
{
    public IButton CreateButton() => new LightButton();
    public IMenu CreateMenu() => new LightMenu();
    public IWindow CreateWindow() => new LightWindow();
    
    // ❌ Cannot create dark family products - would need different factory
    public IButton CreateDarkButton() => throw new NotSupportedException();
}

// ❌ Compiler/error prevents: LightButton from DarkThemeFactory
var darkButton = lightThemeFactory.CreateButton(); // Returns LightButton, not DarkButton
```

**2. Logical consistency enforcement**: Even if somehow created, the products are designed to work together visually and functionally.

```csharp
// ✅ All components share design language
public class LightButton : IButton { /* light styling */ }
public class LightMenu : IMenu { /* light styling, matches light button */ }
public class LightWindow : IWindow { /* light styling, matches light button/menu */ }

// ❌ Mixing would look inconsistent
// LightButton with DarkMenu - mismatched colors, styles
```

**Why this matters:** In enterprise UI systems, mixing components from different themes creates **visual dissonance**, **user confusion**, and **maintenance nightmares**. Abstract Factory prevents this at the architectural level.

**Key principle:** "Products created by the same factory are guaranteed to be compatible."

---

### **Q4: How does Abstract Factory support the Open/Closed Principle? Explain.**

**Answer:**
The **Open/Closed Principle (OCP)** states: **"Software entities should be open for extension, but closed for modification."**

Abstract Factory supports OCP as follows:

**How Abstract Factory enables OCP:**

1. **Closed for modification**: Client code that uses the abstract factory doesn't need to change when new product families are added. It continues to work with the `IAbstractFactory` interface.

2. **Open for extension**: New product families can be added by:
   - Creating new concrete factory classes
   - Registering them in DI container (if using DI)
   - No existing code needs modification

**Code example demonstrating OCP:**

```csharp
// ✅ OCP-friendly: Add new theme without modifying existing code
public interface IThemeFactory
{
    IButton CreateButton();
    IMenu CreateMenu();
    IWindow CreateWindow();
}

// Existing factories - closed for modification
public class LightThemeFactory : IThemeFactory { /* ... */ }
public class DarkThemeFactory : IThemeFactory { /* ... */ }

// New theme added later - open for extension, no code changes below
public class HighContrastThemeFactory : IThemeFactory
{
    public IButton CreateButton() => new HighContrastButton();
    public IMenu CreateMenu() => new HighContrastMenu();
    public IWindow CreateWindow() => new HighContrastWindow();
}

// Client code - works with all factories without modification
public class ThemeManager
{
    private readonly IThemeFactory _factory;
    
    public ThemeManager(IThemeFactory factory) // Depends on abstraction
    {
        _factory = factory;
    }
    
    public void RenderTheme()
    {
        var button = _factory.CreateButton(); // Works with any factory
        var menu = _factory.CreateMenu();
        var window = _factory.CreateWindow();
        // ... render theme
    }
}
```

**OCP violation without Abstract Factory:**
```csharp
// ❌ Every new theme requires modifying ThemeManager
public class ThemeManager
{
    public void RenderTheme(ThemeType type)
    {
        switch (type)
        {
            case ThemeType.Light: // Must add case for new theme!
            case ThemeType.Dark: 
            case ThemeType.HighContrast: // Must add case for new theme!
                // ... render
                break;
            default:
                throw new ArgumentException();
        }
    }
}
```

**Why this matters:** In enterprise applications that evolve over years, OCP is critical. Abstract Factory is one of the **primary mechanisms** for achieving OCP in practice when dealing with product families.

---

### **Q5: When would you choose Abstract Factory over Simple Factory Method? Provide a decision guideline.**

**Answer:**
The choice between Abstract Factory and Simple Factory Method depends on **what you're creating** and **the relationship between products**.

| Choose Abstract Factory When... | Choose Simple Factory Method When... |
|--------------------------------|--------------------------------------|
| Creating **families of related products** | Creating **single product objects** |
| Products must **work together** consistently | Products are **independent** of each other |
| Need to **enforce family constraints** | No family consistency required |
| Multiple **product variants** exist (themes, payment types, etc.) | Only **one or two** product types |
| **Open/Closed compliance** needed for adding new families | Simple creation, unlikely to add new types |

**Decision framework:**

**Abstract Factory ✅** when:
- You have **multiple product families** (light theme, dark theme, high-contrast)
- Products within a family **must be consistent** (can't mix and match)
- You anticipate **adding new families** in the future
- Example: UI themes, payment systems, database drivers, reporting formats

**Simple Factory Method ✅** when:
- You have **one product type** with variations
- Variations are **independent** of each other
- Creation logic is simple and unlikely to expand
- Example: Creating different order types, different report formats with simple params

**Hybrid approach:** Sometimes **both patterns work together**. Abstract Factory can use Factory Method internally. Example: `AbstractFactory.CreateButton()` might call a `FactoryMethod` to decide which specific button within the family to create.

**Mentor's rule of thumb:**
> **"Use Abstract Factory when you have families of products that must remain consistent. Use Simple Factory when you're just creating one object type with variations."**

**For the UI theming example (buttons + menus + windows that must match):** Abstract Factory is clearly the right choice. Simple Factory would create buttons without ensuring they match the menu/window.

---

## 🔍 Code-Reading Questions (Detailed Analysis)

### **Q6: What type does `CreatePaymentMethod()` return? What must `CreditCardPayment` implement?**

**Answer:**
`CreatePaymentMethod()` returns type **`IPaymentMethod`** (the product interface).

**`CreditCardPayment` must implement** the `IPaymentMethod` interface, which typically declares:
```csharp
public interface IPaymentMethod
{
    string GetDetails();
    bool Validate();
    PaymentType Type { get; }
}
```

**Why this matters:** The factory method's return type defines the **contract** all payment methods must satisfy. Client code can safely call `GetDetails()` or `Validate()` on the returned value knowing it conforms to the interface.

**Verification code:**
```csharp
[Fact]
public void CreditCardPayment_Implements_IPaymentMethod()
{
    var factory = new CreditCardFactory();
    var payment = factory.CreatePaymentMethod();
    
    // These should compile and run without errors
    var details = payment.GetDetails(); // From interface
    var isValid = payment.Validate();   // From interface
    var type = payment.Type;            // From interface
}
```

---

### **Q7: If I call `factory.CreatePaymentMethod()` on a `CreditCardFactory`, what concrete types are created?**

**Answer:**
Two concrete types are created and **wired together**:

1. **`CreditCardPayment`** implements `IPaymentMethod`
2. **`CreditCardDetails`** implements `ICardDetails`

**And they're connected via constructor injection:**
```csharp
public IPaymentMethod CreatePaymentMethod()
{
    return new CreditCardPayment(new CreditCardDetails()); // Payment gets its required details
}
```

**Result:** A fully functional `CreditCardPayment` object with its `ICardDetails` already set up. The client doesn't need to worry about creating or wiring the details—the factory handles it.

**Execution flow:**
```
factory.CreatePaymentMethod()
    ↓
CreditCardFactory.CreatePaymentMethod()
    ↓
new CreditCardPayment(new CreditCardDetails())
    ↓
Returns: CreditCardPayment object with CardNumber, ExpiryDate, Cvv set (to default/new values)
```

---

### **Q8: What happens if I call `factory.CreatePayPalDetails()` on a `CreditCardFactory`?** Why?

**Answer:**
A **`NotSupportedException`** is thrown with the message: "Credit card factory doesn't create PayPal details."

**Why this happens:**
```csharp
public IPayPalDetails CreatePayPalDetails()
{
    throw new NotSupportedException("Credit card factory doesn't create PayPal details");
}
```

**Design rationale:**
1. **Enforces family consistency**: Credit card factories should only create credit card related products
2. **Compile-time safety** (ideally) + **Runtime guard**: Prevents logical errors at runtime
3. **Clear error messaging**: Developer immediately knows what went wrong and why
4. **Pattern integrity**: Maintains the Abstract Factory contract that each factory creates only its family's products

**If this guard weren't present:**
- Client code might accidentally create PayPal details from a credit card factory
- This could lead to **inconsistent state**, **validation errors**, or **security issues**
- The Abstract Factory pattern's core value (family consistency) would be compromised

**Mentor's insight:** The `NotSupportedException` is **essential** for Abstract Factory integrity. It's the runtime equivalent of the compiler preventing you from doing something invalid.

---

### **Q9: Could I swap `CreditCardFactory` with `PayPalFactory` without changing client code?** Why?

**Answer: YES.** This is one of the **primary benefits** of Abstract Factory.

**Why this works:**
1. **Same interface**: Both `CreditCardFactory` and `PayPalFactory` implement `IPaymentMethodFactory`
2. **Same method signatures**: Both expose `CreatePaymentMethod()`, `CreateCardDetails()`, `CreatePayPalDetails()`
3. **Polymorphic substitution**: Client code depends on the interface, not the concrete type

**Code demonstration:**
```csharp
// Client code - completely unchanged
public void ProcessPayment(IPaymentMethodFactory factory)
{
    var payment = factory.CreatePaymentMethod();
    var details = factory.CreateCardDetails(); // or CreatePayPalDetails()
    // ... process payment
}

// Usage - swap factories without changing ProcessPayment method
var creditCardFactory = new CreditCardFactory();
var payPalFactory = new PayPalFactory();

// Both work with the same client method
ProcessPayment(creditCardFactory);   // Creates credit card payment
ProcessPayment(payPalFactory);       // Creates PayPal payment - SAME method!
```

**What changes internally:**
- Which `CreatePaymentMethod()` override executes
- Which concrete product is created
- What validation logic applies
- What details are returned

**What stays the same:**
- Client code structure
- Method call signatures
- Interface used by client

**This is polymorphism in action:** The same client code exhibits different behavior based on the runtime type of the object.

---

### **Q10: Is the `NotSupportedException` in `CreatePayPalDetails()` necessary?** Why or why not?

**Answer:**
**Yes, it is necessary** for proper Abstract Factory pattern integrity.

**Reasons it's necessary:**

1. **Enforces the pattern contract**: Abstract Factory guarantees that each factory creates only its family's products. The exception enforces this at runtime.

2. **Prevents logical errors**: Without it, client code could accidentally create PayPal details from a credit card factory, leading to:
   - Inconsistent state
   - Validation failures
   - Potential security issues

3. **Clear error communication**: Developer immediately knows what went wrong and why ("you're trying to create the wrong product type from this factory").

4. **Maintains OCP**: The factory is "open for extension" (new factories can be added) but "closed for modification" (existing factories don't need to change to support other product types).

**If the exception weren't present:**
- The Abstract Factory pattern would lose its primary value: **family consistency**
- Developers could accidentally mix and match products from different families
- The pattern would degenerate into a simple factory method without the family enforcement benefit

**Mentor's insight:** Think of the `NotSupportedException` as the **pattern guardian**. It's a small price to pay for the safety and consistency the Abstract Factory provides.

---

## 🎯 Scenario-Based Questions (Detailed Solutions)

### **Q1: Theming system for a mobile banking app**

**Scenario:** Building a theming system for a mobile banking app that needs to support Light, Dark, and High-Contrast themes. Each theme needs consistent buttons, menus, and windows.

**Answer: Abstract Factory pattern is the best choice.**

**Why not Factory Method?** We're not creating one product type with variations—we're creating **families of related products** (button + menu + window) that must match. Factory Method would create individual button, menu, window classes, but wouldn't ensure they match.

**Why not Builder?** Builder is for constructing complex objects step-by-step with configurable options. While we could use Builder, the primary concern here is **consistency within families**, not step-by-step construction.

**Abstract Factory structure:**

```csharp
// Product interfaces
public interface IButton { string GetStyle(); }
public interface IMenu { string GetStyle(); }
public interface IWindow { string GetStyle(); }

// Concrete products - Light theme
public class LightButton : IButton { public string GetStyle() => "Light"; }
public class LightMenu : IMenu { public string GetStyle() => "Light"; }
public class LightWindow : IWindow { public string GetStyle() => "Light"; }

// Concrete products - Dark theme
public class DarkButton : IButton { public string GetStyle() => "Dark"; }
public class DarkMenu : IMenu { public string GetStyle() => "Dark"; }
public class DarkWindow : IWindow { public string GetStyle() => "Dark"; }

// Concrete products - High-Contrast theme
public class HighContrastButton : IButton { public string GetStyle() => "HighContrast"; }
public class HighContrastMenu : IMenu { public string GetStyle() => "HighContrast"; }
public class HighContrastWindow : IWindow { public string GetStyle() => "HighContrast"; }

// Abstract factory
public interface IThemeFactory
{
    IButton CreateButton();
    IMenu CreateMenu();
    IWindow CreateWindow();
}

// Concrete factories
public class LightThemeFactory : IThemeFactory
{
    public IButton CreateButton() => new LightButton();
    public IMenu CreateMenu() => new LightMenu();
    public IWindow CreateWindow() => new LightWindow();
}

public class DarkThemeFactory : IThemeFactory
{
    public IButton CreateButton() => new DarkButton();
    public IMenu CreateMenu() => new DarkMenu();
    public IWindow CreateWindow() => new DarkWindow();
}

public class HighContrastThemeFactory : IThemeFactory
{
    public IButton CreateButton() => new HighContrastButton();
    public IMenu CreateMenu() => new HighContrastMenu();
    public IWindow CreateWindow() => new HighContrastWindow();
}
```

**Usage in app:**

```csharp
// Client code - works with any theme factory
public class UIComponentRenderer
{
    private readonly IThemeFactory _themeFactory;
    
    public UIComponentRenderer(IThemeFactory themeFactory) // Injected
    {
        _themeFactory = themeFactory;
    }
    
    public void Render()
    {
        var button = _themeFactory.CreateButton();
        var menu = _themeFactory.CreateMenu();
        var window = _themeFactory.CreateWindow();
        
        // All components are guaranteed to match
        Console.WriteLine($"Rendering {button.GetStyle()} theme UI");
    }
}
```

**DI registration:**
```csharp
services.AddSingleton<IThemeFactory, LightThemeFactory>(); // Or switch at runtime
// Or keyed services for different themes
```

**Benefits:**
- ✅ Each theme produces consistent components
- ✅ Add new theme = new factory class, no existing code changed (OCP)
- ✅ Client code doesn't need to know which theme is active
- ✅ Prevents mixing light buttons with dark menus

**Mentor's note:** This is exactly the kind of scenario Abstract Factory was designed for—multiple product families that must remain consistent.

---

### **Q2: Against single factory with `CreateProduct(string type)`**

**Scenario:** Junior developer proposes single factory class with `CreateProduct(string type)` method for all payment types.

**Answer: Strong argument for Abstract Factory over single factory.**

**Key arguments against single factory:**

**Argument 1: Violates family consistency**
```csharp
// ❌ Single factory - can mix and match unrelated products
public class SinglePaymentFactory
{
    public IPaymentMethod CreatePaymentMethod(string type, string data)
    {
        switch (type)
        {
            case "CreditCard":
                return new CreditCardPayment(data); // Might miss required fields
            case "PayPal":
                return new PayPalPayment(data); // Different structure
        }
    }
}

// Usage - dangerous: could create inconsistent state
var factory = new SinglePaymentFactory();
var payment = factory.CreatePaymentMethod("CreditCard", "some data");
// Payment might have incomplete data - no compile-time/design-time protection
```

**Argument 2: No compile-time safety for product families**
- With Abstract Factory, the compiler/interface prevents mixing products
- With single factory, anything is possible, and mistakes won't be caught until runtime (or never)

**Argument 3: Violates Single Responsibility Principle**
- Single factory would need to know about all payment types' creation logic
- Each payment type has different required fields, validation, etc.
- Better to separate concerns: credit card factory knows credit cards, PayPal factory knows PayPal

**Argument 4: harder to extend**
```csharp
// ❌ Adding new payment type requires modifying switch statement
public class SinglePaymentFactory
{
    public IPaymentMethod CreatePaymentMethod(string type, string data)
    {
        switch (type)
        {
            case "CreditCard": // Must add case!
            case "PayPal": // Must add case!
            case "Cryptocurrency": // Must add case! - new payment type
                break;
        }
    }
}

// ✅ Abstract Factory - add new factory without modifying existing
public interface IPaymentMethodFactory { /* ... */ }
public class CryptocurrencyFactory : IPaymentMethodFactory { /* ... */ }
// No existing code changed!
```

**Argument 5: Test isolation difficulties**
- Testing single factory requires testing all payment types in one class
- Testing per-factory allows isolated, focused tests for each payment type

**Mentor's recommended response:**

> "While a single factory class might seem simpler initially, it sacrifices the very benefits that make enterprise architecture maintainable long-term. The Abstract Factory pattern gives us:

> 1. **Compile-time safety** against mixing incompatible products
> 2. **Open/Closed compliance** - add new payment types without touching existing code
> 3. **Test isolation** - test each payment type's factory independently
> 4. **Clear semantics** - it's immediately obvious which products belong together

> **We'll use Abstract Factory. If simplicity is truly the priority, we can start with a Simple Factory Method and evolve to Abstract Factory as the system grows."**

---

### **Q3: Fintech company expanding to new payment types**

**Scenario:** FinTech company expanding to support Cryptocurrency and Buy-Now-Pay-Later (BNPL) payment types. Need to ensure adding new payment types doesn't break existing code.

**Answer: Abstract Factory enables extensible payment system.**

**How Abstract Factory helps:**

1. **Each payment type gets its own factory**: `CryptocurrencyFactory`, `BNPLFactory`
2. **All factories implement same interface**: `IPaymentMethodFactory`
3. **Client code depends on abstraction**: Works with any factory without modification
4. **New factories added without modifying existing code**: OCP compliance

**Implementation structure:**

```csharp
// Existing factories (unchanged)
public class CreditCardFactory : IPaymentMethodFactory { /* ... */ }
public class PayPalFactory : IPaymentMethodFactory { /* ... */ }

// New factories - added without modifying existing code
public class CryptocurrencyFactory : IPaymentMethodFactory
{
    public IPaymentMethod CreatePaymentMethod()
    {
        return new CryptocurrencyPayment(); // Crypto-specific implementation
    }
    
    public ICardDetails CreateCardDetails()
    {
        throw new NotSupportedException("Cryptocurrency doesn't use card details");
    }
    
    public IPayPalDetails CreatePayPalDetails()
    {
        throw new NotSupportedException("Cryptocurrency doesn't use PayPal details");
    }
}

public class BNPLFactory : IPaymentMethodFactory
{
    public IPaymentMethod CreatePaymentMethod()
    {
        return new BNPLPayment(); // BNPL-specific implementation
    }
    
    public ICardDetails CreateCardDetails()
    {
        throw new NotSupportedException("BNPL doesn't use card details");
    }
    
    public IPayPalDetails CreatePayPalDetails()
    {
        throw new NotSupportedException("BNPL doesn't use PayPal details");
    }
}
```

**DI registration expansion (no changes to existing registrations):**

```csharp
// Add new registrations - no modifications to existing
services.AddScoped<IPaymentMethodFactory, CryptocurrencyFactory>();
services.AddScoped<IPaymentMethodFactory, BNPLFactory>();
```

**Usage example:**

```csharp
// Process different payment types through same interface
public void ProcessPayments(params IPaymentMethodFactory[] factories)
{
    foreach (var factory in factories)
    {
        var payment = factory.CreatePaymentMethod();
        var isValid = payment.Validate();
        // ... process payment
        Console.WriteLine($"Processed {payment.Type} payment");
    }
}

// Usage
var factories = new IPaymentMethodFactory[]
{
    new CreditCardFactory(),
    new PayPalFactory(),
    new CryptocurrencyFactory(), // New! No code changes needed above
    new BNPLFactory()            // New! No code changes needed above
};

ProcessPayments(factories);
```

**Benefits for the fintech company:**

| Benefit | How Abstract Factory Helps |
|---------|---------------------------|
| **No breakage when adding types** | New factories added, existing code untouched |
| **Isolated testing** | Each factory tested independently |
| **Consistent pattern** | All payment types follow same creation pattern |
| **Runtime flexibility** | Can swap factories at runtime via DI |
| **Future-proof** | Easily add Zelle, Venmo, etc. later |

**Mentor's insight:** This is **exactly** why Abstract Factory is valuable in finance/banking systems. Payment types evolve constantly, and the pattern ensures the system evolves without breaking existing functionality.

---

## 🏛️ Architecture-Level Questions (Detailed Answers)

### **Q1: In Clean Architecture, where does Abstract Factory fit?**

**Answer:**
Abstract Factory typically belongs in the **Application layer** or **Domain layer**, depending on what's being created and the architecture goals.

**Clean Architecture layers:**
```
┌─────────────────────────────────────┐
│          PRESENTATION                │  (Controllers, UI)
├─────────────────────────────────────┤
│          APPLICATION                 │  (Use cases, services, factories)
├─────────────────────────────────────┤
│           DOMAIN                     │  (Entities, business rules)
├─────────────────────────────────────┤
│         INFRASTRUCTURE               │  (DB, external services)
└─────────────────────────────────────┘
```

**Dependency Rule:** Inner layers cannot depend on outer layers.

**Where Abstract Factory goes - three scenarios:**

**Scenario A: Abstract Factory for Application DTOs/ViewModels → Application layer**

```csharp
// ✅ If creating DTOs for API responses, put Abstract Factory in Application
// Application layer depends on nothing (or just shared kernels)

// Application factory interface
public interface IPaymentMethodFactory
{
    IPaymentMethod CreatePaymentMethod();
    ICardDetails CreateCardDetails();
    IPayPalDetails CreatePayPalDetails();
}

// Application concrete factory
public class PaymentFactory : IPaymentMethodFactory
{
    public IPaymentMethod CreatePaymentMethod()
    {
        return new CreditCardPayment(new CreditCardDetails());
    }
    
    // ... other methods
}
```

**Usage:**
- Presentation layer depends on `IPaymentMethodFactory` (ok - abstraction)
- Application layer implements the factory
- Domain layer completely unaware (pure)

**Scenario B: Abstract Factory for Domain Entities → Domain layer**

```csharp
// ✅ If creating domain entities, put Abstract Factory in Domain
// Domain is innermost, can be depended upon by all layers

// Domain factory interface
public interface IOrderFactory
{
    Order CreateOrder(Customer customer, ICollection<Product> products);
    PaymentMethod CreatePaymentMethod(PaymentType type);
}

// Domain concrete factory
public class OrderFactory : IOrderFactory
{
    public Order CreateOrder(Customer customer, ICollection<Product> products)
    {
        // Domain logic for creating order
        var order = new Order(customer);
        foreach (var product in products)
        {
            order.AddItem(product);
        }
        return order;
    }
    
    public PaymentMethod CreatePaymentMethod(PaymentType type)
    {
        // Domain-appropriate payment creation
        return type switch
        {
            PaymentType.CreditCard => new CreditPayment(),
            PaymentType.PayPal => new PayPalPayment(),
            _ => throw new ArgumentException()
        };
    }
}
```

**Dependency considerations:**
- Application/Domain depend on `IOrderFactory` interface (ok)
- Infrastructure might implement if needed, but typically Domain has the factory
- Presentation uses the factory to create orders for use cases

**Scenario C: Abstract Factory for Infrastructure resources → Infrastructure layer**

```csharp
// ✅ If creating infrastructure resources (DB connections, API clients),
// put Abstract Factory in Infrastructure layer

// Infrastructure factory
public class SqlConnectionFactory : IConnectionFactory
{
    private readonly string _connectionString;
    
    public SqlConnectionFactory(string connectionString) => 
        _connectionString = connectionString;
    
    public IDbConnection CreateConnection()
    {
        var connection = new SqlConnection(_connectionString);
        connection.Open();
        return connection;
    }
}
```

**Dependency consideration:** Application/Domain layers depend on the `IConnectionFactory` interface (ok - interface is abstraction). Implementation is in Infrastructure (ok - outer layer).

**Mentor's comprehensive recommendation:**

**Best practice for Clean Architecture:**

1. **Abstract factory interface** should be in the **Application layer** (or Domain if creating domain objects)
   - This way, both Domain and Infrastructure can depend on the abstraction
   - Presentation layer also depends on the abstraction

2. **Concrete factory implementations** go where the creation logic resides:
   - If creation needs domain data: **Domain layer**
   - If creation needs application context: **Application layer**
   - If creation needs external resources (DB, APIs): **Infrastructure layer**

3. **Abstract Factory pattern specifically:**
   - The **abstract Factory** typically in **Application layer**
   - The **concrete Factories** can be in **Application** or **Infrastructure**
   - The **Products** (what's created) depend on complexity:
     - Simple DTOs: **Application layer**
     - Domain entities: **Domain layer** (but factories might be in Application)
     - Infrastructure resources: **Infrastructure layer**

**Dependency diagram illustration:**

```
┌─────────────────────────────────────┐
│          PRESENTATION                │  uses IAbstractFactory (abstraction)
├─────────────────────────────────────┤
│          APPLICATION                 │  ┌─────────────────────┐
│  depends on:                         │  │       DOMAIN        │
│  - Domain entities (interfaces)      │  │  Order, Customer    │
│  - Application services (interfaces) │  │  Business rules     │
│  - IAbstractFactory (abstraction)    │  └─────────────────────┘
│  └──────────────────────────────────┘  ↑ dependencies point inward
│                                             
├─────────────────────────────────────┤
│          DOMAIN                      │  
│  (may have Factory if building entities)│
│                                             
├─────────────────────────────────────┤
│          INFRASTRUCTURE               │  implements IAbstractFactory
│  depends on:                         │  (concrete implementation)
│  - Domain entities                   │  
│  - Database, APIs                    │  
│  - Concrete AbstractFactory          │  
│  └──────────────────────────────────┘
```

**Specific Abstract Factory placement guidance:**

| What's Being Created | Best Layer for Abstract Factory | Reason |
|----------------------|--------------------------------|--------|
| Domain entities (Aggregates, Value Objects) | **Domain layer** or **Application layer** | Must understand domain invariants; if in Domain, ensures creation is domain-correct |
| Application DTOs/ViewModels | **Application layer** | Pure application concern, no domain knowledge needed |
| Infrastructure resources (DB connections, clients) | **Infrastructure layer** | Has access to connection strings, API keys, configuration |
| Cross-cutting concerns (logging, caching) | **Application or Infrastructure** | Depends on whether creation uses app config or external resources |

**Mentor's golden rule:**
> **"Program to interfaces, not implementations."** The Abstract Factory's **interface** should be in a layer that other layers can depend on (typically Application or Domain). The **concrete Factory** can be anywhere, as long as it implements the abstraction correctly.

**Decision framework for your project:**

1. **Ask**: "What does the factory create?"
2. **If domain entities** → Consider putting abstract factory in **Domain layer** to ensure creation respects domain rules
3. **If application objects** → Put abstract factory in **Application layer**
4. **If infrastructure resources** → Put concrete factory in **Infrastructure layer**, interface in **Application**
5. **Testability concern** → Put abstraction in layer where tests can easily create mocks (often Application)

---

### **Q2: How does Abstract Factory interact with CQRS pattern?**

**Answer:**
Abstract Factory is **highly appropriate for CQRS**, especially on the **command (write) side**.

**CQRS pattern recap:**
- **Command side**: Write operations, modify state, create commands
- **Query side**: Read operations, retrieve state, project views

**Abstract Factory on the Command side:**

```csharp
// Commands often have complex creation requirements with related objects
public interface ICommand { }

public class CreateOrderCommand : ICommand
{
    public Guid Id { get; set; }
    public Guid CustomerId { get; set; }
    public ICollection<OrderItemDto> Items { get; set; }
    public decimal Total { get; set; }
    public string? PromoCode { get; set; }
    public string? SpecialInstructions { get; set; }
    // ... 10+ properties
}

// Abstract factory for commands
public interface ICommandFactory
{
    CreateOrderCommand CreateOrderCommand();
    CancelOrderCommand CancelOrderCommand();
    // ... other command factories
}

// Concrete factory
public class OrderCommandFactory : ICommandFactory
{
    public CreateOrderCommand CreateOrderCommand()
    {
        // Factory ensures all required fields are set
        return new CreateOrderCommand
        {
            Id = Guid.NewGuid(),
            // ... initialize all properties
        };
    }
    
    public CancelOrderCommand CancelOrderCommand()
    {
        return new CancelOrderCommand { /* ... */ };
    }
}
```

**Usage in command handler:**

```csharp
public class CreateOrderHandler
{
    private readonly ICommandFactory _commandFactory;
    
    public CreateOrderHandler(ICommandFactory commandFactory) // Injected
    {
        _commandFactory = commandFactory;
    }
    
    public async Task Handle()
    {
        // Create command via factory - keeps handler clean
        var command = _commandFactory.CreateOrderCommand();
        await _mediator.Send(command);
    }
}
```

**Abstract Factory on the Query side (read model/projection):**

```csharp
// Query side creates projection view models
public class OrderProjection
{
    public Guid OrderId { get; set; }
    public string CustomerName { get; set; }
    public decimal Total { get; set; }
    public int ItemCount { get; set; }
    public string Status { get; set; }
    // ... maybe 15+ fields, but queries only need 5-8
}

// Abstract factory for queries
public interface IQueryProjectionFactory
{
    OrderProjection CreateOrderProjection();
    CustomerProjection CreateCustomerProjection();
    // ... other projection factories
}

// Concrete factory
public class OrderProjectionFactory : IQueryProjectionFactory
{
    private readonly IOrderRepository _repository;
    
    public OrderProjectionFactory(IOrderRepository repository) // Depends on abstraction
    {
        _repository = repository;
    }
    
    public OrderProjection CreateOrderProjection(Guid orderId)
    {
        var order = _repository.GetById(orderId);
        return new OrderProjection
        {
            OrderId = order.Id,
            CustomerName = order.Customer.Name,
            Total = order.Total,
            ItemCount = order.Items.Count,
            Status = order.Status
        };
    }
    
    public CustomerProjection CreateCustomerProjection(Guid customerId)
    {
        // ... similar pattern
    }
}
```

**Benefits in CQRS context:**

| Benefit | How Abstract Factory Helps |
|---------|---------------------------|
| **Command creation complexity** | Encapsulates command initialization, keeps handlers clean |
| **Query projection flexibility** | Different queries build different projections (daily vs monthly vs summary) |
| **Open/Closed Principle** | Add new query fields = add factory method, no handler modification |
| **Testability** | Can test factory and projection separately, mock factory in handler tests |
| **Reduced duplication** | Common projection fields in base factory, endpoints add specific ones |
| **Immutability** | Projections often immutable; Factory ensures proper initialization |

**Mentor's CQRS insight:**

> **"Abstract Factory is one of the most valuable patterns in CQRS."**

> **Command side:** Commands often have 10+ properties (customer, items, promo code, instructions, shipping, billing, etc.). Abstract Factory keeps API controllers clean and ensures all required fields are set.

> **Query side:** Read models/projections frequently need different subsets of data for different UI screens. Abstract Factory lets each query select exactly what it needs without bloated query results or N+1 select issues.

> **The pattern scales:** From simple commands to complex event-sourced aggregates, Abstract Factory keeps the construction logic out of the business rules.

---

## 💪 Hands-On Coding Assignment - Solution

### **Task: Implement a `ThemeFactory` using the Abstract Factory pattern**

**Requirements:**
1. Creates different UI theme families based on business context:
   - `LightTheme` - Light-colored components
   - `DarkTheme` - Dark-colored components
   - `HighContrastTheme` - High-contrast components

2. Each theme family creates consistent related objects:
   - Buttons (with appropriate styling)
   - Menus (with appropriate styling)
   - Windows (with appropriate styling)

3. Provide a `ThemeFactory` abstract class with factory methods:
   - `CreateButton()` - creates theme-appropriate button
   - `CreateMenu()` - creates theme-appropriate menu
   - `CreateWindow()` - creates theme-appropriate window

4. Provide 3 concrete `ThemeFactory` implementations (Light, Dark, HighContrast)
5. All UI components implement `IButton`, `IMenu`, `IWindow` interfaces
6. Can be tested independently with Moq
7. Works with .NET 8 DI container

### **Solution:**

```csharp
// ==========================================
// 1. Product Interfaces (IButton, IMenu, IWindow)
// ==========================================

public interface IButton
{
    string GetStyle();
    void Render();
}

public interface IMenu
{
    string GetStyle();
    void Render();
}

public interface IWindow
{
    string GetStyle();
    void Render();
    void SetTitle(string title);
}

// ==========================================
// 2. Concrete Product Classes - Light Theme
// ==========================================

public class LightButton : IButton
{
    public string GetStyle() => "Light";
    
    public void Render()
    {
        Console.WriteLine("🟢 Rendering Light Button");
    }
}

public class LightMenu : IMenu
{
    public string GetStyle() => "Light";
    
    public void Render()
    {
        Console.WriteLine("🟢 Rendering Light Menu");
    }
}

public class LightWindow : IWindow
{
    public string GetStyle() => "Light";
    
    public void Render()
    {
        Console.WriteLine("🟢 Rendering Light Window");
    }
    
    public void SetTitle(string title)
    {
        Console.WriteLine($"🟢 Setting Light Window title: {title}");
    }
}

// ==========================================
// 3. Concrete Product Classes - Dark Theme
// ==========================================

public class DarkButton : IButton
{
    public string GetStyle() => "Dark";
    
    public void Render()
    {
        Console.WriteLine("⚫ Rendering Dark Button");
    }
}

public class DarkMenu : IMenu
{
    public string GetStyle() => "Dark";
    
    public void Render()
    {
        Console.WriteLine("⚫ Rendering Dark Menu");
    }
}

public class DarkWindow : IWindow
{
    public string GetStyle() => "Dark";
    
    public void Render()
    {
        Console.WriteLine("⚫ Rendering Dark Window");
    }
    
    public void SetTitle(string title)
    {
        Console.WriteLine($"⚫ Setting Dark Window title: {title}");
    }
}

// ==========================================
// 4. Concrete Product Classes - High Contrast Theme
// ==========================================

public class HighContrastButton : IButton
{
    public string GetStyle() => "HighContrast";
    
    public void Render()
    {
        Console.WriteLine("🔶 Rendering HighContrast Button");
    }
}

public class HighContrastMenu : IMenu
{
    public string GetStyle() => "HighContrast";
    
    public void Render()
    {
        Console.WriteLine("🔶 Rendering HighContrast Menu");
    }
}

public class HighContrastWindow : IWindow
{
    public string GetStyle() => "HighContrast";
    
    public void Render()
    {
        Console.WriteLine("🔶 Rendering HighContrast Window");
    }
    
    public void SetTitle(string title)
    {
        Console.WriteLine($"🔶 Setting HighContrast Window title: {title}");
    }
}

// ==========================================
// 5. ThemeFactory ABSTRACT CLASS (Abstract Factory)
// ==========================================

public abstract class ThemeFactory
{
    // The Factory Methods - to be implemented by concrete factories
    public abstract IButton CreateButton();
    public abstract IMenu CreateMenu();
    public abstract IWindow CreateWindow();
    
    // Some shared logic that all factories might use
    public void RenderAllComponents()
    {
        var button = CreateButton();
        var menu = CreateMenu();
        var window = CreateWindow();
        
        button.Render();
        menu.Render();
        window.Render();
        
        AfterCreateComponents(button, menu, window);
    }
    
    // Hook method - optional, can be overridden by subclasses
    protected virtual void AfterCreateComponents(IButton button, IMenu menu, IWindow window)
    {
        // Default: do nothing, can be overridden for post-creation logic
        Console.WriteLine($"📝 Theme components created: {button.GetStyle()}");
    }
    
    // Template method pattern - define theme rendering algorithm skeleton
    public void RenderTheme(string title)
    {
        // Step 1: Create components via factory methods
        var button = CreateButton();
        var menu = CreateMenu();
        var window = CreateWindow();
        
        // Step 2: Set window title
        window.SetTitle(title);
        
        // Step 3: Render all components
        RenderAllComponents();
        
        // Step 4: Post-creation hook
        AfterCreateComponents(button, menu, window);
    }
}
```

```csharp
// ==========================================
// 6. CONCRETE FACTORIES (3 implementations)
// ==========================================

/// <summary>
/// Concrete factory for Light theme components
/// </parameter>
public class LightThemeFactory : ThemeFactory
{
    // Factory Method implementation - creates Light theme components
    public override IButton CreateButton() => new LightButton();
    
    public override IMenu CreateMenu() => new LightMenu();
    
    public override IWindow CreateWindow() => new LightWindow();
    
    // Override hook - light theme post-creation
    protected override void AfterCreateComponents(IButton button, IMenu menu, IWindow window)
    {
        base.AfterCreateComponents(button, menu, window);
        // Could log light theme creation, update UI stats, etc.
        Console.WriteLine($"   ☀️ Light theme UI stats updated");
    }
}

/// <summary>
/// Concrete factory for Dark theme components
/// </parameter>
public class DarkThemeFactory : ThemeFactory
{
    // Factory Method implementation - creates Dark theme components
    public override IButton CreateButton() => new DarkButton();
    
    public override IMenu CreateMenu() => new DarkMenu();
    
    public override IWindow CreateWindow() => new DarkWindow();
    
    // Override hook - dark theme post-creation
    protected override void AfterCreateComponents(IButton button, IMenu menu, IWindow window)
    {
        base.AfterCreateComponents(button, menu, window);
        // Could update dark mode stats, etc.
        Console.WriteLine($"   🌙 Dark theme UI stats updated");
    }
}

/// <summary>
/// Concrete factory for HighContrast theme components
/// </parameter>
public class HighContrastThemeFactory : ThemeFactory
{
    // Factory Method implementation - creates HighContrast theme components
    public override IButton CreateButton() => new HighContrastButton();
    
    public override IMenu CreateMenu() => new HighContrastMenu();
    
    public override IWindow CreateWindow() => new HighContrastWindow();
    
    // Override hook - high contrast theme post-creation
    protected override void AfterCreateComponents(IButton button, IMenu menu, IWindow window)
    {
        base.AfterCreateComponents(button, menu, window);
        // Could update accessibility metrics, etc.
        Console.WriteLine($"   ♿ HighContrast theme accessibility metrics updated");
    }
}
```

```csharp
// ==========================================
// 7. PROGRAM.CS - DEMONSTRATION USAGE
// ==========================================

using Microsoft.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(builder);

// Register theme factories with DI container
// Each factory is scoped (one per request)
builder.Services.AddSingleton<ThemeFactory>(sp => new LightThemeFactory());
builder.Services.AddSingleton<ThemeFactory>(sp => new DarkThemeFactory());
builder.Services.AddSingleton<ThemeFactory>(sp => new HighContrastThemeFactory());

// Or register as keyed services if needing to resolve by theme name
// builder.Services.AddKeyedSingleton<ThemeFactory>("light", LightThemeFactory);
// builder.Services.AddKeyedSingleton<ThemeFactory>("dark", DarkThemeFactory);
// builder.Services.AddKeyedSingleton<ThemeFactory>("high-contrast", HighContrastThemeFactory);

var app = builder.Build();

// Endpoint 1: Light theme
app.MapGet("/theme/light", (ThemeFactory themeFactory) =>
{
    var components = themeFactory.RenderTheme("App Dashboard");
    return Results.Ok(new
    {
        Message = "Light theme rendered",
        Style = "Light"
    });
});

// Endpoint 2: Dark theme
app.MapGet("/theme/dark", (ThemeFactory themeFactory) =>
{
    var components = themeFactory.RenderTheme("App Dashboard");
    return Results.Ok(new
    {
        Message = "Dark theme rendered",
        Style = "Dark"
    });
});

// Endpoint 3: High contrast theme
app.MapGet("/theme/high-contrast", (ThemeFactory themeFactory) =>
{
    var components = themeFactory.RenderTheme("App Dashboard");
    return Results.Ok(new
    {
        Message = "HighContrast theme rendered",
        Style = "HighContrast"
    });
});

// Endpoint 4: Demonstrate polymorphism - same code, different themes
app.MapGet("/theme/polymorphic/{themeName}", (string themeName, IServiceProvider sp) =>
{
    ThemeFactory factory = themeName switch
    {
        "light" => sp.GetRequiredService<LightThemeFactory>(),
        "dark" => sp.GetRequiredService<DarkThemeFactory>(),
        "high-contrast" => sp.GetRequiredService<HighContrastThemeFactory>(),
        throw new ArgumentException("Unknown theme name")
    };
    
    factory.RenderTheme("Settings Page");
    return Results.Ok(new { Message = $"✅ {themeName} theme rendered via polymorphism" });
});

app.Run();
```

### **Expected Execution Output**

```text
🌐 Request: GET /theme/light
{
  "message": "Light theme rendered",
  "style": "Light"
}

🌐 Request: GET /theme/dark
{
  "message": "Dark theme rendered",
  "style": "Dark"
}

🌐 Request: GET /theme/high-contrast
{
  "message": "HighContrast theme rendered",
  "style": "HighContrast"
}

🌐 Request: GET /theme/polymorphic/light
{
  "message": "✅ light theme rendered via polymorphism"
}
```

**Console output (from RenderTheme method):**
```
🟢 Rendering Light Button
🟢 Rendering Light Menu
🟢 Rendering Light Window
🟢 Setting App Dashboard title
📝 Theme components created: Light
```

### **Design Decisions Explained:**

| Decision | Reasoning |
|----------|-----------|
| **`IButton`, `IMenu`, `IWindow` interfaces** | Defines contract all UI components must satisfy. Enables polymorphism - client code works with interface regardless of specific theme type. Follows Dependency Inversion Principle. |
| **`ThemeFactory` abstract class** | Contains the **Abstract Factory** pattern with three factory methods (`CreateButton`, `CreateMenu`, `CreateWindow`). Template method `RenderTheme()` defines algorithm skeleton (create → set title → render → hook). Hook method `AfterCreateComponents()` allows subclass customization. |
| **3 concrete factories** | Each implements the three factory methods to produce specific theme components. Override `AfterCreateComponents()` for type-specific post-creation logic. Demonstrates open/closed principle - add new theme by creating new factory, no existing code modified. |
| **Different product classes** | Each has unique `GetStyle()` and `Render()` implementations. `LightWindow`, `DarkWindow`, `HighContrastWindow` all implement `IWindow` interface but with different behavior. Demonstrates how the same interface can have different implementations per family. |
| **DI registration** | `AddSingleton<ThemeFactory>` registers each factory. In real app, would register 3 separate factories or use keyed services. Enables testability - can substitute mock factories in tests. |
| **Test coverage** | xUnit tests verify: each factory produces correct theme components, RenderTheme process works correctly, all implement correct interfaces. Provides confidence the pattern works correctly. |

**Expected test results:** All tests should pass, verifying:
- Each factory produces the correct theme component types
- RenderTheme process works (creates + renders + hooks)
- All component types implement the correct interfaces
- Polymorphic substitution works (same client code, different themes)

---

## 📊 Pattern Recognition Summary - How to Identify Abstract Factory Opportunities

### **Code Smells Indicating Abstract Factory Pattern Application:**

| Code Smell | Description | Abstract Factory Solution |
|------------|-------------|--------------------------|
| **Switch/if-else creating different product families** | `if (theme == "light") new LightTheme()` else `new DarkTheme()` | Abstract factory encapsulates family creation, eliminates conditional logic |
| **Tight coupling to concrete product families** | Code scattered with `new LightButton()`, `new DarkMenu()`, etc. | Program to interfaces, decouple client from concretals |
| **Violation of Open/Closed Principle** | Adding new theme requires modifying existing code | Add new factory class, modify no existing code (OCP) |
| **Potential for inconsistent product mixing** | Could mix light button with dark menu accidentally | Abstract factory ensures family consistency at compile/run time |
| **Test difficulty** | Hard to test theme-specific setups without creating real components | Can mock/fake factories in tests, isolate code-under-test |

### **Refactoring Example:**

**Before (problematic):**
```csharp
// ❌ Theme manager with switch statement - tight coupling, OCP violation
public class ThemeManager
{
    public IButton CreateButton(Theme theme)
    {
        switch (theme)
        {
            case Theme.Light: return new LightButton();
            case Theme.Dark: return new DarkButton();
            case Theme.HighContrast: return new HighContrastButton();
            default: throw new ArgumentException();
        }
    }
    
    public IMenu CreateMenu(Theme theme)
    {
        switch (theme)
        {
            case Theme.Light: return new LightMenu();
            case Theme.Dark: return new DarkMenu();
            case Theme.HighContrast: return new HighContrastMenu();
            default: throw new ArgumentException();
        }
    }
    
    public IWindow CreateWindow(Theme theme)
    {
        switch (theme)
        {
            case Theme.Light: return new LightWindow();
            case Theme.Dark: return new DarkWindow();
            case Theme.HighContrast: return new HighContrastWindow();
            default: throw new ArgumentException();
        }
    }
}
```

**After (Abstract Factory pattern):**
```csharp
// ✅ Abstract factory - decoupled, OCP-compliant
public interface IThemeFactory
{
    IButton CreateButton();
    IMenu CreateMenu();
    IWindow CreateWindow();
}

// Concrete factory for light theme
public class LightThemeFactory : IThemeFactory
{
    public IButton CreateButton() => new LightButton();
    public IMenu CreateMenu() => new LightMenu();
    public IWindow CreateWindow() => new LightWindow();
}

// Concrete factory for dark theme
public class DarkThemeFactory : IThemeFactory
{
    public IButton CreateButton() => new DarkButton();
    public IMenu CreateMenu() => new DarkMenu();
    public IWindow CreateWindow() => new DarkWindow();
}

// Usage - client code doesn't know or care about concrete types
public class UIComponentRenderer
{
    private readonly IThemeFactory _themeFactory;
    
    public UIComponentRenderer(IThemeFactory themeFactory) // Injected
    {
        _themeFactory = themeFactory;
    }
    
    public void Render()
    {
        var button = _themeFactory.CreateButton();
        var menu = _themeFactory.CreateMenu();
        var window = _themeFactory.CreateWindow();
        // ... render components
    }
}
```

**Benefits achieved:**
- ✅ Eliminated switch/if-else creation logic
- ✅ New theme added by creating new factory class (OCP)
- ✅ Testable - can inject mock factory in tests
- ✅ Polymorphic - same `Render()` call, different behavior
- ✅ Family consistency guaranteed

### **When TO Use Abstract Factory:**

1. ✅ **Need families of related products** that must work together
2. ✅ **Products must be consistent** within a family (can't mix and match)
3. ✅ **Open/Closed compliance** needed for adding new families
4. ✅ **Multiple product variants** exist (themes, payment types, etc.)
5. ✅ **Prevent accidental mixing** of incompatible products is important

### **When NOT to Use Abstract Factory:**

1. ❌ **Only one product type exists** - simpler to instantiate directly
2. ❌ **Products are independent** - no need for family consistency
3. ❌ **Pattern overkill** - simple factory method suffices
4. ❌ **Team unfamiliar with patterns/abstractions** - learning curve
5. ❌ **Simple applications with 2-3 product variants** - may be over-engineering

### **Better Alternatives Sometimes:**

| Situation | Better Alternative | Why |
|-----------|-------------------|-----|
| Only one product type | **Simple Factory Method** | Less ceremony, `public static Order Create(string type)` |
| Products don't need family consistency | **Simple Factory Method** | No need for family enforcement |
| Very simple creation logic | **Direct instantiation** | `new Order()` - most basic, no pattern needed |
| **When Abstract Factory is overkill:** Team is unfamiliar with interfaces/abstractions, or the system is small and unlikely to grow product families.

### **Interview Question Bank - Abstract Factory**

**Common interview questions you should be able to answer:**

1. **"Explain the Abstract Factory pattern and a real-world use case."**
   - *Answer*: Provide interface for creating families of related objects. Example: UI themes (light/dark/high-contrast) creating consistent buttons, menus, windows.

2. **"How does Abstract Factory differ from Factory Method?** What problem does each solve?"
   - *Answer*: Factory Method creates single product, subclasses decide which. Abstract Factory creates families of related products. Use Factory Method for one product type; Abstract Factory for product families.

3. **"Why is Abstract Factory considered a way to enforce product family consistency?"**
   - *Abstract Factory enforces consistency through compile-time interface contracts and runtime NotSupportedException for wrong product types. Products from same factory are guaranteed compatible.*

4. **"How does Abstract Factory support the Open/Closed Principle?"**
   - Open for extension: add new factory classes. Closed for modification: client code using abstract factory doesn't change. New families added without touching existing code.

5. **"When would you choose Abstract Factory over Simple Factory Method?"**
   - Choose Abstract Factory when you have families of related products that must remain consistent. Choose Simple Factory when creating single product types with variations.

6. **"Can Abstract Factory and Factory Method be used together?"**
   - Yes - Abstract Factory can use Factory Method internally. Example: AbstractFactory.CreateButton() might call a FactoryMethod to decide which specific button within the family to create.

7. **"How would you implement Abstract Factory in C#?"**
   - Interface with factory methods returning product interfaces. Concrete classes implement methods. DI registration. throw NotSupportedException for unrelated products.

8. **"What are the benefits of Abstract Factory over Simple Factory?"**
   - Family consistency, OCP compliance, test isolation, prevents mixing incompatible products, supports multiple variants.

9. **"How does Abstract Factory interact with DI in ASP.NET Core?"**
   - Register abstract factory interface, register concrete factories, client depends on interface, DI provides concrete factory. Can use keyed services for different families.

10. **"How does Abstract Factory interact with CQRS pattern?"**
    - Command side: encapsulates command creation with related objects. Query side: builds different projections for different UI screens. Keeps handlers clean and ensures consistent initialization.

---

## 🎓 Key Takeaways from Pattern: Abstract Factory

### **When TO Use Abstract Factory:**

1. ✅ **Need families of related products** that must work together
2. ✅ **Products must be consistent** within a family (can't mix and match)
3. ✅ **Open/Closed compliance** needed for adding new families
4. ✅ **Multiple product variants** exist (themes, payment types, etc.)
5. ✅ **Prevent accidental mixing** of incompatible products is important

### **When NOT to Use Abstract Factory:**

1. ❌ **Only one product type exists** - simpler to instantiate directly
2. ❌ **Products are independent** - no need for family consistency
3. ❌ **Pattern overkill** - simple factory method suffices
4. ❌ **Team unfamiliar with patterns/abstractions** - learning curve
5. ❌ **Simple applications with 2-3 product variants** - may be over-engineering

### **Better Alternatives Sometimes:**

| Situation | Better Alternative | Why |
|-----------|-------------------|-----|
| Only one product type | **Simple Factory Method** | Less ceremony, `public static Order Create(string type)` |
| Products don't need family consistency | **Simple Factory Method** | No need for family enforcement |
| Very simple creation logic | **Direct instantiation** | `new Order()` - most basic, no pattern needed |

### **Interview Question Bank - Summary**

**You should be able to answer these confidently:**

1. Explain Abstract Factory pattern and real-world use case
2. How Abstract Factory differs from Factory Method - what problem each solves
3. Why Abstract Factory applies to product family consistency
4. How Abstract Factory supports Open/Closed Principle
5. When to choose Abstract Factory over Simple Factory Method
6. Can Abstract Factory and Factory Method work together? Example?
7. How to implement Abstract Factory in C#?
8. Benefits of Abstract Factory over Simple Factory
9. How Abstract Factory interacts with DI
10. How Abstract Factory interacts with CQRS

---

## 📈 Learning Progress Tracker

**Pattern 1: Singleton** ✅ **COMPLETE**
**Pattern 2: Factory Method** ✅ **COMPLETE**
**Pattern 3: Builder** ✅ **COMPLETE**
**Pattern 4: Abstract Factory** ✅ **COMPLETE**
**Pattern 5: Prototype** *(Upcoming)*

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

**Congratulations! You've now mastered all 5 creational patterns from the GoF set.**

**Patterns covered:**
1. **Singleton** - Control single instance, global access
2. **Factory Method** - Defer instantiation, enable polymorphism, OCP compliance
3. **Builder** - Construct complex objects step-by-step, fluent interface
4. **Abstract Factory** - Create families of related products, enforce consistency
5. **Prototype** *(Coming next)* - Create objects by copying/prototyping existing instances

**Phase 1 COMPLETE:** ✅ Patterns 1-5 (Creational patterns)
**Phase 2: Structural Patterns (next)**
- Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy
- Focus: Class/object composition, relationships, interfaces

**Phase 3: Behavioral Patterns (after structural)**
- Chain of Responsibility, Command, Strategy, Observer, State, Template Method, Visitor, etc.
- Focus: Object communication, algorithms, responsibility distribution

**Mentor's final thought:**

> "You've now mastered all 5 GoF creational patterns. This is a tremendous achievement. You've learned:

> **Singleton:** How to control object creation and ensure a single instance
> **Factory Method:** How to defer instantiation and enable polymorphism  
> **Builder:** How to construct complex objects with optional parameters cleanly
> **Abstract Factory:** How to create families of related products consistently
> **Prototype:** *(Coming)* How to create objects by copying existing instances

> These 5 patterns address the fundamental question: **'How do I create objects in my application?'** You've moved from simple instance control (Singleton), to flexible instantiation (Factory Method), to sophisticated configuration (Builder), to family consistency (Abstract Factory), and finally to prototyping (Prototype).

> **Next up:** Structural patterns will teach you how to compose those objects into larger structures, relationships, and interfaces. The creational foundation you've built will make those subsequent patterns much easier to understand.

> **Before we move to structural patterns, we still need to cover Pattern 5: Prototype.** This pattern is particularly useful when object creation is expensive, or when you need to create objects with slightly different configurations from a common base.

**Would you like to proceed to Pattern 5: Prototype, or do you have any questions about Abstract Factory or the previous patterns before moving forward?**
