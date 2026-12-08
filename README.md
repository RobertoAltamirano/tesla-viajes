# Viajes en Model Y

Planificador de viajes para el navegador del Tesla Model Y que usa cargadores públicos (no Tesla) de [Open Charge Map](https://openchargemap.org).

- Escribe origen y destino (o usa tu ubicación), elige versión del auto y % de batería.
- Calcula la ruta (OSRM), busca cargadores CCS2 / Tipo 2 a lo largo del camino y propone paradas con % de llegada, % objetivo y minutos de carga estimados.
- "No usar este" descarta un cargador y recalcula.

La primera vez pide una API key gratuita de Open Charge Map; queda guardada solo en el navegador (localStorage), nunca en este repo.

Todo está en `index.html` (Leaflet + OpenStreetMap). Publicado con GitHub Pages desde la rama `main`.
