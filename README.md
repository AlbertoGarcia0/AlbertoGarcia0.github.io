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
| `*.pdf` | CV, TFG y TFM enlazados desde la página. |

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
