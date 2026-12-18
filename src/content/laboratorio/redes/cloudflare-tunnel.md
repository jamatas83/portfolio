---
title: "Cloudflare Tunnel: acceso remoto sin abrir puertos"
description: "Cómo expongo servicios seleccionados del homelab de forma segura."
status: "Implementado · documentación inicial"
---
## Por qué Cloudflare Tunnel

En lugar de abrir puertos en el router (port forwarding) y mantener un IP fija o Dynamic DNS, el demonio `cloudflared` del homelab abre una salida saliente cifrada hacia Cloudflare. Los servicios quedan accesibles en subdominios del dominio personal, con HTTPS gestionado por Cloudflare y la posibilidad de proteger el acceso con autenticación.

## Ventajas para el homelab

- Sin puertos abiertos en el borde: la superficie de ataque se reduce al túnel saliente.
- El certificado TLS lo gestiona Cloudflare; no hay que renovar certificados en el servidor.
- Los servicios siguen funcionando aunque cambie la IP pública.
- Posibilidad de añadir acceso con Cloudflare Access (identidad requerida) a servicios sensibles.

## Configuración general (saneada)

1. Instalar `cloudflared` en el servidor Debian.
2. Autenticar el servidor con un token de túnel (el token **no** se publica nunca).
3. Definir los hostname públicos que apuntan a cada servicio local, por ejemplo:

```yaml
# Ejemplo ilustrativo, sin valores reales
tunnel: <identificador-de-tunel>
credentials-file: /etc/cloudflare/<fichero-credencial>.json

ingress:
  - hostname: servicio.dominio.example
    service: http://localhost:8080
  - service: http_status:404
```

4. Levantar el túnel como servicio systemd para que arranque con el servidor.

## Aprendizajes y pendientes

- Documentar el criterio de qué servicios se publican y cuáles no.
- Evaluar Cloudflare Access para los servicios más sensibles.
- Anotar procedimientos de recuperación ante caídas del túnel.