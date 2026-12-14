# 🏫 Structural Pattern 2: Bridge

## Pattern Overview

| Property | Value |
|----------|-------|
| **Pattern Name** | Bridge |
| **Category** | Structural |
| **GoF Definition** | Decouple an abstraction from its implementation so that the two can vary independently. |
| **Intent** | Separate the interface hierarchy from the implementation hierarchy, allowing both to evolve independently. |
| **Core Problem** | How to avoid a permanent binding between an abstraction and its implementation, allowing them to vary independently? |
| **Key Principle** | **“Program to an interface, not an implementation.”** Use composition over inheritance. |

### UML Class Diagram

```mermaid
classDiagram
    class Abstraction {
        +operation(): string
        +setImplementor(Implementor): void
    }
    
    class RefinedAbstraction {
        +operation(): string
    }
    
    class Implementor {
        +operationImplementation(): string
    }
    
    class ConcreteImplementorA {
        +operationImplementation(): string
    }
    
    class ConcreteImplementorB {
        +operationImplementation(): string
    }
    
    Abstraction ..> Implementor : has-a reference
    RefinedAbstraction ..|> Abstraction
    ConcreteImplementorA ..|> Implementor
    ConcreteImplementorB ..|> Implementor
```

### Real-World Problem Scenario

**Scenario:** A cross‑platform graphics library needs to render shapes (circles, rectangles) on different windowing systems (Windows, macOS, Linux). Without the pattern, you would need a class for every combination: `WindowsCircle`, `MacCircle`, `LinuxCircle`, `WindowsRect`, etc. That’s a combinatorial explosion.

**Business Requirement:**
- Support multiple shape types.
- Support multiple rendering platforms.
- Allow adding new shapes or new platforms without modifying existing code.
- Keep the rendering logic isolated from the shape definitions.

**Why Bridge?**  
- The **Abstraction** (shapes) and **Implementation** (rendering platforms) can vary independently.
- New shapes or new platforms can be added by adding new concrete classes, not by modifying existing ones.
- Avoids the “explosion of classes” that plagues inheritance‑heavy hierarchies.

### Why Bridge Over Other Patterns?

| Pattern | Why Not This? |
|---------|---------------|
| **Adapter** | Adapter makes *incompatible* interfaces work together; Bridge is about *decoupling* two orthogonal hierarchies that both need to vary. |
| **Decorator** | Decorator adds responsibilities to an *existing* object; Bridge is about structuring two separate hierarchies from the ground up. |
| **Facade** | Facade simplifies a subsystem interface; Bridge structures a system with multiple dimensions of variation. |

---

## 🛠️ Understanding the Problem First

### Real‑World Enterprise Scenario: Multi‑Tenant SaaS Reporting Engine

**Business Requirement:**
A SaaS reporting platform serves multiple tenants. Each tenant may use a different database backend (SQL Server, PostgreSQL, MySQL) and a different reporting output format (PDF, Excel, HTML). The system must generate reports without hard‑coupling the report *definition* (what to report) to the *delivery mechanism* (how to render/export).

**Initial Implementation Without Pattern:**

```csharp
// ❌ ReportWriter.cs – Tight coupling between report type and database/format
public class ReportWriter
{
    private readonly string _connectionString;
    private readonly string _format;

    public ReportWriter(string connectionString, string format)
    {
        _connectionString = connectionString;
        _format = format;
    }

    public byte[] GenerateReport(string reportName)
    {
        // Huge switch statement determining both data access and export format
        switch (_format)
        {
            case "PDF":
                // PDF‑specific logic, also needs DB connection
                break;
            case "Excel":
                // Excel‑specific logic
                break;
            default:
                throw new ArgumentException();
        }
        // ... etc.
        return Array.Empty<byte>();
    }
}
```

**Problems Identified:**

| Problem | Impact |
|---------|--------|
| **Class explosion** – every new shape/format/db combination requires a new class. | Maintenance nightmare, OCP violation. |
| **Tight coupling** – `ReportWriter` knows both SQL dialect and export format. | Changing one forces changes in the other. |
| **Test difficulty** – need real DB connections or heavy mocking for each combination. | Slow, fragile tests. |
| **Violation of Single Responsibility** – the class does data access, format selection, and rendering. | Hard to understand, harder to modify. |

### Why Bridge Pattern Solves This

The Bridge pattern **decouples the abstraction** (report type/requirements) **from the implementation** (database driver + export formatter). We have:

- **Abstraction**: `Report` (with methods like `Generate()`).
- **Implementor**: `ReportImplementation` (with methods like `FetchData()`, `Export()`).
- **Refined Abstractions**: `FinancialReport`, `SalesReport`, etc.
- **Concrete Implementors**: `SqlServerImplementation`, `PostgreSqlImplementation`, `PdfExporter`, `ExcelExporter`.

The `Report` abstraction holds a reference to a `ReportImplementation`. To generate a report, it delegates `FetchData` and `Export` to the implementor. Adding a new shape or platform is just a matter of adding a new concrete class.

---

## 💻 Implementation in C#

### Initial Implementation (Without Pattern)

