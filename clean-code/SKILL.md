---
name: clean-code
description: Genera código C# siguiendo las prácticas de Clean Code del libro de Robert C. Martin. Usá este skill siempre que el usuario pida escribir, completar o mejorar código C# en el contexto de la materia Diseño de Aplicaciones 1. También activar cuando el usuario mencione naming, funciones, comentarios, formato, clases, manejo de errores, encapsulamiento o Ley de Demeter.
---

# Clean Code — C# (DA1)

Cuando generás código C# para esta materia, aplicá **todas** las reglas siguientes. No es opcional: el código debe cumplirlas desde el inicio, no como mejora posterior.

---

## Cap. 2 — Nombres Significativos

- Nombres que **revelen intención**: `elapsedTimeInDays`, no `d`.
- **Sin abreviaturas** ni nombres de un solo caracter (excepto índices `i`, `j` en loops cortos).
- Clases: **sustantivo** (`Customer`, `OrderRepository`). Nunca verbos.
- Métodos: **verbo** (`GetUser`, `CalculateTotal`, `SaveOrder`).
- Booleanos: prefijo `is`, `has`, `can` (`isValid`, `hasChildren`).
- Sin prefijos tipo húngaro (`strName`, `iCount` → `name`, `count`).
- Constantes: `PascalCase` en C# (`MaxRetries`, no `MAX_RETRIES`).

## Cap. 3 — Funciones

- **Una sola responsabilidad** por función. Si necesitás un "y" para describirla, dividila.
- **Máximo ~20 líneas**. Si crece más, extraé métodos privados.
- **Un nivel de abstracción** por función: no mezcles lógica de negocio con detalles de implementación.
- **Sin efectos secundarios** ocultos.
- Parámetros: idealmente 0-2. Si necesitás más, agrupá en un objeto.
- Evitá flags booleanos como parámetro: dividí en dos métodos.

## Cap. 4 — Comentarios

- El **código debe explicarse solo**. Un buen nombre elimina la necesidad de comentar.
- **Nunca** comentarios que repiten lo que hace el código:
  ```csharp
  // Incrementa i  ← MALO
  i++;
  ```
- Comentarios válidos: contratos de API públicos (`///`), decisiones de diseño no obvias, TODO/FIXME con contexto.
- **Nunca** código comentado — si no se usa, se borra.

## Cap. 5 — Formato

- Una clase por archivo.
- Métodos públicos primero, privados después.
- Variables relacionadas, juntas. Línea en blanco entre grupos lógicos.
- Líneas: máximo ~120 caracteres.
- Sin bloques anidados profundos (máx. 2-3 niveles). Usá early returns.

## Cap. 6 — Objetos y Estructuras de Datos

- **Encapsulá** el estado: propiedades con lógica de validación, no campos públicos.
- **Ley de Demeter**: un método solo llama métodos de sus dependencias directas. No encadenes: `order.GetCustomer().GetAddress().GetCity()` → introducí método `GetCustomerCity()`.
- Decidí conscientemente entre objeto (esconde datos, expone comportamiento) y estructura de datos (expone datos, sin comportamiento).

## Cap. 7 — Manejo de Errores

- **Usá excepciones**, no códigos de retorno.
- Lanzá excepciones con contexto suficiente para debuggear.
- **No captures excepciones genéricas** sin realmente manejarlas.
- Evitá retornar `null`: lanzá excepción o usá el patrón Null Object.
- No pasés `null` como argumento.

## Cap. 10 — Clases

- **Single Responsibility Principle (SRP)**: una clase = una razón para cambiar.
- **Alta cohesión**: los métodos usan la mayoría de los campos de la clase.
- Clases pequeñas. Si necesitás mucho scroll para leerla, dividila.

---

## Checklist antes de entregar código

Antes de mostrar código al usuario, verificá mentalmente:

- [ ] ¿Todos los nombres revelan intención?
- [ ] ¿Cada función hace una sola cosa?
- [ ] ¿Hay comentarios innecesarios?
- [ ] ¿Se respeta la Ley de Demeter?
- [ ] ¿El manejo de errores usa excepciones con contexto?
- [ ] ¿Cada clase tiene una sola responsabilidad?

---

## Ejemplo de aplicación

```csharp
// ❌ MAL
public class Mgr {
    public string n;
    public int s;
    public bool Proc(string n, int s) {
        if (n != null && s > 0) {
            this.n = n;
            this.s = s;
            return true;
        }
        return false;
    }
}

// ✅ BIEN
public class EmployeeManager {
    private string _name;
    private int _salary;

    public void RegisterEmployee(string name, int salary) {
        ValidateName(name);
        ValidateSalary(salary);
        _name = name;
        _salary = salary;
    }

    private void ValidateName(string name) {
        if (string.IsNullOrEmpty(name))
            throw new ArgumentException("Employee name cannot be empty.");
    }

    private void ValidateSalary(int salary) {
        if (salary <= 0)
            throw new ArgumentException("Salary must be positive.");
    }
}
```