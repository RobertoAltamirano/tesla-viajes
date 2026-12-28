# Ruta y carga

Planificador de viajes para el navegador del auto (Tesla u otros eléctricos) que usa cargadores públicos (no Tesla).

- Escribe origen y destino (o usa tu ubicación), elige marca y modelo y % de batería.
- Calcula la ruta (OSRM), busca cargadores CCS2 / Tipo 2 a lo largo del camino y propone paradas con % de llegada, % objetivo y minutos de carga estimados.
- "No usar este" descarta un cargador y recalcula.

Fuentes de cargadores, en orden de prioridad:

1. [cargadorespublicos.cl](https://cargadorespublicos.cl/), el registro oficial de la SEC y el Ministerio de Energía de Chile: potencia por conector, estado en línea y precio. No necesita clave.
2. [Open Charge Map](https://openchargemap.org), opcional, con una clave gratuita que queda guardada solo en el navegador (localStorage), nunca en este repo.
3. OpenStreetMap (Overpass). Cuando no indica enchufes, la potencia es una estimación y la app lo advierte.

Todo está en `index.html` (Leaflet + OpenStreetMap). Publicado con GitHub Pages desde la rama `main`.
