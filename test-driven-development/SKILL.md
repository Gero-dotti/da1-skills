---
name: test-driven-development
description: Genera código C# siguiendo Test Driven Development (TDD) con MSTest. Usá este skill siempre que el usuario pida escribir tests, implementar una funcionalidad usando TDD, o aplicar el ciclo Red-Green-Refactor en la materia Diseño de Aplicaciones 1. También activar cuando mencione test unitarios, FIRST, test doubles, mocks, stubs, diseño emergente, escuelas inside-out u outside-in.
---

# TDD con MSTest — C# (DA1)

Cuando el usuario pide implementar algo con TDD, **siempre seguís el ciclo Red-Green-Refactor**. Nunca escribas código de producción sin un test que falle primero.

---

## El Ciclo Red-Green-Refactor

```
🔴 RED    → Escribir el test más simple que falle
🟢 GREEN  → Escribir el mínimo código para que pase
🔵 REFACTOR → Limpiar sin romper los tests
```

Presentá el código en este orden: **test primero, implementación después**.

---

## Propiedades FIRST para Tests Unitarios

Cada test debe ser:

| Propiedad | Significado | Cómo lograrlo |
|-----------|-------------|---------------|
| **Fast** | Rápido | Sin I/O, sin DB, sin red |
| **Independent** | Independiente | Sin estado compartido entre tests |
| **Repeatable** | Repetible | Mismo resultado siempre |
| **Self-validating** | Auto-validante | Assert claro, sin inspección manual |
| **Timely** | A tiempo | Escrito *antes* del código de producción |

---

## Estructura de un Test: Arrange-Act-Assert

```csharp
[TestMethod]
public void NombreDelTest_Escenario_ResultadoEsperado() {
    // Arrange - preparar el contexto
    var calculator = new Calculator();

    // Act - ejecutar la acción
    var result = calculator.Add(2, 3);

    // Assert - verificar el resultado
    Assert.AreEqual(5, result);
}
```

**Naming del test**: `MetodoQueSeTestea_Escenario_ResultadoEsperado`
Ejemplos: `Add_TwoPositiveNumbers_ReturnsSum`, `Withdraw_InsufficientFunds_ThrowsException`

---

## Test Doubles — Cuándo usar cada uno

| Tipo | Cuándo usarlo | Ejemplo en MSTest |
|------|--------------|-------------------|
| **Stub** | Reemplazar dependencia con respuesta fija | `emailService.Setup(e => e.Send()).Returns(true)` |
| **Mock** | Verificar que se llamó un método | `emailService.Verify(e => e.Send(), Times.Once)` |
| **Fake** | Implementación simplificada (ej: lista en memoria) | `InMemoryRepository` |
| **Spy** | Registrar llamadas para inspeccionarlas | Generalmente Mock con verificación posterior |

Usá **Moq** para mocks y stubs en C#:
```csharp
var mockRepo = new Mock<IUserRepository>();
mockRepo.Setup(r => r.GetById(1)).Returns(new User { Id = 1, Name = "Ana" });
```

---

## Organización del código

```
MiProyecto/
├── MiProyecto/              ← Código de producción
│   ├── Models/
│   ├── Services/
│   └── Repositories/
└── MiProyecto.Tests/        ← Tests (proyecto separado, misma solución)
    ├── Services/
    │   └── UserServiceTests.cs
    └── Repositories/
```

- Un archivo de tests por clase testeada.
- El namespace de tests refleja el de producción + `.Tests`.
- Cada `[TestClass]` agrupa tests de una sola clase.

---

## Escuelas de TDD

**Inside-Out (Detroit/Classicist)**
- Empezás por las unidades más internas (dominio/modelos).
- Construís hacia afuera, integrando las piezas.
- Menos mocks, más integración real entre clases.

**Outside-In (London/Mockist)**
- Empezás por el comportamiento externo (lo que el usuario ve).
- Usás mocks para simular colaboradores aún no implementados.
- Diseño emergente guiado por las interfaces.

---

## Diseño Emergente

TDD produce diseño, no solo tests. Señales de que el diseño está mejorando:

- Tests fáciles de escribir → bajo acoplamiento ✅
- Tests difíciles, mucho setup → clase con demasiadas responsabilidades ⚠️
- Necesitás instanciar muchas dependencias → violación de SRP ⚠️

---

## Ejemplo completo — Ciclo TDD

**Paso 1 🔴 RED** — Escribir test que falla:
```csharp
[TestMethod]
public void Deposit_PositiveAmount_IncreasesBalance() {
    var account = new BankAccount();
    account.Deposit(100);
    Assert.AreEqual(100, account.Balance);
}
```

**Paso 2 🟢 GREEN** — Mínimo código para pasar:
```csharp
public class BankAccount {
    public decimal Balance { get; private set; }

    public void Deposit(decimal amount) {
        Balance += amount;
    }
}
```

**Paso 3 🔵 REFACTOR** — Mejorar sin romper:
```csharp
public class BankAccount {
    public decimal Balance { get; private set; }

    public void Deposit(decimal amount) {
        ValidatePositiveAmount(amount);
        Balance += amount;
    }

    private void ValidatePositiveAmount(decimal amount) {
        if (amount <= 0)
            throw new ArgumentException("Amount must be positive.");
    }
}
```

Luego, nuevo test para el caso de excepción → repetir ciclo.