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

- El mapa compartido en vivo del mapeo de actores usa la base de datos de claude.ai; fuera de ese entorno la página abre pero indica que no hay conexión con el mapa compartido.
- Sitio publicado con GitHub Pages desde la rama `main`.
