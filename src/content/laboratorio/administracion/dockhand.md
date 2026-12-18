---
title: "Dockhand: gestión de contenedores y stacks"
description: "Interfaz web para administrar los contenedores y stacks de Compose del homelab."
status: "Implementado · documentación inicial"
---
## Objetivo

Graficar y gestionar el día a día de Docker en el homelab: contenedores sueltos y stacks de Compose (Nextcloud, Immich, Jellyfin, ecosistema *arr), sin depender de comandos para las operaciones habituales.

## Instalación

- Formato: **contenedor Docker** (imagen oficial de [Dockhand](https://github.com/Finsys/dockhand)), consistente con el resto de servicios del servidor.
- Necesita acceso al socket de Docker del anfitrión para poder listar y controlar contenedores y stacks.

## Qué permite

- **Contenedores:** estado, logs, consola y acciones (arrancar/parar/reiniciar) en tiempo real.
- **Stacks de Compose:** orquestación de los ficheros `docker-compose.yml`: desplegar, actualizar y parar servicios completos.
- **Multi-entorno:** permitiría gestionar también hosts remotos, aunque por ahora solo se usa el anfitrión local.

## Acceso y seguridad

- Interfaz web accesible desde la **red local**.
- Al tener control del socket de Docker, equivale a un control total del anfitrión: **no se expone a Internet**. El acceso remoto, si hiciera falta, iría vía Cloudflare Tunnel con autenticación.
- Las credenciales de acceso se gestionan en la propia aplicación y no se documentan en este sitio.

## Próximos pasos de documentación

Inventario de stacks gestionados y procedimiento de actualización/rollback de un stack con Dockhand.