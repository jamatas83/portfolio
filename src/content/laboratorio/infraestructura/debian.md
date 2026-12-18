---
title: "Servidor Debian 13 en ZimaBlade"
description: "Descripción general del homelab Linux."
status: "Implementado · documentación inicial"
---
## Objetivo

Disponer de un servidor doméstico para aprender administración Linux y mantener servicios autoalojados.

## Componentes

- **Hardware:** mini PC ZimaBlade.
- **Sistema operativo:** Debian 13.
- **Contenedores:** Docker y Docker Compose.
- **Administración:** Cockpit y Dockhand.
- **Servicios:** Nextcloud, Immich, Jellyfin y ecosistema *arr.
- **Acceso remoto:** Cloudflare Tunnel para servicios seleccionados.

## Principios de diseño

1. Nada expuesto directamente a Internet: el acceso remoto pasa por Cloudflare Tunnel con autenticación.
2. Servicios en contenedores, fáciles de actualizar y de restaurar.
3. Documentación de cada cambio, sin publicar credenciales ni identificadores privados.

## Próximos pasos de documentación

Añadir diagrama de arquitectura saneado, inventario completo de servicios y procedimientos de mantenimiento y recuperación.