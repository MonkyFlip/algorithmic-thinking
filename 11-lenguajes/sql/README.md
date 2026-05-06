# Lenguaje: SQL

**Motor recomendado para practica:** PostgreSQL 16  
**Duracion estimada:** 2 a 3 semanas  
**Caso de uso principal:** Consultas y administracion de bases de datos relacionales

---

## Por que SQL

SQL (Structured Query Language) es el lenguaje declarativo estandar para interactuar con bases de datos relacionales. No importa que lenguaje de backend uses, casi siempre interactuaras con una base de datos relacional. Dominar SQL es una habilidad no negociable en el desarrollo de software profesional.

---

## Instalacion y entorno

```bash
# Docker (recomendado para no instalar localmente)
docker run --name postgres-practica \
  -e POSTGRES_PASSWORD=pass123 \
  -e POSTGRES_DB=aprendizaje \
  -p 5432:5432 -d postgres:16

# Conectar con psql
docker exec -it postgres-practica psql -U postgres -d aprendizaje

# Alternativa: usar SQLite para practica local sin servidor
# Herramienta grafica: DBeaver (gratuita y multi-motor)
```

---

## Contenido

### 11.6.1 Fundamentos relacionales

- Modelo relacional: tablas, filas, columnas, claves primarias y foraneas.
- Tipos de datos comunes: INTEGER, VARCHAR, TEXT, DATE, TIMESTAMP, BOOLEAN, DECIMAL.
- Restricciones (constraints): NOT NULL, UNIQUE, PRIMARY KEY, FOREIGN KEY, CHECK.
- Normalizacion: 1FN, 2FN y 3FN con ejemplos de violaciones y correcciones.

### 11.6.2 DML: Manipulacion de datos

- SELECT: proyeccion de columnas, alias.
- WHERE: filtrado con condiciones, operadores de comparacion, LIKE, IN, BETWEEN, IS NULL.
- ORDER BY: ordenamiento ascendente y descendente.
- LIMIT y OFFSET: paginacion.
- INSERT INTO: insertar una o multiples filas.
- UPDATE: actualizar filas con condicion.
- DELETE: eliminar filas con condicion.

### 11.6.3 Agregaciones y agrupacion

- Funciones de agregacion: COUNT, SUM, AVG, MIN, MAX.
- GROUP BY: agrupar filas por valor de columna.
- HAVING: filtrar grupos (diferencia clave con WHERE).
- Combinacion de WHERE, GROUP BY y HAVING.

### 11.6.4 Joins

- INNER JOIN: filas que tienen correspondencia en ambas tablas.
- LEFT JOIN: todas las filas de la izquierda, con NULL si no hay correspondencia.
- RIGHT JOIN y FULL OUTER JOIN.
- Self JOIN: unir una tabla consigo misma.
- Multiple JOINs: encadenar tres o mas tablas.

### 11.6.5 Subconsultas y CTEs

- Subconsulta en WHERE: filtrar con resultados de otra consulta.
- Subconsulta en FROM: tabla derivada.
- Subconsulta correlacionada: referencia a la consulta exterior.
- CTE (Common Table Expressions) con WITH: subconsultas nombradas y reutilizables.
- CTE recursiva: jerarquias y grafos en SQL.

### 11.6.6 DDL y administracion basica

- CREATE TABLE, ALTER TABLE, DROP TABLE.
- Indices: por que aceleran las busquedas y cuando crearlos.
- Vistas (VIEW): consultas guardadas reutilizables.
- Transacciones: BEGIN, COMMIT, ROLLBACK, propiedades ACID.
- EXPLAIN y EXPLAIN ANALYZE: entender y optimizar el plan de ejecucion.

---

## Ejercicios recomendados

Se proporcionan los scripts de creacion de la base de datos de practica en `esquema.sql`.

### Ejercicio SQL.1 - Consultas basicas
Dado un esquema de libreria (autores, libros, ventas, clientes):
- Lista todos los libros publicados despues del 2000 ordenados por precio descendente.
- Encuentra los 5 autores con mas libros publicados.
- Calcula el ingreso total por genero literario.

### Ejercicio SQL.2 - Joins
- Lista todos los clientes que han comprado libros del genero "Ciencia Ficcion".
- Encuentra libros que nunca han sido vendidos (usa LEFT JOIN con IS NULL).
- Muestra el historial de compras de cada cliente con nombre del libro y fecha.

### Ejercicio SQL.3 - Agregaciones y subqueries
- Encuentra el libro mas vendido de cada autor.
- Lista los clientes cuyo total de compras supera el promedio general.
- Usa una CTE para calcular el ranking de ventas por categoria.

### Ejercicio SQL.4 - Optimizacion
- Ejecuta una consulta compleja con EXPLAIN ANALYZE antes y despues de agregar un indice. Documenta la diferencia en el costo estimado.

---

## Archivos sugeridos

```
11-lenguajes/sql/
├── README.md
├── esquema.sql                  <- Script para crear la BD de practica
├── datos_semilla.sql            <- INSERT de datos de ejemplo
├── consultas/
│   ├── 01_select_basico.sql
│   ├── 02_where_y_filtros.sql
│   ├── 03_agregaciones.sql
│   ├── 04_joins.sql
│   ├── 05_subconsultas_cte.sql
│   └── 06_transacciones.sql
├── ejercicios/
│   ├── enunciados.md
│   └── soluciones/
│       ├── sql1_basico.sql
│       ├── sql2_joins.sql
│       ├── sql3_avanzado.sql
│       └── sql4_optimizacion.sql
└── recursos.md
```
