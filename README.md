# M. Peters Atelier

Sitio de M. Peters Atelier: joyería por encargo (moissanita, plata 925 y acabados en oro) y una pequeña selección de relojes. Next.js 16 (App Router), Tailwind CSS 4, sin base de datos: todo el catálogo es estático.

## Pendiente: terminar la mejora de fotos

Las fotos del catálogo salen de los PDF con unos 450 px. El extractor las agranda con Real-ESRGAN y las mezcla 60 % IA y 40 % original (la IA pura deforma el pavé de piedras pequeñas). En la Mac se procesaron 672 de 997 y se detuvo porque tardaba unos 6 s por foto. Falta terminar en una computadora con gráfica dedicada y subir las fotos a la rama `feature/catalog-photo-enhancement` (PR #5). Mientras tanto el sitio usa las fotos originales.

Lo que hay que llevar de la Mac (no está en git):

- Los 6 PDF del catálogo, en `~/Downloads`: `01_Cadenas_y_Pulseras.pdf`, `02_Tennis_y_Circonias.pdf`, `MP_03_Aretes_Moissanita.pdf`, `MP_04_Anillos_Moissanita.pdf`, `MP_05_Collares_Moissanita.pdf` y `MP_06_Aretes_Accesorios.pdf`. Los tres `MP_06_Accesorios_Parte*` repiten el último y no hacen falta.
- La carpeta `~/mpeters-catalogo/_upscale` (82 MB), con las 672 fotos ya mejoradas. Es opcional: sin ella se procesan las 997 desde cero.

Pasos en Windows (PowerShell). En Mac o Linux, los comandos están en [`tools/catalog-extractor/README.md`](tools/catalog-extractor/README.md).

1. Instalar lo que falte: Git, Node.js 20 o más nuevo, Python 3.10 o más nuevo y los drivers al día de la tarjeta gráfica (Real-ESRGAN usa Vulkan).
2. Bajar el código en la rama del PR #5:

   ```powershell
   git clone https://github.com/DeykenP/mpeters-atelier.git
   cd mpeters-atelier
   git checkout feature/catalog-photo-enhancement
   ```

3. Preparar Python:

   ```powershell
   py -m venv .venv
   .venv\Scripts\pip install -r tools\catalog-extractor\requirements.txt
   ```

4. Descargar `realesrgan-ncnn-vulkan-20220424-windows.zip` de la [versión v0.2.5.0 de Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN/releases/tag/v0.2.5.0) y descomprimirlo en `C:\tools\realesrgan`.
5. Crear la carpeta de trabajo `C:\mpeters-catalogo`, fuera de OneDrive o iCloud, y copiar dentro la carpeta `_upscale` de la Mac: tiene que quedar `C:\mpeters-catalogo\_upscale\done\` con 672 fotos.
6. Correr el extractor. Es una sola línea; cambia `C:\pdfs` por la carpeta de los PDF (si la ruta tiene espacios, va entre comillas):

   ```powershell
   .venv\Scripts\python -I tools\catalog-extractor\extract.py --out C:\mpeters-catalogo --upscaler C:\tools\realesrgan\realesrgan-ncnn-vulkan.exe C:\pdfs\01_Cadenas_y_Pulseras.pdf C:\pdfs\02_Tennis_y_Circonias.pdf C:\pdfs\MP_03_Aretes_Moissanita.pdf C:\pdfs\MP_04_Anillos_Moissanita.pdf C:\pdfs\MP_05_Collares_Moissanita.pdf C:\pdfs\MP_06_Aretes_Accesorios.pdf
   ```

   Debe decir `Real-ESRGAN: 325 photos to enlarge (672 already done)`; si dice 997, no encontró la carpeta `_upscale` del paso 5. Mientras corre muestra el avance (`120/325 · about 4 min left`). Si se corta, el mismo comando sigue donde quedó.
7. Pasar las fotos y los datos al sitio (`robocopy` termina con código 1 cuando copió archivos; eso no es un error):

   ```powershell
   robocopy C:\mpeters-catalogo\images public\catalog /MIR
   copy C:\mpeters-catalogo\products.json src\data\catalog.json
   ```

8. Revisar el sitio con `npm install`, `npm run build` y `npm run dev`, y mirar en <http://localhost:3000> varias piezas: anillos con pavé, tennis, cadenas.
9. Commit y push en la misma rama: el PR #5 se actualiza solo. Revisar la vista previa de Vercel en el celular y mergear.

Cuando esté hecho, borra esta sección.

## Desarrollo

```bash
npm install
```

```bash
npm run dev
```

Abre <http://localhost:3000>.

## Productos

| Origen | Archivo | Qué contiene |
| --- | --- | --- |
| Catálogo por encargo | `src/data/catalog.json` + `public/catalog/` | Generado desde los PDF con [`tools/catalog-extractor`](tools/catalog-extractor/README.md): ~530 diseños con opciones (color, ancho, largo, talla, quilates), código y precio por variante. Las fotos se agrandan con Real-ESRGAN y se publican en dos tamaños: `public/catalog/` (1200 px, ficha) y `public/catalog/sm/` (600 px, grillas). |
| Piezas en existencia | `src/data/products.ts` | Productos cargados a mano con fotos propias. |

`src/lib/catalog.ts` une ambos y es lo que usan las páginas.

## Páginas

- `/` — película de portada, índice de categorías y piezas seleccionadas.
- `/collections` y `/collections/[categoria]` — catálogo con búsqueda por nombre o código (`MPAT-0014…`), filtros de material y color y orden por precio.
- `/products/[slug]` — fotos, selección de opciones con precio y código exactos, y pedido por WhatsApp con el código de la variante.

## Transiciones

Las navegaciones usan la View Transitions API (`experimental.viewTransition` en `next.config.ts` y `<ViewTransition>` de React): la página se funde como un corte de película y la foto del producto viaja de la grilla a su ficha. Los estilos están en `src/app/globals.css`; con "reducir movimiento" activado se desactivan.
