# El año del importador

Calendario visual para importar desde China y vender en Uruguay y Argentina. Versión 2.0, diciembre de 2026.

## Archivos
- `index.html` — la página (diseño y lógica): línea de tiempo con zoom, mapa de calor (importar y vender) y calendario con feriados. No hace falta tocarla para actualizar fechas.
- `fechas.json` — las fechas que se ANUNCIAN cada año.

## Cómo publicarla en GitHub Pages
1. En el repositorio (`lucianodossena/fechas`) subí estos dos archivos a la raíz, reemplazando los anteriores.
2. Settings → Pages → Source: «Deploy from a branch», rama `main`, carpeta `/ (root)`.
3. En un minuto queda en `https://lucianodossena.github.io/fechas/`. Ese es el link para compartir.

## Qué se calcula solo (no hay que tocar nada)
Reyes, San Valentín, Carnaval y Semana de Turismo (según la Pascua), Día de la Madre, del Padre,
de la Niñez / Infancias, de los Abuelos, Black Friday, Navidad, Hot Sale y CyberMonday (estimados),
Feria de Cantón (fechas habituales), temporada alta de fletes, 11.11 y fin de año lento.
También los feriados de China, estimados a partir de las fechas lunares (tabla hasta 2030 en el código, LUNAR):
si `fechas.json` trae los oficiales, se usan esos.
Los feriados oficiales de Uruguay y Argentina (función `feriadosAnio`) se calculan por ley: los fijos, Carnaval,
Semana Santa y los trasladables. Los trasladables de Argentina desde 2027 se ven con «*» (a confirmar por el Gobierno).
La página muestra siempre tres años: el anterior, el que se está planificando y el siguiente (en diciembre ya cuenta el año que viene como el actual).

## Qué hay que actualizar una vez por año (en noviembre)
En `fechas.json`:
- Feriados oficiales de China del año siguiente (el Consejo de Estado los publica a principios de noviembre).
- Confirmaciones: Hot Sale y CyberMonday (CACE), fechas comerciales de Uruguay (Cámara de Comercio),
  inicio de clases y vacaciones de julio (ANEP y Argentina), Feria de Cantón.
- Feriados trasladables de Argentina del año siguiente (decreto con los «días no laborables con fines turísticos»).

Para confirmar una fecha calculada, agregá una línea con el mismo id y `"est": false`, por ejemplo:
`{"id":"hot-2028","s":"2028-05-08","e":"2028-05-10","est":false}`

Los ids son `nombre-año`: cny, qm, may, db, ma, gw (China); satur, carn, tur, peak, 1111, fin (logística);
reyesUY, sanUY, clasUY, madUY, abuUY, padUY, ninUY, hijUY, cibUY1, cibUY2, bfUY, navUY; sanAR, clasAR, hot, padAR, amigoAR, ninAR, madAR, cyb, bfAR, navAR.

Cuando cambies `fechas.json`, actualizá también el campo `"actualizado"` y la copia que trae adentro `index.html`
(`<script id="fechasBase">`); pedile a Claude que lo haga.

## Lo que cada persona guarda en su navegador (no se pierde al actualizar)
Rubros elegidos y propios, fechas propias y correcciones, «Mis tiempos de importación», país, vista, zoom y modo claro u oscuro.
Hay un respaldo (guardar y cargar) en el menú y un botón «Restablecer todo» en «Acerca de» para volver a empezar.

## Abrir sin internet
El `index.html` trae adentro una copia de las fechas, así funciona aunque lo abras directo desde la compu
(el navegador no deja leer `fechas.json` desde un archivo local). En GitHub Pages siempre usa `fechas.json`,
que es el que se actualiza.
