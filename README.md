# Atenea Parfums · web «After Dark»

Es una sola página: `index.html` (el diseño y las animaciones van dentro).
Los perfumes están en `productos.json` y las fotos en la carpeta `img/`.

## Verla en tu computadora

La página lee `productos.json`, así que hay que abrirla con un servidor (si haces doble clic en `index.html`, no carga los perfumes).

1. Instala Node.js (https://nodejs.org), si no lo tienes.
2. Abre una terminal en esta carpeta y escribe:

```bash
npx serve .
```

3. Abre en el navegador el link que aparece (por ejemplo `http://localhost:3000`).

## Poner tu número de WhatsApp

1. Abre `index.html` con un editor de texto (Bloc de notas o VS Code).
2. Busca esta línea (está al inicio del código JavaScript, casi al final del archivo):

```js
const WSP = '';
```

3. Escribe tu número entre las comillas, con el código de Perú (51), sin `+` ni espacios:

```js
const WSP = '51987654321';
```

## Cambiar precios u ofertas

Todo está en `productos.json`. Cada perfume se ve así:

```json
{
  "id": "ccori-rubi",
  "nombre": "Ccori Rubí",
  "para": "ella",
  "precio": 128,
  "precio_antes": 214,
  "oferta": "−40%",
  "codigo": "2035"
}
```

- `precio`: el precio de oferta (en soles, sin «S/»). Para decimales usa punto: `49.5`.
- `precio_antes`: el precio normal (sale tachado). Si no hay, pon `null`.
- `oferta`: el texto de la etiqueta roja.
- `dos_por_uno`: si es `true`, el precio se muestra como «S/ X por 2».
- `es_set` y `es_colonia`: deciden en qué filtro aparece.
- `foto`: el nombre de la foto en `img/`. Usa fotos con fondo transparente (.webp o .png).
- `foto_con_fondo`: ponlo en `true` si la foto tiene fondo (se muestra completa, recortada).

**Cuidado con las comas:** cada dato termina en coma, menos el último de cada perfume. Si la página deja de mostrar los perfumes, revisa que no falte ni sobre una coma. Puedes revisar el archivo en https://jsonlint.com

**Para agregar un perfume:** copia un bloque completo `{ ... }`, pégalo después de otro (con una coma entre los dos), cambia los datos y pon su foto en `img/`.

## Cambiar los 5 destacados

En `index.html`, busca:

```js
const DESTACADOS = ['ccori-rubi', 'temptation-mystic', 'gaia-elixir', 'solo-elixir', 'indomito'];
```

Cambia los nombres por el `id` de los perfumes que quieras (lo ves en `productos.json`). El orden de la lista es el orden en que se presentan.

Si cambias un destacado, ajusta también su lugar en la mesa, unas líneas más abajo:

```js
const INICIO = { 'solo-elixir':[15,62,.72], ... };
```

Los tres números son: posición de izquierda a derecha (0 a 100), qué tan adelante está (más alto = más adelante) y su tamaño. Si no lo agregas, la página le da un lugar automático.

## Publicarla gratis en Netlify

1. Entra a https://app.netlify.com/drop
2. Crea una cuenta gratis (puedes entrar con Google).
3. Arrastra **toda esta carpeta** (con `index.html`, `productos.json` e `img/`).
4. En unos segundos te da un link, por ejemplo `nombre-al-azar.netlify.app`.
5. Para cambiar el nombre del link: **Site configuration → Change site name**.
6. Cada vez que cambies algo, vuelve a arrastrar la carpeta en la pestaña **Deploys**.

## Detalles

- Las animaciones usan GSAP y ScrollTrigger (se cargan desde internet).
- Si el celular tiene activado «reducir movimiento», la página se muestra sin cámara, humo ni desenfoque, como una lista.
- El pedido se guarda en el navegador del cliente, aunque cierre la página.
- Al final de la página hay un código QR para compartir la tienda.
