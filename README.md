# Sistema MEAL · Proyecto RESURGIR

Un solo sitio, con una sola clave de equipo, que reúne las herramientas MEAL del proyecto RESURGIR (CRS Guatemala, Chiquimula).

| Ruta | Herramienta |
|---|---|
| `/` | Menú del sistema (login con la clave del equipo) |
| `/senales/` | Asistente de señales de cambio |
| `/mapeo/` | Mapeo de actores |
| `/kiss/` | Seguimiento del Plan KISS |

## Cómo funciona el acceso

- La clave es la misma del Asistente de señales de cambio. No está escrita en el código: se guarda solo su hash SHA-256.
- Al entrar desde el menú, la clave queda guardada en la sesión de la pestaña (`sessionStorage`, llave `senales-clave`) y las tres herramientas la reconocen sin volver a pedirla.
- "Cerrar sesión" en el menú la borra. Al cerrar la pestaña también se borra.
- Para cambiar la clave hay que actualizar el hash en los cuatro `index.html`.

## Archivos

- `index.html`: portal y menú.
- `senales/`: asistente de señales de cambio (con su service worker y manifest para funcionar sin internet e instalarse como app).
- `mapeo/`: mapeo de actores.
- `kiss/`: seguimiento del Plan KISS (registro de avance por tarea, tablero de análisis, cambio sistémico RRD y reporte en Excel).
- `logo-resurgir.png`, `icon-192.png`, `icon-512.png`: imágenes compartidas.

## Notas

- El mapeo de actores guarda en tiempo real en una base de datos Supabase (proyecto `resurgir-meal`, tablas `actors` y `notes`): todo el equipo ve los mismos cambios al instante. Si no hay internet o la base no responde, la página usa una copia guardada en el navegador.
- Al entrar por primera vez el mapeo pide un nombre; sirve para mostrar quién hizo cada cambio.
- El seguimiento KISS guarda en la misma base (tabla `kiss_docs`, colecciones `acciones`, `avances`, `revisiones` y `config`) y los archivos de evidencia en el bucket `evidencias`. El botón «Exportar Excel» descarga un libro con cuatro hojas: Acciones, Tareas, Reportes mensuales y Revisiones.
- La estructura del plan (acciones y tareas) se carga en la colección `acciones`; sin ella la página muestra «Aún no hay acciones cargadas en el plan».
- Sitio publicado con GitHub Pages desde la rama `main`.