```csharp
// ❌ Program.cs – Demonstrating the problem
using Microsoft.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddScoped<ReportWriter>();
var app = builder.Build();

app.MapGet("/report/{type}/{format}", (ReportWriter writer) =>
{
    // Client must know both dimension names; adding new ones modifies this endpoint.
    return Results.Ok(writer.GenerateReport(type, format));
});

app.Run();
```

```csharp
// ❌ ReportWriter.cs – The problem class
public class ReportWriter
{
    private readonly string _connectionString;
    private readonly string _format;

    public ReportWriter(string connectionString, string format)
    {
        _connectionString = connectionString;
        _format = format;
    }

    public byte[] GenerateReport(string reportName)
    {
        // switch on format, and inside each case switch on DB type
        // ... 4+ nested switch blocks, massive code duplication
        return Array.Empty<byte>();
    }
}
```

### Refactored Implementation (With Bridge Pattern)

**Step 1: Implementor interface**
```csharp
public interface IReportImplementation
{
    byte[] FetchData(string reportName);
    byte[] Export(byte[] data);
}
```

**Step 2: Concrete Implementors**
```csharp
public class SqlServerImplementation : IReportImplementation
{
    private readonly string _connectionString;

    public SqlServerImplementation(string connectionString) => _connectionString = connectionString;

    public byte[] FetchData(string reportName)
    {
        // ADO.NET or EF Core logic for SQL Server
        return Array.Empty<byte>(); // placeholder
    }

    public byte[] Export(byte[] data)
    {
        // SQL Server‑specific export logic (e.g., BCP)
        return data;
    }
}

public class PostgreSqlImplementation : IReportImplementation
{
    private readonly string _connectionString;

    public PostgreSqlImplementation(string connectionString) => _connectionString = connectionString;

    public byte[] FetchData(string reportName) => Array.Empty<byte>();
    public byte[] Export(byte[] data) => data;
}

// Similarly for ExcelExporter, PdfExporter, etc.
```

**Step 3: Abstraction base class**
```csharp
public abstract class Report
{
    protected readonly IReportImplementation _impl;

    protected Report(IReportImplementation impl) => _impl = impl;

    public abstract byte[] Generate(string reportName);
}
```

**Step 4: Refined Abstractions**
```csharp
public class FinancialReport : Report
{
    public FinancialReport(IReportImplementation impl) : base(impl) { }

    public override byte[] Generate(string reportName)
    {
        var data = _impl.FetchData(reportName);
        return _impl.Export(data);
    }
}

public class SalesReport : Report
{
    public SalesReport(IReportImplementation impl) : base(impl) { }

    public override byte[] Generate(string reportName)
    {
        // Different fetch/export logic for sales
        return _impl.Export(_impl.FetchData(reportName));
    }
}
```

**Step 5: DI Registration**
```csharp
builder.Services.AddScoped<IReportImplementation, SqlServerImplementation>();
builder.Services.AddScoped<Report>(); // or register FinancialReport, SalesReport per request
```

**Step 6: Program.cs**
```csharp
app.MapGet("/report/financial", (FinancialReport report) =>
{
    return Results.Ok(new { Size = report.Generate("FinancialQ3") });
});
```

### Dependency Injection Configuration

```csharp
public void ConfigureServices(IServiceCollection services)
{
    // Implementors – one per database/platform
    services.AddScoped<IReportImplementation, SqlServerImplementation>(sp =>
        new SqlReportImplementation(Configuration.GetConnectionString("SqlServer")));

    services.AddScoped<IReportImplementation, PostgreSqlImplementation>(sp =>
        new PostgreSqlImplementation(Configuration.GetConnectionString("Postgre")));

    // Abstractions – can be registered per report type or as transient
    services.AddScoped<FinancialReport>();
    services.AddScoped<SalesReport>();
}
```

### Program.cs Complete Example

```csharp
// ✅ Complete Bridge example
using Microsoft.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(builder);

// Register implementors (the "platform" side)
builder.Services.AddScoped<IReportImplementation, SqlServerImplementation>(sp =>
    new SqlReportImplementation(Configuration.GetConnectionString("SqlServer")));

// Register abstractions (the "shape" side)
builder.Services.AddScoped<FinancialReport>();
builder.Services.AddScoped<SalesReport>();

var app = builder.Build();

// Client code – completely decoupled from DB driver and export format
app.MapGet("/report/financial", (FinancialReport report) =>
{
    byte[] pdf = report.Generate("FinancialQ3");
    return Results.File(pdf, "application/pdf", "FinancialQ3.pdf");
});

app.MapGet("/report/sales", (SalesReport report) =>
{
    byte[] xls = report.Generate("SalesQ3");
    return Results.File(xls, "application/vnd.ms-excel", "SalesQ3.xls");
});

app.Run();
```

### Expected Execution Output

```text
🌐 Request: GET /report/financial
// Returns a PDF file named "FinancialQ3.pdf" with the financial report content.

🌐 Request: GET /report/sales
// Returns an Excel file named "SalesQ3.xls" with the sales report content.
```

### Line-by-Line Code Explanation

