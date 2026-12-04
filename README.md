# API REST de productos con Node.js y Docker

API de práctica con Express. Permite crear, consultar, actualizar y eliminar productos. Los datos se mantienen en memoria mientras el servicio está en ejecución.

## Ejecutar con Docker

```bash
docker build -t api-productos .
docker run --rm -p 3000:3000 api-productos
```

También puedes ejecutar `npm ci` y luego `node server.js`.

## Endpoints

| Método | Ruta | Acción |
| --- | --- | --- |
| GET | `/productos` | Listar productos |
| GET | `/productos/:id` | Consultar un producto |
| POST | `/productos` | Crear un producto con `nombre` y `precio` |
| PUT | `/productos/:id` | Actualizar un producto |
| DELETE | `/productos/:id` | Eliminar un producto |

## Estructura

- [server.js](server.js) contiene la aplicación y sus rutas.
- [package-lock.json](package-lock.json) fija las versiones instaladas por npm.
- [Dockerfile](Dockerfile) define cómo instalar y ejecutar la API en el contenedor.
