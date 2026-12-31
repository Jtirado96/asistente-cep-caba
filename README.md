# Asistente CEP CABA

**Del relevamiento a la ficha parcelaria.**

Herramienta web para agrimensores que acompaña la confección de una **Constitución de Estado Parcelario (CEP)** en la Ciudad Autónoma de Buenos Aires: valida el relevamiento contra el Informe de Dominio, el Certificado de Empadronamiento de AGIP y el catastro de Ciudad 3D, completa el DXF con los bloques de superficie, arma la ficha parcelaria y genera los formularios de avalúo y el informe de excedente fiscal y tolerancia superficial.

**Usar la herramienta:** https://jtirado96.github.io/asistente-cep-caba/

---

## Cómo está organizada

La página sigue el orden del trámite en tres etapas. Una barra fija arriba muestra en qué etapa está el caso.

### Etapa 1 · Validación

1. **Documentación:** se suben el archivo de relevamiento (.dxf) y el Certificado de Empadronamiento de AGIP (.pdf).
2. **Ubicación y Ciudad 3D:** compara el SMP del DXF con el del certificado, consulta la parcela en el catastro del GCBA y verifica la georreferenciación del DXF contra la parcela y la manzana de Ciudad 3D.
3. **Terreno · Mensura contra título:** excedente fiscal según el art. 23 de la Ley 6.437.
4. **Superficie edificada · Relevamiento contra AGIP:** tolerancia superficial según el Título 5 del Reglamento Técnico. Indica si corresponde declarar un alta o informar una baja ante AGIP.

Cierra con el **Resultado de la validación** (terreno y edificado). Los pasos que dieron bien se pliegan solos y muestran su resultado en una línea.

### Etapa 2 · Dibujo

5. **Visor** del DXF, con dos pestañas y modo de pantalla completa:
   - **Plano:** muestra las superficies por planta, con capas que se pueden apagar y la posibilidad de superponer el plano de obra (PDF o imagen) calcado con 3 puntos.
     - **Sin diferencias o con baja:** agrega los bloques `form_empadronado` y `form_descubierto` en el centro de cada polígono. La baja solo se informa y no se dibuja.
     - **Con alta:** permite dividir un polígono, marcar los polígonos a declarar y completar el bloque `form` (TIPO_FORM, Nº_FORM, Nº_POLIG). Sugiere los polígonos que cierran según el certificado y controla que lo declarado entre en la tolerancia.
   - **Ficha parcelaria:** el layout del DXF.
     - **Armado automático:** con Ciudad 3D y la manzana del dibujo arma letras y cotas de los lados, parcelas linderas, prolongación de linderos, L.E. con distancia a las esquinas (no en parcelas en esquina) y superficies de planta baja según el RT 19.4.4.
     - **Edición a mano:** mover líneas y textos, reescribir textos, agregar líneas y textos, cambiar colores y borrar. Las cotas quedan fijas.
     - **Expediente y esquinas:** se puede cargar el Nº de expediente y corregir a mano las distancias a las esquinas.
- **Formularios de avalúo de AGIP:** para cada TIPO_FORM y Nº_FORM declarado se abre el formulario en una ventana. Se marcan las características y el puntaje, la categoría y la validación son los del propio formulario. Se descarga como el PDF impreso.

### Etapa 3 · Descargas

6. **Archivos para presentar**, cada uno con su estado:

| Archivo | Nombre |
|---|---|
| Informe de excedente fiscal y tolerancia (A4) | `CEP_SSS-MMM-PPP_informe.pdf` |
| DXF completado (AutoCAD 2010) | `CEP_SSS-MMM-PPP.dxf` |
| Ficha parcelaria en PDF | `CEP_SSS-MMM-PPP_ficha.pdf` |
| Formularios de avalúo | `CEP_SSS-MMM-PPP_Formulario_XX_N#.pdf` |

La ficha en PDF es vectorial, al tamaño del layout, en negro y con los espesores de punta de `CATASTRO_CABA_PUNTAS.ctb` (Procedimiento de formato de presentación de planos M y MH):

| Color | 1 rojo | 2 amarillo | 7 blanco | 3 verde | 4 cian | 5 azul | 6 magenta | 8 gris | 9 gris claro |
|---|---|---|---|---|---|---|---|---|---|
| Punta (mm) | 0,15 | 0,20 | 0,25 | 0,30 | 0,40 | 0,50 | 0,60 | 0,70 | 0,80 |

## Cómo se usa