| Section | Explanation |
|---------|-------------|
| `public interface IReportImplementation` | **Implementor interface** – defines the operations both concrete implementors must satisfy. |
| `public abstract class Report` | **Abstraction base** – holds a reference to an `IReportImplementation` and declares the `Generate` method signature. |
| `protected readonly IReportImplementation _impl` | **Composition over inheritance** – the abstraction *has-a* implementor, not *is-a* subclass of it. |
| `public override byte[] Generate(string reportName)` | **Refined Abstraction** – each concrete report (`FinancialReport`, `SalesReport`) implements `Generate` by calling the implementor’s methods. |
| `builder.Services.AddScoped<IReportImplementation, SqlServerImplementation>` | **DI registration** – the container provides the correct implementor based on the configured database platform. |
| `FinancialReport report = sp.GetRequiredService<FinancialReport>()` | **Client code** – depends only on the abstraction; never mentions `SqlServerImplementation` or `PostgreSqlImplementation`. |

### Advantages, Disadvantages and Trade-offs

| Aspect | Details |
|--------|---------|
| **Benefits** | - **Decouples two dimensions** of variation (e.g., shape + platform).<br>- **Open/Closed compliant** – add new shapes or platforms without touching existing code.<br>- **Avoids class explosion** – no need for `ShapeDB1`, `ShapeDB2`, `ShapeDB3`…<br>- **Testability** – can mock the implementor independently of the abstraction.<br>- **Single Responsibility** – each class has one reason to change. |
| **Drawbacks** | - More classes/interfaces than a simple inheritance hierarchy.<br>- Slightly more complex to set up initially.<br>- Requires understanding of composition over inheritance. |
| **Performance** | - Negligible overhead (one extra method call through the implementor reference).<br>- No reflection or expensive operations. |
| **When UNNECESSARY** | - Only one implementation type exists.<br>- The abstraction and implementation are tightly coupled and will never change independently. |
| **Common Mistakes** | - Making the implementor a **singleton** when different clients need different instances.<br>- Forgetting to pass the implementor through the abstraction constructor.<br>- Using Bridge when a simple inheritance hierarchy would suffice. |

### Comparison with Similar Patterns

| Feature | Bridge | Adapter | Decorator | Facade |
|---------|--------|---------|-----------|--------|
| **GoF Pattern** | Bridge | Adapter | Decorator | Facade |
| **Intent** | Decouple abstraction from implementation, both can vary. | Make incompatible interfaces work together. | Add responsibilities to an object dynamically. | Provide a simplified interface to a complex subsystem. |
| **What varies** | Both the abstraction and the implementation can vary independently. | Only the adapter’s target interface; adaptee is fixed. | The decorated object’s behavior; not the structure. | Only the subsystem’s complexity is hidden; nothing else varies. |
| **Class count** | More classes (abstraction + implementor + refined + concretes). | Fewer classes (just adapter + adaptee). | Can add many decorators, but each is thin. | Few classes (just facade + subsystem). |
| **When to choose** | You have two independent dimensions of change (e.g., UI theme + database). | You need to make a legacy/class library work with your interface. | You want to add behavior to an object without subclassing. | You want to hide a complex subsystem behind a simple API. |

**Decision guide:**  
- **Bridge** when you have *two independent hierarchies* that should not be permanently bound.  
- **Adapter** when you have *one incompatible interface* you need to match.  
- **Decorator** when you want to *add behavior* to an existing object without subclassing.  
- **Facade** when you want to *simplify* a complex subsystem for clients.

---

## 🎯 Knowledge Assessment - Pattern 2: Bridge

### Conceptual Questions (5)

1. **What is the core problem Bridge pattern solves?** Explain in your own words.
2. **How does Bridge differ from Adapter?** What specific problem does each solve?
3. **Why is Bridge considered a way to achieve Open/Closed Principle compliance?** Explain.
4. **How does composition over inheritance play a role in Bridge?** Explain.
5. **When would you choose Bridge over Factory Method?** Provide a decision guideline.

### Code-Reading Questions (5)

Given this code:

```csharp
public interface IReportImplementation
{
    byte[] FetchData(string reportName);
    byte[] Export(byte[] data);
}

public class SqlServerImplementation : IReportImplementation
{
    public SqlReportImplementation(string connectionString) { /* ... */ }
    public byte[] FetchData(string reportName) { /* ... */ }
    public byte[] Export(byte[] data) { /* ... */ }
}

public abstract class Report
{
    protected readonly IReportImplementation _impl;
    protected Report(IReportImplementation impl) => _impl = impl;
    public abstract byte[] Generate(string reportName);
}

public class FinancialReport : Report
{
    public FinancialReport(IReportImplementation impl) : base(impl) { }
    public override byte[] Generate(string reportName) => _impl.Export(_impl.FetchData(reportName));
}
```

6. **What does the ` _impl` field represent, and who initializes it?** 
7. **If I create `new FinancialReport(new SqlServerImplementation(connString))`, which classes are instantiated and in what order?** 
8. **Could I swap `SqlServerImplementation` with `PostgreSqlImplementation` without changing `FinancialReport`?** Why? 
9. **Is the `Report` class tightly coupled to `SqlServerImplementation`?** Why or why not? 
10. **How does the constructor injection in `Report` enable testability?** 

