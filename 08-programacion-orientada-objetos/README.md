# Modulo 08 - Programacion Orientada a Objetos

**Nivel:** Intermedio - Avanzado  
**Duracion estimada:** 3 a 4 semanas  
**Prerequisitos:** Modulos 01 al 07

---

## Descripcion

La Programacion Orientada a Objetos (POO) es un paradigma de diseno que organiza el software en unidades llamadas objetos, que combinan estado (atributos) y comportamiento (metodos). Este modulo cubre los cuatro pilares de la POO, los principios SOLID, los patrones de diseno basicos y como aplicar POO para crear software mantenible y extensible.

---

## Objetivos de aprendizaje

Al finalizar este modulo, el estudiante sera capaz de:

- Disenar clases con atributos y metodos bien definidos.
- Aplicar encapsulamiento, herencia, polimorfismo y abstraccion.
- Identificar cuando la herencia es apropiada y cuando la composicion es preferible.
- Aplicar los principios SOLID en el diseno de clases.
- Implementar al menos tres patrones de diseno clasicos.
- Distinguir entre interfaz, clase abstracta y clase concreta.

---

## Contenido

### 8.1 Conceptos fundamentales

- Clase vs objeto: plantilla vs instancia.
- Atributos de instancia vs atributos de clase.
- Metodos de instancia, de clase y estaticos.
- Constructor e inicializacion de objetos.
- El operador `self` / `this`.
- Ciclo de vida de un objeto: creacion, uso y destruccion.

### 8.2 Encapsulamiento

- Principio de ocultacion de informacion.
- Modificadores de acceso: publico, privado, protegido.
- Getters y setters: cuándo y por que usarlos.
- Propiedades (properties): acceso controlado con sintaxis natural.
- Invariantes de clase: garantizar que el estado sea siempre valido.

### 8.3 Herencia

- Relacion "es un" (is-a): cuando es valida la herencia.
- Herencia simple y herencia multiple (y sus problemas).
- Sobreescritura de metodos (method overriding).
- La palabra clave super: llamar al constructor o metodo del padre.
- Herencia de implementacion vs herencia de interfaz.
- El problema del diamante en herencia multiple.

### 8.4 Polimorfismo

- Polimorfismo en tiempo de compilacion (sobrecarga de metodos).
- Polimorfismo en tiempo de ejecucion (sobreescritura de metodos).
- Duck typing: el enfoque de Python.
- Clases abstractas: plantillas con implementacion parcial.
- Interfaces: contratos sin implementacion.
- Ventajas del polimorfismo para extensibilidad.

### 8.5 Abstraccion

- Modelar el mundo real: identificar clases, atributos y comportamientos relevantes.
- Separar el "que hace" del "como lo hace".
- Disenar APIs de clase: la interfaz publica como contrato.
- Abstraccion vs encapsulamiento: diferencias sutiles.

### 8.6 Principios SOLID

- S - Single Responsibility: una clase, una razon para cambiar.
- O - Open/Closed: abierto para extension, cerrado para modificacion.
- L - Liskov Substitution: subtipos deben ser sustituibles por sus tipos base.
- I - Interface Segregation: interfaces especificas en lugar de una general.
- D - Dependency Inversion: depender de abstracciones, no de implementaciones.
- Ejemplos de violaciones y correcciones de cada principio.

### 8.7 Composicion sobre herencia

- Por que la herencia profunda crea fragilidad.
- Composicion: "tiene un" (has-a) en lugar de "es un" (is-a).
- Inyeccion de dependencias basica.
- Patron Strategy como alternativa a jerarquias de herencia.

### 8.8 Patrones de diseno basicos

- Patron Singleton: una sola instancia de una clase.
- Patron Factory: delegar la creacion de objetos.
- Patron Observer: notificacion de cambios de estado.
- Patron Strategy: algoritmos intercambiables.
- Patron Decorator: agregar comportamiento sin modificar la clase original.

---

## Ejercicios recomendados

