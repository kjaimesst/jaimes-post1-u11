# Catalogo API — Unidad 11: Buenas Prácticas y Patrones de Diseño

Post-Contenido 1: Refactorización con SOLID, DAO/DTO y @ControllerAdvice  
**Ingeniería de Sistemas — Universidad de Santander (UDES) 2026**

---

## Arquitectura en Capas

```
┌─────────────────────────────────────────────────────────┐
│                  ProductoController                     │
│          @RestController /api/productos                 │
│   Recibe: ProductoRequestDTO  Envía: ProductoResponseDTO│
└──────────────────────┬──────────────────────────────────┘
                       │ depende de interfaz (DIP)
┌──────────────────────▼──────────────────────────────────┐
│              ProductoService (interfaz)                 │
│              ProductoServiceImpl                        │
│   Aplica SRP: solo lógica de negocio                    │
│   Usa ProductoFactory para conversión DTO <-> Entidad   │
└──────────────┬────────────────────┬─────────────────────┘
               │                    │
┌──────────────▼──────┐  ┌──────────▼────────────────────┐
│  ProductoRepository │  │       ProductoFactory          │
│  (DAO — JpaRepo)    │  │  toEntity() / toResponseDTO()  │
│  findByActivoTrue() │  └───────────────────────────────┘
└──────────────┬──────┘
┌──────────────▼──────┐
│   Producto (Entity) │
│   @Entity / H2 DB   │
└─────────────────────┘

┌─────────────────────────────────────────────────────────┐
│           GlobalExceptionHandler                        │
│           @RestControllerAdvice                         │
│  404 RecursoNoEncontradoException → ApiError JSON       │
│  400 MethodArgumentNotValidException → ApiError JSON    │
│  500 Exception genérica → ApiError JSON                 │
└─────────────────────────────────────────────────────────┘
```

---

## Estructura de Paquetes

```
src/main/java/com/empresa/catalogo/
├── CatalogoApplication.java
├── controller/
│   └── ProductoController.java
├── service/
│   ├── ProductoService.java        (interfaz — DIP)
│   └── ProductoServiceImpl.java    (implementación — SRP)
├── repository/
│   └── ProductoRepository.java     (DAO — JpaRepository)
├── dto/
│   ├── ProductoRequestDTO.java     (entrada con validaciones)
│   └── ProductoResponseDTO.java    (salida sin campos sensibles)
├── entity/
│   └── Producto.java               (entidad JPA)
├── factory/
│   └── ProductoFactory.java        (conversión entidad <-> DTO)
└── exception/
    ├── ApiError.java
    ├── GlobalExceptionHandler.java
    └── RecursoNoEncontradoException.java
```

---

## Requisitos

- Java 17+
- Maven 3.9.x
- Sin base de datos externa (usa H2 en memoria)

---

## Ejecución

```bash
# Compilar
mvn compile

# Ejecutar
mvn spring-boot:run
```

La aplicación inicia en: `http://localhost:8080`  
Consola H2: `http://localhost:8080/h2-console`

---

## Endpoints disponibles

| Método | URL                    | Descripción               |
|--------|------------------------|---------------------------|
| GET    | /api/productos         | Lista productos activos   |
| GET    | /api/productos/{id}    | Buscar producto por ID    |
| POST   | /api/productos         | Crear nuevo producto      |
| DELETE | /api/productos/{id}    | Eliminar producto         |

---

## Ejemplos con curl

**Checkpoint 2 — POST exitoso (201):**
```bash
curl -X POST http://localhost:8080/api/productos \
  -H "Content-Type: application/json" \
  -d '{"nombre":"Laptop","precio":3500000,"categoria":"ELECTRONICA"}'
```
Respuesta esperada:
```json
{"id":1,"nombre":"Laptop","precio":3500000.0,"categoria":"ELECTRONICA"}
```

**Checkpoint 3 — GET recurso inexistente (404):**
```bash
curl http://localhost:8080/api/productos/999
```
Respuesta esperada:
```json
{"status":404,"error":"Not Found","mensaje":"Producto con id 999 no encontrado.","timestamp":"...","path":"/api/productos/999"}
```

**Checkpoint 3 — POST con body vacío (400):**
```bash
curl -X POST http://localhost:8080/api/productos \
  -H "Content-Type: application/json" \
  -d '{}'
```
Respuesta esperada:
```json
{"status":400,"error":"Bad Request","mensaje":"nombre: El nombre es obligatorio; precio: El precio debe ser mayor a cero","timestamp":"...","path":"/api/productos"}
```

---

## Principios SOLID aplicados

| Principio | Implementación |
|-----------|---------------|
| **SRP** — Responsabilidad Única | Cada clase tiene un único propósito: Controller (HTTP), Service (negocio), Repository (datos), Factory (conversión) |
| **DIP** — Inversión de Dependencias | `ProductoController` depende de la interfaz `ProductoService`, no de `ProductoServiceImpl` |

## Patrones aplicados

- **DAO** — `ProductoRepository` extiende `JpaRepository`, abstrae el acceso a datos
- **DTO** — `ProductoRequestDTO` (entrada validada) y `ProductoResponseDTO` (salida controlada)
- **Factory** — `ProductoFactory` centraliza la conversión entre entidad y DTOs
