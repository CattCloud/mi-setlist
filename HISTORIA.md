# Mi Setlist — Historias de usuario del MVP

**Modalidad:** 1 desarrollador · 2 sprints · 1 sesión de trabajo por sprint
**Alcance:** exclusivamente las 10 funcionalidades del MVP. Nada fuera de él.
**Nota de lectura:** los criterios de aceptación describen **resultados observables en pantalla**, no cómo se implementan.

Cobertura de las 10 funcionalidades del MVP → 11 historias (la persistencia se parte en "guardar/restaurar" y "recuperación ante corrupción", que son resultados distintos en pantalla).

---

## Sprint 1 — Núcleo: buscar, crear y coleccionar

> Objetivo del sprint: al terminar, puedo buscar música real, crear playlists, meterles canciones, verlas con su fecha y que todo siga ahí al recargar.

### HU-01 · Buscar canciones en el catálogo
**Como** melómano que arma su colección, **quiero** buscar canciones por artista o por título, **para** descubrir temas y ver su información antes de guardarlos.

- Al escribir un término y lanzar la búsqueda, aparece una lista de resultados y cada uno muestra carátula, nombre de la canción, artista y duración.
- La duración de cada resultado se ve en formato minutos:segundos (ej. `3:45`).
- La búsqueda responde igual si escribo el nombre de un artista o el título de una canción.
- Al hacer una nueva búsqueda, los resultados anteriores se reemplazan por los nuevos.

### HU-02 · Comunicar el estado de la búsqueda
**Como** usuario, **quiero** saber en todo momento qué está pasando con mi búsqueda, **para** no quedarme mirando una pantalla en blanco sin entender qué ocurre.

- Mientras la búsqueda está en curso, veo un indicador de carga.
- Si la búsqueda no encuentra coincidencias, veo un mensaje amigable que me invita a probar con otro término.
- Si el servicio de música falla, veo un mensaje de error claro en lugar de resultados.
- Antes de mi primera búsqueda, la zona de resultados muestra un estado inicial que me orienta sobre qué hacer.

### HU-03 · Crear playlists con nombre propio
**Como** usuario organizado, **quiero** crear playlists con el nombre que yo elija (ej. "Road trip", "Ensayo sábado"), **para** agrupar mi música según la ocasión.

- Al escribir un nombre y crear la playlist, esta aparece de inmediato en mi lista de playlists.
- La playlist recién creada aparece vacía y lista para recibir canciones.
- Si intento crear una playlist sin nombre, no se crea y el sistema me lo indica.
- Puedo crear varias playlists y todas conviven visibles en la lista.

### HU-04 · Agregar canciones a una playlist
**Como** usuario, **quiero** agregar canciones desde los resultados de búsqueda a una playlist, **para** ir armando mi colección tema por tema.

- Desde cada resultado de búsqueda puedo elegir a qué playlist agregarlo.
- Al agregar una canción, recibo una señal visible de que se guardó.
- El número de canciones de la playlist se actualiza al agregar.
- Puedo seguir agregando canciones a distintas playlists sin perder mi búsqueda actual.

### HU-05 · Ver el contenido de una playlist
**Como** usuario, **quiero** abrir una playlist y ver las canciones que contiene, **para** revisar lo que he reunido.

- Al seleccionar una playlist, veo la lista de sus canciones con carátula, nombre, artista y duración.
- Cada canción muestra la fecha en que la agregué.
- Si la playlist no tiene canciones todavía, veo un mensaje amigable de estado vacío.
- Mientras reviso la playlist, su nombre es visible.

### HU-06 · Persistir y restaurar mis datos
**Como** usuario, **quiero** que mis playlists sigan ahí cuando recargue o vuelva a abrir la app, **para** no tener que rehacer mi trabajo cada vez.

- Tras recargar la página, mis playlists y sus canciones siguen presentes.
- La fecha en que agregué cada canción se muestra correctamente después de recargar.
- Los cambios que hago (crear una playlist, agregar canciones) se conservan al volver a entrar.

---

## Sprint 2 — Gestión, análisis y robustez

> Objetivo del sprint: al terminar, puedo hacer limpieza con seguridad, entender mi música con métricas, ordenarla a mi gusto y que la app no se rompa aunque los datos guardados se dañen.

### HU-07 · Quitar canciones y eliminar playlists con confirmación
**Como** usuario, **quiero** quitar canciones o eliminar playlists completas con una confirmación previa, **para** hacer limpieza sin borrar algo por accidente.

- Al pedir quitar una canción, aparece un cuadro de confirmación antes de que desaparezca.
- Al pedir eliminar una playlist, la confirmación indica qué playlist se va a eliminar.
- Si confirmo, el elemento desaparece de la pantalla; si cancelo, todo queda tal como estaba.
- La confirmación es una ventana propia de la app, no el aviso genérico del navegador.

### HU-08 · Ver la duración total de la playlist
**Como** usuario, **quiero** ver la duración total de una playlist en un formato legible, **para** saber de un vistazo cuánto dura mi música.

- Cada playlist muestra la suma de la duración de todas sus canciones.
- La duración total se presenta en formato legible tipo "1 h 23 min".
- Al agregar o quitar una canción, la duración total se actualiza.
- Una playlist vacía muestra una duración de cero de forma clara.

### HU-09 · Ver estadísticas de la playlist
**Como** usuario, **quiero** ver estadísticas de una playlist, **para** conocer el perfil de mi colección.

- La playlist muestra la cantidad total de canciones.
- La playlist muestra el género más frecuente entre sus canciones.
- La playlist muestra el artista más repetido.
- Las estadísticas se actualizan cuando agrego o quito canciones.

### HU-10 · Ordenar las canciones de una playlist
**Como** usuario, **quiero** ordenar las canciones de una playlist, **para** encontrarlas según me convenga en cada momento.

- Puedo ordenar por más recientes y por más antiguas, según cuándo agregué cada canción.
- Puedo ordenar alfabéticamente.
- Al elegir un criterio de orden, la lista se reordena a la vista de inmediato.
- El orden elegido se mantiene mientras sigo revisando la playlist.

### HU-11 · Recuperarse ante datos corruptos
**Como** usuario, **quiero** que la app no se rompa si mis datos guardados se dañan, **para** poder seguir usándola sin quedar bloqueado.

- Si los datos guardados están dañados, la app carga igual, sin quedar en blanco ni congelada.
- En ese caso, veo una opción clara de "Empezar de cero".
- Al elegir "Empezar de cero", la app queda lista para usarse con un estado limpio.

---

## Trazabilidad MVP → Historias

| # | Funcionalidad del MVP | Historia | Sprint |
|---|---|---|---|
| 1 | Buscar canciones (carátula, nombre, artista, duración) | HU-01 | 1 |
| 2 | Estados de búsqueda (carga, error, sin resultados) | HU-02 | 1 |
| 3 | Crear playlists con nombre propio | HU-03 | 1 |
| 4 | Agregar canciones desde los resultados | HU-04 | 1 |
| 5 | Ver contenido de la playlist + fecha de agregado | HU-05 | 1 |
| 6 | Quitar canciones / eliminar playlists con modal | HU-07 | 2 |
| 7 | Duración total legible | HU-08 | 2 |
| 8 | Estadísticas (cantidad, género, artista) | HU-09 | 2 |
| 9 | Ordenar canciones | HU-10 | 2 |
| 10 | Persistir y restaurar · recuperación ante corrupción | HU-06 · HU-11 | 1 · 2 |