# Lenguaje: Java

**Version recomendada:** Java 21 LTS  
**Duracion estimada:** 2 a 3 semanas  
**Caso de uso principal:** Backend empresarial, microservicios (Spring Boot), Android

---

## Por que Java

Java es el lenguaje mas usado en sistemas empresariales durante los ultimos veinte anos. Su tipado estatico estricto, su JVM madura y frameworks como Spring Boot lo hacen la opcion predeterminada en bancos, aseguradoras y grandes corporaciones. La JVM tambien permite interoperabilidad con Kotlin y Scala.

---

## Instalacion y entorno

```bash
# Instalar via SDKMAN (recomendado)
sdk install java 21-tem
sdk use java 21-tem

# Verificar
java --version
javac --version

# Crear proyecto Maven
mvn archetype:generate -DgroupId=com.ejemplo -DartifactId=mi-app \
  -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false
```

---

## Contenido

### 11.3.1 Caracteristicas del lenguaje

- Tipado estatico y fuerte: todas las variables declaran su tipo en compilacion.
- Compilado a bytecode: ejecutado por la JVM, independiente del SO.
- Orientado a objetos puro (hasta Java 8): todo dentro de una clase.
- Verboso por diseno: explicito sobre implicito.
- Caracteristicas modernas: records (Java 16), sealed classes (Java 17), pattern matching (Java 21).

### 11.3.2 Sintaxis y estructura

- Clases, interfaces, clases abstractas y enumeraciones.
- Generics: colecciones tipadas, wildcards.
- Checked vs unchecked exceptions.
- Streams API: procesamiento funcional de colecciones.
- Optional: manejo seguro de valores nulos.
- Lambdas y referencias a metodos.

### 11.3.3 Concurrencia

- Threads y el problema de las condiciones de carrera.
- synchronized, volatile, locks.
- ExecutorService y thread pools.
- CompletableFuture: programacion asincrona.
- Virtual threads (Java 21): concurrencia ligera.

### 11.3.4 Ecosistema

- Build: Maven, Gradle.
- Frameworks: Spring Boot, Quarkus, Micronaut.
- Testing: JUnit 5, Mockito.
- ORM: Hibernate, Spring Data JPA.

---

## Ejercicios recomendados

### Ejercicio J.1
Implementa una clase generica `Pila<T>` en Java con push, pop y peek. Usa generics para que sea segura en tipos.

### Ejercicio J.2
Dado un List de objetos `Empleado` (nombre, departamento, salario), usa la Streams API para: filtrar los del departamento "Ingenieria", ordenarlos por salario descendente y calcular el salario promedio.

### Ejercicio J.3
Crea una API REST minima con Spring Boot que exponga CRUD de una entidad `Tarea`. Usa una lista en memoria como repositorio. Incluye manejo de excepciones con @ControllerAdvice.

---

## Archivos sugeridos

```
11-lenguajes/java/
├── README.md
├── src/
│   ├── 01_HolaMundo.java
│   ├── 02_ClasesYOOP.java
│   ├── 03_Generics.java
│   ├── 04_StreamsAPI.java
│   └── 05_Concurrencia.java
├── ejercicios/
│   ├── j1_Pila.java
│   ├── j2_Streams.java
│   └── j3_springboot/
│       ├── pom.xml
│       └── src/
└── recursos.md
```
