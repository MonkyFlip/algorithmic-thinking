# Modulo 07 - Algoritmos Fundamentales

**Nivel:** Intermedio  
**Duracion estimada:** 3 semanas  
**Prerequisitos:** Modulos 01 al 06

---

## Descripcion

Un algoritmo es un conjunto finito de pasos que resuelve un problema de forma sistematica. Este modulo cubre los algoritmos clasicos de busqueda y ordenamiento, la notacion Big-O para analizar eficiencia, y las tecnicas de diseno algoritmico mas importantes. Es el modulo donde el pensamiento computacional se vuelve riguroso y medible.

---

## Objetivos de aprendizaje

Al finalizar este modulo, el estudiante sera capaz de:

- Analizar la complejidad temporal y espacial de un algoritmo usando notacion Big-O.
- Implementar y comparar algoritmos de busqueda: lineal y binaria.
- Implementar y comparar algoritmos de ordenamiento clasicos.
- Aplicar las tecnicas de diseno: divide y venceras, programacion dinamica y algoritmos voraces.
- Elegir el algoritmo mas adecuado segun el tamano del problema y las restricciones.

---

## Contenido

### 7.1 Notacion Big-O y analisis de complejidad

- Que mide Big-O: comportamiento asintotico.
- Clases comunes: O(1), O(log n), O(n), O(n log n), O(n^2), O(2^n), O(n!).
- Como calcular la complejidad de un bloque de codigo.
- Complejidad temporal vs complejidad espacial.
- Mejor caso, peor caso y caso promedio.
- Reglas para simplificar expresiones Big-O.

### 7.2 Algoritmos de busqueda

- Busqueda lineal: O(n), aplicable a cualquier coleccion.
- Busqueda binaria: O(log n), requiere coleccion ordenada.
- Implementacion iterativa y recursiva de busqueda binaria.
- Variantes: buscar primer/ultimo elemento igual, buscar en matriz ordenada.

### 7.3 Algoritmos de ordenamiento basicos

- Bubble Sort: O(n^2), educativo, no se usa en produccion.
- Selection Sort: O(n^2), minimiza el numero de intercambios.
- Insertion Sort: O(n^2) peor caso, O(n) mejor caso, eficiente para listas casi ordenadas.
- Analisis comparativo: cuando cada uno es preferible.

### 7.4 Algoritmos de ordenamiento eficientes

- Merge Sort: O(n log n), divide y venceras, estable.
- Quick Sort: O(n log n) promedio, O(n^2) peor caso, in-place.
- Heap Sort: O(n log n), basado en estructura de heap.
- Counting Sort y Radix Sort: O(n) bajo condiciones especificas.
- Cuando usar el ordenamiento de la libreria estandar vs uno propio.

### 7.5 Tecnicas de diseno algoritmico

- Divide y venceras: dividir el problema en subproblemas similares.
- Programacion dinamica: almacenar resultados de subproblemas (memoizacion y tabulacion).
- Algoritmos voraces (greedy): tomar la decision localmente optima en cada paso.
- Backtracking: explorar todas las posibilidades descartando caminos invalidos.

### 7.6 Problemas clasicos

- Maximo subarray (algoritmo de Kadane): O(n).
- Problema de la mochila (knapsack) 0/1: programacion dinamica.
- Cambio de monedas (coin change): greedy y programacion dinamica.
- Problema del viajante (TSP): introduccion a NP-completo.

---

## Ejercicios recomendados

### Ejercicio 7.1 - Analisis Big-O
Calcula la complejidad temporal de cada uno de los siguientes fragmentos de codigo. Justifica cada respuesta:
- Un bucle simple que recorre un arreglo.
- Dos bucles anidados sobre el mismo arreglo.
- Un bucle que reduce el rango a la mitad en cada iteracion.
- Una funcion recursiva que se llama dos veces con n/2.

### Ejercicio 7.2 - Busqueda binaria
Implementa busqueda binaria de forma iterativa y recursiva. Luego implementa una variante que encuentre el indice del primer elemento igual al objetivo en un arreglo con duplicados.

### Ejercicio 7.3 - Implementa y compara ordenamientos
Implementa Bubble Sort, Insertion Sort y Merge Sort. Genera arreglos aleatorios de tamanio 100, 1000 y 10000 elementos. Mide el tiempo de ejecucion de cada algoritmo en cada caso. Documenta los resultados en una tabla.

### Ejercicio 7.4 - Merge Sort paso a paso
Implementa Merge Sort y agrega trazado de ejecucion: imprime el estado del arreglo en cada paso de la division y en cada paso de la fusion. Ejecuta con el arreglo `[5, 2, 8, 1, 9, 3]`.

### Ejercicio 7.5 - Programacion dinamica: Fibonacci tabulado
Implementa Fibonacci usando tabulacion (bottom-up) en lugar de recursion con memoizacion. Compara la complejidad temporal y espacial de ambos enfoques.

### Ejercicio 7.6 - Problema del cambio de monedas
Dado un conjunto de denominaciones de monedas y un monto objetivo, encuentra el numero minimo de monedas para completar el monto. Implementa la solucion greedy y la solucion con programacion dinamica. Identifica un caso donde greedy falla.

### Ejercicio 7.7 - Anagramas
Escribe una funcion que determine si dos cadenas son anagramas. Implementa al menos dos versiones con diferente complejidad y compara su rendimiento.

---

## Estructura de archivos sugerida

```
07-algoritmos-fundamentales/
├── README.md
├── teoria/
│   ├── 01-notacion-bigo.md
│   ├── 02-busqueda.md
│   ├── 03-ordenamiento-basico.md
│   ├── 04-ordenamiento-eficiente.md
│   └── 05-tecnicas-de-diseno.md
├── implementaciones/
│   ├── busqueda_lineal.py
│   ├── busqueda_binaria.py
│   ├── bubble_sort.py
│   ├── insertion_sort.py
│   ├── merge_sort.py
│   ├── quick_sort.py
│   └── programacion_dinamica.py
├── benchmarks/
│   ├── comparar_ordenamientos.py
│   └── resultados.md
├── ejercicios/
│   ├── enunciados.md
│   └── soluciones/
│       ├── ejercicio-01-bigo.md
│       ├── ejercicio-02-busqueda.py
│       ├── ejercicio-03-benchmark.py
│       ├── ejercicio-05-fibonacci-dp.py
│       └── ejercicio-06-monedas.py
└── recursos.md
```

---

## Notas de documentacion

El `README.md` de este modulo debe incluir:

- Una tabla visual de clases de complejidad con descripcion de su crecimiento y un ejemplo de algoritmo en cada clase.
- Un grafico ASCII o imagen que muestre el crecimiento de cada clase de complejidad.
- Una tabla comparativa de algoritmos de ordenamiento con: complejidad en mejor/peor/promedio caso, estabilidad, uso de memoria y cuando recomendarlos.
- Cada implementacion debe incluir docstring con complejidad temporal y espacial.

---

## Antes de continuar al modulo 08

Verifica que puedes responder con confianza:

- [ ] Puedo calcular la complejidad Big-O de cualquier fragmento de codigo que vea.
- [ ] Implemento busqueda binaria sin errores en el primer intento.
- [ ] Explico el funcionamiento de Merge Sort paso a paso sobre un arreglo de 6 elementos.
- [ ] Identifico si un problema puede resolverse con programacion dinamica o con greedy.
- [ ] Elijo el algoritmo de ordenamiento correcto segun las caracteristicas del problema.
