# El año del importador

Calendario visual para importar desde China y vender en Uruguay y Argentina.

## Archivos
- `index.html` — la página (diseño y lógica): línea de tiempo, mapa de calor (importar y vender) y calendario. No hace falta tocarla para actualizar fechas.
- `fechas.json` — las fechas que se ANUNCIAN cada año.

## Cómo publicarla en GitHub Pages
1. Creá un repositorio nuevo (por ejemplo `anio-del-importador`) y subí estos archivos a la raíz.
2. En el repositorio: Settings → Pages → Source: «Deploy from a branch», rama `main`, carpeta `/ (root)`.
3. En un minuto queda en `https://TU-USUARIO.github.io/anio-del-importador/`. Ese es el link para compartir.

## Qué se calcula solo (no hay que tocar nada)
Reyes, San Valentín, Carnaval y Semana de Turismo (según la Pascua), Día de la Madre, del Padre,
de la Niñez / Infancias, de los Abuelos, Black Friday, Navidad, Hot Sale y CyberMonday (estimados),
Feria de Cantón (fechas habituales), temporada alta de fletes, 11.11 y fin de año lento.
También los feriados de China, estimados a partir de las fechas lunares (tabla hasta 2030 en el código, LUNAR):
si `fechas.json` trae los oficiales, se usan esos.
La página muestra siempre tres años: el anterior, el que se está planificando y el siguiente (en diciembre ya cuenta el año que viene como el actual).

## Qué hay que actualizar una vez por año (en noviembre)
En `fechas.json`:
- Feriados oficiales de China del año siguiente (el Consejo de Estado los publica a principios de noviembre).
- Confirmaciones: Hot Sale y CyberMonday (CACE), fechas comerciales de Uruguay (Cámara de Comercio),
  inicio de clases (ANEP y Argentina), Feria de Cantón.

Para confirmar una fecha calculada, agregá una línea con el mismo id y `"est": false`, por ejemplo:
`{"id":"hot-2028","s":"2028-05-08","e":"2028-05-10","est":false}`

Los ids son `nombre-año`: cny, qm, may, db, ma, gw (China); satur, carn, tur, peak, 1111, fin (logística);
reyesUY, sanUY, clasUY, madUY, abuUY, padUY, ninUY, hijUY, cibUY1, cibUY2, bfUY, navUY; sanAR, clasAR, hot, padAR, amigoAR, ninAR, madAR, cyb, bfAR, navAR.

Los tiempos que cada persona carga en «Mis tiempos de importación» se guardan en su navegador
y no se pierden al actualizar.

## Abrir sin internet
El `index.html` trae adentro una copia de las fechas, así funciona aunque lo abras directo desde la compu
(el navegador no deja leer `fechas.json` desde un archivo local). En GitHub Pages siempre usa `fechas.json`,
que es el que se actualiza. Cuando actualices `fechas.json`, pedile a Claude que también renueve la copia interna.
