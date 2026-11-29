# TP13 - Salas: consultas web y MongoDB

Aplicación de gestión de reservas desarrollada con Node.js, Express, EJS, Mongoose y MongoDB Atlas.

## Requisitos

- Node.js 20.19 o superior.
- npm.
- Una base de datos MongoDB accesible desde la computadora.

## Instalación

Desde la carpeta raíz del proyecto:

```bash
npm ci
```

Copiar `.env.example` como `.env` y configurar las variables:

```env
PORT=3000
NODE_ENV=development
MONGODB_URI=mongodb+srv://USUARIO:CLAVE@HOST/reservas_salas_u13?retryWrites=true&w=majority
```

Reemplazar `USUARIO`, `CLAVE` y `HOST` por los datos reales de MongoDB Atlas. No compartir ni subir el archivo `.env`.

En MongoDB Atlas, comprobar que la IP esté habilitada en Network Access y que el usuario tenga permisos sobre la base de datos.

## Ejecutar

```bash
npm start
```

Abrir:

- Aplicación: http://localhost:3000/
- Reservas: http://localhost:3000/reservas
- Estado del servidor: http://localhost:3000/estado

El servidor se conecta a MongoDB antes de comenzar a escuchar el puerto. Si falla la conexión, revisar `MONGODB_URI`, el acceso de red y los permisos del usuario de base de datos.

## Consultas web

La pantalla `/reservas` permite:

- Buscar por nombre de estudiante mediante `q`.
- Filtrar por sala mediante `sala`.
- Ordenar por estudiante o por cantidad de personas.
- Paginar resultados mediante `pagina` y `limite`.

Ejemplos:

```text
/reservas?q=ana
/reservas?sala=Sala%20Norte
/reservas?orden=personas-asc
/reservas?q=ana&sala=Sala%20Norte&orden=personas-desc&pagina=1&limite=5
```

## Rutas web

| Método | Ruta                     | Acción                            |
| ------ | ------------------------ | --------------------------------- |
| GET    | `/`                      | Página de inicio                  |
| GET    | `/estado`                | Estado del servidor               |
| GET    | `/reservas`              | Listar, buscar, filtrar y ordenar |
| GET    | `/reservas/nueva`        | Mostrar formulario                |
| POST   | `/reservas`              | Crear reserva                     |
| GET    | `/reservas/:id`          | Ver detalle                       |
| GET    | `/reservas/:id/editar`   | Mostrar edición                   |
| POST   | `/reservas/:id/editar`   | Guardar edición                   |
| GET    | `/reservas/:id/eliminar` | Mostrar confirmación              |
| POST   | `/reservas/:id/eliminar` | Confirmar eliminación             |

## API REST

La API está disponible bajo `/api/reservas`.

| Método | Ruta                      | Acción                                |
| ------ | ------------------------- | ------------------------------------- |
| GET    | `/api/reservas`           | Listar reservas                       |
| GET    | `/api/reservas/consultar` | Consultar con criterios y paginación  |
| GET    | `/api/reservas/:id`       | Obtener una reserva                   |
| POST   | `/api/reservas`           | Crear una reserva                     |
| PUT    | `/api/reservas/:id`       | Reemplazar los siete campos editables |
| PATCH  | `/api/reservas/:id`       | Actualizar `personas` y/o `estado`    |
| DELETE | `/api/reservas/:id`       | Eliminar una reserva                  |

Para POST, PUT y PATCH enviar `Content-Type: application/json` y un cuerpo JSON. PUT requiere exactamente `estudiante`, `email`, `sala`, `fecha`, `turno`, `personas` y `estado`.

## Comprobaciones

```bash
npm run check
node --env-file=.env scripts/comprobar-conexion.js
```

`npm run check` ejecuta Prettier y ESLint. El script de conexión comprueba el acceso a MongoDB sin iniciar el servidor web.

## Seguridad

- No subir `.env`, contraseñas ni URI reales de MongoDB.
- No subir `node_modules`; se recupera con `npm ci`.
- La aplicación de práctica no implementa autenticación ni autorización de usuarios.
