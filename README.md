# Biblioteca API

API REST para administrar libros y préstamos de una biblioteca. Está desarrollada con Node.js, Express y SQLite mediante `better-sqlite3`.

## Requisitos

- Node.js (versión LTS recomendada)
- npm
- Visual Studio Code (opcional, para ejecutar `requests.http`)
- Extensión REST Client de Huachao Mao (opcional)

## Instalación

1. Abre una terminal en la carpeta del proyecto.
2. Instala las dependencias:

   ```bash
   npm install
   ```

3. Crea un archivo `.env` en la raíz del proyecto, tomando como referencia `.env.example`:

   ```env
   PORT=3000
   DB_FILE=biblioteca.db
   ```

4. Inicia el servidor en modo desarrollo:

   ```bash
   npm run dev
   ```

   Para iniciar normalmente:

   ```bash
   npm start
   ```

La API estará disponible en `http://localhost:3000`. La base de datos y sus tablas se crean automáticamente al iniciar la aplicación.

## Estructura

```text
biblioteca-api/
├── src/
│   ├── config/db.js
│   ├── controllers/
│   ├── middlewares/
│   ├── models/
│   ├── routes/
│   ├── utils/httpError.js
│   ├── app.js
│   └── server.js
├── requests.http
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

## Modelo de datos

### Tabla `libros`

| Campo | Tipo | Descripción |
|---|---|---|
| id | INTEGER | Identificador autoincremental |
| titulo | TEXT | Título del libro (obligatorio) |
| autor | TEXT | Autor del libro (obligatorio) |
| anio | INTEGER | Año de publicación (opcional) |
| isbn | TEXT | ISBN único (opcional) |
| disponible | INTEGER | 1 disponible; 0 prestado |

### Tabla `prestamos`

| Campo | Tipo | Descripción |
|---|---|---|
| id | INTEGER | Identificador autoincremental |
| libro_id | INTEGER | Referencia al libro |
| nombre_usuario | TEXT | Persona que solicita el préstamo |
| fecha_prestamo | TEXT | Fecha de creación automática |
| fecha_devolucion | TEXT | Fecha de devolución; nula mientras siga prestado |

## Endpoints

### Libros

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/` | Comprueba que la API funciona |
| GET | `/api/libros` | Lista todos los libros |
| GET | `/api/libros?autor=texto` | Filtra libros por autor |
| GET | `/api/libros/:id` | Consulta un libro |
| POST | `/api/libros` | Crea un libro |
| PUT | `/api/libros/:id` | Actualiza un libro |
| DELETE | `/api/libros/:id` | Elimina un libro |

Para crear o actualizar un libro, envía JSON con `titulo` y `autor`; `anio` e `isbn` son opcionales. El ISBN debe ser único.

Ejemplo:

```json
{
  "titulo": "Cien años de soledad",
  "autor": "Gabriel García Márquez",
  "anio": 1967,
  "isbn": "9780307474728"
}
```

### Préstamos

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/prestamos` | Lista los préstamos con el título del libro |
| POST | `/api/prestamos` | Registra un préstamo |
| PUT | `/api/prestamos/:id/devolver` | Registra la devolución |

Para crear un préstamo:

```json
{
  "libro_id": 1,
  "nombre_usuario": "Oscar"
}
```

Un libro no puede prestarse si no existe o si ya está prestado. Al registrar un préstamo, `disponible` cambia a `0`; al devolverlo, cambia a `1`.

## Ejemplos de respuesta

`POST /api/libros` responde `201`:

```json
{ "id": 1, "titulo": "Cien años de soledad", "autor": "Gabriel García Márquez", "anio": 1967, "isbn": "9780307474728", "disponible": 1 }
```

`POST /api/prestamos` responde `201`:

```json
{ "id": 1, "libro_id": 1, "nombre_usuario": "Oscar", "fecha_prestamo": "2026-12-06 18:00:00", "fecha_devolucion": null }
```

## Manejo de errores

La API devuelve respuestas JSON con la propiedad `error`. Entre los códigos utilizados están:

- `400`: faltan datos obligatorios.
- `404`: no se encontró la ruta, el libro o el préstamo.
- `409`: conflicto, por ejemplo ISBN duplicado, libro no disponible o préstamo ya devuelto.
- `500`: error interno del servidor.

## Pruebas

Abre `requests.http` en Visual Studio Code y usa **Send Request** sobre cada solicitud. Ejecútalas en orden sobre una base de datos nueva para que los IDs de ejemplo coincidan. Si ya existen registros, consulta los IDs actuales y ajusta los valores del archivo.

El archivo incluye casos correctos y errores `400`, `404` y `409`.

## Tecnologías

- Node.js
- Express
- SQLite
- better-sqlite3
- dotenv
- nodemon

## Autor

Oscar de Jesús Rodríguez Calleros