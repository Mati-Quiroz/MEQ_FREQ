# MEQ_FREQ — Buscador de Frecuencias Aeronáuticas de Chile

Aplicación web ligera y autónoma diseñada para que pilotos y despachadores consulten de forma rápida las frecuencias radiales aeronáuticas de Chile publicadas en la **AIP Chile Volumen I (Enmienda 68, vigente al 26 de noviembre de 2026)** de la DGAC.

## Características
- **Búsqueda instantánea:** Filtra en tiempo real por código OACI (`SCEL`, `SCTB`, `SCFA`, etc.), nombre de ciudad, aeródromo, dependencia, identificador de radioayuda o frecuencia.
- **Filtros combinables:** Selector desplegable por aeródromo/FIR, categoría operacional (ACC/FIR/SAR, Controlados/AFIS/MIL, No Controlados TIBA/PCL, Radioayudas VOR/ILS/DME) y tipo de servicio (`TWR`, `APP`, `GNDC`, `AFIS`, `TIBA`, `VOR`, `ILS`).
- **Accesos rápidos y copiado en un clic:** Botones directos para los principales aeropuertos y copiado rápido de frecuencias al portapapeles.
- **100 % estático (sin servidor ni base de datos externa):** Funciona directamente en GitHub Pages o incluso abriendo el archivo `index.html` sin conexión a internet en una tablet o EFB.

## Cómo publicarlo en GitHub Pages
1. Crea un nuevo repositorio público en GitHub llamado **`MEQ_FREQ`**.
2. Sube el archivo `index.html` (y este `README.md`) a la rama `main`.
3. Ve a **Settings → Pages** en tu repositorio.
4. En **Build and deployment → Source**, selecciona **Deploy from a branch**, elige la rama `main` y la carpeta `/ (root)`, y haz clic en **Save**.
5. En unos segundos GitHub te entregará el enlace público (`https://<tu-usuario>.github.io/MEQ_FREQ/`) listo para compartir.
