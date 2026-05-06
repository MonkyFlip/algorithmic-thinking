# Modulo 03 - Fundamentos de Programacion

**Nivel:** Basico  
**Duracion estimada:** 2 semanas  
**Prerequisitos:** Modulos 01 y 02

---

## Descripcion

Este modulo introduce los bloques constructivos de cualquier programa: variables, tipos de datos, operadores y expresiones. Es el primer modulo donde se escribe codigo real. Los ejemplos se presentan en pseudocodigo y en Python por su sintaxis legible, pero los conceptos son aplicables a cualquier lenguaje.

---

## Objetivos de aprendizaje

Al finalizar este modulo, el estudiante sera capaz de:

- Declarar y usar variables con tipos de datos apropiados.
- Distinguir entre tipos primitivos y tipos compuestos.
- Usar operadores aritmeticos, relacionales y logicos en expresiones.
- Leer entrada del usuario y mostrar salida en pantalla.
- Identificar errores de tipo (type errors) y conversion entre tipos.
- Comprender el concepto de mutabilidad e inmutabilidad.

---

## Contenido

### 3.1 Variables y constantes

- Que es una variable: nombre, tipo, valor y direccion de memoria.
- Reglas de nomenclatura (naming conventions): snake_case, camelCase, PascalCase.
- Diferencia entre variable y constante.
- Declaracion, asignacion e inicializacion.
- Variables no inicializadas y su peligro.

### 3.2 Tipos de datos primitivos

- Enteros (int): rango, desbordamiento, representacion en memoria.
- Punto flotante (float/double): precision, errores de redondeo, IEEE 754.
- Booleanos (bool): true, false y su relacion con 1 y 0.
- Caracteres (char): tabla ASCII, Unicode.
- Cadenas de texto (string): inmutabilidad, longitud, indexacion.

### 3.3 Tipos compuestos y referencias

- Arreglos (arrays): definicion, acceso por indice, longitud fija.
- Diferencia entre tipo por valor y tipo por referencia.
- Introduccion al concepto de null/None y errores de referencia nula.

### 3.4 Operadores

- Operadores aritmeticos: +, -, *, /, % (modulo), ** (potencia).
- Operadores relacionales: ==, !=, <, >, <=, >=.
- Operadores logicos: AND, OR, NOT.
- Operadores de asignacion: =, +=, -=, *=, /=.
- Operadores de incremento y decremento: ++, -- (donde aplica).
- Prioridad y asociatividad de operadores.

### 3.5 Expresiones y conversiones de tipo

- Evaluacion de expresiones aritmeticas.
- Conversion implicita (coercion) vs conversion explicita (casting).
- Riesgos de la conversion automatica de tipos.
- Representacion de numeros muy grandes y muy pequenos.

### 3.6 Entrada y salida basica

- Lectura de datos desde teclado.
- Impresion de resultados en pantalla.
- Formateo de cadenas de texto (interpolacion, format, f-strings).
- Separadores, saltos de linea y tabulaciones.

---

## Ejercicios recomendados

### Ejercicio 3.1 - Variables y tipos
Declara variables para almacenar: el nombre de un usuario, su edad, su promedio academico, y si esta activo en el sistema. Elige el tipo de dato mas apropiado para cada caso y justifica tu eleccion.

### Ejercicio 3.2 - Operadores aritmeticos
Escribe un programa que:
- Lea dos numeros enteros del usuario.
- Calcule e imprima: suma, resta, multiplicacion, division entera, division real y el residuo.
- Indique si el primer numero es divisible entre el segundo.

### Ejercicio 3.3 - Conversion de temperatura
Escribe un programa que convierta grados Celsius a Fahrenheit y a Kelvin. Formula: F = C * 9/5 + 32 y K = C + 273.15. Presta atencion a la precision del resultado.

### Ejercicio 3.4 - Error de tipos
Predice el resultado de las siguientes operaciones (sin ejecutarlas) y explica por que:
- `"5" + 3` en Python
- `"5" + 3` en JavaScript
- `5 / 2` en Python 3 vs Python 2
- `0.1 + 0.2 == 0.3` en cualquier lenguaje

### Ejercicio 3.5 - Intercambio de variables
Escribe el algoritmo para intercambiar el valor de dos variables `a` y `b` sin usar una tercera variable auxiliar. Luego escribe la version con variable auxiliar y compara cual es mas legible.

### Ejercicio 3.6 - Calculadora de IMC
Crea un programa que lea el peso (kg) y la altura (m) de una persona, calcule el Indice de Masa Corporal (IMC = peso / altura^2) e imprima el resultado con dos decimales.

---

## Estructura de archivos sugerida

```
03-fundamentos-programacion/
├── README.md
├── teoria/
│   ├── 01-variables-y-constantes.md
│   ├── 02-tipos-de-datos.md
│   ├── 03-operadores.md
│   ├── 04-expresiones-y-conversiones.md
│   └── 05-entrada-y-salida.md
├── ejemplos/
│   ├── variables_basicas.py
│   ├── operadores.py
│   ├── conversion_temperatura.py
│   └── entrada_salida.py
├── ejercicios/
│   ├── enunciados.md
│   └── soluciones/
│       ├── ejercicio-01.py
│       ├── ejercicio-02.py
│       ├── ejercicio-03.py
│       └── ejercicio-06-imc.py
└── recursos.md
```

---

## Notas de documentacion

El `README.md` de este modulo debe incluir:

- Una tabla de tipos de datos primitivos con: nombre del tipo, rango o tamanio, valor por defecto y ejemplo de declaracion en Python y en pseudocodigo.
- Una seccion "Errores frecuentes" que documente al menos: division entera inesperada, errores de punto flotante y referencias nulas.
- Notas sobre convencion de nombres: incluir ejemplos de nombres buenos y malos para variables.
- En cada archivo de ejemplo, incluir comentarios explicando cada linea relevante, no solo el codigo en blanco.

---

## Antes de continuar al modulo 04

Verifica que puedes responder con confianza:

- [ ] Puedo elegir el tipo de dato correcto para cualquier valor del mundo real.
- [ ] Entiendo la diferencia entre division entera y division real.
- [ ] Puedo predecir el resultado de una expresion con multiples operadores sin ejecutarla.
- [ ] Se como leer datos del usuario y mostrar resultados formateados.
- [ ] Identifico cuando ocurre una conversion de tipo implicita y sus riesgos.
