Welcome to the parcial_2do_corte wiki!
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
