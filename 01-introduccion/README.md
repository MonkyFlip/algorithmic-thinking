# Modulo 01 - Introduccion a la Programacion

**Nivel:** Basico  
**Duracion estimada:** 1 a 2 semanas  
**Prerequisitos:** Ninguno

---

## Descripcion

Este modulo introduce los conceptos fundamentales del pensamiento computacional y la programacion. No se asume ningun conocimiento previo. El objetivo es que el estudiante entienda que es un programa, como piensa una computadora y como se descompone un problema en instrucciones ejecutables.

---

## Objetivos de aprendizaje

Al finalizar este modulo, el estudiante sera capaz de:

- Explicar que es un algoritmo y para que sirve.
- Identificar las partes de un programa basico.
- Representar soluciones a problemas mediante pseudocodigo y diagramas de flujo.
- Diferenciar entre hardware y software, y entre lenguajes de alto y bajo nivel.
- Entender el ciclo de desarrollo de un programa: editar, compilar/interpretar, ejecutar.

---

## Contenido

### 1.1 Que es la programacion

- Definicion de programa, instruccion y algoritmo.
- Diferencia entre programar y codificar.
- Ejemplos de algoritmos en la vida cotidiana (receta de cocina, instrucciones de ensamblaje).

### 1.2 Como piensa una computadora

- Representacion binaria: bits y bytes.
- Concepto de memoria, procesador y entrada/salida.
- Como se ejecuta una instruccion (ciclo fetch-decode-execute).

### 1.3 Lenguajes de programacion

- Lenguajes de bajo nivel vs alto nivel.
- Lenguajes compilados vs interpretados.
- Ejemplos representativos: C (compilado), Python (interpretado), Java (compilado a bytecode).

### 1.4 Pseudocodigo

- Reglas para escribir pseudocodigo legible.
- Estructuras basicas: secuencia, decision, repeticion.
- Ejemplos de algoritmos escritos en pseudocodigo.

### 1.5 Diagramas de flujo

- Simbolos estandar: inicio/fin, proceso, decision, entrada/salida.
- Como diagramar un algoritmo simple.
- Herramientas recomendadas: draw.io, Lucidchart, papel y lapiz.

### 1.6 Ciclo de desarrollo

- Fase de analisis del problema.
- Diseno de la solucion.
- Implementacion (codificacion).
- Prueba y depuracion.
- Mantenimiento.

---

## Ejercicios recomendados

### Ejercicio 1.1 - Algoritmo cotidiano
Escribe en pseudocodigo el algoritmo para preparar una taza de te. Identifica al menos una decision (si/no) y una repeticion.

### Ejercicio 1.2 - Diagrama de flujo
Dibuja el diagrama de flujo del siguiente algoritmo: dado un numero, determinar si es par o impar e imprimir el resultado.

### Ejercicio 1.3 - Clasificacion de lenguajes
Investiga los siguientes lenguajes y clasificalos en: compilado, interpretado o hibrido. Justifica tu respuesta.
- Python, C++, Java, JavaScript, Rust, Ruby.

### Ejercicio 1.4 - Identificar instrucciones
Dado el siguiente pseudocodigo, identifica cuantas instrucciones de secuencia, cuantas de decision y cuantas de repeticion hay:

```
INICIO
  LEER numero
  SI numero > 0 ENTONCES
    MIENTRAS numero > 0 HACER
      ESCRIBIR numero
      numero = numero - 1
    FIN MIENTRAS
  SINO
    ESCRIBIR "El numero no es positivo"
  FIN SI
FIN
```

### Ejercicio 1.5 - Diseno de algoritmo
Diseña el algoritmo (en pseudocodigo) para calcular el promedio de tres calificaciones y determinar si el estudiante aprobo (promedio mayor o igual a 60).

---

## Estructura de archivos sugerida

```
01-introduccion/
├── README.md                    <- Este archivo
├── teoria/
│   ├── 01-que-es-programar.md
│   ├── 02-como-piensa-computadora.md
│   ├── 03-lenguajes.md
│   ├── 04-pseudocodigo.md
│   └── 05-diagramas-flujo.md
├── ejercicios/
│   ├── enunciados.md
│   └── soluciones/
│       ├── ejercicio-01.md
│       ├── ejercicio-02.md
│       └── ejercicio-03.md
├── diagramas/
│   ├── diagrama-par-impar.png
│   └── diagrama-promedio.png
└── recursos.md
```

---

## Notas de documentacion

El `README.md` de este modulo debe incluir:

- Una introduccion motivacional de no mas de tres oraciones (para que sirve lo que se va a aprender).
- Los objetivos expresados como habilidades concretas (no como temas).
- Una seccion de "antes de continuar" con criterios minimos de comprension que el estudiante debe verificar antes de pasar al siguiente modulo.
- Referencias a recursos externos gratuitos (libros, videos, articulos).

El archivo `recursos.md` debe listar:
- Al menos dos libros clasicos recomendados (por ejemplo: "Introduccion a la Computacion" de Dale y Lewis).
- Dos o tres plataformas interactivas para practicar pseudocodigo (PseInt, Flowgorithm).
- Un enlace a la norma ISO para simbolos de diagramas de flujo si se quiere profundizar.

---

## Antes de continuar al modulo 02

Verifica que puedes responder con confianza:

- [ ] Puedo explicar que es un algoritmo con mis propias palabras.
- [ ] Puedo escribir pseudocodigo con estructura basica (secuencia, decision, repeticion).
- [ ] Puedo dibujar un diagrama de flujo simple.
- [ ] Entiendo la diferencia entre lenguaje compilado e interpretado.
- [ ] Identifique al menos un lenguaje de cada tipo.
