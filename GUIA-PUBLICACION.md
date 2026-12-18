# Guía de publicación: karnage.es

El sitio es 100 % estático (Astro genera `dist/`), así que puede alojarse en varios sitios.
El dominio ya está en Cloudflare (ahí están los túneles del homelab), lo que simplifica mucho el enlace.

## Opción A — Cloudflare Pages (recomendada)

Ventajas: gratis, HTTPS automático, despliegue automático al hacer `git push`, y el sitio
sigue en línea aunque el homelab esté apagado.

1. **Subir el proyecto a GitHub** (repositorio privado o público):

   ```bash
   cd ~/Documents/portfolio_karnage
   git init
   git add -A
   git commit -m "Portfolio Astro"
   git branch -M main
   # crear repo en github.com y luego:
   git remote add origin git@github.com:USUARIO/jam-portfolio.git
   git push -u origin main
   ```

   > No subir nunca credenciales, tokens de túnel ni IP privadas. `.gitignore` ya excluye `node_modules` y `dist`.

2. **Conectar con Cloudflare Pages:**
   - Dashboard de Cloudflare → **Workers & Pages** → **Create** → pestaña **Pages** → **Connect to Git**.
   - Seleccionar el repositorio. Cloudflare pide autorización de la app de GitHub (una vez).
   - Ajustes de compilación:
     - Framework preset: **Astro**
     - Build command: `npm run build`
     - Build output directory: `dist`

3. **Enlazar el dominio:**
   - En el proyecto de Pages → **Custom domains** → **Set up a custom domain** → `karnage.es`.
   - Como el DNS ya está en Cloudflare, el registro CNAME se crea solo y el certificado HTTPS se emite en minutos.
   - Los subdominios existentes del homelab (túneles) **no se tocan**.

4. A partir de ahí, cada `git push` a `main` redespliega el sitio automáticamente.

## Opción B — En el homelab mediante Cloudflare Tunnel

Ventajas: todo queda en casa, sin dependencias externas. Inconvenientes: el sitio cae si el
homelab cae, y hay que mantener el servicio web.

1. **Servir el contenido estático.** Copiar `dist/` al servidor y servirlo con Caddy o nginx.
   Ejemplo con Caddy (sencillo, HTTPS interno automático):

   ```bash
   sudo mkdir -p /srv/www/karnage
   # copiar dist/ aquí tras cada build
   ```

   ```caddyfile
   # /etc/caddy/Caddyfile
   :8080 {
       root * /srv/www/karnage
       file_server
   }
   ```

2. **Añadir la ruta al túnel.** En el dashboard de Cloudflare → **Zero Trust** → **Networks** →
   **Tunnels** → túnel del homelab → **Public hostname**:
   - Hostname: `karnage.es` (y `www.karnage.es` si se quiere)
   - Type: HTTP → URL: `localhost:8080`

   O bien, si se gestiona por fichero de configuración, añadir al `ingress`:

   ```yaml
   - hostname: karnage.es
     service: http://localhost:8080
   ```

3. `cloudflared` ya corre como servicio; el registro DNS público se crea automáticamente
   al definir el public hostname.

4. **Despliegue:** tras cada cambio, `npm run build` y copiar `dist/` a `/srv/www/karnage`.
   Se puede automatizar con un script o un hook de git.

## Recomendación

Para un portfolio profesional, la **Opción A** es la más robusta (disponibilidad y cero
mantenimiento). La Opción B encaja si el objetivo es practicar más infraestructura y no
importa que el sitio esté fuera cuando el homelab se reinicia. También es posible combinar:
Pages como principal y el túnel solo para entornos de prueba.

## Antes de hacer público (checklist)

- [x] Datos de contacto reales (correo, LinkedIn, Credly).
- [x] CV en PDF enlazado desde portada, sobre mí y contacto.
- [ ] Revisar que no haya IP privadas, tokens ni UUID de túneles en el contenido.
- [ ] Decidir si se publica el teléfono (ahora no está en la web, solo en el CV).
- [ ] Opcional: sustituir la fuente Google Fonts por Montserrat local para quitar la dependencia externa.