### Scenario-Based Questions (3)

1. **You are designing a logging system for a microservices architecture.** Each service may use a different logging target (SQL Server, Elasticsearch, File). Each service also may want different log formats (JSON, XML, plain text). Which pattern would you use: Bridge, Adapter, or Decorator? Why? How would you structure the classes?
2. **During a code review, a senior developer proposes creating a `ReportFactory` that returns `FinancialReport` or `SalesReport` based on a string parameter.** You need to argue for Bridge. What are your key arguments? What problems would this solve?
3. **Your platform supports three template engines (Razor, Blazor, Angular) and three data sources (SQL, NoSQL, CSV).** You need to generate reports with any combination. How would Bridge help you avoid a combinatorial class explosion?

### Architecture-Level Questions (2)

1. **In Clean Architecture, where does Bridge fit?** Should the abstraction and implementor interfaces be in the Domain layer, Application layer, or Infrastructure layer? Explain your reasoning with respect to the dependency rule (inner layers cannot depend on outer layers).
2. **How does Bridge interact with CQRS pattern?** Consider a write model that creates commands and a read model that queries state. Should the command/create and query sides use Bridge? Why or why not? How would you implement it?

### Hands-On Coding Assignment (Outline)

**Task:** Implement a `ShapeRenderer` using the Bridge pattern that:

1. Creates shapes (Circle, Rectangle) and rendering platforms (Canvas, SVG, PDF).
2. Each shape has a reference to a rendering platform.
3. Provide an `IShape` interface with `Draw()` method.
4. Provide an `IShapeImplementation` interface with `Render()` method.
5. Provide concrete shapes and implementations.
6. Can be tested independently with Moq.
7. Works with .NET 8 DI container.

**Deliverables:**
- Complete `IShape` and `IShapeImplementation` interface definitions.
- Concrete shape classes (Circle, Rectangle) and concrete implementations (CanvasRenderer, SvgRenderer, PdfRenderer).
- `Shape` abstract class or implementation that bridges the two.
- `Program.cs` demonstrating rendering a circle to SVG and PDF.
- xUnit test class verifying `Draw()` produces correct output for each platform.
- Brief explanation of design decisions.

**Submit your code, and I'll review it with detailed feedback!**
# 📋 Pattern 2: Bridge - Detailed Assessment Answers

## 🧠 Conceptual Questions (Detailed Answers)

### **Q1: What is the core problem Bridge pattern solves? Explain in your own words.**

**Answer:**
The Bridge pattern solves the problem of **avoiding permanent binding between an abstraction and its implementation**, allowing both to vary independently. It **decouples an abstraction from its implementation so that the two can vary independently**.

**Why this matters in enterprise applications:**
- **Avoids class explosion**: Without Bridge, adding a new feature (e.g., a new shape) to an existing hierarchy (e.g., a platform) requires creating many new subclasses (e.g., `WindowsCircle`, `MacCircle`, `LinuxCircle`), leading to a combinatorial nightmare.
- **Supports independent variation**: You can change the implementation (e.g., switch database backend) without touching the abstraction (e.g., report type), and vice versa.
- **Open/Closed compliant**: New abstractions or new implementations can be added by creating new concrete classes, with **no modification** to existing code.

**Real-world analogy**: A **remote control** operating a **television**. The remote (abstraction) has buttons like Power, Volume, Channel. The TV (implementation) has different brands/models with different internal wiring. The remote doesn’t need to know the TV’s internal details; it just sends signals. You can swap TVs without buying a new remote, and you can add new TV features without redesigning the remote.

**Key insight**: Bridge is not about "making things work together" (that’s Adapter); it’s about **structurally separating two independent dimensions of change** so they can evolve separately.

---

### **Q2: How does Bridge differ from Adapter? What specific problem does each solve?**

**Answer**:

| Aspect | **Bridge** | **Adapter** |
|--------|------------|-------------|
| **Intent** | Decouple an abstraction from its implementation so both can vary independently. | Convert the interface of a class into another interface clients expect. |
| **What it addresses** | Two orthogonal hierarchies that need to evolve separately (e.g., shapes + platforms). | One incompatible interface that needs to match another (legacy third‑party code). |
| **Class structure** | Abstraction *has-a* Implementor (composition). | Adapter *wraps* Adaptee; client uses Target interface. |
| **Class proliferation** | Avoids explosion by splitting concerns into two independent hierarchies. | Avoids modification of existing code, but adds an Adapter class. |
| **When to use** | You own both the abstraction and implementation and want them to evolve separately. | You’re integrating third‑party/legacy code you cannot modify. |

**Mentor’s insight**: “Use **Bridge** when you’re *designing* a system with two independent dimensions of change. Use **Adapter** when you’re *integrating* existing code that has a different interface.”

---

### **Q3: Why is Bridge considered a way to achieve Open/Closed Principle compliance?**

**Answer**:
The **Open/Closed Principle (OCP)** states: “Software entities should be **open for extension**, but **closed for modification**.”

Bridge supports OCP as follows:

