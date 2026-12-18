---
title: "Mis contenedores: Docker Compose en el homelab"
description: "Qué servicios tengo montados, cómo los organizo y cómo los mantengo."
status: "Implementado"
---
## Cómo los organizo

Todos mis servicios corren en contenedores administrados con **Docker Compose**: un fichero por stack, con los volúmenes de datos fuera de los contenedores para poder actualizar o restaurar sin perder nada. El día a día lo llevo desde **Dockhand** (gestión de stacks) y **Cockpit** (el anfitrión); [aquí](/laboratorio/administracion/) cuento cómo las uso.

## Lo que tengo montado

| Stack | Servicios | Para qué lo uso |
| --- | --- | --- |
| media | Jellyfin, Jellyseerr, Sonarr, Radarr, Bazarr, Prowlarr, qBittorrent | Mi servidor multimedia y su cadena de gestión de contenido |
| immich | Immich (server, machine-learning, postgres, redis) | Autogestión de mis fotos |
| nextcloud | Nextcloud + PostgreSQL | Sincronización de archivos entre mis equipos y el móvil |
| cloudflared | cloudflared | El túnel de acceso remoto |
| dockhand | Dockhand | Gestión de los propios contenedores |
| flaresolverr | FlareSolverr | Lo usa la cadena de media para algunos indexadores |

El acceso remoto a los servicios seleccionados pasa por Cloudflare Tunnel (ver la sección de redes); no publico puertos en el router.

## Cómo los mantengo

- **Actualizaciones manuales y revisadas:** Dockhand me avisa de las imágenes con update disponible, pero antes de aplicarlas echo un vistazo a los cambios. `docker compose pull` + `up -d` cuando toca.
- **Copias de seguridad:** las configuraciones y los datos de Nextcloud e Immich los respaldo a mano; automatizarlo es de mis pendientes (ver roadmap).
- **Principio de privacidad:** aquí no publico credenciales, tokens, IPs privadas ni rutas internas reales.