1. Abrí la página y subí el **DXF de relevamiento** y el **Certificado de Empadronamiento**.
2. Revisá la **Validación**. Si hace falta, corregí los datos del certificado desde "Corregir datos del certificado".
3. En el **Dibujo**:
   - Si corresponde un alta, marcá los polígonos a declarar y completá los formularios de avalúo.
   - En la pestaña **Ficha parcelaria**, armá la ficha y revisala.
4. En **Descargas**, bajá los archivos.

**Ejemplos resueltos** (con los archivos reales incluidos en la página):
- **Bogotá 3922:** dentro de la tolerancia, sin declarar.
- **Cabezón José León 3889:** alta de 20,52 m², con el polígono semicubierto de 25,55 m² declarado (formulario 01) y la ficha parcelaria. El número de expediente del ejemplo es ficticio.

## Requisitos del DXF

El DXF debe respetar los niveles de información del documento **Detalle_Layers_Bloques v4** (GCBA, marzo 2025). Tiene que estar guardado como **DXF ASCII**. Para completarlo y armar la ficha, en formato **AutoCAD 2010**.

| Capa | Uso |
|---|---|
| `09-M-PARCELA` | Polígono de mensura (SSM) |
| `14-M-TITULO` | Polígono de título (SST) |
| `10-M-MURO-SEPARATIVO-PARC` | Muros: si hay trazos, se considera límite cerrado por muros |
| `07-M-MANZANA` | Manzana: mapa, frente de la parcela y distancias a las esquinas de la ficha |
| `05-M-NOMBRE-DE-CALLE`, `06-M-NUMERO-DE-PUERTA` | Frente de la parcela y detección de parcelas en esquina |
| `M-M-PB-SUP`, `M-M-01P-SUP`, … `M-M-01S-SUP`, `M-M-01E-SUP` | Superficies por planta, clasificadas por color |
| `11-M-EXCEDENTE` | Debe quedar vacía en un CEP; si tiene elementos, se avisa |

- **Pestaña del layout:** se llama con el formato `SSS-MMM-PPP` (por ejemplo `077-092-001b`) y tiene la ventana de la ficha parcelaria.
- **Bloque `PARCELA_SURGENTE`:** su atributo `NPARC` también se verifica, y su círculo verde se repite en la ficha con el mismo radio.
- **Bloques de superficie:** `form`, `form_empadronado` y `form_descubierto` deben estar definidos en el dibujo.
- **Coordenadas:** para ubicar el DXF en el mapa y en Ciudad 3D, debe estar en **CABA 2019 (POSGAR 2007, EPSG:9498)**.

### Clasificación por color en las capas `*-SUP`

| Color | Superficie | Cómputo |
|---|---|---|
| Rojo (1) | Cubierta | Construido |
| Amarillo (2) | Semicubierta | Construido (100 %) |
| Cyan (4) | Balcón semicubierto | Construido |
| 30 | Cuerpo saliente | Construido |
| 52 | Precaria | Construido |
| 104 | En contravención | Construido |
| Verde (3) | Descubierta | Informativa |
| 5 (azul) | Balcón descubierto | Informativa (suma a descubierta) |
| 200 / 220 | Superpuesta interior / exterior | No se computa |
| 32 | Vano a descontar | No se computa |
| 150 | Pileta | No se computa |

## Criterios que aplica

**Terreno (art. 23, Ley 6.437):**
- Tolerancia % = (SSM − SST) × 100 / SST, aplicable solo si SSM > SST.
- Límite cerrado por muros: **5 %**. Cerramiento no materializado o precario: **1 %**.
- Si se supera la tolerancia, se configura **excedente fiscal**. En un CEP su ubicación no se dibuja, porque se determina mediante mensura.

**Superficie edificada (Título 5 del Reglamento Técnico):**

| Superficie según certificado | Tolerancia |
|---|---|
| ≤ 500 m² | 5 % |
| > 500 m² y ≤ 5.000 m² | 3 % |
| > 5.000 m² | 2 % |

Si la diferencia supera la tolerancia: relevado mayor que AGIP → **alta**; relevado menor → **baja**.

