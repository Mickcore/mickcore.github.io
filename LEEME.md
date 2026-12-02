# Página de Iwanke Games: cómo publicarla gratis

## Qué hay en la carpeta

- `index.html`: la página completa (una sola página).
- `img/logo-mark.svg`: el símbolo del logo.
- `img/favicon.svg`: el ícono de la pestaña del navegador.
- `img/mickcore-cthulhu.gif`: tu GIF de transformación (sección "El estudio").
- `img/cthulhu.png`: la imagen que aparece al compartir el enlace en redes.

## Antes de publicar: lo que tienes que completar

Busca en `index.html` todo lo que esté entre corchetes `[ ]` y cámbialo:

1. (Listo) Correo de contacto: iwankegames@gmail.com.
2. (Listo) Instagram puesto. Para agregar más redes, copia el botón de Instagram en la sección de contacto y cambia el enlace y el nombre.
3. (Listo) Todas las descripciones de los juegos están completas.
4. Revisa que tu perfil de itch.io sea `https://mickcore.itch.io`. Si no, cambia ese enlace en las tres partes donde aparece.
5. Sección "Apoya el desarrollo": el botón lleva a tu itch.io. En itch.io, al editar cada juego, en la parte de precio (Pricing) elige la opción de descarga gratis con donación ("$0 or donate"), para que la gente pague lo que quiera. Cuando decidas una plataforma de donación directa, busca `[ENLACE DE DONACIÓN]` y quita los signos de comentario `<!--` y `-->` de ese botón.
6. Cuando tengas la página de Ulferling en Steam, cambia el enlace del botón "Agrégalo a tu lista de deseos" (hoy apunta a `#contacto`).

## Cambiar las imágenes de los juegos

Las imágenes están en `img/juegos/`. Bochica, Bochinche, Vereda Maldita, Crownless e Intocables tienen un logo temporal (.svg); cuando tengas capturas, pon el JPG en esa carpeta y cambia el nombre del archivo en su tarjeta.

1. Crea la carpeta `img/juegos/` y pon ahí tus capturas en JPG, por ejemplo `ulferling.jpg`.
2. En `index.html`, dentro de la tarjeta del juego, cambia `<span>Captura</span>` por:
   `<img src="img/juegos/ulferling.jpg" alt="Captura de Ulferling">`
3. Usa imágenes horizontales de 1280×720 o menos para que la página cargue rápido.

## Publicar en GitHub Pages (gratis)

1. Crea una cuenta en github.com, si no la tienes. Con el usuario `mickcore`, la página quedará en `mickcore.github.io`.
2. Crea un repositorio público llamado exactamente `mickcore.github.io`.
3. Dentro del repositorio: "Add file" › "Upload files" y arrastra **todo el contenido** de esta carpeta (`index.html` y la carpeta `img`). Luego "Commit changes".
4. Ve a Settings › Pages. En "Source" elige "Deploy from a branch", rama `main`, carpeta `/ (root)`, y guarda.
5. En uno o dos minutos la página estará en `https://mickcore.github.io`.

Para actualizarla, sube de nuevo el `index.html` cambiado; se publica sola.

## Más adelante: tu propio dominio (unos 10 USD al año)

1. Compra `iwanke.com` (o el que esté libre) en Cloudflare Registrar, que lo vende a precio de costo.
2. En GitHub: Settings › Pages › "Custom domain", escribe el dominio y guarda.
3. En Cloudflare, en la configuración DNS del dominio, agrega los registros que indica la guía de GitHub ("Managing a custom domain for your GitHub Pages site").
4. Cuando GitHub lo permita, activa "Enforce HTTPS".
