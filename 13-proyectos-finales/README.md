# Modulo 13 - Proyectos Finales

**Nivel:** Variable (Basico, Intermedio, Avanzado)  
**Duracion estimada:** 2 a 6 semanas por proyecto  
**Prerequisitos:** Segun el nivel del proyecto (ver cada seccion)

---

## Descripcion

Los proyectos finales son la prueba real de que el conocimiento se ha integrado. Este modulo proporciona propuestas de proyectos integradores organizados por nivel de dificultad. Cada proyecto esta disenado para combinar multiples modulos anteriores, enfrentarte a decisiones de diseno reales y producir un entregable que puedas mostrar en un portfolio.

---

## Objetivos del modulo

- Integrar conocimientos de multiples modulos en un proyecto cohesionado.
- Tomar decisiones de diseno reales sin instrucciones paso a paso.
- Documentar el proyecto de forma profesional con README, decisiones de arquitectura y pruebas.
- Construir un portfolio de proyectos demostrables.

---

## Como abordar un proyecto final

1. Lee el enunciado completo antes de escribir una sola linea de codigo.
2. Diseña la arquitectura en papel o en un diagrama antes de implementar.
3. Crea el repositorio de Git desde el inicio y haz commits frecuentes.
4. Implementa incrementalmente: version minima funcional primero, luego mejoras.
5. Escribe pruebas para la logica critica.
6. Documenta el README como si fuera un proyecto publico.

---

## Nivel Basico (Modulos 01 al 06 completados)

### Proyecto B.1 - Gestor de tareas en consola

**Descripcion:** Aplicacion de linea de comandos para gestionar una lista de tareas pendientes.

**Funcionalidades minimas:**
- Agregar tarea con titulo, descripcion y fecha de vencimiento.
- Listar tareas (todas, pendientes, completadas).
- Marcar tarea como completada.
- Eliminar tarea.
- Persistencia en archivo JSON o CSV.

**Extension sugerida:** filtrar por fecha, busqueda por texto, exportar reporte.

**Entregables:** codigo fuente, README con instrucciones de uso, al menos 5 casos de prueba.

---

### Proyecto B.2 - Calculadora de expresiones

**Descripcion:** Calculadora que evalua expresiones matematicas escritas como cadena de texto.

**Funcionalidades minimas:**
- Soporte para +, -, *, / y parentesis.
- Manejo correcto de prioridad de operadores.
- Mensajes de error claros para expresiones invalidas.

**Pista tecnica:** usar una pila para convertir de notacion infija a postfija.

---

## Nivel Intermedio (Modulos 01 al 09 completados)

### Proyecto I.1 - API REST de biblioteca

**Descripcion:** API REST para gestionar un catalogo de libros con autores, usuarios y prestamos.

**Funcionalidades minimas:**
- CRUD completo de libros y autores.
- Registro de prestamos: que usuario tiene que libro, fecha de devolucion.
- Busqueda de libros por titulo, autor o genero.
- Endpoint de estadisticas: libros mas prestados, usuarios con mas prestamos.
- Autenticacion basica con token.

**Stack sugerido:** Python + FastAPI + SQLite o PostgreSQL.

**Entregables:** codigo fuente, README con instrucciones, coleccion de Postman o archivo OpenAPI, pruebas de integracion.

---

### Proyecto I.2 - Motor de busqueda de texto simple

**Descripcion:** Indexa un conjunto de documentos de texto y permite buscar por palabras clave.

**Funcionalidades minimas:**
- Indexar documentos desde archivos .txt.
- Construir indice invertido: palabra -> lista de documentos que la contienen.
- Busqueda simple: retornar documentos que contienen todas las palabras buscadas.
- Ranking basico: ordenar resultados por frecuencia del termino.

**Estructura de datos clave:** indice invertido con tabla hash.

---

### Proyecto I.3 - Simulador de banco

**Descripcion:** Sistema de cuentas bancarias con operaciones transaccionales.

**Funcionalidades minimas:**
- Crear cuentas de ahorro y corriente.
- Depositar, retirar y transferir entre cuentas.
- Historial de transacciones por cuenta.
- Validacion de saldo suficiente.
- Generacion de extracto en formato texto.

**Conceptos aplicados:** OOP (jerarquia de cuentas), transacciones, manejo de errores.

---

## Nivel Avanzado (Todos los modulos completados)

### Proyecto A.1 - Microservicio de procesamiento de eventos

**Descripcion:** Servicio que recibe eventos via HTTP, los procesa de forma asincrona y almacena los resultados.

**Funcionalidades minimas:**
- Endpoint POST /eventos para recibir eventos en formato JSON.
- Cola interna de procesamiento (en memoria o con Redis).
- Procesadores de eventos configurables por tipo.
- Endpoint GET /resultados para consultar resultados procesados.
- Metricas: tiempo de procesamiento, eventos por segundo, errores.

**Stack sugerido:** Go o Python + FastAPI + Docker.

---

### Proyecto A.2 - Interprete de lenguaje simple

**Descripcion:** Implementa un interprete para un lenguaje de programacion minimalista con variables, operaciones aritmeticas y condicionales.

**Fases del proyecto:**
1. Lexer: convertir el codigo fuente en tokens.
2. Parser: construir el arbol de sintaxis abstracta (AST).
3. Evaluador: recorrer el AST y ejecutar las instrucciones.

**Conceptos aplicados:** arboles, recursion, patrones de diseno, manejo de errores.

---

### Proyecto A.3 - Dashboard de monitoreo

**Descripcion:** Aplicacion web que muestra metricas en tiempo real de uno o mas servicios.

**Funcionalidades minimas:**
- Backend que recolecta metricas (uso de CPU, memoria, peticiones por segundo).
- API REST para exponer las metricas.
- Frontend simple que muestra graficas actualizadas cada N segundos.
- Alertas configurables cuando una metrica supera un umbral.

**Stack sugerido:** Python (backend) + React o HTML/JS (frontend) + Docker Compose.

---

## Estructura de archivos sugerida

```
13-proyectos-finales/
├── README.md
├── nivel-basico/
│   ├── B1-gestor-tareas/
│   │   ├── enunciado.md
│   │   └── solucion-referencia/    <- No leer antes de intentar
│   └── B2-calculadora/
│       └── enunciado.md
├── nivel-intermedio/
│   ├── I1-api-biblioteca/
│   │   └── enunciado.md
│   ├── I2-motor-busqueda/
│   │   └── enunciado.md
│   └── I3-simulador-banco/
│       └── enunciado.md
└── nivel-avanzado/
    ├── A1-microservicio-eventos/
    │   └── enunciado.md
    ├── A2-interprete/
    │   └── enunciado.md
    └── A3-dashboard/
        └── enunciado.md
```

---

## Notas de documentacion

Cada enunciado de proyecto debe incluir:

- Descripcion del problema en lenguaje natural (sin especificar la solucion tecnica).
- Lista de funcionalidades minimas (MVP) y extensiones opcionales.
- Criterios de evaluacion: que hace que el proyecto este "terminado".
- Pistas tecnicas (no soluciones).
- Checklist de entregables: codigo, README, pruebas, documentacion.

Cada proyecto resuelto por el estudiante debe tener su propio repositorio de GitHub con:
- README profesional con descripcion, instalacion y uso.
- Commits atomicos con mensajes descriptivos.
- Al menos una suite de pruebas.
- Archivo `.gitignore` apropiado para el lenguaje.
