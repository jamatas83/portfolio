---
title: "Cockpit: consola de administración del servidor"
description: "Monitorización y administración del Debian 13 del homelab desde el navegador."
status: "Implementado · documentación inicial"
---
## Objetivo

Administración y monitorización del servidor sin depender de SSH para las tareas del día a día: estado de recursos, servicios, registros y almacenamiento desde una interfaz web.

## Instalación

- Formato: **paquete .deb** instalado directamente en el sistema operativo del servidor (Debian 13), no como contenedor.
- Servicio systemd gestionado por el propio sistema (`cockpit.socket` / `cockpit.service`).
- Actualizaciones: vía `apt` junto con el resto del sistema; al ser del repositorio de Debian, se actualiza con las parches de seguridad habituales.

## Qué permite

- **Visión general:** uso de CPU, memoria, disco y red en tiempo real.
- **Servicios:** inspeccionar y arrancar/parar unidades systemd.
- **Registros:** consultar los logs del sistema (journald) y de servicios.
- **Almacenamiento:** estado de discos y sistemas de archivos.
- **Red:** interfaces y configuración básica.
- **Terminal:** consola shell en el navegador, útil cuando SSH no está disponible.
- **Cuentas de usuario:** gestión de usuarios y sudo desde la web.

## Acceso y seguridad

- Interfaz web servida por el propio sistema (puerto 9090 por defecto).
- Uso restringido a la **red local**; el servidor no expone Cockpit a Internet (el acceso remoto, si hiciera falta, iría siempre vía Cloudflare Tunnel con autenticación, como el resto de servicios).
- Autenticación con usuarios del sistema y sus privilegios sudo.

## Próximos pasos de documentación

Capturas o descripciones de los paneles que más uso, y procedimiento de recuperación si Cockpit deja de responder.