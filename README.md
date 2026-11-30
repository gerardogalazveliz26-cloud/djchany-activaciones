# DJ Chany · Activaciones

Aquí guarda el **DJ Chany Panel** las activaciones de los equipos **DJ Chany IPTV** (desde la versión 1.3.0).

- Cada equipo tiene un archivo `activaciones/<id>.json` **cifrado con AES-256-GCM**. La clave sale del código del equipo (`DJ-XXXXX-XXXXX`), así que sin el código no se puede leer.
- El repositorio debe ser **público**: los equipos leen su activación sin token.
- El token del panel necesita acceso **solo a este repositorio**, con permiso *Contents: Read and write*. No da acceso a `smart-box-connect` ni a NexumID.
