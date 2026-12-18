# Portfolio técnico de José Antonio Matas Mateo

Proyecto inicial con **Astro**, páginas de portfolio, documentación Markdown y selector de tema claro/oscuro. Diseñado para publicarse en `https://karnage.es` sin alterar los subdominios del homelab.

## Requisitos

- Node.js compatible con Astro 5 (recomendado Node 22 LTS).
- npm y Git.

## Iniciar localmente

```bash
npm install
npm run dev
```

Abrir la dirección local que muestre Astro (habitualmente `http://localhost:4321`).

## Compilar

```bash
npm run build
npm run preview
```

El resultado estático se genera en `dist/`.

## Editar contenido

- Portada: `src/pages/index.astro`.
- Estilos y paleta: `src/styles/global.css`.
- Menú y selector de tema: `src/layouts/Base.astro`.
- Documentación: `src/content/laboratorio/` (archivos `.md` con `title`, `description` y `status`).
- Roadmap: `src/pages/roadmap.astro`.

## Publicación

Ver [GUIA-PUBLICACION.md](GUIA-PUBLICACION.md): decisión tomada, se publicará en
**Cloudflare Pages** (servicio externo); el homelab queda solo para uso personal.
Incluye cómo enlazar `karnage.es` sin tocar los túneles existentes.

**No se ha publicado nada ni se han modificado DNS o túneles.**

## Antes de hacer público

- Sustituir datos de contacto y añadir enlaces reales a LinkedIn/GitHub.
- Incorporar un CV definitivo sin datos privados innecesarios.
- Revisar textos, fechas y documentación.
- Sustituir las fuentes de Google por archivos de Montserrat alojados localmente si se quiere eliminar esa dependencia externa.
- Publicar solo configuraciones saneadas; no incluir credenciales, IP privadas reales, tokens o UUID de túneles.
- Los apuntes de seguridad deben ser propios y los ejercicios limitarse a sistemas propios o autorizados.
