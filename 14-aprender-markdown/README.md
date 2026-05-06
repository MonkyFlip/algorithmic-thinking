# Modulo 14 - Aprender Markdown

**Nivel:** Basico  
**Duracion estimada:** 3 a 5 dias  
**Prerequisitos:** Ninguno (puede completarse en cualquier momento)

---

## Descripcion

Markdown es un lenguaje de marcado ligero que convierte texto plano en HTML formateado. Es el estandar de facto para documentar proyectos en GitHub, wikis tecnicas, foros de desarrolladores y herramientas como Notion, Obsidian y Confluence. Aprender Markdown es una habilidad practica que todo desarrollador usa a diario. Este modulo cubre desde la sintaxis basica hasta la creacion de READMEs profesionales.

---

## Objetivos de aprendizaje

Al finalizar este modulo, el estudiante sera capaz de:

- Usar toda la sintaxis de Markdown estandar: encabezados, listas, tablas, codigo, imagenes y enlaces.
- Crear un README profesional para cualquier proyecto de software.
- Usar badges, alertas y extensiones de GitHub Flavored Markdown (GFM).
- Escribir documentacion tecnica clara y bien estructurada.
- Convertir documentos de texto plano a Markdown con formato apropiado.

---

## Contenido

### 14.1 Que es Markdown y por que usarlo

- Historia: creado por John Gruber en 2004.
- Como funciona: el texto en `.md` es procesado por un renderizador que genera HTML.
- Variantes: Markdown estandar, CommonMark, GitHub Flavored Markdown (GFM).
- Casos de uso: README de repositorios, documentacion de APIs, wikis, notas tecnicas.
- Herramientas para escribir Markdown: VSCode (con preview), Obsidian, Typora, el editor de GitHub.

---

### 14.2 Sintaxis basica

#### Encabezados

```markdown
# Encabezado nivel 1 (H1) - Solo uno por documento
## Encabezado nivel 2 (H2)
### Encabezado nivel 3 (H3)
#### Encabezado nivel 4 (H4)
##### Encabezado nivel 5 (H5)
###### Encabezado nivel 6 (H6)
```

Regla: siempre deja una linea en blanco antes y despues de un encabezado.

#### Parrafos y saltos de linea

```markdown
Un parrafo es simplemente una o mas lineas de texto consecutivas.

Un parrafo nuevo requiere una linea en blanco entre ellos.

Para un salto de linea dentro del mismo parrafo,  
agrega dos espacios al final de la linea.
```

#### Enfasis y formato de texto

```markdown
*texto en cursiva* o _texto en cursiva_
**texto en negrita** o __texto en negrita__
***texto en negrita y cursiva***
~~texto tachado~~
`codigo en linea`
```

Resultado: *cursiva*, **negrita**, ***negrita y cursiva***, ~~tachado~~, `codigo`

---

### 14.3 Listas

#### Listas no ordenadas

```markdown
- Elemento uno
- Elemento dos
  - Sub-elemento (dos espacios de indentacion)
  - Otro sub-elemento
- Elemento tres

* Tambien se puede usar asterisco
+ O signo de mas
```

#### Listas ordenadas

```markdown
1. Primer paso
2. Segundo paso
   1. Sub-paso 2.1
   2. Sub-paso 2.2
3. Tercer paso
```

Nota: el numero exacto no importa en Markdown; el renderizador lo ajusta automaticamente. Puedes usar `1.` para todos los elementos si planeas reordenarlos.

#### Lista de tareas (GFM)

```markdown
- [x] Tarea completada
- [ ] Tarea pendiente
- [ ] Otra tarea pendiente
```

---

### 14.4 Bloques de codigo

#### Codigo en linea

```markdown
Usa el metodo `append()` para agregar elementos a la lista.
```

#### Bloque de codigo con resaltado de sintaxis

Encierra el codigo con tres backticks y especifica el lenguaje:

```markdown
    ```python
    def saludar(nombre):
        return f"Hola, {nombre}!"
    
    print(saludar("Miguel"))
    ```
```

Resultado:

```python
def saludar(nombre):
    return f"Hola, {nombre}!"

print(saludar("Miguel"))
```

Lenguajes soportados comunes: `python`, `javascript`, `java`, `go`, `sql`, `bash`, `json`, `yaml`, `html`, `css`, `typescript`, `dockerfile`.

#### Bloque de codigo sin resaltado

```markdown
    ```
    Este bloque no tiene resaltado de sintaxis.
    ```
```

---

### 14.5 Tablas

```markdown
| Columna 1 | Columna 2 | Columna 3 |
|-----------|:---------:|----------:|
| Izquierda | Centro    | Derecha   |
| Dato A    | Dato B    | Dato C    |
| Dato D    | Dato E    | Dato F    |
```

Resultado:

| Columna 1 | Columna 2 | Columna 3 |
|-----------|:---------:|----------:|
| Izquierda | Centro    | Derecha   |
| Dato A    | Dato B    | Dato C    |

- `:---` alinea a la izquierda (por defecto).
- `:---:` centra el contenido.
- `---:` alinea a la derecha.

