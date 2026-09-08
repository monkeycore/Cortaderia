# Cortadería Splitter

Parser visual de beacons de analítica. Pegas la URL de una llamada de medición y la herramienta la desglosa en bloques legibles, para poder inspeccionar cada variable sin leer la query string en crudo.

**Demo:** https://monkeycore.github.io/Cortaderia/

## Plataformas soportadas

La plataforma se detecta automáticamente a partir de la URL:

- **Adobe Analytics** — AppMeasurement (`/b/ss/`) y Web SDK / Edge (`/ee/`, `/interact`). Acepta formato largo (`eVar12`) y corto (`v12`, `c4`).
- **Google Analytics 4** — Measurement Protocol (`/g/collect`). Reconoce `en`, `ep.` / `epn.`, `up.`, productos `pr1…`, IDs de sesión y parámetros de dispositivo.

## Qué hace

- **Decodifica** la query string a una variable por línea, agrupada en bloques.
- **Guarda trazas** en un historial local para recuperarlas más tarde.
- **Compara dos trazas** (A · B) con un diff filtrable: todas, solo diferencias, cambios, solo A, solo B.
- Copiar, pegar y limpiar desde la barra de acciones.

## Cómo obtener el beacon

En Chrome, Edge o Firefox: DevTools → pestaña **Network** → filtra por `/b/ss/` (Adobe) o `/g/collect` (GA4) → clic derecho sobre la petición → **Copy** → **Copy URL**.

En Charles Proxy: clic derecho sobre la request → **Copy URL**.

## Uso

Es un único `index.html` sin dependencias ni build. Puedes usar la demo o descargar el archivo y abrirlo en el navegador.

Las trazas guardadas viven en el `localStorage` del navegador. No se envía nada a ningún servidor.
