# 🏫 Structural Pattern 3: Composite

## Pattern Overview

| Property | Value |
|----------|-------|
| **Pattern Name** | Composite |
| **Category** | Structural |
| **GoF Definition** | Compose objects into tree structures to represent part-whole hierarchies. Composite lets clients treat individual objects and compositions of objects uniformly. |
| **Intent** | "Tree" structure of objects, uniform interface for all components, recursive composition, recursive traversal. |
| **Core Problem** | How to treat individual objects and compositions of objects uniformly without type-checking or instanceof checks? |
| **Why Introduced** | Recursive tree structures, recursive algorithms, part-whole hierarchies, recursive traversal, recursive object composition. |
| **Key Principle** | **"Uniform treatment of individual and composite objects."** |

### UML Class Diagram

```mermaid
classDiagram
    class Component {
        <<interface>>
        +operation() string
    }

    class Leaf {
        +operation() string
    }

    class Composite {
        -children: List~Component~
        +add(component: Component) void
        +remove(component: Component) void
        +getChild(index: int) Component
        +operation() string
    }

    Component <|.. Leaf
    Component <|.. Composite
    Composite "1" *-- "0..*" Component : children
```

### Real-World Problem Scenario

**Scenario:** A graphic rendering engine must render hierarchical shapes (groups of shapes, sub-groups, individual shapes). Each shape can be drawn, resized, or have its bounding box calculated. The system must treat a single circle and a group of circles identically—both should respond to `draw()`, `resize()`, and `getBounds()` calls without the client code needing to know whether it's dealing with one shape or many.

**Initial Implementation Without Pattern:**

```csharp
// ❌ ShapeManager.cs – Type-checking nightmare
public class ShapeManager
{
    public void Process(Shape shape)
    {
        if (shape is Circle circle)
        {
            circle.Radius = 10;
        }
        else if (shape is Rectangle rect)
        {
            rect.Width = 10;
            rect.Height = 10;
        }
        else if (shape is Group group)
        {
            foreach (var subShape in group.Shapes)
            {
                // Recursive logic duplicated everywhere
                Process(subShape);
            }
        }
    }
}
```

**Problems Identified:**

| Problem | Impact |
|---------|--------|
| **Type-checking everywhere** | `if (is Circle) ... else if (is Rectangle) ...` scattered across codebase. |
| **Violation of OCP** | Adding a new shape type (e.g., `Triangle`) requires modifying `Process` in every class that traverses shapes. |
| **Duplicate recursive logic** | Every client that needs to operate on part-whole hierarchies re-implements the recursion. |
| **Fragile component model** | Adding a new operation (e.g., `rotate()`) requires modifying every class in the hierarchy. |

**Why Composite Pattern Solves This**:

The Composite pattern **composes objects into tree structures** to represent part-whole hierarchies. It lets clients **treat individual objects and compositions uniformly** through a **common interface**. The key is the **Component** base/interface, **Leaf** for individual objects, and **Composite** for containers that hold children and delegate operations to them.

---

## 🛠️ Implementation in C#

### Initial Implementation (Without Pattern)

```csharp
// ❌ Program.cs – Demonstrating the problem
using Microsoft.Extensions.Ding;
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddScoped<ShapeManager>();
var app = builder.Build();

app.MapPost("/process", (ShapeManager mgr, Shape shape) =>
{
    // Client must know the concrete type to dispatch
    mgr.Process(shape);
    return Results.Ok("Processed");
});

app.Run();
```

```csharp
// ❌ Shape.cs – Base class with type-checking logic
public abstract class Shape
{
    public string Name { get; set; }
    
    public virtual void Resize(int factor)
    {
        // Default does nothing; each concrete must override
    }
    
    public virtual void Draw()
    {
        // Default drawing logic
    }
    
    // Type-checking client code must use
    public void Process()
    {
        if (this is Circle c) { c.Radius = 10; }
        else if (this is Rectangle r) { r.Width = 10; r.Height = 10; }
        else throw new NotSupportedException();
    }
}
```

```csharp
// ❌ Concrete shapes and Group
public class Circle : Shape
{
    public double Radius { get; set; }
}

public class Rectangle : Shape
{
    public double Width { get; set; }
    public double Height { get; set; }
}

public class Group : Shape
{
    public List<Shape> Shapes { get; set; } = new();
    // No uniform interface; client must check type at runtime
}
```

### Refactored Implementation (With Composite Pattern)

**Step 1: Component interface**

```csharp
// ✅ IComponent interface – the uniform interface
public interface IComponent
{
    string Name { get; }
    void Add(IComponent component);
    void Remove(IComponent component);
    void Draw();
}
```

**Step 2: Leaf (individual object)**

```csharp
// ✅ Leaf – individual shape
public class Circle : IComponent
{
    public string Name { get; }
    public double Radius { get; set; }
    
    public Circle(string name, double radius)
    {
        Name = name;
        Radius = radius;
    }
    
    public void Add(IComponent component) => throw new NotSupportedException("Leaf cannot have children.");
    public void Remove(IComponent component) => throw new NotSupportedException("Leaf cannot have children.");
    
    public void Draw() => Console.WriteLine($"🔵 Drawing Circle: Radius={Radius}");
}
```

**Step 3: Composite (container)**

