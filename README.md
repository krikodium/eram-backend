# eram-backend

API REST de [ERAM](https://github.com/krikodium/eram), la plataforma de concientización y detección temprana de autismo.

## Stack

- **Node.js + Express 5**
- **PostgreSQL** (`pg`)
- `helmet` para cabeceras de seguridad y `express-validator` para validación de entrada
- Deploy en **Render**

## Endpoints

| Método | Ruta | Descripción |
| --- | --- | --- |
| GET | `/` | Healthcheck del servicio |
| GET | `/api/productos` | Listado de productos |
| GET | `/api/categorias` | Listado de categorías |

## Correr localmente

```bash
npm install
npm start
```

Variables de entorno en un archivo `.env`: credenciales de PostgreSQL y, si hace falta, el puerto (`PORT`, por defecto 3001).

## Estructura

```
index.js          # arranque del servidor y registro de rutas
src/config        # configuración y conexión a la base
src/controllers   # lógica de cada recurso
src/routes        # definición de endpoints
```
