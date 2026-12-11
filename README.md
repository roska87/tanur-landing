# Tanur

Landing page de Tanur: procesos y tecnología para empresas.

## Publicación

La landing está publicada en <https://roska87.github.io/tanur-landing/>. GitHub Pages publica automáticamente la raíz de la rama `main` después de cada push. El archivo `.nojekyll` indica que se sirve como sitio estático, sin procesamiento de Jekyll.

## Vista local

Abrir `index.html` en un navegador o servir esta carpeta:

```sh
python3 -m http.server 8000
```

Luego visitar <http://localhost:8000>. No requiere instalación de dependencias ni compilación.

## Origen

Importado el 10 de diciembre de 2026 desde `Tanur_landing.html`, compartido por WhatsApp y proporcionado desde Descargas. La importación original está en el commit `742e26a`. Posteriormente se incorporaron los avatares del equipo y sus mascotas en `index.html`.

SHA-256 del archivo original: `bf24bc6d0a71d23ec3a7d19cba2e66a03b253095763aaaaaee8ce452bfb8f481`.

El HTML incluye los estilos; los tres avatares se encuentran en `assets/avatars/`. Para compartir o desplegar la página hay que incluir esa carpeta junto a `index.html`. Las tipografías Inter y Lora se cargan desde Google Fonts, con fuentes de respaldo locales.

## Avatares

Retratos de Nicolás con Kairos, Ari con Metzíe y Paul con Max, generados con la herramienta integrada de imágenes a partir de las fotografías proporcionadas. Comparten un estilo anime editorial y la paleta cálida de Tanur. Los prompts están documentados en [docs/avatar-prompts.md](docs/avatar-prompts.md).

## Pendientes del archivo recibido

- Completar los tres enlaces de LinkedIn, actualmente `#`.

El contacto utiliza `mailto:hola@tanur.uy`.