```csharp
// ✅ Composite – composition of IComponent objects
public class Group : IComponent
{
    public string Name { get; }
    private readonly List<IComponent> _children = new();
    
    public Group(string name) => Name = name;
    
    public void Add(IComponent component)
    {
        _children.Add(component);
    }
    
    public void Remove(IComponent component)
    {
        _children.Remove(component);
    }
    
    public void Draw()
    {
        Console.WriteLine($"📦 Drawing Group: {Name}");
        foreach (var child in _children)
        {
            child.Draw(); // Recursive delegation
        }
    }
}
```

**Step 4: DI Registration**

```csharp
builder.Services.AddScoped<IComponent, Circle>(sp => new Circle("Sun", 5));
builder.Services.AddScoped<IComponent, Circle>(sp => new Circle("Earth", 8));
builder.Services.AddScoped<IComponent, Group>(sp => new Group("Solar System")
{
    // Add leaves at registration or later
});
```

**Step 4: Program.cs Complete Example**

```csharp
// ✅ Complete Composite example
using Microsoft.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(args);

// Register leaves and composites
builder.Services.AddScoped<IComponent>(sp => new Circle("Sun", 5));
builder.Services.AddScoped<IComponent>(sp => new Circle("Earth", 8));
var solarSystem = new Group("Solar System");
solarSystem.Add(sp.GetRequiredService<IComponent>()); // Sun
solarSystem.Add(sp.GetRequiredService<IComponent>()); // Earth
builder.Services.AddScoped<IComponent>(sp => solarSystem);

var app = builder.Build();

// Client code – completely unaware of tree structure
app.MapPost("/draw", (IComponent root) =>
{
    root.Draw(); // Draws Sun, Earth, and recursively any sub-groups
    return Results.Ok(new { Message = "All shapes drawn" });
});

app.Run();
```

### Expected Execution Output

```text
🔵 Drawing Circle: Radius=5
🔵 Drawing Circle: Radius=8
📦 Drawing Group: Solar System
```

### Line-by-Line Code Explanation

| Section | Explanation |
|---------|-------------|
| `public interface IComponent` | **Component interface** – the uniform contract. Both `Circle` (Leaf) and `Group` (Composite) implement this. |
| `public void Draw()` | **Operation** – each component knows how to draw itself. The `Group`’s `Draw()` **recursively** calls `Draw()` on all children. |
| `public void Add(IComponent component)` | **Composite-only method** – allows adding children. Not available on `Leaf` (throws `NotSupportedException`). |
| `public class Circle : IComponent` | **Leaf** – represents an individual object in the tree. Implements `IComponent` but throws on `Add`/`Remove`. |
| `public class Group : IComponent` | **Composite** – contains a collection of `IComponent` children and delegates operations to them. |
| `app.MapPost("/draw", (IComponent root) => { root.Draw(); })` | **Client code** – treats a `Group` and a single `Circle` identically. No type checks, no `is` patterns. |

### Dependency Injection Configuration

```csharp
public void ConfigureServices(IServiceCollection services)
{
    // Register individual shapes (leaves)
    services.AddScoped<IComponent>(sp => new Circle("Sun", 5));
    services.AddScoped<IComponent>(sp => new Circle("Earth", 8));
    
    // Register a group and add children manually or via resolver
    var solarSystem = new Group("Solar System");
    solarSystem.Add(sp.GetRequiredService<IComponent>()); // Sun
    solarSystem.Add(sp.GetRequiredService<IComponent>()); // Earth
    services.AddScoped<IComponent>(sp => solarSystem);
}
```

### Advantages, Disadvantages and Trade-offs

| Aspect | Details |
|--------|---------|
| **Benefits** | - **Uniform treatment** of individual and composite objects via a common interface.<br>- **Recursive operations** become trivial; just call the operation on the root, and it propagates down.<br>- **Open/Closed compliant** – add new leaf or composite types without modifying existing code.<br>- **Encapsulation** – clients don’t need to know about the tree structure.<br>- **Single Responsibility** – each class knows only its own behavior and children (for Composites). |
| **Drawbacks** | - **Recursive traversal** can cause stack overflow on very deep trees (mitigate with iterative approaches or depth limits).<br>- **Adding operations** requires modifying the `Component` interface and all implementations (though this is true for any pattern that adds behavior).<br>- **Overhead** for simple hierarchies where a single class would suffice. |
| **Performance** | - Recursive descent is O(n) where n = number of nodes.<br>- Negligible overhead; the pattern’s benefit (uniform code) far outweighs the cost. |
| **When UNNECESSARY** | - Flat structures with no part-whole hierarchy.<br>- Objects that never need to be treated uniformly.<br>- One-off processing where type-checking is acceptable. |
| **Common Mistakes** | - Forgetting to throw `NotSupportedException` on `Add`/`Remove` in `Leaf`.<br>- Letting the `Composite` do too much logic; keep behavior delegated to children.<br>- Not protecting the tree structure (e.g., allowing null children). |

### Comparison with Similar Patterns

| Feature | Composite | Decorator | Facade |
|---------|-----------|-----------|--------|
| **GoF Pattern** | Composite | Decorator | Facade |
| **Intent** | Part-whole hierarchies, uniform treatment. | Add responsibilities to an object dynamically. | Subsystem interface simplification. |
| **Structure** | Tree of components (parent ↔ children). | Wrapper → wrapped object. | Facade ↔ subsystem. |
| **Focus** | Recursive composition, uniform interface. | Responsibility stacking, interface expansion. | Subsystem simplification, hiding complexity. |
| **When to choose** | You need tree structures, part-whole hierarchies. | You want to add behavior to existing objects without subclassing. | You want to hide a complex subsystem behind a simple API. |

