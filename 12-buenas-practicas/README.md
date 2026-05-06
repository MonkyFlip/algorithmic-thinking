# Modulo 12 - Buenas Practicas y Herramientas

**Nivel:** Intermedio - Avanzado  
**Duracion estimada:** 2 a 3 semanas  
**Prerequisitos:** Modulos 01 al 08 (minimo)

---

## Descripcion

Escribir codigo que funcione es solo el primer paso. Este modulo cubre las practicas y herramientas que distinguen a un desarrollador profesional de uno amateur: control de versiones con Git, pruebas automatizadas, tecnicas de depuracion, codigo limpio y flujos de trabajo colaborativos. Este modulo es transversal y debe aplicarse desde el inicio del aprendizaje.

---

## Objetivos de aprendizaje

Al finalizar este modulo, el estudiante sera capaz de:

- Usar Git de forma profesional: ramas, commits atomicos, resolcion de conflictos.
- Escribir y ejecutar pruebas unitarias e de integracion.
- Aplicar principios de codigo limpio en cualquier lenguaje.
- Depurar programas usando un depurador (debugger) en lugar de print statements.
- Configurar un flujo de trabajo basico de CI con GitHub Actions.

---

## Contenido

### 12.1 Control de versiones con Git

- Por que Git: historial, colaboracion, revertir cambios.
- Conceptos clave: repositorio, commit, rama (branch), merge, rebase.
- Comandos esenciales: init, clone, add, commit, push, pull, status, log, diff.
- Estrategias de ramificacion: Git Flow, GitHub Flow, trunk-based development.
- Commits atomicos: un commit = un cambio logico.
- Mensajes de commit: convencion Conventional Commits.
- Resolver conflictos de merge: estrategia y herramientas.
- .gitignore: que no debe estar en el repositorio nunca.

```bash
# Flujo tipico de trabajo
git checkout -b feat/nueva-funcionalidad
# ... hacer cambios ...
git add archivo.py
git commit -m "feat: agrega validacion de email en registro"
git push origin feat/nueva-funcionalidad
# Abrir Pull Request en GitHub
```

### 12.2 GitHub y flujo colaborativo

- Fork, Pull Request y Code Review.
- Issues: documentar bugs y tareas.
- GitHub Actions: automatizacion basica (ejecutar tests al hacer push).
- Proteccion de ramas: requerir Pull Request y tests verdes antes de merge.
- README, LICENSE, CONTRIBUTING.md: documentacion de repositorio profesional.

### 12.3 Testing

