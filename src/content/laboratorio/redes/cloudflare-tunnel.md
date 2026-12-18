---
title: "Cloudflare Tunnel: mi acceso remoto sin abrir puertos"
description: "Por qué expongo mis servicios del homelab a través de un túnel y no con port forwarding."
status: "Implementado"
---
## Por qué elegí esto

Lo primero que aprendí de redes es que abrir puertos en el router (port forwarding) es la forma más rápida de tener sustos. Con **Cloudflare Tunnel** evito eso: el demonio `cloudflared` de mi servidor abre una salida saliente cifrada hacia Cloudflare, y los servicios quedan en subdominios de mi dominio con HTTPS gestionado por Cloudflare.

Lo que gano con esto:

- **Cero puertos abiertos** en el borde: la superficie de ataque se reduce al túnel saliente.
- **Sin certificados que renovar** en el servidor: los gestiona Cloudflare.
- **Sin dramas si cambia la IP pública**: el túnel sale hacia fuera, no al revés.
- Y puedo añadir **Cloudflare Access** (identidad requerida) a los servicios sensibles.

## Cómo lo configuré (saneado)

1. Instalé `cloudflared` en el Debian del servidor (lo corre como contenedor, en su stack propio).
2. Autenticué el servidor con un token de túnel. El token **no se publica nunca**, eso sí.
3. Definí los hostname públicos que apuntan a cada servicio local, por ejemplo:

```yaml
# Ejemplo ilustrativo, sin valores reales
tunnel: <identificador-de-tunel>
credentials-file: /etc/cloudflare/<fichero-credencial>.json

ingress:
  - hostname: servicio.dominio.example
    service: http://localhost:8080
  - service: http_status:404
```

4. Lo dejé levantado como servicio para que arranque con el servidor.

## Criterio de publicación y pendientes

Mi criterio actual: **el homelab es para uso personal**, así que sólo publico por el túnel lo que de verdad necesito desde fuera (hoy, Docker/Dockhand y algún servicio concreto), y con autenticación encima.

Me queda por documentar:

- El listado exacto de lo que publico y por qué.
- Evaluar Cloudflare Access para los servicios más sensibles.
- Un procedimiento de recuperación si el túnel se cae.