**Decision guide**:
- **Composite**: "I have part-whole hierarchies and need to treat all components uniformly."
- **Decorator**: "I want to add behavior to an existing object without subclassing."
- **Facade**: "I want to provide a simple interface to a complex subsystem."

---

## 🎯 Knowledge Assessment - Pattern 3: Composite

### Conceptual Questions (5)

1. **What is the core problem Composite pattern solves?** Explain in your own words.
2. **How does Composite differ from inheritance-based hierarchy?** What problem does it specifically address?
3. **Why is Composite considered a way to achieve uniform treatment of individual and composite objects?** Explain.
4. **How does Composite support the Open/Closed Principle?** Explain.
5. **When would you choose Composite over Decorator?** Provide a decision guideline.

### Code-Reading Questions (5)

Given this code:

```csharp
public interface IComponent
{
    string Name { get; }
    void Add(IComponent component);
    void Remove(IComponent component);
    void Draw();
}

public class Circle : IComponent
{
    public string Name { get; }
    public double Radius { get; set; }
    public Circle(string name, double radius) { Name = name; Radius = radius; }
    public void Add(IComponent component) => throw new NotSupportedException();
    public void Remove(IComponent component) => throw new NotSupportedException();
    public void Draw() => Console.WriteLine($"Drawing Circle: {Radius}");
}

public class Group : IComponent
{
    public string Name { get; }
    private readonly List<IComponent> _children = new();
    public Group(string name) => Name = name;
    public void Add(IComponent component) => _children.Add(component);
    public void Remove(IComponent component) => _children.Remove(component);
    public void Draw() => Console.WriteLine($"Drawing Group: {Name}") + children.ForEach(c => c.Draw());
}
```
6. **What does the `Add` method do in `Circle` and why does it throw `NotSupportedException`?**
7. **If I create a `Group` with two `Circle` children and call `Draw()`, what happens internally?**
8. **Could I call `group.Add(null)`?** Why or why not?
9. **Is the `IComponent` interface tightly coupled to `Circle` and `Group`?** Explain.
10. **How does the `Draw()` method in `Group` enable recursive traversal?** 

### Scenario-Based Questions (3)

1. **You are building a file system browser** that needs to calculate total size of all files in a directory, including nested subdirectories. Which pattern would you use: Composite, Adapter, or Builder? Why? How would you model the directory/file relationship?
2. **During a code review, a junior developer proposes creating a `Shape` base class with a virtual `Draw()` method, and then `Circle`, `Rectangle`, and `Group` each override `Draw()`.** You need to argue for Composite. What are your key arguments? What specific problems would this solve?
3. **Your application needs to export a hierarchical data structure** (XML, JSON, Markdown) to different formats. You want the traversal logic to be the same, only the output format changes. Which pattern would you use and how would you structure it?

### Architecture-Level Questions (2)

1. **In Clean Architecture, where does Composite fit?** Should the component interface be in the Domain layer, Application layer, or Infrastructure layer? Explain your reasoning, especially regarding the dependency rule (inner layers cannot depend on outer layers) and whether the tree structure should be an entity, a value object, or a separate aggregate.
2. **How does Composite interact with CQRS pattern?** Consider a write model that creates complex tree structures and a read model that queries flattened data. Should the write model use Composite? Why or why not? How would you implement the read model projection using Composite?

### Hands-On Coding Assignment

**Task:** Implement a `FileSystem` using the Composite pattern that:

1. Models a file system with `File` and `Directory` components.
2. Each `Directory` can contain `File` objects and other `Directory` objects (recursive).
3. Provide an `IFileSystemComponent` interface with `GetSize()`, `GetName()`, and `GetPath()` methods.
4. Provide `File` and `Directory` classes implementing the interface.
5. Provide a `GetAllFiles()` method that returns all `File` objects in the tree (recursive).
6. Can be tested independently with Moq.
7. Works with .NET 8 DI container.

**Deliverables:**
- Complete `IFileSystemComponent` interface definition.
- `File` class implementing `IFileSystemComponent`.
- `Directory` class implementing `IFileSystemComponent` with `Add`, `Remove`, and child management.
- `GetAllFiles()` recursive method.
- `Program.cs` demonstrating directory structure, size calculation, and file listing.
- xUnit test class verifying `GetSize()`, `GetAllFiles()`, and path construction.
- Brief explanation of design decisions.

**Submit your code, and I'll review it with detailed feedback!**
# 📋 Pattern 3: Composite - Detailed Assessment Answers

## 🧠 Conceptual Questions (Detailed Answers)

### **Q1: What is the core problem Composite pattern solves? Explain in your own words.**

**Answer:**
The Composite pattern solves the problem of **treating individual objects and compositions of objects uniformly** without requiring type-checking or instanceof checks. It **composes objects into tree structures to represent part-whole hierarchies**, allowing clients to operate on the whole hierarchy as if it were a single object.

**Why this matters in enterprise applications:**
- **Eliminates type-checking pollution**: No more `if (is Circle) ... else if (is Rectangle) ...` scattered throughout the codebase.
- **Enables recursive operations**: Operations like `draw()`, `calculateSize()`, or `delete()` can be expressed once on the root component and automatically propagate through the entire tree.
- **Supports part-whole hierarchies**: Models real-world structures like file systems, organizational charts, graphics compositions, and XML/JSON trees.
- **Open/Closed compliant**: Add new component types (leaves or composites) without modifying existing code that uses the common component interface.

