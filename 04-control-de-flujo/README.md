# Modulo 04 - Control de Flujo

**Nivel:** Basico - Intermedio  
**Duracion estimada:** 2 semanas  
**Prerequisitos:** Modulos 01, 02 y 03

---

## Descripcion

El control de flujo determina el orden en que se ejecutan las instrucciones de un programa. Este modulo cubre estructuras condicionales e iterativas, que son las herramientas fundamentales para crear programas que tomen decisiones y repitan operaciones. Dominar el control de flujo es indispensable para resolver cualquier problema computacional.

---

## Objetivos de aprendizaje

Al finalizar este modulo, el estudiante sera capaz de:

- Implementar logica condicional con if, else y elif/else if.
- Seleccionar la estructura de bucle adecuada segun el problema: for, while, do-while.
- Controlar la ejecucion de bucles con break, continue y return.
- Identificar y corregir bucles infinitos.
- Anidar estructuras de control sin perder legibilidad.
- Calcular la complejidad basica de ejecucion de estructuras iterativas.

---

## Contenido

### 4.1 Estructuras condicionales

- if simple: ejecucion condicional de un bloque.
- if-else: bifurcacion entre dos caminos.
- if-elif-else (if-else if-else): multiples condiciones excluyentes.
- Switch/match (donde el lenguaje lo soporte): comparacion por valor exacto.
- Operador ternario: expresion condicional en una sola linea.
- Condiciones anidadas: como y cuando anidar, y cuando refactorizar.

### 4.2 Bucles deterministicos: for

- Iteracion sobre un rango numerico.
- Iteracion sobre colecciones (arrays, listas).
- Variable de control e indice.
- Bucles for anidados: matrices y combinaciones.
- Patrones comunes: acumulador, maximo/minimo, contador, bandera.

### 4.3 Bucles indeterministicos: while

- Estructura basica: condicion de entrada.
- Diferencia clave con for: cuando no se conoce el numero de iteraciones.
- Bucle centinela: terminacion controlada por valor especial.
- Validacion de entrada con while.

### 4.4 Do-while y equivalentes

- Estructura do-while: la condicion se evalua al final.
- Garantia de al menos una ejecucion.
- Implementacion equivalente en lenguajes que no tienen do-while (Python).

### 4.5 Control de bucles

- break: salida anticipada del bucle.
- continue: saltar a la siguiente iteracion.
- Uso de banderas (flags) como alternativa a break anidado.
- Bucles infinitos intencionales con `while True` y su uso correcto.

### 4.6 Errores comunes y depuracion

- Bucle infinito: como detectarlo y prevenirlo.
- Error de uno mas o uno menos (off-by-one error).
- Condicion de bucle incorrecta.
- Modificacion de la variable de control dentro del bucle.

---

## Ejercicios recomendados

### Ejercicio 4.1 - Clasificacion con condicionales
Escribe un programa que lea la calificacion de un examen (0-100) y determine la letra correspondiente: A (90-100), B (80-89), C (70-79), D (60-69), F (menos de 60).

### Ejercicio 4.2 - Tablas de multiplicar
Usando bucles for anidados, genera e imprime las tablas de multiplicar del 1 al 10 en formato de matriz. La salida debe estar alineada en columnas.

### Ejercicio 4.3 - Validacion de entrada
Escribe un programa que pida al usuario un numero entre 1 y 100. Si el usuario ingresa un valor fuera de rango, el programa debe seguir pidiendo hasta que el valor sea valido. Usa un bucle while.

### Ejercicio 4.4 - Numero primo
Escribe un programa que determine si un numero entero positivo es primo. Optimiza el algoritmo para que no verifique divisores innecesarios (pista: solo necesitas verificar hasta la raiz cuadrada del numero).

### Ejercicio 4.5 - Serie de Fibonacci
Imprime los primeros N numeros de la serie de Fibonacci, donde N es ingresado por el usuario. La serie comienza: 0, 1, 1, 2, 3, 5, 8, 13...

### Ejercicio 4.6 - Adivina el numero
Implementa un juego donde el programa genera un numero aleatorio entre 1 y 100 y el usuario debe adivinarlo. El programa indica si el intento es "muy alto", "muy bajo" o "correcto". Cuenta el numero de intentos.

### Ejercicio 4.7 - Patron de asteriscos
Imprime el siguiente patron usando bucles anidados, donde N es ingresado por el usuario:
```
*
**
***
****
*****
```

---

## Estructura de archivos sugerida

```
04-control-de-flujo/
├── README.md
├── teoria/
│   ├── 01-condicionales.md
│   ├── 02-bucle-for.md
│   ├── 03-bucle-while.md
│   ├── 04-control-de-bucles.md
│   └── 05-errores-comunes.md
├── ejemplos/
│   ├── condicionales.py
│   ├── bucles_for.py
│   ├── bucles_while.py
│   ├── break_continue.py
│   └── patrones_bucles.py
├── ejercicios/
│   ├── enunciados.md
│   └── soluciones/
│       ├── ejercicio-01-calificaciones.py
│       ├── ejercicio-02-tablas.py
│       ├── ejercicio-03-validacion.py
│       ├── ejercicio-04-primo.py
│       ├── ejercicio-05-fibonacci.py
│       ├── ejercicio-06-adivina.py
│       └── ejercicio-07-patron.py
└── recursos.md
```

---

## Notas de documentacion

El `README.md` de este modulo debe incluir:

- Un diagrama de flujo o tabla comparativa entre `for`, `while` y `do-while` explicando cuando usar cada uno.
- Una seccion "Patrones clasicos de bucle" con pseudocodigo para: acumulador, contador, busqueda de maximo, bandera de resultado.
- Notas sobre legibilidad: cuando extraer un bucle anidado a una funcion separada.
- Una subseccion de "Senales de alerta" listando codigo que probablemente tiene un bucle infinito o un off-by-one error.

---

## Antes de continuar al modulo 05

Verifica que puedes responder con confianza:

- [ ] Se cuando usar for y cuando usar while sin dudarlo.
- [ ] Puedo detectar y corregir un off-by-one error.
- [ ] Entiendo la diferencia entre break y continue y cuando usar cada uno.
- [ ] Puedo anidar estructuras de control manteniendo el codigo legible.
- [ ] Identifico bucles infinitos antes de ejecutar el codigo.
