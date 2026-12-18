# Guía de publicación: karnage.es

**Decisión tomada (dic 2026): alojar el sitio en un servicio externo (Cloudflare Pages).**
El homelab queda reservado exclusivamente para uso personal; no se publica nada ahí ni se
abren puertos/túneles nuevos para la web.

El sitio es 100 % estático (Astro genera `dist/`) y el dominio ya está en Cloudflare (ahí
están los túneles del homelab), lo que simplifica mucho el enlace.

## Publicación en Cloudflare Pages

Ventajas: gratis, HTTPS automático, despliegue automático al hacer `git push`, y el sitio
sigue en línea aunque el homelab esté apagado.

1. **Subir el proyecto a GitHub.** El repositorio local ya está inicializado con un commit
   inicial (`main`). Solo falta crear el repo en GitHub y subirlo:

   ```bash
   # 1. Crear un repo vacío en github.com (p. ej. jam-portfolio), sin README
   cd ~/Documents/portfolio_karnage
   git remote add origin git@github.com:USUARIO/jam-portfolio.git
   git push -u origin main
   ```

   > No subir nunca credenciales, tokens de túnel ni IP privadas. `.gitignore` ya excluye `node_modules`, `dist` y `*.bak`.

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

## Alternativa descartada: homelab vía Cloudflare Tunnel

Queda descartada por decisión personal: el homelab se reserva para uso exclusivo propio,
sin servicios públicos. Se deja apuntada por si algún día cambia el criterio (servir `dist/`
con Caddy en un puerto local y añadir el public hostname `karnage.es` → `localhost:8080`
al túnel existente), pero **no hay que abrir nada nuevo en el homelab para la web**.

## Antes de hacer público (checklist)

- [x] Datos de contacto reales (correo, LinkedIn, Credly).
- [x] CV en PDF enlazado desde portada, sobre mí y contacto.
- [x] Revisar que no haya IP privadas, tokens ni UUID de túneles en el contenido.
- [x] Decidir si se publica el teléfono (ahora no está en la web, solo en el CV).
- [ ] Opcional: sustituir la fuente Google Fonts por Montserrat local para quitar la dependencia externa.