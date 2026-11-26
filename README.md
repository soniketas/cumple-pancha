# Cumple Seba

Pagina minimalista para el cumpleanos de Seba. Sin framework: HTML/CSS/JS plano.
En vez de scroll vertical, el scroll mueve la escena en el eje Z — las fotos flotan en el espacio y se acercan a camara a medida que se avanza.

## Desarrollo

```
npm run dev
```

Sirve el sitio estatico en `http://localhost:5800`.

## Imagenes

Por ahora no hay fotos estaticas cargadas (`index.html` arranca con `#depth-layer` vacio) — todas las fotos llegan en vivo via el libro de visitas (`/firmar`, ver abajo), a medida que la gente las sube durante la fiesta.

Si mas adelante queres precargar fotos propias antes del evento (como se hizo con las de Pancha), se agregan como `<div class="photo" data-index="N" style="--x: ...; --y: ...; --z: ...; --rot: ...;">` dentro de `#depth-layer` en `index.html`, con la imagen convertida a webp (`npm run convert`, usa `sharp` sobre PNGs intermedios generados con `sips` si el original es HEIC). El `script.js` calcula la profundidad total solo (`maxDepth`), asi que agregar o sacar fotos estaticas no rompe nada.

## Libro de visitas (`/firmar`)

Los invitados escanean el QR, suben nombre + foto y/o mensaje, y aparece solo en la pagina principal (sin que nadie lo cargue a mano) via Firestore en tiempo real. Ver `firebase-config.js` para las credenciales del proyecto de Firebase — **cada evento necesita su propio proyecto de Firebase** para no mezclar invitados/fotos de una fiesta con otra.