- Por que hacer pruebas: detectar regresiones, documentar comportamiento.
- Piramide de pruebas: unitarias, integracion, end-to-end.
- Pruebas unitarias: probar una sola unidad de logica en aislamiento.
- Mocks y stubs: aislar dependencias externas.
- TDD (Test-Driven Development): escribir el test antes que el codigo.
- Cobertura de codigo: que mide, que no mide, y por que 100% no es el objetivo.
- Frameworks por lenguaje: pytest (Python), Jest (JavaScript), JUnit 5 (Java), xUnit (C#).

```python
# Ejemplo de test unitario en Python con pytest
def calcular_descuento(precio, porcentaje):
    if porcentaje < 0 or porcentaje > 100:
        raise ValueError("Porcentaje invalido")
    return precio * (1 - porcentaje / 100)

def test_descuento_normal():
    assert calcular_descuento(100, 20) == 80.0

def test_descuento_porcentaje_invalido():
    with pytest.raises(ValueError):
        calcular_descuento(100, 150)
```

### 12.4 Codigo limpio

- Nombres que revelan intencion: variables, funciones y clases descriptivas.
- Funciones pequenas: una funcion, una responsabilidad.
- Comentarios: cuando son necesarios y cuando son una senal de codigo confuso.
- Evitar numeros magicos: usar constantes nombradas.
- DRY (Don't Repeat Yourself): extraer logica repetida.
- Formateo y estilo consistente: linters y formatters automaticos.
  - Python: black, flake8, ruff.
  - JavaScript: ESLint, Prettier.
  - Java: Checkstyle.
  - Go: gofmt (integrado en el lenguaje).

### 12.5 Depuracion (Debugging)

- El proceso de depuracion: reproducir, aislar, identificar, corregir, verificar.
- Usar el depurador del IDE: breakpoints, step over, step into, step out, watch variables.
- Depuracion de programas remotos y en contenedores Docker.
- Lectura de stack traces: como interpretar el error desde abajo hacia arriba.
- Estrategia de "dividir y conquistar": acotar el rango del bug.
- Rubber duck debugging: explicar el codigo en voz alta.
- Logs estructurados: diferencia entre print para debug y logging para produccion.

### 12.6 Documentacion tecnica

- Docstrings y comentarios de API.
- Generar documentacion desde el codigo: Sphinx (Python), JSDoc (JavaScript).
- OpenAPI/Swagger: documentar APIs REST.
- ADR (Architecture Decision Records): documentar decisiones de arquitectura.
- README efectivo: descripcion, instalacion, uso, contribucion, licencia.

---

## Ejercicios recomendados

### Ejercicio 12.1 - Git interactivo
Crea un repositorio, realiza 5 commits en una rama de feature, haz merge a main, simula un conflicto al editar la misma linea desde dos ramas y resuelvelo. Documenta cada paso en un archivo `PRACTICA_GIT.md`.

### Ejercicio 12.2 - Suite de pruebas
Toma el codigo del ejercicio 6.1 (calculadora de estadisticas) y escribe una suite de pruebas unitarias con al menos 10 casos de prueba: valores normales, valores extremos, listas vacias y tipos incorrectos.

### Ejercicio 12.3 - TDD
Implementa una clase `Carrito` de compras usando TDD: escribe el test, verifica que falla, implementa el codigo minimo para que pase, refactoriza. Operaciones: agregar item, quitar item, calcular total, aplicar cupon de descuento.

### Ejercicio 12.4 - GitHub Actions
Configura un workflow de GitHub Actions que ejecute los tests del ejercicio 12.2 automaticamente en cada push y Pull Request. El workflow debe fallar si algun test no pasa.

### Ejercicio 12.5 - Refactorizacion con codigo limpio
Se proporciona un archivo `codigo_sucio.py` con funciones de 80+ lineas, variables de un caracter y numeros magicos. Refactorizalo aplicando los principios de codigo limpio. Asegurate de que los tests pasen antes y despues del refactor.

---

## Estructura de archivos sugerida

```
12-buenas-practicas/
├── README.md
├── teoria/
│   ├── 01-git-profesional.md
│   ├── 02-github-colaborativo.md
│   ├── 03-testing.md
│   ├── 04-codigo-limpio.md
│   ├── 05-debugging.md
│   └── 06-documentacion.md
├── ejemplos/
│   ├── .gitignore.ejemplo
│   ├── conventional_commits.md
│   ├── test_unitarios_ejemplo.py
│   ├── codigo_limpio_antes.py
│   ├── codigo_limpio_despues.py
│   └── .github/
│       └── workflows/
│           └── tests.yml
├── ejercicios/
│   ├── codigo_sucio.py
│   ├── enunciados.md
│   └── soluciones/
│       ├── ejercicio-02-tests.py
│       ├── ejercicio-03-tdd-carrito.py
│       └── ejercicio-05-refactor.py
└── recursos.md
```

---

## Notas de documentacion

El `README.md` de este modulo debe incluir:

- Una seccion "Checklist de Pull Request" que el estudiante pueda usar antes de enviar codigo a revision.
- Una guia rapida de los comandos Git mas usados en el dia a dia (cheatsheet de una pagina).
- Ejemplos de mensajes de commit buenos y malos con explicacion.
- Una plantilla de `.github/workflows/tests.yml` lista para copiar y pegar.

---

## Antes de continuar al modulo 13

Verifica que puedes responder con confianza:

- [ ] Trabajo exclusivamente con ramas y nunca hago commits directamente a main.
- [ ] Mis commits son atomicos y tienen mensajes descriptivos en formato Conventional Commits.
- [ ] Escribo pruebas unitarias para cualquier funcion con logica de negocio.
- [ ] Uso el depurador de mi IDE en lugar de prints para encontrar bugs.
- [ ] Mi codigo sigue convenciones de estilo verificadas por un linter automatico.
