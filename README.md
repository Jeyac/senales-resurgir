# Sistema MEAL · Proyecto RESURGIR

Un solo sitio, con una sola clave de equipo, que reúne las herramientas MEAL del proyecto RESURGIR (CRS Guatemala, Chiquimula).

| Ruta | Herramienta |
|---|---|
| `/` | Menú del sistema (login con la clave del equipo) |
| `/senales/` | Asistente de señales de cambio |
| `/mapeo/` | Mapeo de actores |

## Cómo funciona el acceso

- La clave es la misma del Asistente de señales de cambio. No está escrita en el código: se guarda solo su hash SHA-256.
- Al entrar desde el menú, la clave queda guardada en la sesión de la pestaña (`sessionStorage`, llave `senales-clave`) y las dos herramientas la reconocen sin volver a pedirla.
- "Cerrar sesión" en el menú la borra. Al cerrar la pestaña también se borra.
- Para cambiar la clave hay que actualizar el hash en los tres `index.html`.

## Archivos

- `index.html`: portal y menú.
- `senales/`: asistente de señales de cambio (con su service worker y manifest para funcionar sin internet e instalarse como app).
- `mapeo/`: mapeo de actores.
- `logo-resurgir.png`, `icon-192.png`, `icon-512.png`: imágenes compartidas.

## Notas

- El mapeo de actores guarda en tiempo real en una base de datos Supabase (proyecto `resurgir-meal`, tablas `actors` y `notes`): todo el equipo ve los mismos cambios al instante. Si no hay internet o la base no responde, la página usa una copia guardada en el navegador.
- Al entrar por primera vez el mapeo pide un nombre; sirve para mostrar quién hizo cada cambio.
- Sitio publicado con GitHub Pages desde la rama `main`.