**Real-world analogy**: A **folder on your computer**. A folder can contain files (leaf objects) and other folders (composite objects). When you ask the folder to "calculate total size," you don't need to know whether it contains files or other folders—the folder recursively asks its children for their size and sums them up. The user interface presents a uniform "Folder" icon whether it contains files or other folders.

**Key insight**: The pattern isn't just about "tree structures"—it's about **uniform client code** that works the same way whether it's dealing with a leaf node or a complex composite subtree.

---

### **Q2: How does Composite differ from inheritance-based hierarchy?** What specific problem does it address?

**Answer**:
**Inheritance-based hierarchy** relies on "is-a" classification and requires type-checking at the client level:

```csharp
// ❌ Inheritance approach – type-checking everywhere
public void Process(Shape shape)
{
    if (shape is Circle c) { c.Radius = 10; }
    else if (shape is Rectangle r) { r.Width = 10; r.Height = 10; }
    else if (shape is Group g) { /* recursive logic duplicated everywhere */ }
}
```

**Composite pattern** provides a **uniform interface** that eliminates the need for such checks:

```csharp
// ✅ Composite approach – uniform treatment
public void Process(Component component) => component.Operation(); // Works for both Leaf and Composite
```

**Problems addressed by Composite**:
1. **No more instanceof checks**: Client code doesn't need to know or care whether it's dealing with a single object or a composition.
2. **No duplicate recursive logic**: Each operation is implemented once in the Component/Composite, and the recursion happens automatically.
3. **Open/Closed compliant**: Add new Leaf or Composite types without modifying existing code that uses the Component interface.
4. **Single operation signature**: One `Operation()` call does the right thing regardless of tree depth or structure.

**Mentor's insight**: "Inheritance says 'this is a type of that.' Composite says 'this can be treated uniformly as a component, whether it's alone or part of a tree.'"

---

### **Q3: Why is Composite considered a way to achieve uniform treatment of individual and composite objects?**

**Answer**:
Composite achieves uniform treatment through **three mechanisms**:

1. **Common interface** (`IComponent` or `Component`): Both `Leaf` and `Composite` implement the same methods (`Operation()`, `Add()`, `Remove()`).

2. **Recursive delegation**: The `Composite`'s `Operation()` method calls `Operation()` on each of its children, which may themselves be Composites, propagating the call down the entire tree.

3. **Leaf compliance**: `Leaf` implements the same interface but provides default/no-op implementations for `Add()`/`Remove()` (typically throwing `NotSupportedException`), ensuring the interface contract is consistent.

**Code demonstration of uniform treatment**:

```csharp
// Client code – completely agnostic about tree structure
public void DrawAll(Component component) => component.Draw();

// Usage – works identically for both
var circle = new Circle(5);
var group = new Group("Shapes") { new Circle(3), new Rectangle(4, 5) };

DrawAll(circle);   // Output: "Drawing Circle: Radius=3"
DrawAll(group);    // Output: "Drawing Group: Shapes" + recursively draws Circle(3) and Rectangle(4,5)
```

**The uniform treatment** means the client code `DrawAll()` doesn't need to know or care whether it received a single object or a composition. The `Component` interface guarantees the method exists and has the right signature.

---

### **Q4: How does Composite support the Open/Closed Principle?**

**Answer**:
Composite supports OCP in two key ways:

1. **Closed for modification**: Client code that uses the `Component` interface doesn't need to change when new component types are added. It continues to call `component.Operation()` regardless of whether the component is a `Circle`, `Group`, or any future `Triangle`, `TreeNode`, etc.

2. **Open for extension**: New component types can be added by:
   - Creating a new `Leaf` class that implements `IComponent`
   - Creating a new `Composite` class that implements `IComponent` and contains other components
   - No existing code needs modification

**Code demonstration**:

```csharp
// Existing code – closed for modification
public void ProcessComponents(Component component) => component.Operation();

// Adding a new component type – open for extension, no code change below
public class Triangle : IComponent { /* implements IComponent */ }
public class TreeNode : IComponent { /* implements IComponent */ }

// Usage – same method works for all
ProcessComponents(circle);
ProcessComponents(group);
ProcessComponents(triangle);     // No code change needed!
ProcessComponents(treeNode);     // No code change needed!
```

**Why this matters**: In a file system browser, shape renderer, or any part-whole hierarchy, new component types (different file types, new diagram elements, additional document sections) can be added without touching the core processing logic.

---

### **Q5: When would you choose Composite over Decorator?** Provide a decision guideline.

**Answer**:
The choice depends on whether you're building **part-whole hierarchies** or **adding responsibilities dynamically**.

| Choose **Composite** When... | Choose **Decorator** When... |
|------------------------------|------------------------------|
| You have **part-whole hierarchies** (trees, directories, shapes groups). | You want to **add responsibilities** to an existing object dynamically. |
| You need **recursive traversal** (calculate total size, draw all shapes). | You want to **wrap an object** with additional behavior without subclassing. |
| Clients need to treat **individual and composite objects uniformly**. | The object's core responsibilities remain, but additional cross-cutting concerns are added. |
| Example: File system, UI component tree, organization chart. | Example: Scrollbars, border coloring, input validation on a text box. |