1. **Closed for modification**: Client code that depends on the abstraction (e.g., `Report`, `Shape`) does **not** need to change when new implementations are added. It continues to call the same interface methods.

2. **Open for extension**: New implementations (e.g., new database backend, new render target) can be added by creating **new concrete classes** that implement the `Implementor` interface. No existing code needs to be touched.

**Code demonstration**:

```csharp
// Client code – closed for modification
public class ReportService
{
    private readonly IReportImplementation _impl;
    public ReportService(IReportImplementation impl) => _impl = impl;

    public byte[] Generate() => _impl.FetchData() _impl.Export();
}

// Adding a new implementor – open for extension, no code change below
public class OracleImplementation : IReportImplementation { /* ... */ }
public class MongoDbImplementation : IReportImplementation { /* ... */ }
```

**Why this matters**: In enterprise systems where requirements evolve (new data sources, new output formats), Bridge ensures that adding a new option is as simple as `new SomeImplementation() : IReportImplementation`, without breaking existing report generators or query handlers.

---

### **Q4: How does composition over inheritance play a role in Bridge?**

**Answer**:
Bridge **prefers composition over inheritance** to solve the problem of varying capabilities across two dimensions.

**How it works**:
- **Abstraction** (e.g., `Report`, `Shape`) *holds a reference* to an **Implementor** interface.
- The abstraction does **not** inherit from the implementor; it *uses* it via delegation.
- This means you can swap implementations at runtime, and both hierarchies can grow independently.

**Contrast with inheritance‑based approach**:

```csharp
// ❌ Inheritance approach – class explosion
public class SqlServerReport { /* ... */ }
public class PostgreSqlReport { /* ... */ }
public class OracleReport { /* ... */ }
// Need a new class for every DB + report combo

// ✅ Bridge approach – composition
public interface IReportImplementation { /* ... */ }
public class SqlServerImplementation : IReportImplementation { /* ... */ }
public class PostgreSqlImplementation : IReportImplementation { /* ... */ }
public abstract class Report { protected readonly IReportImplementation _impl; }
// New reports just extend Report + provide an implementor; no new classes needed for each DB combo
```

**Key benefit**: Adding a new implementor (e.g., `OracleImplementation`) requires **one new class**, not `N` new classes (one per existing abstraction). This is the core "magic" of Bridge.

---

### **Q5: When would you choose Bridge over Factory Method?** Provide a decision guideline.

**Answer**:
The choice depends on whether you’re **creating objects** (Factory Method) or **structuring existing objects** with varying capabilities (Bridge).

| Choose **Factory Method** When... | Choose **Bridge** When... |
|-----------------------------------|---------------------------|
| You need to **create instances** of different product types. | You need to **structure existing objects** with varying capabilities. |
| Subclasses decide which product to instantiate. | Both the "product" and the "capability" need to evolve independently. |
| Example: Creating different order types (WebOrder, MobileOrder). | Example: Shapes rendered on different platforms (Circle on Windows, macOS, SVG). |
| Focus: **Creational** – "Which class should be instantiated?" | Focus: **Structural** – "How do these objects relate and vary?" |

**Decision guideline**:  
> “Use **Factory Method** when you’re *selecting* a product type at creation time. Use **Bridge** when you’re *configuring* an object’s behavior from independent dimensions.”

**Mentor’s rule of thumb**: “If you’re asking ‘What type of object should be created?’ → Factory Method. If you’re asking ‘How should this object behave given its context?’ → Bridge.”

---

## 🔍 Code-Reading Questions (Detailed Analysis)

### **Q6: What does the ` _impl` field represent, and who initializes it?**

**Answer**:
`_impl` is a **protected readonly field** of type `IReportImplementation` that holds a reference to the **implementation object**. It is **initialized via constructor injection** in the `Report` base class:

```csharp
protected Report(IReportImplementation impl) => _impl = impl;
```

Client code (or DI container) provides the concrete implementor when instantiating a refined abstraction:

```csharp
var report = new FinancialReport(new SqlServerImplementation(connString));
// Order of instantiation:
// 1. SqlServerImplementation(connString) is constructed
// 2. FinancialReport constructor receives it and passes base(impl)
// 3. _impl field in FinancialReport (inherited from Report) now points to SqlServerImplementation
```

---

### **Q7: If I create `new FinancialReport(new SqlServerImplementation(connString))`, which classes are instantiated and in what order?**

**Answer**:
1. **`SqlServerImplementation`** is instantiated first, receiving the `connString` parameter.
2. **`FinancialReport`** is instantiated second, with its constructor calling `base(new SqlServerImplementation(connString))`, which assigns the implementor to `_impl`.
3. The resulting `FinancialReport` object has its `_impl` field set to the `SqlServerImplementation` instance.

No other classes are involved in this instantiation chain.

---

### **Q8: Could I swap `SqlServerImplementation` with `PostgreSqlImplementation` without changing `FinancialReport`?** Why?

**Answer**:
**Yes**. Because `FinancialReport` depends on the **abstraction** `IReportImplementation`, not on the concrete `SqlServerImplementation`. As long as `PostgreSqlImplementation` implements the same interface methods (`FetchData`, `Export`), the swap is transparent:

