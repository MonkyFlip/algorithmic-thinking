# Lenguaje: C#

**Version recomendada:** .NET 8 LTS  
**Duracion estimada:** 2 a 3 semanas  
**Caso de uso principal:** Backend empresarial (.NET), videojuegos (Unity), aplicaciones de escritorio

---

## Por que C#

C# es el lenguaje principal del ecosistema .NET de Microsoft. Con .NET 8, es completamente multiplataforma (Windows, Linux, Mac). Es uno de los lenguajes mejor disenados: ha incorporado funciones modernas como LINQ, async/await, records y pattern matching de forma coherente. Es la opcion predeterminada en muchas empresas que operan con infraestructura Microsoft.

---

## Instalacion y entorno

```bash
# Instalar .NET SDK desde dotnet.microsoft.com
dotnet --version

# Crear proyecto de consola
dotnet new console -n MiApp
cd MiApp
dotnet run

# Crear proyecto Web API
dotnet new webapi -n MiApi
```

---

## Contenido

### 11.4.1 Caracteristicas del lenguaje

- Tipado estatico y fuerte con inferencia de tipos (`var`).
- Compilado a IL (Intermediate Language), ejecutado por el CLR.
- Orientado a objetos con soporte completo para programacion funcional.
- Nullable reference types: el compilador ayuda a prevenir NullReferenceException.
- Pattern matching avanzado con switch expressions.

### 11.4.2 Sintaxis y estructuras

- Clases, structs, records, interfaces y enumeraciones.
- Properties: getter y setter con sintaxis concisa.
- Generics con restricciones de tipo.
- Delegates, events y lambdas.
- LINQ (Language Integrated Query): consultas sobre colecciones con sintaxis SQL-like.
- Extension methods: agregar metodos a tipos existentes sin modificarlos.

### 11.4.3 Async/Await y concurrencia

- Task y Task<T>: la unidad de trabajo asincrono.
- async/await: modelo de programacion asincrona integrado en el lenguaje.
- Parallel.ForEach y PLINQ: paralelismo de datos.
- CancellationToken: cancelacion cooperativa de operaciones.

### 11.4.4 Ecosistema

- Build y gestion de paquetes: NuGet, dotnet CLI.
- Web: ASP.NET Core, Minimal APIs.
- ORM: Entity Framework Core.
- Testing: xUnit, NUnit, FluentAssertions.
- Videojuegos: Unity (motor de juegos que usa C# como lenguaje de scripting).

---

## Ejercicios recomendados

### Ejercicio CS.1
Usa LINQ para procesar una lista de objetos `Producto` (nombre, categoria, precio, stock). Obtiene: productos de la categoria "Electronica" con precio menor a 500, ordenados por precio. Calcula el valor total de inventario por categoria.

### Ejercicio CS.2
Crea una Minimal API en .NET 8 con tres endpoints CRUD para una entidad `Nota`. Usa inyeccion de dependencias para el repositorio y maneja errores con middleware.

### Ejercicio CS.3
Implementa el patron Repository con Entity Framework Core para una entidad `Tarea` con SQLite. Incluye operaciones Create, Read, Update y Delete con manejo de transacciones.

---

## Archivos sugeridos

```
11-lenguajes/csharp/
├── README.md
├── 01_SintaxisBasica/
│   └── Program.cs
├── 02_ClasesYOOP/
│   └── Program.cs
├── 03_LINQ/
│   └── Program.cs
├── 04_AsyncAwait/
│   └── Program.cs
├── ejercicios/
│   ├── cs1_linq/
│   ├── cs2_minimal_api/
│   └── cs3_efcore/
└── recursos.md
```
