# API de Gestión de Estudiantes

Práctica para **Programación II** desarrollada con Python, FastAPI y SQLite. Permite probar un CRUD completo desde Postman.

## 1. Preparar el proyecto

Abra la carpeta en VS Code y ejecute en la terminal:

### Windows

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

### Linux o macOS

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## 2. Ejecutar la API

```bash
uvicorn main:app --reload
```

Dirección de la API: `http://127.0.0.1:8000`

Documentación automática: `http://127.0.0.1:8000/docs`

La base de datos `estudiantes.db` y su tabla se crean automáticamente al iniciar.

## 3. Pruebas en Postman

En las peticiones POST y PUT seleccione **Body > raw > JSON**.

| Operación | Método | URL |
|---|---|---|
| Verificar API | GET | `http://127.0.0.1:8000/` |
| Registrar | POST | `http://127.0.0.1:8000/estudiantes` |
| Listar todos | GET | `http://127.0.0.1:8000/estudiantes` |
| Buscar por ID | GET | `http://127.0.0.1:8000/estudiantes/1` |
| Actualizar | PUT | `http://127.0.0.1:8000/estudiantes/1` |
| Eliminar | DELETE | `http://127.0.0.1:8000/estudiantes/1` |

JSON para registrar o actualizar:

```json
{
  "nombre": "Ana Martínez",
  "cuenta": "20261001",
  "carrera": "Ingeniería en Sistemas",
  "correo": "ana@example.com",
  "edad": 21
}
```

También puede importar en Postman el archivo `API_Estudiantes.postman_collection.json`, que ya contiene todas las peticiones.

## Conceptos que se practican

- API REST y rutas o endpoints.
- Métodos GET, POST, PUT y DELETE.
- Códigos HTTP: 200, 201, 404, 409 y 422.
- Clases y objetos mediante modelos Pydantic.
- Validación de datos.
- Consultas SQL parametrizadas.
- Persistencia con SQLite.
- Pruebas de servicios con Postman.