```csharp
// No code changes needed in FinancialReport
var report = new FinancialReport(new PostgreSqlImplementation(connString));
// report.Generate() will now use PostgreSQL logic instead of SQL Server
```

This is the power of **programming to an interface**, a core tenal of Bridge.

---

### **Q9: Is the `Report` class tightly coupled to `SqlServerImplementation`?** Why or why not?

**Answer**:
**No**. `Report` depends on `IReportImplementation`, a **plain interface**. It has no knowledge of `SqlServerImplementation` or any concrete class. The concrete type is provided **externally** via constructor injection. This is the essence of **Dependency Inversion** and what makes Bridge flexible.

---

### **Q10: How does constructor injection in `Report` enable testability?**

**Answer**:
Constructor injection allows **test doubles** (mocks/stubs) to be passed in place of real implementors:

```csharp
[Fact]
public void Report_Generation_Uses_Mock_Implementation()
{
    // Arrange
    var mockImpl = new Mock<IReportImplementation>();
    mockImpl.Setup(i => i.FetchData(It.IsAny<string>())).Returns(new byte[] { 1, 2, 3 });
    mockImpl.Setup(i => i.Export(It.IsAny<byte[]>())).Returns(new byte[] { 4, 5 });

    // Act
    var report = new FinancialReport(mockImpl.Object);
    var result = report.Generate("test");

    // Assert
    mockImpl.Verify(i => i.FetchData("test"), Times.Once);
    mockImpl.Verify(i => i.Export(It.IsAny<byte[]>()), Times.Once);
}
```

Without constructor injection, you’d have to either modify the `Report` class to set the implementor via a property/method (less clean) or instantiate it with a real implementor (harder to isolate tests).

---

## 🎯 Scenario-Based Questions (Detailed Solutions)

### **Q1: Logging system with different targets (SQL, Elasticsearch, File) and formats (JSON, XML, plain text).**

**Answer: Bridge pattern is suitable**, but with a nuance. You have **two independent dimensions**: logging *target* and logging *format*. Bridge works well for the first dimension (target), while format could be handled via **Strategy** or **Decorator** within the implementor.

**Bridge structure**:

```csharp
// Abstraction
public interface ILogger
{
    void Log(string message);
}

// Implementor interface
public interface ILogSink
{
    void Write(string message);
}

// Concrete implementors – targets
public class SqlSink : ILogSink { /* ... */ }
public class ElasticsearchSink : ILogSink { /* ... */ }
public class FileSink : ILogSink { /* ... */ }

// Refined abstractions – could combine format + target, 
// or format is handled inside each sink's Write method
public class ConsoleLogger : ILogger
{
    private readonly ILogSink _sink;
    public ConsoleLogger(ILogSink sink) => _sink = sink;
    public void Log(string message) => _sink.Write(message);
}
```

**Why Bridge?** It lets you add new sinks (targets) without touching logger code, and new formats (if embedded in sink logic) without touching client code. If formats are truly independent, consider **Decorator** wrapping the sink, or a **two-level Bridge** (abstraction → intermediate implementor → concrete implementor).

**Why not Adapter?** You’re not retrofitting an existing interface; you’re designing for independent variation from the start.

**Why not Decorator?** Decorator adds responsibilities to an *existing* object dynamically; Bridge is about composing two hierarchies from the ground up.

---

### **Q2: Against `ReportFactory` proposing Bridge.**

**Key arguments**:

1. **Factory Method centralizes creation** but doesn’t address the **two-dimensional variation problem**. A `ReportFactory` with a `string type` parameter quickly becomes a switch statement that violates OCP when new report types or new data sources are added.

2. **Bridge decouples the hierarchies**. With Bridge, you have:
   - Abstraction hierarchy: `FinancialReport`, `SalesReport` (open/closed: add new ones without touching factory).
   - Implementor hierarchy: `SqlServerImplementation`, `PostgreSqlImplementation` (open/closed: add new ones without touching factory or reports).

3. **Factory + Bridge can coexist**. A Factory can create the correct `Abstraction` instance, while Bridge ensures the `Abstraction` *uses* the correct `Implementor`. Example:

```csharp
public class ReportFactory
{
    public IReport GetReport(string reportType, string dbType)
    {
        var impl = dbType switch
        {
            "sql" => new SqlServerImplementation(connString),
            "postgres" => new PostgreSqlImplementation(connString),
            // ...
        };
        return reportType switch
        {
            "financial" => new FinancialReport(impl),
            "sales" => new SalesReport(impl),
            // ...
        };
    }
}
```

This **combines** both patterns cleanly: Factory handles *which* abstraction, Bridge handles the *abstraction-implementor* relationship.

---

### **Q3: Three template engines (Razor, Blazor, Angular) + three data sources (SQL, NoSQL, CSV) = 9 combinations. How Bridge helps?**

**Answer**: Bridge reduces the class count from 9 to **3 + 3 = 6**.

**Bridge structure**:

- **Abstraction hierarchy** (3 shapes): `RazorReport`, `BlazorReport`, `AngularReport` (all implement `IReport`).
- **Implementor hierarchy** (3 data sources): `SqlImplementation`, `NoSqlImplementation`, `CsvImplementation` (all implement `IReportWriter`).

