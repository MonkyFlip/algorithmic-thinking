# Lenguaje: JavaScript

**Version recomendada:** Node.js 20 LTS  
**Duracion estimada:** 2 a 3 semanas  
**Caso de uso principal:** Frontend web, backend (Node.js), scripting, APIs REST

---

## Por que JavaScript

JavaScript es el unico lenguaje que corre de forma nativa en todos los navegadores web. Con Node.js, tambien es un lenguaje de servidor de primer nivel. El ecosistema npm es el mas grande del mundo en numero de paquetes. Conocer JavaScript es obligatorio para cualquier desarrollador web.

---

## Instalacion y entorno

```bash
# Instalar Node.js (recomendado via nvm)
nvm install 20
nvm use 20

# Verificar instalacion
node --version
npm --version

# Crear proyecto
mkdir mi-proyecto && cd mi-proyecto
npm init -y
```

---

## Contenido

### 11.2.1 Caracteristicas del lenguaje

- Tipado dinamico y debil: coerciones implicitas que pueden generar bugs sutiles.
- Prototipado: el sistema de herencia original de JavaScript.
- Event loop y modelo de concurrencia no bloqueante.
- Single-threaded con callbacks, Promises y async/await.

### 11.2.2 Sintaxis moderna (ES6+)

- var vs let vs const: alcance de bloque y problemas del hoisting.
- Arrow functions: sintaxis concisa y this lexico.
- Destructuring: desempacar arrays y objetos.
- Spread y rest operators.
- Template literals: interpolacion de cadenas con backticks.
- Modulos: import/export (ESModules) vs require (CommonJS).
- Optional chaining (?.) y nullish coalescing (??).

### 11.2.3 Programacion asincrona

- Callbacks: el problema del callback hell.
- Promises: encadenamiento con .then() y manejo de errores con .catch().
- Async/await: sintaxis sincrona sobre Promises.
- Promise.all, Promise.race, Promise.allSettled.

### 11.2.4 TypeScript (introduccion)

- Por que TypeScript: tipado estatico opcional sobre JavaScript.
- Tipos basicos: string, number, boolean, array, tuple, enum.
- Interfaces y tipos personalizados.
- Configuracion minima: tsconfig.json.

### 11.2.5 Ecosistema

- Gestion de paquetes: npm, yarn, pnpm.
- Backend: Express, Fastify, NestJS.
- Frontend: React, Vue, Svelte.
- Testing: Jest, Vitest.
- Herramientas de build: Vite, esbuild.

---

## Ejercicios recomendados

### Ejercicio JS.1
Demuestra el comportamiento de `var`, `let` y `const` en bucles y funciones. Incluye un ejemplo donde `var` produce un bug clasico de closure en bucle y como `let` lo corrige.

### Ejercicio JS.2
Implementa una funcion `fetchConReintentos(url, intentos)` que realice una peticion HTTP y reintente hasta N veces en caso de error. Usa async/await y manejo de errores con try/catch.

### Ejercicio JS.3
Crea un servidor HTTP minimo con Node.js puro (sin frameworks) que sirva archivos estaticos desde una carpeta. Luego reimplementalo con Express en menos lineas.

### Ejercicio JS.4
Implementa una pipeline de transformacion de datos usando map, filter y reduce sobre un array de objetos de productos. Calcula el precio total de productos activos con descuento mayor al 10%.

---

## Archivos sugeridos

```
11-lenguajes/javascript/
├── README.md
├── 01_var_let_const.js
├── 02_funciones_y_closures.js
├── 03_promesas_y_async.js
├── 04_modulos_esm/
│   ├── index.js
│   └── utils.js
├── 05_typescript_intro/
│   ├── index.ts
│   └── tsconfig.json
├── ejercicios/
│   ├── js1_hoisting.js
│   ├── js2_fetch_retry.js
│   ├── js3_servidor/
│   │   ├── server_puro.js
│   │   └── server_express.js
│   └── js4_pipeline.js
└── recursos.md
```
