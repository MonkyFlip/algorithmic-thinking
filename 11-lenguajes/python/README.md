# Lenguaje: Python

**Version recomendada:** Python 3.11+  
**Duracion estimada:** 2 a 3 semanas  
**Caso de uso principal:** Backend, scripting, data science, automatizacion, IA/ML

---

## Por que Python

Python es el lenguaje de mayor crecimiento en los ultimos diez anos. Su sintaxis es deliberadamente legible, lo que lo hace ideal para aprender y para prototipar rapido. Es el lenguaje dominante en ciencia de datos, machine learning y scripting. En backend, frameworks como FastAPI y Django lo hacen competitivo para APIs y aplicaciones web.

---

## Instalacion y entorno

```bash
# Verificar version instalada
python --version

# Crear entorno virtual (buena practica obligatoria)
python -m venv .venv
source .venv/bin/activate        # Linux/Mac
.venv\Scripts\activate           # Windows

# Instalar paquetes con pip
pip install requests fastapi
```

Herramientas recomendadas: VSCode con la extension de Python, o PyCharm Community.

---

## Contenido

### 11.1.1 Caracteristicas del lenguaje

- Tipado dinamico y fuerte: las variables no declaran tipo, pero los tipos no se convierten silenciosamente.
- Indentacion obligatoria como delimitador de bloques.
- Todo es un objeto: funciones, clases, modulos.
- GIL (Global Interpreter Lock): limitacion para concurrencia de hilos.

### 11.1.2 Sintaxis basica

- Variables, tipos primitivos y colecciones nativas: list, tuple, dict, set.
- Funciones: def, parametros, *args, **kwargs, valores por defecto.
- Clases: __init__, self, herencia, metodos magicos (__str__, __repr__, __len__).
- Manejo de errores: try, except, finally, raise.
- Comprensiones: list comprehension, dict comprehension, generator expressions.

### 11.1.3 Caracteristicas modernas

- Tipado con anotaciones de tipo (type hints): Python 3.5+.
- Dataclasses: clases de datos con boilerplate minimo.
- Pattern matching (match/case): Python 3.10+.
- Async/await: programacion asincrona con asyncio.

### 11.1.4 Ecosistema y librerias clave

- Gestion de dependencias: pip, poetry, uv.
- Testing: pytest, unittest.
- HTTP: requests (sincrono), httpx (asincrono).
- Web: FastAPI, Flask, Django.
- Data: pandas, numpy, polars.
- CLI: argparse, click, typer.

---

## Ejercicios recomendados

### Ejercicio P.1
Implementa las mismas estructuras del modulo 05 (lista enlazada, pila, cola) usando clases de Python. Usa type hints en todos los metodos.

### Ejercicio P.2
Escribe un script que lea un archivo CSV de ventas (producto, cantidad, precio) y calcule: total de ventas, producto mas vendido y promedio de precio. Usa solo la libreria estandar (csv y collections).

### Ejercicio P.3
Crea una API REST minima con FastAPI que exponga tres endpoints: GET /usuarios, POST /usuarios y GET /usuarios/{id}. Usa una lista en memoria como almacenamiento. Incluye validacion con Pydantic.

### Ejercicio P.4
Implementa un decorador `@reintentar(n)` que reintente una funcion hasta N veces si lanza una excepcion. Pruebalo con una funcion que falla aleatoriamente.

---

## Archivos sugeridos

```
11-lenguajes/python/
├── README.md
├── 01_sintaxis_basica.py
├── 02_clases_y_oop.py
├── 03_type_hints.py
├── 04_comprehensions.py
├── 05_async_await.py
├── ejercicios/
│   ├── p1_estructuras.py
│   ├── p2_csv_ventas.py
│   ├── p3_fastapi_api/
│   │   ├── main.py
│   │   └── requirements.txt
│   └── p4_decorador_retry.py
└── recursos.md
```
