# ClearPool and Garden Services

Web de [clearpool.es](https://clearpool.es): mantenimiento de piscinas y jardines en Jávea, Moraira y Teulada (Marina Alta).

Es una web estática (HTML, CSS y JavaScript, sin dependencias ni paso de compilación), publicada en GitHub Pages.

## Estructura

| Ruta | Contenido |
|---|---|
| `index.html` | Home: hero, servicios, quiénes somos, zona y formulario de contacto |
| `*-javea/index.html` | Una landing por servicio (piscinas, jardines, poda de palmeras, parcelas, comunidades y segundas residencias) |
| `styles.css` | Todos los estilos, compartidos por todas las páginas |
| `script.js` | Efecto del hero, animaciones al hacer scroll y envío del formulario por WhatsApp |
| `fonts/` | Montserrat y Open Sans alojadas en la propia web, con su licencia OFL |
| `sitemap.xml`, `robots.txt` | Para buscadores |
| `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`, `og-image.jpg` | Iconos e imagen para compartir en redes |

`fondo.avif`, `fondo2.jpg` y `fondo3.jpg`–`fondo5.jpg` son fotos originales que no se usan; se guardan en el repo pero no se publican.

## Ver la web en local

Desde la carpeta del repo:

```bash
python3 -m http.server 8000
```

y abre <http://localhost:8000>. Hace falta un servidor (y no abrir el archivo directamente) porque las landings usan rutas que empiezan por `/`.

## Publicar cambios

Todo lo que llega a `main` se publica solo con el workflow `.github/workflows/deploy.yml`. Copia la web a `_site` sin las fotos que no se usan ni los archivos internos del repo, y la sube a GitHub Pages.

En **Settings → Pages**, el origen (**Source**) debe ser **GitHub Actions**. Si está en «Deploy from a branch», GitHub publica además el repo entero.

### Al cambiar `styles.css` o `script.js`

Sube el número de versión en el enlace de **las 7 páginas** (por ejemplo, `styles.css?v=23` → `styles.css?v=24`). Si no, los navegadores pueden seguir mostrando la versión anterior que tienen guardada.

## Añadir un servicio nuevo

1. Copia la carpeta de una landing (por ejemplo, `poda-palmeras-javea/`) con el nuevo nombre y cambia el contenido, el `<title>`, la descripción y las URLs de `canonical` y `og:url`.
2. Añade su tarjeta en la sección de servicios de `index.html`.
3. Añade el enlace en la lista «Servicios en detalle» del pie de **todas** las páginas.
4. Añade su tarjeta en el bloque «Otros servicios en Jávea» de las demás landings.
5. Añade la URL en `sitemap.xml`.