**Decision guideline**:  
> “Use **Composite** when you’re modeling **part-whole structures** and need uniform treatment. Use **Decorator** when you’re **adding behavior** to an existing object without subclassing.”

**Mentor's rule of thumb**: "If it's a *tree* → Composite. If it's a *wrapper* → Decorator."

---

## 🔍 Code-Reading Questions (Detailed Analysis)

### **Q6: What does the `Add` method do in `Circle` and why does it throw `NotSupportedException`?**

**Answer**:
`Circle.Add()` throws `NotSupportedException` because `Circle` is a **Leaf**—it cannot have children. The `IComponent` interface declares `Add(IComponent component)` as part of its contract, but leaf nodes in a composite tree semantically cannot contain children. The exception prevents incorrect usage at runtime.

**Design rationale**: This enforces the **tree invariant** at runtime. If you try to add a child to a leaf, you get an immediate exception rather than subtle bugs later. A `Group` (Composite) would implement `Add` by actually adding the child to its internal collection.

---

### **Q7: If I create a `Group` with two `Circle` children and call `Draw()`, what happens internally?**

**Answer**:
The `Group.Draw()` method iterates through its children and calls `Draw()` on each:

```csharp
public void Draw()
{
    Console.WriteLine($"Drawing Group: {Name}");
    foreach (var child in _children)  // _children contains the two Circle objects
    {
        child.Draw();  // Calls Circle.Draw() for each
    }
}
```

**Output sequence**:
1. `Console.WriteLine("Drawing Group: MyGroup")`
2. `Circle.Draw()` → `Console.WriteLine("Drawing Circle: Radius=3")` (for first circle)
3. `Circle.Draw()` → `Console.WriteLine("Drawing Circle: Radius=5")` (for second circle)

**Result**: The group's `Draw` method recursively renders all its children, producing a combined visual representation.

---

### **Q8: Could I call `group.Add(null)`?** Why or why not?

**Answer**:
**No**, this would typically throw an `ArgumentNullException` (or similar), depending on the implementation. A well-designed `Group.Add()` method would validate its input:

```csharp
public void Add(IComponent component)
{
    if (component == null)
        throw new ArgumentNullException(nameof(component));
    _children.Add(component);
}
```

**Why this matters**: Allowing `null` children would break the tree invariant, cause `NullReferenceException` later when traversing, and violate the **Liskov Substitution Principle** (the method contract promises a valid `IComponent`, not a nullable one).

---

### **Q9: Is the `IComponent` interface tightly coupled to `Circle` and `Group`?** Explain.

**Answer**:
**No**, the `IComponent` interface is **not tightly coupled** to either `Circle` or `Group`. This is the whole point of the pattern:

- `Circle` *implements* `IComponent`—it *has* the interface, but the interface doesn't *contain* or *depend* on the class.
- `Group` *implements* `IComponent`—same relationship.
- The interface defines a **contract** that both happen to satisfy, but they could be swapped with other classes that also implement `IComponent` (e.g., `Triangle`, `TreeNode`, `MenuItem`) without changing the interface or client code.

**Key design benefit**: The interface defines *what* operations are supported, not *which* classes provide them. This is **programming to an interface**, a core SOLID principle.

---

### **Q10: How does the `Draw()` method in `Group` enable recursive traversal?**

**Answer**:
The `Group.Draw()` method enables recursive traversal by **calling `Draw()` on each of its children**:

```csharp
public void Draw()
{
    Console.WriteLine($"Drawing Group: {Name}");
    foreach (var child in _children)
    {
        child.Draw();  // <-- Recursive call
    }
}
```

**How it works**:
1. Client calls `group.Draw()`.
2. `Group.Draw()` outputs its own status.
3. It then loops through `_children` (which may contain `Circle`, `Rectangle`, or even other `Group` objects).
4. For each child, it calls `child.Draw()`.
5. If the child is a `Leaf` (e.g., `Circle`), `Leaf.Draw()` executes its own logic.
6. If the child is another `Composite` (e.g., nested `Group`), `Group.Draw()` runs again, **recursively descending** the tree.

**Depth example**: A `Group` containing two `Circle`s and one nested `Group` (which contains two more `Circle`s) would produce:
- 1 call to top-level `Group.Draw()`
- 2 calls to `Circle.Draw()` (direct children)
- 1 call to nested `Group.Draw()`
- 2 more calls to `Circle.Draw()` (grandchildren)
- **Total**: 5 `Draw()` calls for a tree of 4 nodes.

---

## 🎯 Scenario-Based Questions (Detailed Solutions)

### **Q1: File system browser – calculating total size**

**Scenario**: Building a file system browser that needs to calculate total size of all files in a directory, including nested subdirectories.

**Answer: Composite pattern is the natural choice.**

**Why not Decorator or Builder?**  
- **Decorator** adds responsibilities to an existing object; it doesn't model part-whole hierarchies.  
- **Builder** constructs complex objects step by step; it's not about recursive traversal of existing structures.

**Composite structure**:

