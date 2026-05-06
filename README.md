# Repositorio de Programacion: De Cero a Avanzado

> Un repositorio progresivo, modular y autodidacta para aprender programacion desde los conceptos mas basicos hasta temas avanzados de software profesional.

---

## Descripcion general

Este repositorio esta disenado para ser una guia de aprendizaje estructurada y progresiva. Cada modulo es independiente y contiene teoria, ejercicios practicos y ejemplos de codigo. Puede ser usado por:

- Personas sin experiencia previa que quieren aprender a programar.
- Estudiantes intermedios que buscan consolidar fundamentos.
- Autodidactas que necesitan una ruta de aprendizaje clara y ordenada.

El contenido esta organizado de forma que cada modulo construye sobre el anterior. Se recomienda seguir el orden numerado, aunque los modulos avanzados pueden consultarse de forma independiente.

---

## Como empezar

### 1. Clonar el repositorio

```bash
git clone https://github.com/tu-usuario/nombre-del-repo.git
cd nombre-del-repo
```

### 2. Elegir un punto de entrada

- Si eres principiante absoluto: comienza por `01-introduccion`.
- Si ya conoces los conceptos basicos: puedes iniciar desde `04-control-de-flujo` o `06-funciones-y-modularidad`.
- Si buscas consolidar OOP o algoritmos: ve directamente a `07-algoritmos-fundamentales` o `08-programacion-orientada-objetos`.

### 3. Leer el README de cada modulo

Cada carpeta contiene un `README.md` con:
- Descripcion del modulo.
- Objetivos de aprendizaje.
- Lista de temas y subtemas.
- Ejercicios propuestos.
- Estructura de archivos.

### 4. Practicar

Cada modulo incluye ejercicios con enunciados concretos. Se recomienda resolverlos antes de avanzar al siguiente modulo.

---

## Estructura de carpetas

```
/
├── README.md                          <- Este archivo
├── 01-introduccion/
├── 02-logica-fundamental/
├── 03-fundamentos-programacion/
├── 04-control-de-flujo/
├── 05-estructuras-datos-basicas/
├── 06-funciones-y-modularidad/
├── 07-algoritmos-fundamentales/
├── 08-programacion-orientada-objetos/
├── 09-estructuras-datos-avanzadas/
├── 10-resolucion-de-problemas/
├── 11-lenguajes/
│   ├── python/
│   ├── javascript/
│   ├── java/
│   ├── csharp/
│   ├── go/
│   └── sql/
├── 12-buenas-practicas/
├── 13-proyectos-finales/
└── 14-aprender-markdown/
```

---

## Indice de modulos

| # | Modulo | Nivel | Descripcion breve |
|---|--------|-------|-------------------|
| 01 | Introduccion a la programacion | Basico | Conceptos esenciales, algoritmos y pensamiento computacional |
| 02 | Logica fundamental | Basico | Logica booleana, tablas de verdad, diagramas de flujo |
| 03 | Fundamentos de programacion | Basico | Variables, tipos de datos, operadores |
| 04 | Control de flujo | Basico-Intermedio | Condicionales, bucles, iteracion |
| 05 | Estructuras de datos basicas | Intermedio | Arrays, listas, pilas, colas |
| 06 | Funciones y modularidad | Intermedio | Funciones, parametros, alcance, recursion |
| 07 | Algoritmos fundamentales | Intermedio | Busqueda, ordenamiento, complejidad |
| 08 | Programacion orientada a objetos | Intermedio-Avanzado | Clases, herencia, polimorfismo, SOLID |
| 09 | Estructuras de datos avanzadas | Avanzado | Arboles, grafos, hash maps, heaps |
| 10 | Resolucion de problemas | Avanzado | Estrategias, patrones, practica estructurada |
| 11 | Introduccion a lenguajes | Variable | Python, JavaScript, Java, C#, Go, SQL |
| 12 | Buenas practicas y herramientas | Intermedio-Avanzado | Git, testing, debugging, codigo limpio |
| 13 | Proyectos finales | Avanzado | Proyectos integradores por nivel |
| 14 | Aprender Markdown | Basico | Sintaxis, buenas practicas, README profesional |

---

## Rutas de aprendizaje sugeridas

### Ruta principiante (0 a 3 meses)
```
01 -> 02 -> 03 -> 04 -> 14 -> 05 -> 06
```

### Ruta intermedia (3 a 6 meses)
```
06 -> 07 -> 08 -> 11 (Python o JavaScript) -> 12
```

### Ruta avanzada (6 a 12 meses)
```
09 -> 10 -> 11 (lenguajes adicionales) -> 12 -> 13
```

---

## Como contribuir

1. Haz un fork del repositorio.
2. Crea una rama con el nombre del cambio: `git checkout -b feat/nuevo-ejercicio-modulo-05`.
3. Realiza los cambios respetando la estructura de carpetas y el formato de documentacion establecido.
4. Abre un Pull Request con una descripcion clara de los cambios y el modulo afectado.
5. Asegurate de que el README del modulo se actualice si agregas contenido nuevo.

### Convenciones de commits

```
feat: agrega ejercicio de ordenamiento burbuja en modulo 07
fix: corrige ejemplo de herencia en modulo 08
docs: mejora descripcion de objetivos en modulo 03
refactor: reorganiza estructura de carpetas en modulo 11/python
```

---

## Licencia

Este proyecto esta disponible bajo la licencia **MIT**.
Puedes usar, modificar y distribuir el contenido con la condicion de mantener la atribucion original.

```
MIT License - Copyright (c) 2024
```

---

## Notas finales

- Todo el contenido esta en espanol para maximizar el acceso a la comunidad hispanohablante.
- Los ejemplos de codigo intentan ser neutrales en cuanto al lenguaje cuando es posible.
- Se recomienda tomar notas propias y resolver los ejercicios sin ver la solucion primero.
- La practica constante supera la lectura pasiva: prioriza escribir codigo.
