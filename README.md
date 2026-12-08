# AlbertoGarcia0.github.io

Web personal y portfolio de Alberto García Aparicio (Data Tech Lead), publicada con GitHub Pages en https://albertogarcia0.github.io/.

## Estructura

| Archivo | Qué es |
|---|---|
| `index.html` | Toda la página: hero, experiencia, proyectos, formación, stack y contacto. |
| `styles.css` | Estilos. Tema claro/oscuro automático según el sistema. |
| `main.js` | Menú móvil, resaltado de sección, animación de entrada y botón de copiar correo. |
| `favicon.svg` | Icono de la pestaña. |
| `images/alberto-retrato.jpg` | Retrato del hero (560×700, recortado de la foto original). |
| `images/tcaest.jpg` | Captura de TCE Doris para la sección de proyectos personales. |
| `images/og.jpg` | Imagen para compartir en redes (Open Graph / Twitter), 1200×630. |
| `tfm/index.html` | Página del TFM en `/tfm/` (URL corta para LinkedIn), con enlace al PDF. Usa `images/tfm.png` como imagen para compartir. |
| `*.pdf` | CV, TFG y TFM enlazados desde la página. |
| `robots.txt` | Permite el rastreo de todo el sitio e indica dónde está el sitemap. |
| `sitemap.xml` | Lista de URLs para los buscadores (portada, TFM y TFG). |
| `llms.txt` | Resumen del sitio para asistentes de IA. Opcional: Google no lo usa. |
| `404.html` | Página de error que GitHub Pages sirve para rutas inexistentes (`noindex`). |

## SEO

- Datos estructurados JSON-LD (`@graph`: Person, WebSite, ProfilePage y las dos tesis) en el `<head>` de `index.html`.
- Al cambiar contenido relevante, actualizar `dateModified` en el JSON-LD y `<lastmod>` en `sitemap.xml`.

Sin frameworks, sin build y sin dependencias: HTML, CSS y JS plano. Solo carga las fuentes Geist desde Google Fonts.

## Ejecutar en local

```bash
npx serve .
# o
python -m http.server 8000
```

Abrir http://localhost:3000 (serve) o http://localhost:8000 (Python).

## Publicar

Hacer push a `master`: GitHub Pages sirve la raíz del repo.

## Actualizar contenido

- CV: sustituir `ALBERTO_GARCIA_APARICIO_CV.pdf` manteniendo el nombre.
- Experiencia, proyectos y stack: editar las secciones correspondientes de `index.html`.