Consejo: usa la extension "Markdown Table Formatter" en VSCode para alinear tablas automaticamente.

---

### 14.6 Enlaces e imagenes

#### Enlace

```markdown
[Texto del enlace](https://url-completa.com)
[Enlace con titulo](https://url.com "Titulo que aparece en hover")
[Referencia a un archivo local](./carpeta/archivo.md)
[Ancla a una seccion del mismo documento](#nombre-del-encabezado)
```

Nota para anclas: GitHub convierte los encabezados a anclas en minusculas con guiones. "Mi Seccion" -> `#mi-seccion`.

#### Imagen

```markdown
![Texto alternativo](./ruta/imagen.png)
![Logo del proyecto](https://url-externa.com/imagen.png "Titulo opcional")
```

#### Imagen como enlace

```markdown
[![Texto alternativo](./imagen.png)](https://enlace-destino.com)
```

---

### 14.7 Elementos adicionales

#### Linea horizontal

```markdown
---
```

#### Cita (blockquote)

```markdown
> Esta es una cita o nota importante.
> Puede ocupar multiples lineas.
>
> Y puede tener parrafos separados.
```

#### Texto escapado

Usa `\` para mostrar caracteres especiales de Markdown literalmente:

```markdown
\*Esto no sera italica\*
\# Esto no sera un encabezado
```

#### HTML en Markdown

Markdown permite HTML directo cuando la sintaxis no es suficiente:

```markdown
<details>
  <summary>Haz clic para expandir</summary>
  Contenido oculto que se revela al hacer clic.