### Ejercicio 8.1 - Sistema de formas geometricas
Diseña una jerarquia de clases para formas geometricas: `Figura`, `Circulo`, `Rectangulo`, `Triangulo`. Cada clase debe tener metodos `area()` y `perimetro()`. Crea una lista de figuras y calcula el area total usando polimorfismo.

### Ejercicio 8.2 - Encapsulamiento y validacion
Crea una clase `CuentaBancaria` con saldo privado. El saldo no puede ser negativo. Implementa metodos `depositar`, `retirar` y `consultar_saldo`. Asegura que los invariantes se mantengan en todo momento.

### Ejercicio 8.3 - Violaciones de SOLID
Lee el siguiente codigo (incluido como archivo `codigo_violaciones.py` en el repositorio) que tiene al menos tres violaciones de principios SOLID. Identifica cada violacion, explica por que es un problema y refactoriza el codigo.

### Ejercicio 8.4 - Patron Observer
Implementa un sistema de notificaciones usando el patron Observer. Un `EventoDeportivo` tiene estado (score). Multiples `Suscriptor` (aplicacion web, app movil, servicio de SMS) deben ser notificados cuando el score cambia.

### Ejercicio 8.5 - Composicion vs herencia
Modela un sistema de empleados: `Empleado`, `EmpleadoTiempoCompleto`, `EmpleadoContrato`, `Gerente`. Primero modelalo con herencia. Luego identifica los problemas y reimplementalo usando composicion con roles o estrategias de pago.

### Ejercicio 8.6 - Patron Factory
Diseña una fabrica de conexiones a base de datos. Segun el tipo de base de datos (MySQL, PostgreSQL, SQLite), la fabrica retorna el objeto de conexion apropiado. Todos deben implementar la misma interfaz `ConexionDB`.

---

## Estructura de archivos sugerida

```
08-programacion-orientada-objetos/
├── README.md
├── teoria/
│   ├── 01-conceptos-fundamentales.md
│   ├── 02-encapsulamiento.md
│   ├── 03-herencia.md
│   ├── 04-polimorfismo.md
│   ├── 05-abstraccion.md
│   ├── 06-principios-solid.md
│   └── 07-patrones-de-diseno.md
├── ejemplos/
│   ├── clases_basicas.py
│   ├── herencia.py
│   ├── polimorfismo.py
│   ├── solid_ejemplos.py
│   └── patrones/
│       ├── singleton.py
│       ├── factory.py
│       ├── observer.py
│       └── strategy.py
├── ejercicios/
│   ├── codigo_violaciones.py
│   ├── enunciados.md
│   └── soluciones/
│       ├── ejercicio-01-formas.py
│       ├── ejercicio-02-cuenta.py
│       ├── ejercicio-04-observer.py
│       └── ejercicio-06-factory.py
└── recursos.md
```

---

## Notas de documentacion

El `README.md` de este modulo debe incluir:

- Un diagrama UML simple (en texto ASCII o imagen) que muestre la jerarquia de ejemplo del ejercicio 8.1.
- Una tabla de los principios SOLID con: nombre, acronimo, descripcion de una frase, senal de violacion y solucion tipica.
- Una seccion "Composicion vs herencia" con la regla practica: "Prefiere composicion cuando no puedas justificar una relacion 'es un' verificable".
- Los patrones de diseno documentados con: proposito, estructura resumida, cuando usarlo y cuando NO usarlo.

---

## Antes de continuar al modulo 09

Verifica que puedes responder con confianza:

- [ ] Puedo disenar la jerarquia de clases de un sistema real desde cero.
- [ ] Identifico violaciones de SOLID en codigo que no escribi yo.
- [ ] Entiendo cuando la composicion es mejor que la herencia y puedo argumentarlo.
- [ ] Implemento el patron Observer y Factory sin necesidad de consultar documentacion.
- [ ] Se la diferencia entre clase abstracta e interfaz y cuando usar cada una.
