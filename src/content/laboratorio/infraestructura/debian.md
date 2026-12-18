---
title: "Mi servidor: Debian 13 en un ZimaBlade"
description: "Cómo es mi homelab, por qué lo monté así y qué hay corriendo en él."
status: "Implementado"
---
## Por qué este servidor

Empecé con un mini PC **ZimaBlade** porque quería un servidor doméstico que consumiera poco y que me sirviera para aprender administración Linux de verdad, no sólo leer sobre ello. Le puse **Debian 13**, que es donde me siento más cómodo y donde las herramientas (Docker, Cockpit, cloudflared) se instalan sin dramas.

## Qué hay en él

- **Contenedores:** Docker y Docker Compose, con un stack por servicio (Nextcloud, Immich, Jellyfin y el ecosistema *arr).
- **Administración:** Cockpit para el anfitrión y Dockhand para los contenedores (tengo una [sección propia](/laboratorio/administracion/) sobre ello).
- **Acceso remoto:** Cloudflare Tunnel para los servicios que necesito ver fuera de casa, sin abrir puertos.

## Mis reglas de diseño

1. **Nada expuesto directamente a Internet.** El acceso remoto pasa por Cloudflare Tunnel con autenticación. El homelab es mío y para uso personal; lo público en la red pública es, como mucho, lo que realmente necesito.
2. **Servicios en contenedores**, con los datos persistentes fuera de los contenedores, para poder actualizar y restaurar sin dolor.
3. **Documentar cada cambio**, y no publicar nunca credenciales, tokens ni IPs privadas en esta web.

## Pendientes que tengo apuntados

- Automatizar las copias de seguridad de Nextcloud e Immich (hoy las hago a mano).
- Un diagrama de la arquitectura, saneado, para entenderlo mejor yo y explicarlo a otros.
- Procedimientos de recuperación escritos antes de que hagan falta, no después.