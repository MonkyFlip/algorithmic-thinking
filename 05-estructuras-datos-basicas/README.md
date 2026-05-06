# Modulo 05 - Estructuras de Datos Basicas

**Nivel:** Intermedio  
**Duracion estimada:** 2 a 3 semanas  
**Prerequisitos:** Modulos 01 al 04

---

## Descripcion

Las estructuras de datos son formas organizadas de almacenar y acceder a colecciones de datos. Este modulo cubre las estructuras mas fundamentales: arreglos, listas enlazadas, pilas y colas. Comprender estas estructuras es esencial porque son la base de casi todo el software y porque muchos algoritmos dependen directamente de ellas.

---

## Objetivos de aprendizaje

Al finalizar este modulo, el estudiante sera capaz de:

- Declarar, inicializar y manipular arreglos unidimensionales y multidimensionales.
- Implementar una lista enlazada simple con sus operaciones basicas.
- Implementar y usar una pila (stack) con operaciones push, pop y peek.
- Implementar y usar una cola (queue) con operaciones enqueue y dequeue.
- Elegir la estructura de datos adecuada segun el caso de uso.
- Analizar la complejidad temporal de las operaciones basicas de cada estructura.

---

## Contenido

### 5.1 Arreglos (Arrays)

- Definicion y caracteristicas: tipo homogeneo, tamanio fijo, acceso O(1).
- Declaracion e inicializacion.
- Acceso por indice: lectura y escritura.
- Recorrido con bucles.
- Arreglos multidimensionales: matrices y su representacion en memoria.
- Operaciones comunes: busqueda lineal, insercion al final, eliminacion.
- Limitaciones: tamanio fijo, insercion/eliminacion costosa en el medio.

### 5.2 Listas dinamicas

- Diferencia entre arreglo y lista dinamica.
- Listas en lenguajes modernos (Python list, Java ArrayList).
- Operaciones: agregar, insertar en posicion, eliminar, buscar.
- Complejidad de operaciones: amortized O(1) para agregar al final, O(n) para insertar en el medio.

### 5.3 Listas enlazadas (Linked Lists)

- Concepto de nodo: dato + puntero al siguiente.
- Lista enlazada simple: estructura, ventajas y desventajas.
- Operaciones: insertar al inicio, insertar al final, eliminar, buscar, recorrer.
- Lista doblemente enlazada: puntero previo y siguiente.
- Lista circular: el ultimo nodo apunta al primero.
- Comparacion con arreglos: cuando usar cada una.

### 5.4 Pilas (Stacks)

- Concepto LIFO: Last In, First Out.
- Operaciones: push (agregar), pop (quitar), peek (ver tope), isEmpty.
- Implementacion con arreglo e implementacion con lista enlazada.
- Casos de uso clasicos: historial de navegacion, deshacer/rehacer, llamadas a funciones (call stack), validacion de parentesis.

### 5.5 Colas (Queues)

- Concepto FIFO: First In, First Out.
- Operaciones: enqueue (encolar), dequeue (desencolar), front, isEmpty.
- Implementacion con arreglo circular e implementacion con lista enlazada.
- Cola de doble extremo (Deque): insercion y eliminacion en ambos extremos.
- Casos de uso: procesamiento de tareas, sistemas de impresion, BFS en grafos.

### 5.6 Comparativa de estructuras

- Tabla comparativa de complejidad temporal: acceso, busqueda, insercion, eliminacion.
- Criterios para elegir la estructura correcta.
- Impacto en la memoria: arreglo contiguo vs nodos enlazados.

---

## Ejercicios recomendados

### Ejercicio 5.1 - Operaciones con arreglos
Dado un arreglo de N numeros enteros:
- Encuentra el valor maximo y el minimo.
- Calcula el promedio.
- Invierte el arreglo sin usar una copia.
- Elimina los duplicados (sin usar estructuras de la libreria estandar).

### Ejercicio 5.2 - Matriz identidad
Escribe una funcion que reciba un entero N y genere la matriz identidad de N x N. Luego multiplica dos matrices 3x3 dadas por el usuario.

### Ejercicio 5.3 - Lista enlazada desde cero
Implementa una clase `ListaEnlazada` con los metodos: `insertar_inicio`, `insertar_final`, `eliminar_por_valor`, `buscar` e `imprimir`. No uses estructuras de la libreria estandar.

### Ejercicio 5.4 - Validacion de parentesis
Usa una pila para verificar si una cadena de caracteres tiene los parentesis, corchetes y llaves correctamente balanceados. Ejemplo: `{[()]}` es valido, `{[(])}` no lo es.

### Ejercicio 5.5 - Cola de atencion al cliente
Simula un sistema de cola de atencion al cliente donde se pueden agregar clientes, atender al siguiente en la cola e imprimir cuantos clientes estan esperando.

### Ejercicio 5.6 - Implementacion de pila con maximo
Implementa una pila que, ademas de push y pop, soporte la operacion `obtener_maximo` en tiempo O(1). Pista: usa una segunda pila auxiliar.

---

## Estructura de archivos sugerida

```
05-estructuras-datos-basicas/
├── README.md
├── teoria/
│   ├── 01-arreglos.md
│   ├── 02-listas-dinamicas.md
│   ├── 03-listas-enlazadas.md
│   ├── 04-pilas.md
│   ├── 05-colas.md
│   └── 06-comparativa.md
├── implementaciones/
│   ├── arreglos.py
│   ├── lista_enlazada.py
│   ├── pila.py
│   └── cola.py
├── ejercicios/
│   ├── enunciados.md
│   └── soluciones/
│       ├── ejercicio-01-arreglos.py
│       ├── ejercicio-03-lista-enlazada.py
│       ├── ejercicio-04-parentesis.py
│       ├── ejercicio-05-cola-atencion.py
│       └── ejercicio-06-pila-maximo.py
└── recursos.md
```

---

## Notas de documentacion

El `README.md` de este modulo debe incluir:

- Una tabla comparativa de complejidad Big-O para cada estructura: Array, Lista enlazada, Pila, Cola, con columnas para acceso, busqueda, insercion y eliminacion.
- Diagramas ASCII o imagenes que muestren visualmente la estructura de cada tipo (nodos, punteros, tope de pila, frente/final de cola).
- Una seccion "En la practica" que mencione donde aparece cada estructura en sistemas reales (call stack del SO, cola de mensajes en microservicios, etc.).
- Las implementaciones deben incluir docstrings con descripcion, parametros y complejidad de cada metodo.

---

## Antes de continuar al modulo 06

Verifica que puedes responder con confianza:

- [ ] Puedo implementar una lista enlazada simple desde cero sin ayuda.
- [ ] Entiendo la diferencia entre LIFO y FIFO y un caso de uso real para cada uno.
- [ ] Puedo explicar por que insertar en el medio de un arreglo es O(n).
- [ ] Elijo entre arreglo y lista enlazada segun el patron de acceso y modificacion.
- [ ] Implemento una pila para validar expresiones con parentesis balanceados.