</details>
```

---

### 14.8 Badges

Los badges son imagenes dinamicas que muestran informacion del proyecto. Se usan en la parte superior del README.

#### Fuente de badges

El servicio mas comun es `shields.io`:

```markdown
![Estado del build](https://img.shields.io/github/actions/workflow/status/usuario/repo/tests.yml)
![Licencia](https://img.shields.io/github/license/usuario/repo)
![Version de Python](https://img.shields.io/badge/python-3.11+-blue.svg)
![Cobertura](https://img.shields.io/badge/coverage-92%25-brightgreen)
```

#### Badges estaticos personalizados

```markdown
![nombre](https://img.shields.io/badge/ETIQUETA-VALOR-COLOR)

Ejemplo:
![status](https://img.shields.io/badge/estado-en_desarrollo-orange)
![docs](https://img.shields.io/badge/docs-completo-brightgreen)
```

Colores disponibles: `brightgreen`, `green`, `yellowgreen`, `yellow`, `orange`, `red`, `lightgrey`, `blue`.

---

### 14.9 Extensiones de GitHub Flavored Markdown (GFM)

#### Alertas (GitHub)

```markdown
> [!NOTE]
> Informacion adicional que el lector debe considerar.

> [!TIP]
> Consejo opcional para facilitar la tarea.

> [!IMPORTANT]
> Informacion critica necesaria para el exito.

> [!WARNING]
> Contenido critico que demanda atencion inmediata.

> [!CAUTION]
> Consecuencias negativas de una accion.
```

#### Menciones y referencias automaticas de GitHub

```markdown
@usuario           <- Menciona a un usuario de GitHub
#42                <- Referencia al issue o PR numero 42
organización/repo  <- Referencia a otro repositorio
SHA del commit     <- Enlace automatico al commit
```

---

### 14.10 Estructura de un README profesional

Un buen README tiene estas secciones, en este orden:

```markdown
# Nombre del Proyecto

Descripcion de una o dos lineas. Que hace el proyecto y para quien.

[![Badge de Build](url)](url)  <- Badges opcionales pero recomendados

## Descripcion detallada

Parrafo explicando el problema que resuelve y por que este proyecto.

## Funcionalidades principales

- Funcionalidad 1
- Funcionalidad 2
- Funcionalidad 3

## Tecnologias usadas

- Python 3.11
- FastAPI 0.110
- PostgreSQL 16
- Docker

## Requisitos previos

- Python 3.11+
- Docker y Docker Compose

## Instalacion

    ```bash
    git clone https://github.com/usuario/repo.git
    cd repo
    cp .env.example .env
    docker compose up -d
    ```

## Uso

Describe como usar el proyecto con ejemplos concretos.

    ```bash
    # Ejemplo de uso
    python main.py --input datos.csv --output resultados.json
    ```

## Estructura del proyecto

    ```
    /
    ├── src/
    ├── tests/
    ├── docs/
    └── README.md
    ```

## Contribucion

Pasos para contribuir: fork, rama, commit, PR.

## Licencia

MIT License - ver archivo LICENSE para detalles.
```

---

## Ejercicios recomendados

### Ejercicio 14.1 - Conversion a Markdown
Toma el siguiente documento de texto plano (incluido en `ejercicios/documento_plano.txt`) que describe un proyecto ficticio. Convierte todo el contenido a Markdown con formato apropiado: encabezados jerarquicos, listas, tabla de tecnologias, bloque de codigo de instalacion y un enlace a la documentacion.

### Ejercicio 14.2 - README completo
Elige uno de los proyectos que desarrollaste en modulos anteriores (puede ser el ejercicio 6.1, 5.3 o cualquier otro). Crea un README profesional completo con todas las secciones del apartado 14.10. Incluye al menos: una tabla, un bloque de codigo, tres badges y una lista de tareas.

### Ejercicio 14.3 - Tabla de comparacion
Crea una tabla Markdown que compare los seis lenguajes del modulo 11 con las columnas: Lenguaje, Tipado, Paradigma, Compilado/Interpretado, Caso de uso principal, Dificultad (1-5). Asegurate de que las columnas numericas esten alineadas a la derecha.

### Ejercicio 14.4 - Documentacion de API
Documenta una API ficticia de tres endpoints en Markdown. Para cada endpoint incluye: metodo HTTP, ruta, descripcion, parametros en tabla, ejemplo de request en bloque de codigo JSON y ejemplo de response.

### Ejercicio 14.5 - Markdown desde cero con restricciones
Escribe un documento Markdown que explique el algoritmo de busqueda binaria. El documento debe incluir: encabezado principal, descripcion en parrafo, pseudocodigo en bloque de codigo, tabla de complejidad y una lista de casos de uso. Solo puedes usar Markdown, no HTML.

---

## Estructura de archivos sugerida

```
14-aprender-markdown/
├── README.md                      <- Este archivo (es en si mismo un ejemplo)
├── teoria/
│   ├── 01-introduccion.md
│   ├── 02-sintaxis-basica.md
│   ├── 03-tablas-y-codigo.md
│   ├── 04-imagenes-y-enlaces.md
│   ├── 05-badges.md
│   ├── 06-gfm-extensiones.md
│   └── 07-readme-profesional.md
├── ejemplos/
│   ├── ejemplo-readme-proyecto-pequeno.md
│   ├── ejemplo-readme-libreria.md
│   ├── ejemplo-documentacion-api.md
│   └── cheatsheet.md
├── ejercicios/
│   ├── documento_plano.txt        <- Para el ejercicio 14.1
│   ├── enunciados.md
│   └── soluciones/
│       ├── ejercicio-01-convertido.md
│       ├── ejercicio-02-readme-proyecto.md
│       ├── ejercicio-03-tabla-lenguajes.md
│       ├── ejercicio-04-docs-api.md
│       └── ejercicio-05-busqueda-binaria.md
└── recursos.md
```

---

## Ejemplo practico: README para un proyecto pequeno

A continuacion se muestra un README completo para un proyecto de ejemplo llamado "Conversor de Temperatura":

---

```markdown
# Conversor de Temperatura

Herramienta de linea de comandos para convertir temperaturas entre Celsius, Fahrenheit y Kelvin.

![Python](https://img.shields.io/badge/python-3.11+-blue.svg)
![Licencia](https://img.shields.io/badge/licencia-MIT-green.svg)
![Tests](https://img.shields.io/badge/tests-pasando-brightgreen)

## Uso rapido

    ```bash
    python conversor.py --valor 100 --de celsius --a fahrenheit
    # Salida: 212.0 °F
    ```

## Instalacion

No requiere dependencias externas. Solo necesitas Python 3.11+.

    ```bash
    git clone https://github.com/usuario/conversor-temperatura.git
    cd conversor-temperatura
    python conversor.py --help
    ```

## Conversiones soportadas

| Origen     | Destino    | Formula              |
|------------|------------|----------------------|
| Celsius    | Fahrenheit | F = C * 9/5 + 32     |
| Celsius    | Kelvin     | K = C + 273.15       |
| Fahrenheit | Celsius    | C = (F - 32) * 5/9   |
| Kelvin     | Celsius    | C = K - 273.15       |

## Estado del proyecto

- [x] Conversion Celsius <-> Fahrenheit
- [x] Conversion Celsius <-> Kelvin
- [ ] Soporte para Rankine
- [ ] Interfaz grafica

## Licencia

MIT License. Ver archivo [LICENSE](./LICENSE) para detalles.
```

---

## Notas de documentacion

El `README.md` de este modulo es en si mismo un ejemplo de buenas practicas de Markdown. Al documentar este modulo:

- Incluye una hoja de referencia rapida (cheatsheet) en un unico archivo de una pagina.
- El archivo `ejemplos/cheatsheet.md` debe poder imprimirse en una hoja A4 y servir como referencia de escritorio.
- Documenta explicitamente las diferencias entre Markdown estandar y GitHub Flavored Markdown, ya que no todos los renderizadores soportan las mismas extensiones.
- Incluye capturas de pantalla (en la carpeta de imagenes) mostrando como se ve el Markdown renderizado en GitHub.

---

## Antes de continuar a otros modulos

Verifica que puedes responder con confianza:

- [ ] Creo encabezados, listas, tablas y bloques de codigo sin consultar documentacion.
- [ ] Escribo un README completo para cualquier proyecto en menos de 30 minutos.
- [ ] Uso correctamente la alineacion de columnas en tablas.
- [ ] Agrego badges de shields.io a mis repositorios.
- [ ] Conozco al menos tres extensiones de GitHub Flavored Markdown que no existen en Markdown estandar.