Each `IReport` has a reference to an `IReportWriter`. To render a report:

```csharp
var report = new RazorReport(new SqlImplementation());
// report.Draw() delegates to SqlImplementation’s render logic
```

**Without Bridge**, you’d need 9 concrete classes: `RazorSqlReport`, `RazorNoSqlReport`, `RazorCsvReport`, `BlazorSqlReport`, etc.

**With Bridge**, you just create the 3 abstractions and 3 implementors, and combine them at runtime. Adding a 4th template engine or 4th data source just adds one new class to each hierarchy, not a combinatorial explosion.

---

## 🏛️ Architecture-Level Questions (Detailed Answers)

### **Q1: In Clean Architecture, where does Bridge fit?** Should the abstraction and implementor interfaces be in the Domain layer, Application layer, or Infrastructure layer? Explain your reasoning with respect to the dependency rule (inner layers cannot depend on outer layers).

**Answer**:
Bridge placement hinges on **which direction the dependency arrow points** and **where the "policy" lives**.

**Clean Architecture layers**:
```
┌─────────────────────────────────────┐
│          PRESENTATION                │  (Controllers, UI)
├─────────────────────────────────────┤
│          APPLICATION                 │  (Use cases, services)
├─────────────────────────────────────┤
│           DOMAIN                     │  (Entities, business rules)
├─────────────────────────────────────┤
│         INFRASTRUCTURE               │  (DB, external APIs, drivers)
└─────────────────────────────────────┘
```

**Dependency Rule**: Inner layers cannot depend on outer layers. Dependencies point **inward**.

**Scenario A: Abstraction in Application, Implementor in Infrastructure**

```
┌─────────────────────────────────────┐
│          PRESENTATION                │  uses IReport (abstraction)
├─────────────────────────────────────┤
│          APPLICATION                 │  ┌─────────────────────┐
│  depends on:                         │  │       DOMAIN        │
│  - IReport (abstraction)             │  │  IReportImplementation│
│  - Use case interfaces               │  │  (interface only)   │
│  └──────────────────────────────────┘  ↑ dependencies point inward
│                                             
├─────────────────────────────────────┤
│          DOMAIN                      │  
│  (no Bridge logic needed if pure)   │
│                                             
├─────────────────────────────────────┤
│          INFRASTRUCTURE               │  implements IReportImplementation
│  (SqlServerImplementation, etc.)    │
│                                             
└─────────────────────────────────────┘
```

**How it works**:
- The **Application layer** defines the `IReportImplementation` interface (the contract).
- The **Infrastructure layer** provides concrete implementations (`SqlServerImplementation`, `PostgreSqlImplementation`) that satisfy that interface.
- The **Domain/Presentation layers** depend only on the interface—never on the concrete classes.
- This satisfies the dependency rule because the inner layers (Application/Domain) depend on abstractions that live *inner* to the Infrastructure layer.

**Scenario B: Abstraction in Domain, Implementor in Infrastructure** (when the abstraction is pure domain logic).

```csharp
// Domain layer – defines the contract
public interface IReportWriter
{
    byte[] Generate(string template);
}

// Infrastructure layer – provides the implementation
public class SqlReportWriter : IReportWriter
{
    public byte[] Generate(string template) { /* ADO.NET, EF Core, etc. */ }
}
```

**Why put the interface in Domain?** If the "abstraction" is a core business capability (e.g., "generate a report"), it belongs in the Domain layer. The Infrastructure layer then provides the technical realization. The Application layer wires them together.

**Mentor’s definitive guidance**:  
> “**The Bridge’s abstraction lives where the policy decision is made.** If the decision of *which* implementation to use is a business/application concern, put the abstraction in **Application**. If the abstraction is a **domain capability**, put it in **Domain**. The implementor always lives in **Infrastructure** (or a project that references Infrastructure), because it deals with external systems, DB drivers, file systems, etc. The golden rule: **the interface lives one layer inboard of the implementation**.”

---

### **Q2: How does Bridge interact with CQRS pattern?** Consider a write model that creates commands and a read model that queries state. Should the command/create and query sides use Bridge? Why or why not? How would you implement it?

**Answer**:

**Query side (read model)**: **Yes, Bridge is highly appropriate.**

Read models/projections often need to fetch data from different sources with different schemas (SQL vs NoSQL, relational vs document store, external API vs cache). Bridge decouples the query logic from the data access implementation.

```csharp
// Target interface (query side)
public interface IReportProjection
{
    UserDto GetUserProfile(string userId);
}

 // Implementor interface (data access)
public interface IUserDataSource
{
    UserDto GetUser(string userId);
}

// Implementors
public class SqlUserDataSource : IUserDataSource { /* ADO.NET */ }
public class NoSqlUserDataSource : IUserDataSource { /* MongoDB driver */ }

 // Abstraction (query handler)
public class UserQueryHandler
{
    private readonly IUserDataSource _dataSource;
    public UserQueryHandler(IUserDataSource dataSource) => _dataSource = dataSource;

    public UserDto GetUserProfile(string userId) => _dataSource.GetUser(userId);
}
```

