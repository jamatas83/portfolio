---
title: "Administración: Cockpit y Dockhand"
description: "Las dos herramientas con las que monitorizo el servidor y gestiono los contenedores del homelab."
status: "Implementado"
---
## Cómo organizo la administración

Llevo la administración del homelab en dos capas, una por cada nivel del sistema:

- **Cockpit** para el servidor anfitrión: recursos, servicios, logs y terminal.
- **Dockhand** para lo que hay dentro de Docker: contenedores y stacks de Compose.

Me sirve para no depender de la consola para el día a día, pero tampoco para creer que la interfaz sustituye entender lo que hago: ambas son herramientas de apoyo, y las decisiones (qué se actualiza, qué se expone, cómo se restaura) las sigo tomando yo.

## Cockpit: el servidor

Cockpit lo instalé como paquete .deb directamente en Debian 13, no como contenedor: tiene que ver el sistema real (unidades systemd, discos, journals), y así es más simple de mantener porque se actualiza con el `apt` habitual.

Lo que más uso:

- **Visión general** de CPU, memoria y disco. El ZimaBlade tiene 4 núcleos y 15.5 GB de RAM, y me gusta vigilar que el uso no se dispare cuando algo falla.
- **Servicios systemd**: arrancar, parar y revisar el estado de todo lo que corre en el anfitrión, incluido el propio `cloudflared`.
- **Journals** para consultar logs sin abrir una sesión SSH.
- **Terminal** web, que acabo usando cuando SSH no está a mano.

Solo lo acceso desde la red local. No tiene ningún sentido exponer un panel con control total del servidor a Internet, y para el acceso remoto ya tengo Cloudflare Tunnel con autenticación para lo que de verdad necesito ver fuera de casa.

## Dockhand: los contenedores

Dockhand lo tengo como contenedor más (imagen `fnsys/dockhand`), con acceso al socket de Docker del anfitrión. Es la herramienta con la que trabajo a diario: ahora mismo gestiona **16 contenedores** repartidos en stacks:

| Stack | Contenido |
| --- | --- |
| media | Jellyfin, Sonarr, Radarr, Bazarr, Prowlarr, qBittorrent, Jellyseerr |
| immich | Immich (server, machine-learning, postgres, redis) |
| nextcloud | Nextcloud y su PostgreSQL |
| cloudflared | El túnel de Cloudflare |
| dockhand | La propia instancia de Dockhand |
| flaresolverr | FlareSolverr |

Lo que hago con él normalmente:

- Revisar el **estado y los logs** de los contenedores sin entrar por SSH.
- **Actualizar** imágenes y stacks: Dockhand avisa de las actualizaciones disponibles (en el último vistazo llevaba 5 pendientes), pero las aplico revisando antes los cambios, no a ciegas.
- Levantar o parar servicios sueltos cuando toco algo.

Al igual que con Cockpit, Dockhand no se expone a Internet directamente: tiene el control de Docker, o sea el control total del anfitrión, y eso no lo publico en la red pública.

## Lo que aprendí montando esto

- Separar "servidor" y "contenedores" en dos herramientas distintas me aclaró mucho el día a día: cuando algo va mal, lo primero es mirar si el problema es del anfitrión (Cockpit) o de un stack (Dockhand).
- Tener las actualizaciones de contenedores a la vista ayuda, pero la costumbre de revisar los changelogs antes de actualizar es lo que evita sustos.