# Modulo 10 - Resolucion de Problemas

**Nivel:** Avanzado  
**Duracion estimada:** 4 semanas (continuo)  
**Prerequisitos:** Modulos 01 al 09

---

## Descripcion

La resolucion de problemas es la habilidad central de un programador. Este modulo proporciona un marco metodologico para abordar problemas desconocidos de forma sistematica, cubre estrategias y patrones reconocibles, y ofrece practica estructurada a traves de problemas clasicos de entrevistas tecnicas y competencias de programacion.

---

## Objetivos de aprendizaje

Al finalizar este modulo, el estudiante sera capaz de:

- Aplicar un proceso sistematico de cuatro fases para resolver cualquier problema de programacion.
- Reconocer patrones comunes de problemas y mapearlos a tecnicas conocidas.
- Resolver problemas con ventana deslizante, dos punteros y backtracking.
- Disenar soluciones optimas partiendo de una solucion ingenua y mejorándola iterativamente.
- Comunicar su proceso de pensamiento mientras resuelve un problema (crucial para entrevistas).

---

## Contenido

### 10.1 Marco metodologico de resolucion

- Fase 1 - Entender el problema: leer lento, identificar entradas, salidas y restricciones.
- Fase 2 - Explorar ejemplos: casos normales, casos extremos (edge cases), casos vacios.
- Fase 3 - Disenar la solucion: pensar en voz alta, comenzar con fuerza bruta.
- Fase 4 - Implementar y verificar: escribir codigo limpio y probar con los ejemplos.
- La regla de no escribir codigo hasta entender el problema completamente.
- Como identificar casos extremos: coleccion vacia, un elemento, todos iguales, enteros negativos, null.

### 10.2 Patron: Ventana deslizante (Sliding Window)

- Aplicacion: problemas sobre subarreglos o subcadenas contiguas.
- Ventana de tamanio fijo: suma maxima de K elementos consecutivos.
- Ventana de tamanio variable: subcadena mas larga sin caracteres repetidos.
- Reconocimiento del patron: "subcadena/subarreglo contiguo que cumple X condicion".

### 10.3 Patron: Dos punteros (Two Pointers)

- Aplicacion: problemas sobre arreglos o listas ordenadas.
- Punteros en extremos opuestos: par con suma objetivo, contenedor con mas agua.
- Punteros en la misma direccion: eliminar duplicados, particionar arreglo.
- Reconocimiento del patron: arreglo ordenado, buscar par/tripla con propiedad.

### 10.4 Patron: Busqueda binaria generalizada

- Aplicacion mas alla de buscar un elemento: buscar en el espacio de respuestas.
- Minimizar/maximizar con condicion monotona.
- Ejemplos: capacidad minima de envio, comer naranjas en D dias.

### 10.5 Patron: Backtracking

- Estructura general del backtracking: elegir, explorar, deshacer.
- Poda (pruning): descartar ramas invalidas temprano.
- Problemas clasicos: N reinas, sudoku, permutaciones, subconjuntos.
- Complejidad: generalmente exponencial, la poda reduce el tiempo real.

### 10.6 Patron: Programacion dinamica aplicada

- Como identificar que un problema admite DP: subproblemas solapados + subestructura optima.
- Disenar la tabla DP: que representa cada celda.
- Transicion entre estados: la ecuacion de recurrencia.
- Problemas clasicos: LCS (subsecuencia comun mas larga), LIS (subsecuencia creciente mas larga), edicion de distancia, problema de la mochila.

### 10.7 Practica estructurada

- Como usar plataformas de practica: LeetCode, HackerRank, Codeforces.
- Plan de practica semanal: cuantos problemas, de que dificultad, como revisar las soluciones.
- Como revisar soluciones ajenas sin spoilerear el aprendizaje.
- Llevar un diario de problemas: fecha, enunciado, enfoque, complejidad, aprendizaje.

---

## Ejercicios recomendados

### Ejercicio 10.1 - Suma de dos numeros
Dado un arreglo de enteros y un objetivo, encuentra los indices de los dos numeros que suman el objetivo. Implementa: a) fuerza bruta O(n^2), b) con tabla hash O(n), c) con dos punteros en arreglo ordenado O(n log n). Compara.

### Ejercicio 10.2 - Ventana deslizante variable
Encuentra la longitud de la subcadena mas larga sin caracteres repetidos en una cadena dada. Ejemplo: "abcabcbb" -> 3 ("abc"). Usa ventana deslizante con un mapa de frecuencias.

### Ejercicio 10.3 - N Reinas
Implementa la solucion al problema de las N Reinas usando backtracking. Para N=8, cuenta cuantas soluciones validas existen. Agrega poda basada en ataques diagonales.

### Ejercicio 10.4 - Edicion de distancia (Levenshtein)
Implementa el algoritmo de distancia de edicion: dado dos palabras, encuentra el numero minimo de operaciones (insercion, eliminacion, sustitucion) para transformar una en la otra. Usa DP tabulado.

### Ejercicio 10.5 - Reorganizar cadena
Dada una cadena, reorganiza los caracteres para que no haya dos caracteres iguales adyacentes. Si es imposible, retorna cadena vacia. Ejemplo: "aab" -> "aba". Usa un heap de maxima frecuencia.

### Ejercicio 10.6 - Diario de problemas
Resuelve 10 problemas de nivel facil/medio en LeetCode durante dos semanas. Para cada problema documenta en `diario.md`: el enunciado resumido, el patron reconocido, la solucion con complejidad y el aprendizaje principal.

---

## Estructura de archivos sugerida

```
10-resolucion-de-problemas/
├── README.md
├── teoria/
│   ├── 01-marco-metodologico.md
│   ├── 02-patron-ventana-deslizante.md
│   ├── 03-patron-dos-punteros.md
│   ├── 04-patron-backtracking.md
│   └── 05-patron-dp-aplicada.md
├── patrones/
│   ├── sliding_window.py
│   ├── two_pointers.py
│   ├── backtracking.py
│   └── dp_clasicos.py
├── ejercicios/
│   ├── enunciados.md
│   └── soluciones/
│       ├── ejercicio-01-dos-sumas.py
│       ├── ejercicio-02-subcadena.py
│       ├── ejercicio-03-n-reinas.py
│       ├── ejercicio-04-edicion-distancia.py
│       └── ejercicio-05-reorganizar.py
├── diario.md
└── recursos.md
```

---

## Notas de documentacion

El `README.md` de este modulo debe incluir:

- El marco metodologico en formato de lista de verificacion que el estudiante puede seguir para cada problema nuevo.
- Una tabla de patrones con: nombre del patron, cuando reconocerlo (senales clave), estructura de solucion tipica y ejemplo de problema canonico.
- El archivo `diario.md` debe ser una plantilla que el estudiante complete con sus propios problemas resueltos.
- En `recursos.md`: lista de los 20 problemas mas recomendados por patron para comenzar la practica.

---

## Antes de continuar al modulo 11

Verifica que puedes responder con confianza:

- [ ] Aplico el marco de cuatro fases antes de escribir cualquier linea de codigo.
- [ ] Reconozco los patrones de ventana deslizante y dos punteros al leer un enunciado.
- [ ] Implemento backtracking con poda para problemas de combinatoria.
- [ ] Diseño la tabla DP y la ecuacion de recurrencia para problemas clasicos.
- [ ] Llevo un diario de problemas con al menos 10 entradas documentadas.
