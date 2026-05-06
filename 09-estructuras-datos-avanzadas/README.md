# Modulo 09 - Estructuras de Datos Avanzadas

**Nivel:** Avanzado  
**Duracion estimada:** 3 a 4 semanas  
**Prerequisitos:** Modulos 01 al 08

---

## Descripcion

Este modulo cubre estructuras de datos no lineales y especializadas: arboles, grafos, tablas hash y heaps. Estas estructuras son fundamentales en sistemas de produccion, bases de datos, motores de busqueda, redes y algoritmos de optimizacion. El enfoque esta en la implementacion, el analisis de complejidad y la aplicacion en problemas reales.

---

## Objetivos de aprendizaje

Al finalizar este modulo, el estudiante sera capaz de:

- Implementar y recorrer arboles binarios, arboles de busqueda binaria (BST) y arboles AVL.
- Representar grafos con listas de adyacencia y matrices, e implementar BFS y DFS.
- Entender el funcionamiento de las tablas hash y manejar colisiones.
- Implementar un heap y usarlo para construir una cola de prioridad.
- Elegir la estructura de datos correcta en funcion del problema y las operaciones requeridas.

---

## Contenido

### 9.1 Arboles

- Terminologia: raiz, nodo, hoja, padre, hijo, altura, profundidad, nivel.
- Arbol binario: cada nodo tiene como maximo dos hijos.
- Recorridos de arbol binario: preorden, inorden y postorden (DFS).
- Recorrido por niveles (BFS con cola).
- Arbol de Busqueda Binaria (BST): invariante de ordenamiento.
- Operaciones en BST: insercion, busqueda, eliminacion.
- Complejidad de operaciones en BST: O(h) donde h es la altura.
- Arboles degenerados: el peor caso de un BST.

### 9.2 Arboles balanceados

- Por que es necesario el balanceo: altura garantizada O(log n).
- Arbol AVL: factor de balanceo, rotaciones simples y dobles.
- Arbol Rojo-Negro: propiedades y aplicaciones (usado en la mayoria de lenguajes).
- Arbol B y B+: estructuras para almacenamiento en disco y bases de datos.
- Introduccion a los tries: arboles de prefijos para busqueda de cadenas.

### 9.3 Grafos

- Definicion: vertices (nodos) y aristas (edges).
- Grafos dirigidos vs no dirigidos.
- Grafos ponderados: aristas con peso.
- Representacion: lista de adyacencia y matriz de adyacencia.
- Comparacion de representaciones: densidad, complejidad de operaciones.
- Conceptos: grado, camino, ciclo, componente conexa, grafo aciclico dirigido (DAG).

### 9.4 Algoritmos sobre grafos

- BFS (Breadth-First Search): recorrido en amplitud, camino mas corto en grafos no ponderados.
- DFS (Depth-First Search): recorrido en profundidad, deteccion de ciclos.
- Algoritmo de Dijkstra: camino mas corto en grafos ponderados sin pesos negativos.
- Algoritmo de Bellman-Ford: camino mas corto con pesos negativos.
- Ordenamiento topologico: ordenar tareas con dependencias.
- Algoritmo de Kruskal y Prim: arbol de expansion minima (MST).

### 9.5 Tablas hash (Hash Maps)

- Funcion hash: transformar una clave en un indice.
- Propiedades de una buena funcion hash: distribucion uniforme, rapidez, determinismo.
- Colisiones y metodos de resolucion: encadenamiento y sondeo lineal/cuadratico.
- Factor de carga y rehashing.
- Complejidad: O(1) promedio para insercion, busqueda y eliminacion.
- Tablas hash en la libreria estandar: dict en Python, HashMap en Java.
- Casos de uso: conteo de frecuencias, indices invertidos, cache.

### 9.6 Heaps y colas de prioridad

