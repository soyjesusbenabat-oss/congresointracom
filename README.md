# congresointracom.com

Web del Congreso Internacional INTRACOM (Universidad de La Laguna, Tenerife).

- `/` y `/en/`: VII edición, INTRACOM 2027 · Comunicación y contracorrientes (online el 30 de
  noviembre; presencial el 1, 2 y 3 de diciembre de 2027). HTML normal: `index.html`,
  `en/index.html`, `styles.css`, `fonts/`, `img/` y `assets/`. Se edita a mano.
- `/2026/`: VI edición, «Democracia contra algoritmo». Diseño de Claude Design en formato
  empaquetado (el HTML se monta con JavaScript y lleva `seo.js`). Lleva arriba un aviso que enlaza
  con la edición 2027.
- En la raíz, compartidos: `legal/`, `legal.js`, `cookies.js` (generados por scripts/webs-legales
  de la plataforma), favicons y `programa.pdf` (el programa de 2026, enlazado desde el QR del
  cartel de la sede; no moverlo).
- `/simposios/`: convocatoria de simposios en PDF (ES, EN y PT). Los PDF y la sección `#simposios` de las
  tres portadas se generan con `datos-trabajo/simposios-2027/gen.mjs` de la plataforma.