```cinterface IFileSystemComponent
{
    string GetName();
    long GetSize();
    string GetPath();
    void Add(IFileSystemComponent component); // Only for Directory
    void Remove(IFileSystemComponent component);
}

public class File : IFileSystemComponent
{
    public string Name { get; }
    public long Size { get; }
    public File(string name, long size) { Name = name; Size = size; }
    public long GetSize() => Size;
    public string GetName() => Name;
    public string GetPath() => Name; // simplified
    public void Add(IFileSystemComponent component) => throw new NotSupportedException();
    public void Remove(IFileSystemComponent component) => throw new NotSupportedException();
}

public class Directory : IFileSystemComponent
{
    public string Name { get; }
    private readonly List<IFileSystemComponent> _children = new();
    public Directory(string name) => Name = name;
    public long GetSize()
    {
        return _children.Sum(c => c.GetSize()); // recursive sum
    }
    public string GetName() => Name;
    public string GetPath() => /* build path from parent chain */;
    public void Add(IFileSystemComponent component) => _children.Add(component);
    public void Remove(IFileSystemComponent component) => _children.Remove(component);
}
```

**Usage**:

```csharp
var root = new Directory("C:/");
root.Add(new File("document.txt", 2048));
var subDir = new Directory("Pictures");
subDir.Add(new File("photo.jpg", 5120));
root.Add(subDir);

// Calculate total size
var total = root.GetSize(); // 2048 + 5120 = 7168
```

**Why Composite?**  
- Recursive `GetSize()` call automatically handles arbitrary depth.
- `GetAllFiles()` can be implemented as `children.Where(c => c is File).Select(c => c.GetName()).Concat(subDir.GetAllFiles())`.
- Adding new file types or directory types just means new `IFileSystemComponent` implementations, no core logic changes.

---

### **Q2: Against junior developer’s Shape base class with virtual Draw().**

**Scenario**: Junior developer proposes `class Shape` with virtual `Draw()`, and `Circle`, `Rectangle`, `Group` each override `Draw()`.

**Key arguments against**:

1. **Type-checking proliferation**: Every client code must know the concrete type to dispatch correctly:
   ```csharp
   if (shape is Circle) ... else if (shape is Rectangle) ... else if (shape is Group) ...
   ```
   This violates OCP and becomes unmaintainable as new shape types are added.

2. **Fragile base class**: Any change to `Shape.Draw()` ripple-effects all subclasses, even those that don't use that method.

3. **No uniform treatment**: Client code must constantly check the concrete type. If you add `Triangle`, you must add another `else if` branch.

4. **Composite advantage**: With Composite, you have a **uniform interface** `IComponent`:
   ```csharp
   public void Process(Component component) => component.Operation();
   ```
   No type checks. Works for `Circle`, `Rectangle`, and `Group` identically.

**Argument for Composite**:

> "Using a base class with virtual methods forces every client to become aware of the type hierarchy. Composite gives us a **uniform interface**—the client code doesn't need to know or care whether it's dealing with a leaf or a composite. This eliminates the type-checking nightmare, supports the Open/Closed Principle, and makes it trivial to add new shape types without modifying existing processing code."

---

### **Q3: Exporting hierarchical data structure to XML, JSON, Markdown**

**Scenario**: Application needs to export a hierarchical data structure to different formats (XML, JSON, Markdown). The traversal logic should be the same; only the output format changes.

**Answer: Composite pattern provides the tree structure; the **Strategy pattern** (or Visitor) handles the format variation**.

**Composite for the tree**:

```csharp
public interface IElement
{
    string GetName();
    void Accept(IVisitor visitor);
}

public class Directory : IElement { /* ... */ }
public class File : IElement { /* ... */ }
```

**Visitor for format variation**:

```csharp
public interface IVisitor
{
    void VisitDirectory(Directory dir);
    void VisitFile(File file);
}

public class XmlVisitor : IVisitor
{
    public void VisitDirectory(Directory dir) { /* ... XML output ... */ }
    public void VisitFile(File file) { /* ... XML output ... */ }
}

public class JsonVisitor : IVisitor { /* ... */ }
public class MarkdownVisitor : IVisitor { /* ... */ }
```

**Usage**:

```csharp
var root = /* build tree */;
var xmlVisitor = new XmlVisitor();
root.Accept(xmlVisitor); // Produces XML output

var jsonVisitor = new JsonVisitor();
root.Accept(jsonVisitor); // Produces JSON output
```

**Why Composite + Visitor?**  
- **Composite** gives you the tree structure with uniform `Accept(visitor)` method.  
- **Visitor** lets you add new operations (formats) without modifying the element classes.  
- Together, they separate the **structure** (Composite) from the **output format** (Visitor), making both independently extensible.

---

## 🏛️ Architecture-Level Questions (Detailed Answers)

### **Q1: In Clean Architecture, where does Composite fit?** Should the component interface be in the Domain layer, Application layer, or Infrastructure layer? Explain your reasoning, especially regarding the dependency rule (inner layers cannot depend on outer layers) and whether the tree structure should be an entity, a value object, or a separate aggregate.

**Answer**:
Composite placement depends on **what the tree represents** and **where the tree behavior lives**.

**Scenario A: Tree is a Domain Entity** → Composite in **Domain layer**

```csharp
// Domain layer – the tree IS a domain concept
public interface IFileSystemComponent
{
    string GetName();
    long GetSize();
    string GetPath();
    void Add(IFileSystemComponent component);
    void Remove(IFileSystemComponent component);
}

public class Directory : IFileSystemComponent { /* ... */ }
public class File : IFileSystemComponent { /* ... */ }
```

