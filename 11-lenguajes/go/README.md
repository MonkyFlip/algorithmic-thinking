# Lenguaje: Go

**Version recomendada:** Go 1.22+  
**Duracion estimada:** 2 semanas  
**Caso de uso principal:** Microservicios, herramientas CLI, infraestructura, servicios de alto rendimiento

---

## Por que Go

Go fue disenado por Google con un objetivo claro: simplicidad, compilacion rapida y concurrencia nativa. No tiene clases tradicionales, herencia ni excepciones. Su modelo de concurrencia con goroutines y canales es uno de los mas elegantes de cualquier lenguaje moderno. Es el lenguaje detras de Docker, Kubernetes y Terraform.

---

## Instalacion y entorno

```bash
# Descargar desde golang.org/dl
# Verificar instalacion
go version

# Inicializar modulo
mkdir mi-app && cd mi-app
go mod init github.com/usuario/mi-app

# Ejecutar
go run main.go

# Compilar binario
go build -o mi-app .
```

---

## Contenido

### 11.5.1 Caracteristicas del lenguaje

- Tipado estatico con inferencia de tipos (`:=`).
- Compilado a binario nativo: sin JVM, sin interprete.
- Sin herencia: composicion por embedding.
- Interfaces implicitas: si implementas los metodos, implementas la interfaz.
- Manejo de errores explicito: no hay excepciones, se retorna `error`.
- Recolector de basura integrado.

### 11.5.2 Sintaxis y estructuras

- Variables: `var`, `:=`, tipos basicos.
- Structs: la unidad de organizacion de datos en Go.
- Metodos sobre structs (no clases).
- Interfaces: contrato implicito.
- Arrays y slices: la diferencia es critica.
- Maps: tabla hash nativa.
- Punteros: Go tiene punteros pero no aritmetica de punteros.

### 11.5.3 Manejo de errores

- El patron `if err != nil`: explicito, verbose, pero predecible.
- Errores personalizados con `errors.New` y tipos de error.
- Wrapping de errores: `fmt.Errorf("operacion X: %w", err)`.
- Panic y recover: el equivalente a excepciones, solo para casos criticos.

### 11.5.4 Concurrencia con goroutines y canales

- Goroutines: hilos ligeros iniciados con `go funcion()`.
- Canales (channels): comunicacion tipada entre goroutines.
- Canales con buffer vs sin buffer.
- Select: esperar en multiples canales.
- sync.WaitGroup: sincronizar finalizacion de goroutines.
- sync.Mutex: seccion critica para datos compartidos.
- El mantra de Go: "comparte memoria comunicando, no comuniques compartiendo memoria".

---

## Ejercicios recomendados

### Ejercicio G.1
Implementa una funcion concurrente que calcule el factorial de N numeros en paralelo usando goroutines y recolecte los resultados con un canal.

### Ejercicio G.2
Crea un servidor HTTP con el paquete `net/http` estandar que exponga dos endpoints: GET /ping y POST /eco (devuelve el cuerpo recibido). Sin frameworks externos.

### Ejercicio G.3
Implementa un worker pool: N goroutines trabajadoras que toman tareas de un canal de entrada y envian resultados a un canal de salida. Procesa una lista de 100 URLs y verifica cuales responden (usa un mock).

---

## Archivos sugeridos

```
11-lenguajes/go/
├── README.md
├── 01_sintaxis_basica/
│   └── main.go
├── 02_structs_interfaces/
│   └── main.go
├── 03_errores/
│   └── main.go
├── 04_goroutines/
│   └── main.go
├── ejercicios/
│   ├── g1_factorial_concurrente/
│   │   └── main.go
│   ├── g2_servidor_http/
│   │   └── main.go
│   └── g3_worker_pool/
│       └── main.go
└── recursos.md
```