**Command side (write model)**: **Less commonly needed**, but can be used when command creation involves varying infrastructure (e.g., different messaging queues, different database connection strategies for write models).

**Benefits in CQRS**:

| Benefit | How Bridge Helps |
|---------|------------------|
| **Query handler purity** | Handlers depend on `IUserDataSource`, not on SQL strings or MongoDB queries. |
| **Testability** | Provide a fake `IUserDataSource` in unit tests; handlers remain unchanged. |
| **Future-proofing** | Migrate from SQL to NoSQL by creating a new `NoSqlUserDataSource`; swap via DI, no handler changes. |
| **Single Responsibility** | Handlers focus on business rules; data access is delegated. |

**Implementation example** (full circle):

```csharp
// DI registration
builder.Services.AddScoped<IUserDataSource, SqlUserDataSource>(); // or NoSqlUserDataSource
builder.Services.AddScoped<UserQueryHandler>(); // depends on IUserDataSource

// Usage
public class UserQueryHandler
{
    private readonly IUserDataSource _dataSource;
    public UserQueryHandler(IUserDataSource dataSource) => _dataSource = dataSource;

    public async Task<UserDto> Handle(GetUserProfileQuery query)
    {
        return await _dataSource.GetUser(query.UserId);
    }
}
```

**Mentor’s CQRS insight**:  
> “Bridge is underutilized in CQRS. Most projects hard‑code SQL or ORM calls into query handlers, making migrations painful. Bridge isolates that variability, making the query side as flexible as the command side (via CQRS) already aims to be.”

---

## 💪 Hands-On Coding Assignment – Solution Outline

**Task**: Implement a `ShapeRenderer` using the Bridge pattern.

**Deliverables & Code**:

### 1. Interfaces

```csharp
public interface IShapeImplementation
{
    string Render(); // or Draw(string canvas)
}

public interface IShape
{
    string Name { get; }
    string Draw(); // delegates to implementation
}
```

### 2. Implementors (Platforms)

```csharp
public class CanvasImplementation : IShapeImplementation
{
    public string Render() => "Drawing on HTML Canvas";
}

public class SvgImplementation : IShapeImplementation
{
    public string Render() => "Drawing SVG path data";
}

public class PdfImplementation : IShapeImplementation
{
    public string Render() => "Embedding PDF drawing commands";
}
```

### 3. Abstraction (Shapes)

```csharp
public abstract class Shape : IShape
{
    protected readonly IShapeImplementation _impl;
    protected Shape(IShapeImplementation impl) => _impl = impl;
    public string Name { get; set; }
    public abstract string Draw(); // will call _impl.Render()
}

public class Circle : Shape
{
    public Circle(IShapeImplementation impl, string name = "Circle") : base(impl) => Name = name;
    public override string Draw() => $"Circle: {_impl.Render()}";
}

public class Rectangle : Shape
{
    public Rectangle(IShapeImplementation impl, string name = "Rectangle") : base(impl) => Name = name;
    public override string Draw() => $"Rectangle: {_impl.Render()}";
}
```

### 2. DI Registration

```csharp
builder.Services.AddScoped<IShapeImplementation, CanvasImplementation>();
builder.Services.AddScoped<IShape>(); // or register Circle, Rectangle individually
```

### 3. Program.cs Demonstration

```csharp
var circleSvg = new Circle(new SvgImplementation(), "My Circle");
Console.WriteLine(circleSvg.Draw()); // "Circle: Drawing SVG path data"

var circleCanvas = new Circle(new CanvasImplementation(), "My Circle");
Console.WriteLine(circleCanvas.Draw()); // "Circle: Drawing on HTML Canvas"
```

### 4. xUnit Test Class

```csharp
public class ShapeTests
{
    [Fact]
    public void Circle_Draws_Using_Svg_Implementation()
    {
        // Arrange
        var shape = new Circle(new SvgImplementation());

        // Act
        var result = shape.Draw();

        // Assert
        Assert.Contains("SVG", result);
    }

    [Fact]
    public void Circle_Draws_Using_Canvas_Implementation()
    {
        var shape = new Circle(new CanvasImplementation());
        var result = shape.Draw();
        Assert.Contains("Canvas", result);
    }
}
```

### 5. Design Decisions Explained

- **`IShapeImplementation` interface** isolates the rendering logic, making it swap‑able.
- **`Shape` abstract class** uses constructor injection to receive the implementor, adhering to Dependency Inversion.
- **`Circle`/`Rectangle`** inherit from `Shape` and simply delegate `Draw()` to `_impl.Render()`.
- **DI registration** allows runtime switching of rendering targets without modifying shape code.
- **Testability** is achieved by mocking `IShapeImplementation` and verifying `Draw()` output.

**Key takeaway**: Bridge reduces a hypothetical 3×3 = 9 class scenario to 3 abstractions + 3 implementors, with runtime combination via composition. This is the pattern’s primary value proposition.

---

Would you like me to proceed with the **comprehensive summary and pattern selection matrix** for all 5 creational patterns, or do you have any remaining questions about Bridge before we move forward?
