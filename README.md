# Kroma QR Studio

Estudio para diseñar códigos QR y llevarlos a impresión. Funciona completo en el navegador, sin servidor ni cuentas.

![Kroma QR Studio: contenido y estilo a la izquierda, vista previa a la derecha](docs/estudio.png)

## Qué hace

- **Cuatro tipos de contenido:** enlace, red Wi-Fi, chat de WhatsApp con mensaje y contacto (vCard 3.0).
- **Estilo a medida:** seis formas de punto, marcos y centros de los ojos, color sólido o degradado, siete paletas y fondo transparente.
- **Logo al centro:** con tamaño y margen ajustables.
- **Revisión de contraste:** mide la relación entre el código y el fondo según WCAG y avisa cuando baja de 3:1.
- **Descarga individual:** PNG de 512, 1024 o 2048 px, y SVG.
- **Lotes:** convierte una lista o un CSV en un ZIP con un código por fila.
- **Hojas A4:** cartel, inserto para acrílico de 10 × 15 cm, tarjetas de 85 × 55 mm y stickers de 48 mm, con marcas de corte.

## Generar un lote

Pega la lista o sube un archivo `.csv`, `.tsv` o `.txt`. La primera columna le pone nombre al archivo y la segunda es el contenido del código:

```csv
nombre,url,etiqueta
mesa-01,https://ejemplo.com/m/1,Terraza
mesa-02,https://ejemplo.com/m/2,Salón
```

También acepta punto y coma, tabulador o solo un enlace por línea. El ZIP trae los códigos en PNG, SVG o JPEG, más `manifest.json` y `resumen.csv` con el contenido de cada uno.

![Ventana para generar códigos por lotes](docs/lotes.png)

## Privacidad

El contenido y el logo se procesan en el navegador y no se envían a ningún servidor.

El estudio recuerda en `localStorage` lo último que escribiste, incluida la clave del Wi-Fi. En un equipo compartido, pulsa **Empezar de nuevo** al terminar.

## Correrlo en local

Requiere Node.js 20.19 o 22.12 en adelante.

```bash
git clone https://github.com/TheWiche/Kroma_QR.git
cd Kroma_QR
npm install
npm run dev
```

| Comando | Qué hace |
| --- | --- |
| `npm run dev` | Servidor de desarrollo |
| `npm run build` | Revisa los tipos y compila en `dist/` |
| `npm run preview` | Sirve la versión compilada |
| `npm run lint` | Revisa el código con Oxlint |

## Cómo está organizado

| Ruta | Contenido |
| --- | --- |
| `src/lib/qr-engine.ts` | Formatos de vCard, Wi-Fi y WhatsApp, y cálculo de contraste |
| `src/hooks/useStudioState.ts` | Estado del estudio y guardado en el navegador |
| `src/hooks/useQRCode.ts` | Creación del código con sus opciones de estilo |
| `src/components/bulk/` | Lectura del CSV y armado del ZIP |
| `src/components/mockups/` | Plantillas de impresión en PDF |

Los colores y la tipografía están en [`DESIGN_SYSTEM.md`](DESIGN_SYSTEM.md).

## Tecnologías

React 19, TypeScript, Vite, Tailwind CSS, [qr-code-styling](https://github.com/kozakdenys/qr-code-styling), jsPDF y JSZip.