**Why**: If the tree represents a core domain concept (e.g., a document structure, an organizational chart, a file system in a file-management app), it belongs in the **Domain layer**. The Domain layer owns the business rules and structure.

**Dependency rule compliance**: The Domain layer's `IFileSystemComponent` interface is **depended upon** by the Application layer (use cases) and Infrastructure layer (persistence). No inner layer depends on an outer layer.

**Scenario B: Tree is a DTO/ViewModel** → Composite in **Application layer**

```csharp
// Application layer – the tree is a DTO for UI display
public interface ITreeNode
{
    string Name { get; }
    IEnumerable<ITreeNode> Children { get; }
    string GetPath();
}

public class DirectoryNode : ITreeNode { /* ... */ }
public class FileNode : ITreeNode { /* ... */ }
```

**Why**: If the tree is a **presentation concern**—how data is displayed in a UI, with expand/collapse state, selection highlights—it belongs in the **Application layer**. The Domain layer remains unaware of the UI tree.

**Scenario C: Tree is a persistence structure** → Composite in **Infrastructure layer**

```csharp
// Infrastructure layer – the tree is how data is stored/retrieved
public class SqlDirectory : IFileSystemComponent { /* EF Core, stored procedures */ }
public class SqlFile : IFileSystemComponent { /* ... */ }
```

**Why**: If the tree structure is determined by the **database schema** or **persistence mechanism**, it lives in Infrastructure. The interface might still be defined in Domain or Application for abstraction, but the concrete implementations are in Infrastructure.

**Mentor's definitive guidance**:

> "The placement question comes down to **what the tree REPRESENTS**:
> 
> 1. **If the tree IS the domain concept** (e.g., a file system, a document outline, an org chart) → **Domain layer**.
> 2. **If the tree IS a UI/presentation construct** (e.g., a bindable tree view, a breadcrumb trail) → **Application layer**.
> 3. **If the tree IS a persistence mechanism** (how data is organized in a DB) → **Infrastructure layer** (or at least the concrete implementations reside there).
> 
> **The interface** should always reside in the **inner layer** (Domain or Application), **the concrete implementations** in the **outer layer** (Infrastructure). This ensures the dependency rule: inner layers depend on abstractions, outer layers implement them."

---

### **Q2: How does Composite interact with CQRS pattern?** Consider a write model that creates complex tree structures and a read model that queries flattened data. Should the write model use Composite? Why or why not? How would you implement the read model projection using Composite?

**Answer**:

**Write model (commands)**: **Yes, Composite is highly appropriate.**

Commands often create hierarchical structures (e.g., a new forum post with nested replies, a product category tree, a nested invoice with line items). Composite makes it easy to build and validate these structures.

```csharp
// Write model – Composite for command creation
public class CreateForumPostCommand
{
    public string Title { get; set; }
    public CreatePostCommand ParentPost { get; set; } // Null for top-level
    public ICollection<CreatePostCommand> Children { get; set; } = new();
    
    public void AddReply(CreatePostCommand reply) => Children.Add(reply);
}
```

**Read model (queries)**: **Composite helps build the flat projection**, but the read model itself is typically **flattened** (not a tree).

```csharp
// Read model projection using Composite traversal
public class ForumPostQueryDto
{
    public string Title { get; set; }
    public string ParentTitle { get; set; }
    public int Depth { get; set; } // 0 = top-level, 1 = reply, etc.
    public string ChildrenTitles { get; set; } // comma-separated list
}

public class ForumProjectionService
{
    public IEnumerable<ForumPostQueryDto> Project(ForumPostRoot root)
    {
        // Recursive traversal yielding flat DTOs
        yield return Flatten(root, depth: 0);
        foreach (var child in root.Children)
            foreach (var dto in Project(child, depth: dto.Depth + 1))
                yield return dto;
    }

    private ForumPostQueryDto Flatten(ForumPostRoot post, int depth)
    {
        return new ForumPostQueryDto
        {
            Title = post.Title,
            ParentTitle = post.ParentPost?.Title,
            Depth = depth,
            ChildrenTitles = string.Join(",", post.Children.Select(c => c.Title))
        };
    }
}
```

**Benefits in CQRS**:

| Benefit | How Composite Helps |
|---------|---------------------|
| **Write model simplicity** | Building hierarchical commands is intuitive with recursive `Add()` / `Remove()` operations. |
| **Read model flattening** | The same Composite traversal that builds the tree can also flatten it for the query side, avoiding duplicate logic. |
| **Testability** | Both the command creation and the projection flattening can be tested with tree-traversal unit tests. |
| **Consistency** | The same component model is used throughout; no mismatch between write and read representations. |

**Mentor's CQRS insight**:  
> “Composite is invaluable in CQRS write models where hierarchical data (comments, categories, categories-with-subcategories) is the norm. For the read side, Composite traversal enables efficient **flattening**—converting the tree into the DTOs your API controllers need—without duplicating the tree-walking logic.”

---

## 💪 Hands-On Coding Assignment – Solution Outline

**Task**: Implement a `FileSystem` using the Composite pattern.

**Deliverables & Code**:

### 1. `IFileSystemComponent` Interface

```csharp
public interface IFileSystemComponent
{
    string GetName();
    long GetSize();
    string GetPath();
    void Add(IFileSystemComponent component);
    void Remove(IFileSystemComponent component);
}
```

### 2. `File` Class

