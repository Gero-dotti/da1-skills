---
name: refactoring
description: Aplica técnicas de refactoring a código C# existente, identifica code smells y mejora el diseño sin cambiar el comportamiento. Usá este skill siempre que el usuario pida mejorar, limpiar o reestructurar código C# en DA1. También activar cuando mencione code smells, duplicación, métodos largos, clases grandes, acoplamiento, o quiera refactorizar antes/después de aplicar TDD.
---

# Refactoring — C# (DA1)

Refactoring = **cambiar la estructura interna del código sin cambiar su comportamiento externo**.

Siempre que refactorizás, los tests deben seguir pasando. Si no hay tests, el primer paso es escribirlos.

---

## Proceso de Refactoring

```
1. Identificar el code smell
2. Asegurarse de tener tests que cubran el código a cambiar
3. Aplicar la técnica de refactoring
4. Verificar que los tests siguen pasando
5. Repetir
```

---

## Code Smells — Señales de que hay que refactorizar

### 🔴 Smells de Métodos

| Smell | Síntoma | Técnica |
|-------|---------|---------|
| **Long Method** | Método de más de 20 líneas | Extract Method |
| **Long Parameter List** | Más de 3 parámetros | Introduce Parameter Object |
| **Duplicate Code** | Lógica repetida | Extract Method, Pull Up Method |
| **Feature Envy** | Método que usa más datos de otra clase que de la propia | Move Method |
| **Switch Statements** | Switch/if-else sobre tipo | Replace Conditional with Polymorphism |

### 🔴 Smells de Clases

| Smell | Síntoma | Técnica |
|-------|---------|---------|
| **Large Class** | Clase con demasiadas responsabilidades | Extract Class |
| **Data Class** | Clase solo con getters/setters, sin comportamiento | Move Method |
| **Refused Bequest** | Subclase que no usa lo que hereda | Replace Inheritance with Delegation |
| **Divergent Change** | La clase cambia por múltiples razones distintas | Extract Class (SRP) |

### 🔴 Smells de Acoplamiento

| Smell | Síntoma | Técnica |
|-------|---------|---------|
| **Inappropriate Intimacy** | Clases que conocen detalles internos de otras | Move Method/Field, Extract Class |
| **Message Chains** | `a.GetB().GetC().GetD()` (viola Ley de Demeter) | Hide Delegate |
| **Middle Man** | Clase que solo delega sin agregar valor | Remove Middle Man |

---

## Técnicas de Refactoring más usadas en DA1

### Extract Method
Cuando un bloque de código puede agruparse con un nombre descriptivo:

```csharp
// ❌ Antes
public void PrintOrder(Order order) {
    Console.WriteLine("=== ORDER ===");
    Console.WriteLine($"Customer: {order.CustomerName}");
    Console.WriteLine($"Total: {order.Total}");
    double discount = order.Total > 1000 ? order.Total * 0.1 : 0;
    Console.WriteLine($"Discount: {discount}");
    Console.WriteLine($"Final: {order.Total - discount}");
}

// ✅ Después
public void PrintOrder(Order order) {
    PrintHeader();
    PrintOrderDetails(order);
    PrintDiscount(order);
}

private void PrintHeader() => Console.WriteLine("=== ORDER ===");

private void PrintOrderDetails(Order order) {
    Console.WriteLine($"Customer: {order.CustomerName}");
    Console.WriteLine($"Total: {order.Total}");
}

private void PrintDiscount(Order order) {
    var discount = CalculateDiscount(order.Total);
    Console.WriteLine($"Discount: {discount}");
    Console.WriteLine($"Final: {order.Total - discount}");
}

private double CalculateDiscount(double total) =>
    total > 1000 ? total * 0.1 : 0;
```

### Replace Conditional with Polymorphism
Cuando un switch o if-else ramifica por tipo:

```csharp
// ❌ Antes
public double CalculateArea(Shape shape) {
    switch (shape.Type) {
        case "Circle": return Math.PI * shape.Radius * shape.Radius;
        case "Rectangle": return shape.Width * shape.Height;
        default: throw new ArgumentException("Unknown shape");
    }
}

// ✅ Después
public abstract class Shape {
    public abstract double CalculateArea();
}

public class Circle : Shape {
    public double Radius { get; set; }
    public override double CalculateArea() => Math.PI * Radius * Radius;
}

public class Rectangle : Shape {
    public double Width { get; set; }
    public double Height { get; set; }
    public override double CalculateArea() => Width * Height;
}
```

### Introduce Parameter Object
Cuando un método recibe muchos parámetros relacionados:

```csharp
// ❌ Antes
public void CreateUser(string firstName, string lastName, string email, int age) { ... }

// ✅ Después
public void CreateUser(UserRegistrationData data) { ... }

public class UserRegistrationData {
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string Email { get; set; }
    public int Age { get; set; }
}
```

---

## Relación con TDD

- Refactoring es el **tercer paso del ciclo** Red-Green-**Refactor**.
- Sin tests, refactorizar es arriesgado. Primero escribí tests, después refactorizá.
- El diseño emergente de TDD produce código que naturalmente invita al refactoring continuo.

---

## Cómo presentar un refactoring al usuario

1. **Identificar el smell** con nombre y explicación breve.
2. **Mostrar el código original** con el problema marcado.
3. **Mostrar el código refactorizado** con la técnica aplicada.
4. **Explicar qué mejoró** (legibilidad, cohesión, acoplamiento, etc.).