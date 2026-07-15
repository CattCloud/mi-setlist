## Sprint 1 (Clase 18) — Meta: busco una canción y la agrego a una playlist que sobrevive al recargar
- HU1: Buscar canciones en la API (va primero: casi todo depende de tener resultados)
- HU2: Estados de carga, error y sin-resultados (pegada a la HU1, es la misma pantalla)
- HU3: Crear playlist con nombre propio
- HU4: Agregar canciones a la playlist y persistirlas

## Sprint 2 (Clase 19) — Meta: la playlist se gestiona completa: quitar, ordenar, stats y robustez
- HU5: Quitar canciones y eliminar playlists con modal propio
- HU6: Duración total y estadísticas
- HU7: Ordenar la playlist
- HU8: Restaurar al recargar y resistir datos corruptos

## Dependencias detectadas
- Para HU4 (agregar canciones) necesito antes HU1 (búsqueda) porque sin resultados no hay qué agregar.

## Mi reto técnico principal
La HU que más me intimida es la HU8 porque nunca he validado un JSON corrupto a mano.