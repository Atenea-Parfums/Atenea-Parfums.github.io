# Atenea Parfums

Tienda web de perfumes Yanbal (Campaña 13: del 5 al 30 de diciembre de 2026). Los pedidos se envían por WhatsApp.

- `index.html`: la página completa (diseño, productos y funciones).
- `img/`: las fotos de los 36 perfumes (formato `.webp`).

## Poner tu número de WhatsApp (importante)

1. Abre `index.html` y busca `const WSP=''`.
2. Escribe tu número con código de país, sin `+` ni espacios. Por ejemplo: `const WSP='51987654321';`

Mientras esté vacío, el pedido se abre en WhatsApp pero sin destinatario.

## Cambiar precios u ofertas

Busca `const D=[` en `index.html`. Cada perfume tiene estos datos:
- `"p"`: precio de oferta.
- `"o"`: precio normal (el que sale tachado).
- `"of"`: texto de la etiqueta dorada.
- `"c"`: código del catálogo.
- `"no"`: notas del perfume.

Cambia solo lo que va entre comillas o el número.

## Agregar un perfume

1. Copia el bloque de un perfume parecido, desde `{"id":` hasta `}`.
2. Cambia el `id` y los demás datos.
3. Pon su foto en `img/` con el mismo nombre que el `id`, terminada en `.webp`.

## Publicar gratis

1. Entra a https://app.netlify.com/drop
2. Arrastra esta carpeta completa.

También funciona en GitHub Pages.

## Aviso

Atenea Parfums es un negocio independiente que vende productos Yanbal. No es una página oficial de Yanbal (esto ya está escrito en el pie de la página).
