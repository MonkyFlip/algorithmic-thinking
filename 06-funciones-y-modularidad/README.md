# Modulo 06 - Funciones y Modularidad

**Nivel:** Intermedio  
**Duracion estimada:** 2 semanas  
**Prerequisitos:** Modulos 01 al 05

---

## Descripcion

Las funciones son la unidad fundamental de organizacion del codigo. Este modulo cubre el diseno de funciones, el manejo de parametros, el alcance de variables, la recursion y los principios de modularidad que permiten construir software mantenible y reutilizable. El enfoque esta en escribir funciones bien disenadas, no solo funciones que "funcionen".

---

## Objetivos de aprendizaje

Al finalizar este modulo, el estudiante sera capaz de:

- Disenar funciones con responsabilidad unica y parametros bien definidos.
- Distinguir entre paso por valor y paso por referencia.
- Manejar correctamente el alcance de variables (scope).
- Implementar funciones recursivas e identificar cuando la recursion es apropiada.
- Organizar codigo en modulos y entender la separacion de responsabilidades.
- Aplicar principios de funciones puras y evitar efectos secundarios innecesarios.

---

## Contenido

### 6.1 Anatomia de una funcion

- Declaracion, nombre, parametros, cuerpo y valor de retorno.
- Convencion de nombres para funciones: verbos descriptivos.
- Funciones sin retorno (void/None) vs funciones con retorno.
- Documentacion de funciones: docstrings y comentarios de firma.

### 6.2 Parametros y argumentos

- Diferencia entre parametro (definicion) y argumento (llamada).
- Parametros posicionales, por nombre (keyword) y con valor por defecto.
- Numero variable de argumentos: *args y **kwargs (o equivalentes).
- Paso por valor: el argumento no se modifica externamente.
- Paso por referencia: el argumento puede modificarse externamente.
- Como se comportan los tipos primitivos vs las colecciones en cada lenguaje.

### 6.3 Alcance de variables (Scope)

- Alcance local: variable solo visible dentro de la funcion.
- Alcance global: variable visible en todo el programa.
- Regla LEGB en Python (Local, Enclosing, Global, Built-in).
- Por que evitar variables globales mutables.
- Closures: funciones que capturan variables del entorno circundante.

### 6.4 Retorno de valores

- Retorno simple vs retorno multiple (tuplas, structs, objetos).
- Retorno temprano (early return) como tecnica de simplificacion.
- Funciones que retornan otras funciones (higher-order functions).
- None/null como retorno: cuando usarlo y cuando no.

### 6.5 Recursion

- Que es la recursion: una funcion que se llama a si misma.
- Elementos de una funcion recursiva: caso base y caso recursivo.
- Call stack y profundidad de recursion.
- Recursion vs iteracion: cuando una es mejor que la otra.
- Recursion de cola (tail recursion) y optimizacion.
- Ejemplos clasicos: factorial, Fibonacci, torres de Hanoi.
- Riesgo de desbordamiento de pila (stack overflow).

### 6.6 Funciones de orden superior y funciones lambda

- Funciones como ciudadanos de primera clase.
- Pasar funciones como argumentos: callbacks.
- Retornar funciones: fabricas de funciones.
- Funciones anonimas (lambda): uso apropiado y limitaciones.
- Map, filter, reduce: transformaciones funcionales sobre colecciones.

### 6.7 Principios de diseno de funciones

- Principio de responsabilidad unica (SRP) aplicado a funciones.
- Funciones puras: misma entrada, misma salida, sin efectos secundarios.
- Tamanio ideal de una funcion: si no cabe en pantalla, probablemente debe dividirse.
- Evitar duplicacion de logica (DRY: Don't Repeat Yourself).
- Modularizacion: organizacion de funciones relacionadas en modulos o archivos.

---

## Ejercicios recomendados

### Ejercicio 6.1 - Refactorizacion
Toma el siguiente codigo monolitico (un bloque de 40 lineas sin funciones) y refactorizalo en funciones con responsabilidad unica. El codigo calcula estadisticas (promedio, mediana, moda, desviacion estandar) de una lista de numeros.

### Ejercicio 6.2 - Paso por referencia vs valor
Escribe ejemplos que demuestren el comportamiento de paso por valor y por referencia en el lenguaje que uses. Incluye un caso donde modificar una lista dentro de una funcion afecta al llamador, y uno donde no lo afecta.

### Ejercicio 6.3 - Recursion: Torres de Hanoi
Implementa la solucion recursiva al problema de las Torres de Hanoi para N discos. Imprime cada movimiento. Analiza cuantos movimientos se realizan para N = 3, 4, 5 y deduce la formula general.

### Ejercicio 6.4 - Decorador simple
Implementa un decorador (o funcion de orden superior equivalente) que mida el tiempo de ejecucion de cualquier funcion que reciba como argumento. Aplícalo a al menos dos funciones diferentes.

### Ejercicio 6.5 - Generador de validadores
Escribe una funcion `crear_validador(minimo, maximo)` que retorne una funcion validadora. La funcion retornada debe recibir un numero y devolver True si esta en el rango [minimo, maximo]. Usa este patron para crear validadores de edad, temperatura y calificacion.

### Ejercicio 6.6 - Memoizacion manual
Implementa la funcion de Fibonacci de forma recursiva pero con memoizacion: guarda los resultados ya calculados en un diccionario para evitar recalculos. Compara el tiempo de ejecucion con la version sin memoizacion para N = 35.

---

## Estructura de archivos sugerida

```
06-funciones-y-modularidad/
├── README.md
├── teoria/
│   ├── 01-anatomia-de-funciones.md
│   ├── 02-parametros-y-alcance.md
│   ├── 03-recursion.md
│   ├── 04-funciones-orden-superior.md
│   └── 05-principios-de-diseno.md
├── ejemplos/
│   ├── funciones_basicas.py
│   ├── scope_y_closures.py
│   ├── recursion_ejemplos.py
│   ├── funciones_lambda.py
│   └── map_filter_reduce.py
├── ejercicios/
│   ├── codigo_a_refactorizar.py
│   ├── enunciados.md
│   └── soluciones/
│       ├── ejercicio-01-refactor.py
│       ├── ejercicio-03-hanoi.py
│       ├── ejercicio-04-decorador.py
│       ├── ejercicio-05-validadores.py
│       └── ejercicio-06-memoizacion.py
└── recursos.md
```

---

## Notas de documentacion

El `README.md` de este modulo debe incluir:

- Una seccion "Caracteristicas de una buena funcion" con lista de criterios concretos y verificables.
- Un ejemplo de funcion mal disenada vs bien disenada (mismo proposito, diferente calidad).
- Una tabla comparativa entre recursion e iteracion: legibilidad, rendimiento, riesgo de stack overflow, casos de uso idoneos.
- Notas sobre cuando las funciones lambda son apropiadas y cuando son un abuso de la sintaxis.

---

## Antes de continuar al modulo 07

Verifica que puedes responder con confianza:

- [ ] Puedo disenar una funcion con responsabilidad unica para cualquier tarea descrita.
- [ ] Entiendo la diferencia entre paso por valor y por referencia en el lenguaje que uso.
- [ ] Puedo implementar cualquier algoritmo recursivo identificando claramente el caso base.
- [ ] Se cuando la recursion es una mejor opcion que la iteracion y vice versa.
- [ ] Puedo usar funciones de orden superior para simplificar transformaciones sobre colecciones.
