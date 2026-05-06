# Modulo 02 - Logica Fundamental

**Nivel:** Basico  
**Duracion estimada:** 1 semana  
**Prerequisitos:** Modulo 01

---

## Descripcion

La logica es el cimiento matematico de toda la programacion. Este modulo cubre logica booleana, operadores logicos, tablas de verdad y razonamiento deductivo aplicado a la resolucion de problemas computacionales. Comprender estos conceptos permite al programador tomar decisiones correctas en el codigo y disenar condiciones precisas.

---

## Objetivos de aprendizaje

Al finalizar este modulo, el estudiante sera capaz de:

- Evaluar expresiones logicas usando operadores AND, OR y NOT.
- Construir tablas de verdad para expresiones compuestas.
- Simplificar expresiones logicas usando leyes del algebra de Boole.
- Aplicar logica proposicional en la escritura de condiciones de codigo.
- Identificar falacias logicas comunes en algoritmos mal disenados.

---

## Contenido

### 2.1 Logica booleana

- Valores de verdad: verdadero (true) y falso (false).
- Variables proposicionales.
- Proposiciones simples y compuestas.

### 2.2 Operadores logicos

- Negacion (NOT): inversion del valor de verdad.
- Conjuncion (AND): ambas condiciones deben ser verdaderas.
- Disyuncion (OR): al menos una condicion debe ser verdadera.
- Disyuncion exclusiva (XOR): exactamente una condicion verdadera.
- Implicacion (IF... THEN...): relacion entre antecedente y consecuente.
- Bicondicional (IF AND ONLY IF): equivalencia logica.

### 2.3 Tablas de verdad

- Construccion sistematica de tablas de verdad.
- Evaluacion de expresiones complejas.
- Identificacion de tautologias y contradicciones.

### 2.4 Leyes del algebra de Boole

- Ley de identidad, nulidad, idempotencia y complemento.
- Leyes de De Morgan: negacion de conjuncion y disyuncion.
- Ley distributiva y asociativa.
- Aplicacion para simplificar condiciones en codigo.

### 2.5 Logica en programacion

- Expresiones booleanas en lenguajes de programacion.
- Cortocircuito en evaluacion de condiciones (short-circuit evaluation).
- Errores comunes: comparacion con `==` vs asignacion con `=`.
- Prioridad de operadores logicos.

### 2.6 Razonamiento deductivo

- Silogismos y su relacion con estructuras IF-THEN.
- Prueba de correctitud de un algoritmo simple.
- Introduccion al concepto de invariante de bucle.

---

## Ejercicios recomendados

### Ejercicio 2.1 - Tablas de verdad
Construye la tabla de verdad completa para las siguientes expresiones:
- `(A AND B) OR (NOT A)`
- `NOT (A OR B) AND C`
- `(A XOR B) AND (B OR C)`

### Ejercicio 2.2 - Simplificacion con De Morgan
Simplifica las siguientes expresiones usando las leyes de De Morgan:
- `NOT (llueve OR hace_frio)`
- `NOT (usuario_activo AND tiene_permiso)`

### Ejercicio 2.3 - Condiciones en codigo
Dado el siguiente enunciado, escribe la expresion booleana equivalente:
"Un usuario puede acceder si esta autenticado Y (es administrador O tiene el rol 'editor') Y su cuenta no esta suspendida."

### Ejercicio 2.4 - Cortocircuito
Explica por que el siguiente pseudocodigo es seguro aunque `divisor` pueda ser cero:
```
SI divisor != 0 AND resultado / divisor > umbral ENTONCES
  EJECUTAR accion
FIN SI
```
Que pasaria si los operandos estuvieran en orden inverso?

### Ejercicio 2.5 - Errores logicos
Identifica el error logico en el siguiente pseudocodigo y corrígelo:
```
SI edad >= 18 OR tiene_identificacion AND es_ciudadano ENTONCES
  PERMITIR acceso
FIN SI
```

---

## Estructura de archivos sugerida

```
02-logica-fundamental/
├── README.md
├── teoria/
│   ├── 01-booleana-y-operadores.md
│   ├── 02-tablas-de-verdad.md
│   ├── 03-algebra-de-boole.md
│   └── 04-logica-en-programacion.md
├── ejercicios/
│   ├── enunciados.md
│   └── soluciones/
│       ├── ejercicio-01-tablas.md
│       ├── ejercicio-02-demorgan.md
│       └── ejercicio-03-condiciones.md
└── recursos.md
```

---

## Notas de documentacion

El `README.md` de este modulo debe incluir:

- Un parrafo explicando por que la logica es critica para escribir condiciones correctas (bug de logica vs bug de sintaxis).
- Una tabla resumen de operadores logicos con su equivalente en pseudocodigo y en al menos dos lenguajes (Python, JavaScript).
- La seccion "Errores frecuentes" listando al menos tres patrones de error logico comunes en principiantes.
- Un enlace al simulador de logica booleana recomendado (por ejemplo: logic.ly o similar).

---

## Antes de continuar al modulo 03

Verifica que puedes responder con confianza:

- [ ] Puedo construir la tabla de verdad de cualquier expresion booleana compuesta.
- [ ] Aplico correctamente las leyes de De Morgan para simplificar condiciones.
- [ ] Entiendo el cortocircuito en evaluacion de expresiones AND y OR.
- [ ] Puedo traducir un enunciado en lenguaje natural a una expresion logica precisa.
- [ ] Identifico y corrijo errores de prioridad en expresiones logicas.
