Welcome to the parcial_2do_corte wiki!

# 📘 Proyecto: API de Gestión de Tareas — Parcial Nº2

## 📋 Descripción
Este proyecto implementa una **API RESTful** para la **gestión de tareas**, desarrollada con **Node.js** y **Express**, aplicando una **arquitectura por capas** que separa claramente las responsabilidades en módulos especializados.  
Cada capa cumple un rol definido para garantizar la mantenibilidad, escalabilidad y claridad del código.

Cumple los lineamientos del **Parcial Nº2 – Desarrollo de Software II**, garantizando un diseño modular, limpio y alineado con buenas prácticas de desarrollo backend.

---

## 🧱 Arquitectura por capas

La aplicación está diseñada bajo una **arquitectura por capas**, donde cada una tiene una responsabilidad específica:

| Capa | Carpeta | Responsabilidad |
|------|----------|------------------|
| **Controller** | `/controller` | Maneja las rutas HTTP (peticiones y respuestas del cliente). |
| **Service** | `/service` | Contiene la lógica de negocio y las validaciones. |
| **Repository** | `/repository` | Administra los datos y simula la persistencia en memoria. |
| **Model** | `/model` | Define la estructura de la entidad `Task`. |
| **DTO (Data Transfer Object)** | `/dto` | Define el formato de los datos de entrada desde el cliente. |

---


## 📚 Endpoints disponibles

| Método     | Endpoint            | Descripción                      |
| ----------- | ------------------- | -------------------------------- |
| **POST**   | `/tasks`            | Crea una nueva tarea             |
| **GET**    | `/tasks`            | Lista todas las tareas           |
| **GET**    | `/tasks?status=...` | Filtra tareas por estado         |
| **PATCH**  | `/tasks/:id/status` | Actualiza el estado de una tarea |
| **DELETE** | `/tasks/:id`        | Elimina una tarea                |
| **GET**    | `/tasks/overdue`    | Lista tareas vencidas            |

---

## 🧠 Notas técnicas

- El servidor se ejecuta en el puerto **3000**.  
- Los datos se almacenan **en memoria** mediante el arreglo `tasks[]` del repositorio.  
- Al reiniciar el servidor, las tareas se eliminan (no hay persistencia real).  
- La aplicación sigue los principios de **separación de responsabilidades**:

  - El **controller** gestiona las peticiones y respuestas.  
  - El **service** contiene la lógica de negocio.  
  - El **repository** maneja los datos.  
  - El **model** define la estructura de una tarea.  
  - El **dto** controla los datos que llegan desde el cliente.  

---





```markdown
# 🚀 Prueba los endpoints en Postman

Abre Postman y sigue las siguientes instrucciones.

## 1️⃣ Crear una nueva tarea

- **Método:** POST
- **URL:** `http://localhost:3000/tasks`

### Body → raw → JSON

```json
{
  "title": "Estudiar para el parcial",
  "description": "Repasar arquitectura por capas",
  "dueDate": "2025-10-25"
}
```

### Respuesta esperada (201 Created):

```json
{
  "id": 1,
  "title": "Estudiar para el parcial",
  "description": "Repasar arquitectura por capas",
  "status": "pending",
  "dueDate": "2025-10-25"
}
```

## Obtener todas las tareas

- **Método:** GET
- **URL:** `http://localhost:3000/tasks`

### Respuesta esperada (200 OK):

```json
[
  {
    "id": 1,
    "title": "Estudiar para el parcial",
    "description": "Repasar arquitectura por capas",
    "status": "pending",
    "dueDate": "2025-10-25"
  }
]
```

## Filtrar tareas por estado

- **Método:** GET
- **URL:** `http://localhost:3000/tasks?status=pending`

Esto devolverá solo las tareas con estado "pending".

## 4️⃣ Actualizar el estado de una tarea

- **Método:** PATCH
- **URL:** `http://localhost:3000/tasks/1/status`

### Body → raw → JSON

```json
{
  "status": "completed"
}
```
```
## 👨‍💻 Autor

**Nombre:** Robinson Amaya  
**Materia:** Desarrollo de Software II  
**Institución:** Unicatólica  
**Año:** 2025