- Definicion de heap: arbol binario casi completo con propiedad de heap.
- Max-heap y min-heap.
- Operaciones: insertar (heapify up), extraer raiz (heapify down).
- Representacion de heap en arreglo: formulas para padre e hijos.
- Heap Sort: ordenamiento usando heap.
- Cola de prioridad: implementacion basada en heap.
- Casos de uso: algoritmo de Dijkstra, procesamiento de tareas por prioridad.

---

## Ejercicios recomendados

### Ejercicio 9.1 - BST completo
Implementa un Arbol de Busqueda Binaria con las operaciones: insertar, buscar, eliminar, minimo, maximo, sucesor inorden y los tres recorridos DFS. Dibuja el arbol resultante de insertar: 50, 30, 70, 20, 40, 60, 80.

### Ejercicio 9.2 - Verificacion de BST
Escribe una funcion que verifique si un arbol binario es un BST valido. Considera el caso donde un valor igual puede ir en el hijo derecho o izquierdo segun la convencion elegida.

### Ejercicio 9.3 - BFS y DFS en grafos
Dado un grafo representado como lista de adyacencia, implementa BFS y DFS. Usando BFS, encuentra el camino mas corto (en numero de aristas) entre dos nodos. Demuestra con el siguiente grafo:
```
A - B - C
|   |
D - E
```

### Ejercicio 9.4 - Dijkstra
Implementa el algoritmo de Dijkstra para encontrar el camino mas corto desde un origen hasta todos los demas nodos. Pruebalo con un grafo de ciudades con distancias en km.

### Ejercicio 9.5 - Hash Map desde cero
Implementa una tabla hash con encadenamiento para manejar colisiones. Incluye las operaciones put, get, delete y un metodo que muestre el factor de carga actual. Implementa rehashing cuando el factor de carga supere 0.75.

### Ejercicio 9.6 - K elementos mas grandes
Dado un arreglo de N numeros, encuentra los K elementos mas grandes usando un min-heap de tamanio K. Analiza por que este enfoque es O(n log k) y cuando es mejor que ordenar todo el arreglo.

---

## Estructura de archivos sugerida

```
09-estructuras-datos-avanzadas/
├── README.md
├── teoria/
│   ├── 01-arboles-binarios.md
│   ├── 02-bst-y-balanceo.md
│   ├── 03-grafos-representacion.md
│   ├── 04-algoritmos-grafos.md
│   ├── 05-tablas-hash.md
│   └── 06-heaps-y-prioridad.md
├── implementaciones/
│   ├── arbol_binario.py
│   ├── bst.py
│   ├── grafo.py
│   ├── bfs_dfs.py
│   ├── dijkstra.py
│   ├── hash_map.py
│   └── heap.py
├── ejercicios/
│   ├── enunciados.md
│   └── soluciones/
│       ├── ejercicio-01-bst.py
│       ├── ejercicio-03-bfs-dfs.py
│       ├── ejercicio-04-dijkstra.py
│       ├── ejercicio-05-hashmap.py
│       └── ejercicio-06-k-elementos.py
└── recursos.md
```

---

## Notas de documentacion

El `README.md` de este modulo debe incluir:

- Diagramas ASCII de cada estructura: arbol, grafo, representacion de heap en arreglo, tabla hash con encadenamiento.
- Tabla comparativa de estructuras avanzadas: operacion, complejidad promedio, complejidad peor caso, uso tipico.
- Una seccion "En produccion" que mencione donde aparecen estas estructuras en sistemas reales: indices de bases de datos (arboles B+), motores de busqueda (tries), scheduling de procesos (heaps), redes sociales (grafos).

---

## Antes de continuar al modulo 10

Verifica que puedes responder con confianza:

- [ ] Implemento un BST con insercion, eliminacion y los tres recorridos DFS.
- [ ] Explico por que un BST degenerado tiene complejidad O(n) y como el balanceo lo corrige.
- [ ] Implemento BFS y DFS sobre un grafo y se en que casos aplicar cada uno.
- [ ] Entiendo como funciona el rehashing en una tabla hash y cuando es necesario.
- [ ] Uso un heap para implementar una cola de prioridad.