**Georreferenciación (DXF vs Ciudad 3D),** con los criterios del [Validador Automático CEP](https://github.com/nquinterno/Validador_Automatico_CEP):
- Las coordenadas de Ciudad 3D se llevan al marco oficial de catastro (CABA 2019 con la transformación de Helmert que usa el validador) antes de comparar.
- **Parcela:** cada vértice de la parcela medida debe quedar a menos de **0,51 m** de la parcela de Ciudad 3D; entre 0,51 y 2,01 m corresponde **verificar**; más de **2,01 m** es **error**.
- **Manzana:** la parcela medida no debe exceder la manzana de Ciudad 3D en más de **0,51 m** (verificar) ni de **1,01 m** (error).

**Ficha parcelaria (RT 19.4.4):**
- **Contenido:** solo planta baja; las superficies de las demás plantas, el título y los muros separativos quedan apagados en la ventana.
- **Representación:**
  - Cubierta: rayado a 45° de la L.O.
  - Semicubierta: doble línea cruzada de vértice a vértice.
  - Descubierta: solo contorno.
  - Precaria: rayado a 90°.
- **Escala:** se elige la mayor escala normalizada en la que entra la parcela.

## Estructura del repositorio

| Archivo | Contenido |
|---|---|
| `index.html` | La página completa (HTML, CSS y JavaScript en un solo archivo), con los archivos de los dos ejemplos incluidos |
| `formularios/` | Los 15 formularios de avalúo de AGIP en PDF (01, 01 descriptivo, 02, 04, 05, 06, 08, 09, 10, 13, 14, 15, 16, 17 y 18), que la página abre cuando hacen falta |
| `worker-ciudad3d.js` | Intermediario de Cloudflare para consultar Ciudad 3D |
| `README.md` | Este archivo |

## Fuentes de datos

- **Catastro de Ciudad 3D (GCBA):** servicio `epok.buenosaires.gob.ar/catastro` (parcela, geometría por SMP y por manzana, y listado de parcelas de la manzana para las linderas).
- **Intermediario (`worker-ciudad3d.js`):** un Cloudflare Worker que consulta el servicio de Ciudad 3D cuando el navegador no puede hacerlo directamente. Sólo atiende pedidos de esta página y rutas de catastro.
- **Mapa:** fotografía aérea 2021 y Mapa BA del GCBA (USIG), según [datosgcba/tiles-gcba](https://github.com/datosgcba/tiles-gcba), y OpenStreetMap.
- **Normativa:**
  - Ley 6.437 de Catastro de la CABA (art. 23).
  - Título 5 y punto 19.4.4 del Reglamento Técnico.
  - Detalle_Layers_Bloques v4.
  - Procedimiento de formato de presentación de planos M y MH.
  - Instrucciones de uso de los formularios de avalúo de AGIP.

## Privacidad

- **Los archivos no salen de tu computadora:** el DXF, el certificado, el plano de obra y los formularios se procesan en el navegador y no se envían a ningún servidor.
- **Consulta a Ciudad 3D:** se envía únicamente el SMP de la parcela, o la sección y manzana para las linderas (directo o a través del intermediario).
- **Estadísticas de uso:** la página registra de forma anónima, sin cookies, las visitas y la cantidad de informes generados, mediante [GoatCounter](https://www.goatcounter.com/). No se registra ningún dato de los archivos ni de las parcelas.

## Tecnología

- **Página única** sin servidor propio, publicada con GitHub Pages.
- **Lector y editor de DXF propios:** cálculo de superficies con arcos (bulge), escritura del DXF sin alterar el resto del archivo (bloques, rayados asociativos, cotas y layout compatibles con AutoCAD 2010) y conversión de coordenadas CABA 2019 ↔ WGS84.
- **Librerías:**
  - [pdf.js](https://mozilla.github.io/pdf.js/): lectura del certificado, del plano de obra y de los formularios.
  - [Leaflet](https://leafletjs.com/): mapa.
  - [html2canvas](https://html2canvas.hertzen.com/) y [jsPDF](https://github.com/parallax/jsPDF): informe y ficha en PDF.
  - [pdf-lib](https://pdf-lib.js.org/): formularios de avalúo en PDF.

## Limitaciones

- **DXF binario:** no se admite; hay que guardarlo como DXF ASCII. Para completarlo y armar la ficha, en formato AutoCAD 2010.
- **Certificados escaneados:** no se leen automáticamente; sus datos se cargan a mano.
- **Ciudad 3D:** la consulta, el mapa y el armado automático de la ficha dependen de la disponibilidad de los servicios del GCBA.
- **Zoom del mapa:** la fotografía aérea del GCBA se publica hasta zoom 18.
- **Revisión:** el DXF completado y la ficha conviene revisarlos en AutoCAD antes de presentarlos.

## Aviso

Esta herramienta realiza un **control técnico preliminar** y asiste en el dibujo. No reemplaza la evaluación del agrimensor ni el dictamen del organismo de aplicación (DGROC / AGIP).

---

Desarrollado por **Ing. Agrim. Junior Tirado**.
