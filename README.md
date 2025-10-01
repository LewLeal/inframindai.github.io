# InfraMindAI — Landing mínima

**Estado:** Próximamente  
**Descripción:** Landing ultra ligera para centralizar la marca y enlaces de **InfraMindAI** mientras preparamos el lanzamiento.  
**Tagline:** *Insights de DevOps con IA. Próximamente.*  
**English:** *AI-powered DevOps insights. Coming soon.*

## Enlaces
- **Sitio:** https://inframindai.io
- **LinkedIn:** https://www.linkedin.com/company/inframindai
- **Instagram:** https://www.instagram.com/inframindai
- **X (Twitter):** https://x.com/inframindai
- **Contacto:** devopsai@inframindai.io

## Qué hay en este repo
- `index.html`: página única con Tailwind (CDN) y CTA a redes.
- `/assets`: imágenes del logo y banners (OG/hero).
- `CNAME`: apunta el dominio `inframindai.io` a GitHub Pages.
- `.gitignore`: limpieza básica.

## Cómo desplegar (GitHub Pages)
1. Crea este repo (personal u organización).
2. Sube `index.html`, `CNAME`, `.gitignore` y la carpeta `assets/`.
3. En **Settings → Pages → Build and deployment**:
   - Source: **Deploy from branch**
   - Branch: `main` / carpeta `/root`
4. En tu proveedor de dominio, crea un **CNAME**:
   - `inframindai.io` → `inframindai.github.io`
5. Espera el SSL automático de GitHub y prueba en `https://inframindai.io`.

## Personalización rápida
- Cambia links de redes en el `index.html`.
- Ajusta textos (ES/EN) del hero.
- Sustituye imágenes en `/assets/` con tus definitivas.

## Futuro
- Migrar a Next.js cuando publiquemos artículos técnicos.
- Agregar blog y secciones de “Recursos”/“Frameworks”.

## Licencia
MIT — ver el archivo LICENSE si se agrega.