```csharp
public class File : IFileSystemComponent
{
    public string Name { get; }
    public long Size { get; }
    public string Path { get; }

    public File(string name, long size, string path)
    {
        Name = name;
        Size = size;
        Path = path;
    }

    public string GetName() => Name;
    public long GetSize() => Size;
    public string GetPath() => Path;

    public void Add(IFileSystemComponent component) => throw new NotSupportedException("File cannot contain children.");
    public void Remove(IFileSystemComponent component) => throw new NotSupportedException("File cannot be removed from a flat structure.");
}
```

### 3. `Directory` Class

```csharp
public class Directory : IFileSystemComponent
{
    public string Name { get; }
    private readonly List<IFileSystemComponent> _children = new();
    private string _basePath;

    public Directory(string name, string basePath = "")
    {
        Name = name;
        _basePath = basePath;
    }

    public string GetName() => Name;

    public long GetSize()
    {
        return _children.Sum(c => c.GetSize());
    }

    public string GetPath()
    {
        return string.IsNullOrEmpty(_basePath)
            ? Name
            : Path.Combine(_basePath, Name);
    }

    public void Add(IFileSystemComponent component)
    {
        _children.Add(component);
        component.GetPath(); // Ensure path is set recursively (or set manually)
    }

    public void Remove(IFileSystemComponent component) => _children.Remove(component);
}
```

### 4. `GetAllFiles()` Recursive Method

```csharp
public static class FileSystemExtensions
{
    public static IEnumerable<IFileSystemComponent> GetAllFiles(this IFileSystemComponent root)
    {
        if (root is File file)
            yield return file;

        if (root is Directory directory)
        {
            foreach (var child in directory._children)
                yield return child.GetAllFiles();
        }
    }
}
```

### 4. `Program.cs` – Demonstration

```csharp
var root = new Directory("C:/");
var docsDir = new Directory("Documents", root.GetPath());
var photosDir = new Directory("Pictures", root.GetPath());

root.Add(docsDir);
root.Add(photosDir);

docsDir.Add(new File("report.txt", 1024, docsDir.GetPath()));
docsDir.Add(new File("summary.docx", 2048, docsDir.GetPath()));
photosDir.Add(new File("vacation.jpg", 5120, photosDir.GetPath()));
photosDir.Add(new File("screenshot.png", 1024, photosDir.GetPath()));

// Demonstrate GetSize
Console.WriteLine($"Total size: {root.GetSize()} KB");

// Demonstrate GetAllFiles
Console.WriteLine("\nAll files:");
foreach (var file in root.GetAllFiles())
{
    Console.WriteLine($" - {file.GetName()} ({file.GetSize()} KB) - {file.GetPath()}");
}

// Demonstrate Add/Remove
var newFile = new File("notes.txt", 512, root.GetPath());
root.Add(newFile);
Console.WriteLine($"\nAfter adding notes.txt, total size: {root.GetSize()} KB");
root.Remove(newFile);
Console.WriteLine($"After removal, total size: {root.GetSize()} KB");
```

### 4. xUnit Test Class

```csharp
public class FileSystemTests
{
    [Fact]
    public void GetSize_Returns_Correct_Total()
    {
        // Arrange
        var root = new Directory("Root");
        root.Add(new File("A", 100));
        root.Add(new Directory("Sub").Add(new File("B", 200)));

        // Act
        var size = root.GetSize();

        // Assert
        Assert.Equal(300, size);
    }

    [Fact]
    public void GetAllFiles_Returns_All_Files()
    {
        // Arrange
        var root = new Directory("Root");
        root.Add(new File("A", 100));
        var sub = new Directory("Sub");
        root.Add(sub);
        sub.Add(new File("C", 300));

        // Act
        var files = root.GetAllFiles().ToList();

        // Assert
        Assert.Equal(3, files.Count());
        Assert.Contains(f => f.GetName() == "A", files);
        Assert.Contains(f => f.GetName() == "C", files);
    }

    [Fact]
    public void Add_Remove_Children()
    {
        // Arrange
        var dir = new Directory("Parent");
        var file = new File("Child", 50);

        // Act
        dir.Add(file);
        dir.Remove(file);

        // Assert
        Assert.Contains(file, dir._children); // Access via internal or friend
        // Or test via public API: after removal, count should be 0
    }
}
```

### 5. Design Decisions Explained

- **`IFileSystemComponent` interface**: Defines the **contract** all filesystem nodes must satisfy. Enables polymorphism—client code works with `IFileSystemComponent` regardless of whether it's a `File` or `Directory`.
- **`File.ThrowOnAddRemove`**: Enforces the **tree invariant**—leaves cannot have children. This prevents invalid state and makes the tree structure explicit.
- **`Directory.GetSize()`**: Recursively sums children's sizes. This is the core benefit of Composite: operations that were once O(n²) with type-checking become O(n) with a single recursive call.
- **`Directory.GetPath()`**: Builds the full path by combining the directory name with its parent's path. Could also be stored as a stored property for performance.
- **`GetAllFiles()` as extension method**: Keeps the `IFileSystemComponent` interface clean while providing a utility for traversing the tree to collect leaves.
- **DI registration**: `Directory` and `File` can be registered as `Scoped` or `Singleton` depending on whether you want a shared filesystem instance or per-request instances.

**Key takeaway**: Composite reduces what would be complex nested type-checking into a **recursive, uniform interface**. Adding a new file or directory type just means adding a new class that implements `IFileSystemComponent`—no core logic changes required.
