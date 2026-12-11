# Portafolio geoespacial – Antonella Dávila

Sitio estático HTML para publicar con GitHub Pages.

## Publicación
1. Crear un repositorio público en GitHub.
2. Subir `index.html` a la raíz del repositorio.
3. Abrir **Settings → Pages**.
4. En **Build and deployment**, elegir **Deploy from a branch**, rama `main` y carpeta `/ (root)`.
5. Guardar y esperar la URL publicada.

## Contenido
- Perfil profesional y fotografía integrada en el HTML (data URI).
- Visor OpenLayers con WMS de GeoServer y mapa base Esri World Imagery.
- Gestión de descargas KML por estudiante, basada en el inventario `Estudiantes_capas.pdf`.
- Mapa embebido de QGIS Cloud.

## Requisitos externos
La página carga OpenLayers y Proj4 desde jsDelivr y consume servicios públicos de GeoServer, Esri y QGIS Cloud. La disponibilidad de descargas depende de WFS y de que GeoServer admita KML para cada capa.
