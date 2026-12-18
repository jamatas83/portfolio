---
title: "Docker Compose: organización del homelab"
description: "Inventario de servicios y notas de despliegue y mantenimiento de contenedores."
status: "Implementado · documentación inicial"
---
## Contexto

Utilizo **Docker Compose** para administrar los contenedores del homelab, **Dockhand** como interfaz de gestión de stacks y **Cockpit** como panel de administración del servidor.

## Inventario de servicios

| Servicio | Función |
| --- | --- |
| Nextcloud | Sincronización de archivos entre equipos y móvil |
| Immich | Autogestión de fotos |
| Jellyfin | Servidor multimedia |
| Jellyseerr | Solicitud de contenido sobre Jellyfin |
| Sonarr / Radarr / Bazarr | Gestión de series, películas y subtítulos |
| Prowlarr | Gestión centralizada de indexadores |
| qBittorrent | Cliente de descarga |
| Cockpit / Dockhand | Administración del servidor y de los stacks |

El acceso remoto a los servicios seleccionados se hace mediante Cloudflare Tunnel (ver la sección de redes), sin publicar puertos en el router.

## Notas de operación

- Un stack por archivo Compose, con volúmenes persistentes fuera de los contenedores.
- Actualizaciones manuales y revisadas: `docker compose pull` + `up -d` tras comprobar cambios.
- Copias de seguridad de las configuraciones y de los datos de Nextcloud e Immich (pendiente de automatizar, ver roadmap).

> **Nota de privacidad:** en esta página no se publican credenciales, tokens, IP privadas ni rutas internas reales.