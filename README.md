# d4l.es · Sapere Aude con D4L

Web estática (solo HTML y CSS) lista para publicar gratis en GitHub Pages con el dominio d4l.es.

## Qué hay en la carpeta

```
d4l-web/
├── index.html          Portada: bienvenida, tarjetas de secciones y novedades
├── sobre.html          Sobre D4L y contacto
├── 404.html            Página de error
├── CNAME               Le dice a GitHub que el dominio es d4l.es (no lo toques)
├── css/estilo.css      Diseño de toda la web (los colores están arriba del todo)
├── img/                Fotos y el paisaje del pueblo medieval
└── secciones/          Una página por hobby
    ├── cursos.html
    ├── impresion-3d.html
    ├── lectura.html
    ├── deporte.html
    ├── miniaturas.html
    ├── juegos-de-mesa.html
    └── videos.html
```

## Cómo rellenarla (copiar y pegar)

Busca en cada archivo los comentarios con **✏️ PEGA AQUÍ** y cambia el texto que hay debajo.

**Para añadir una entrada a una sección:**
1. Abre la página de la sección (por ejemplo `secciones/lectura.html`).
2. Arriba hay una **PLANTILLA DE ENTRADA** dentro de un comentario `<!-- ... -->`.
3. Copia desde `<article class="entrada">` hasta `</article>`.
4. Pégalo justo debajo de `▼▼▼ ENTRADAS (la más nueva arriba) ▼▼▼`.
5. Cambia el título, la fecha y el texto. Si no hay foto, borra la línea `<img ...>`.
6. Cuando tengas tu primera entrada, borra la de ejemplo (la que tiene `class="entrada ejemplo"`).

**Fotos:** súbelas a la carpeta `img/` con nombres sin espacios ni acentos (por ejemplo `dragon-pintado.jpg`) y en la entrada pon `src="../img/dragon-pintado.jpg"`. Antes de subirlas, redúcelas a unos 1600 px de ancho.

**Vídeos:** en `secciones/videos.html` la plantilla es para YouTube; solo tienes que cambiar `CODIGO-DEL-VIDEO`.

**Novedades de la portada:** en `index.html`, copia una línea `<li>...</li>` por cada novedad.

**Contacto:** en `sobre.html`, cambia `CORREO@d4l.es` por tu dirección.

## Publicarla en GitHub Pages

1. Crea un repositorio **público** en GitHub (por ejemplo `d4l-web`).
2. Sube todo el contenido de esta carpeta: *Add file → Upload files* y arrastra los archivos y carpetas.
3. Ve a **Settings → Pages**. En *Source* elige *Deploy from a branch*, rama `main` y carpeta `/ (root)`.
4. En **Custom domain** debería aparecer `d4l.es` (lo lee del archivo CNAME). Si no aparece, escríbelo y guarda.

## DNS en OVH (Dominio → Zona DNS)

- Borra el registro **A** de `d4l.es` que viene por defecto.
- Añade 4 registros **A** con el subdominio vacío:
  - `185.199.108.153`
  - `185.199.109.153`
  - `185.199.110.153`
  - `185.199.111.153`
- Añade un **CNAME** para `www` que apunte a `TUUSUARIO.github.io.` (con el punto final).
- ⚠️ **No toques MX, SPF, DKIM ni SRV**: son los del correo Zimbra.

Cuando GitHub verifique el dominio (puede tardar unas horas), marca **Enforce HTTPS** en *Settings → Pages*.

## Actualizar la web

Edita el archivo en GitHub (botón del lápiz) o súbelo de nuevo. Los cambios se publican en uno o dos minutos.

## Más adelante: pasarla al servidor de casa

La web son solo archivos, así que basta con copiar la carpeta al servidor y cambiar en OVH los registros A por DynHost. El correo no se ve afectado.
