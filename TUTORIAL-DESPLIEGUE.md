# Tutorial de despliegue: karnage.es con Cloudflare Pages

Guía paso a paso para publicar el portfolio y dejarlo accesible en
`https://karnage.es` y `https://www.karnage.es`. Requisitos previos: cuenta de GitHub y
tu cuenta de Cloudflare (donde ya está el DNS de karnage.es y los túneles del homelab).

> Nota: Cloudflare recomienda "Workers Builds" para proyectos Git nuevos, pero Cloudflare
> Pages sigue plenamente operativo, es más sencillo para un sitio estático y cubre este
> caso de sobra. Esta guía usa Pages.

---

## Fase 1 — Subir el proyecto a GitHub

El repositorio local ya está inicializado (`~/Documents/portfolio_karnage`, rama `main`,
con los commits hechos). Solo falta crear el repo remoto y subirlo.

1. Entra en <https://github.com/new> y crea un repositorio vacío:
   - Nombre: `jam-portfolio` (o el que quieras).
   - **No** marques "Add a README" ni .gitignore ni licencia (el repo local ya tiene todo).
   - Público o privado da igual: Pages despliega ambos.
2. Sube el código local. Dos opciones de autenticación:

   **Opción SSH (recomendada si ya usas claves SSH):**
   ```bash
   cd ~/Documents/portfolio_karnage
   git remote add origin git@github.com:TU_USUARIO/jam-portfolio.git
   git push -u origin main
   ```

   **Opción HTTPS con token (Personal Access Token):**
   ```bash
   cd ~/Documents/portfolio_karnage
   git remote add origin https://github.com/TU_USUARIO/jam-portfolio.git
   git push -u origin main
   # usuario: tu usuario de GitHub; contraseña: el token (Settings → Developer settings
   # → Personal access tokens → Tokens (classic) → scope repo)
   ```

3. Comprueba en GitHub que están todos los ficheros (`src/`, `public/`, `package.json`,
   `astro.config.mjs`, `GUIA-PUBLICACION.md`...). `node_modules/` y `dist/` NO deben estar.

## Fase 2 — Crear el proyecto en Cloudflare Pages

1. Dashboard de Cloudflare → **Workers & Pages** → **Create** (o "Create application").
2. Abajo de la página, pulsa el enlace **Continue to Pages** / **Get started** y luego
   **Import an existing Git repository** → **GitHub**.
3. Autoriza a Cloudflare con tu cuenta de GitHub (solo la primera vez).
4. Selecciona el repositorio `jam-portfolio`.
5. En **Configure build settings** rellena:
   - **Project name:** `jam-portfolio` (este será el subdominio `jam-portfolio.pages.dev`).
   - **Framework preset:** `Astro` (si no aparece, elige `None`).
   - **Build command:** `npm run build`
   - **Build output directory:** `dist`
   - **Environment variables (opcional pero recomendado):** añade `NODE_VERSION` = `22`
     para fijar la versión de Node del builder.
6. Pulsa **Save and Deploy**. Tarda 1–3 minutos.
7. Al terminar verás la URL temporal `https://jam-portfolio.pages.dev`. Ábrela y comprueba
   que el sitio funciona (portada, laboratorio, descarga del CV).

## Fase 3 — Enlazar karnage.es

Como el DNS de karnage.es ya está en Cloudflare, todo se resuelve sin salir del dashboard
y **sin tocar los registros de los túneles del homelab**.

1. En el proyecto de Pages → pestaña **Custom domains** → **Set up a custom domain**.
2. Escribe `karnage.es` → **Use custom domain**. Cloudflare crea automáticamente el registro
   DNS (CNAME) y emite el certificado TLS. Estado "Active" en 1–5 minutos.
3. Repite el proceso para `www.karnage.es` si quieres que también resuelva.
   - Opcional: para que `www` redirija siempre a la raíz sin `www`, crea una
     **Redirect Rule** (Rules → Redirect Rules): si `Hostname` es `www.karnage.es`,
     redirige (301) a `https://karnage.es` + path.
4. Comprueba en **DNS** (dominio karnage.es) que han aparecido los registros nuevos y que
   los existentes de tus túneles siguen intactos.

## Fase 4 — Verificación final

```bash
curl -sI https://karnage.es | head -5        # espera HTTP/2 200
curl -sI https://www.karnage.es | head -5    # si lo has añadido
curl -sI https://karnage.es/CV_Jose_Antonio_Matas_Sistemas_Ciberseguridad.pdf | head -3
```

Revisa también desde el navegador:
- [ ] Portada, Sobre mí, Proyectos, Laboratorio, Roadmap, Contacto y /tfg/ cargan.
- [ ] El candado de HTTPS aparece (y sin avisos de certificado).
- [ ] El CV se descarga correctamente.
- [ ] Tema claro/oscuro funciona.
- [ ] Los subdominios del homelab siguen respondiendo con normalidad.

## Despliegues posteriores

No hay que hacer nada manual: cada `git push` a `main` redespliega automáticamente.

```bash
cd ~/Documents/portfolio_karnage
# ... cambios ...
npm run build          # comprueba localmente que compila
git add -A && git commit -m "..." && git push
```

En el dashboard, **Deployments** muestra el historial; cada rama que no sea `main` genera
además una URL de vista previa. Si algo sale mal, se puede **Rollback** a un despliegue
anterior con un clic.

## Solución de problemas

- **Fallo de build por Node:** añade la variable `NODE_VERSION=22` (Fase 2.5).
- **El dominio no activa:** espera la propagación del certificado (hasta ~15 min); revisa
  que el registro CNAME exista en DNS y que el dominio esté "Active" en el proyecto.
- **404 en alguna ruta:** comprueba que el build incluye la página (`dist/`) y que la URL
  termina en `/` (Astro genera carpetas con `index.html`).
- **No redespliega tras un push:** mira en Deployments si el build falló; los logs están
  ahí mismos.
- **¿Y si quiero volver atrás?** El proyecto se puede borrar (Settings → Delete project)
  sin afectar al resto del dominio ni a los túneles.