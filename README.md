
    
  
# Jonathan Haysan Burgos Saldivia

**Automatización con Python · Infraestructura TI · Gestión de operaciones**

Punta Arenas, Magallanes, Chile · [jonathanburgoss@outlook.com](mailto:jonathanburgoss@outlook.com)

[Proyectos](#proyectos) · [Experiencia](#experiencia) · [Habilidades](#habilidades) · [Formación](#credenciales)

---

Soy ingeniero de ejecución en Administración y técnico de nivel superior en Computación. Trabajo con los equipos que usan la tecnología a diario. Estudio cómo realizan sus tareas, identifico qué se puede automatizar y pruebo las soluciones con casos reales.

En la Universidad de Magallanes pasé de digitalizar documentos a estar a cargo del soporte computacional. Años después, reuní ambas experiencias en un proyecto municipal donde desarrollé software para convertir lotes de escaneos en comprobantes que se pueden buscar, identificar y revisar.

> **114.137 páginas** en un proyecto municipal de digitalización.  
> **182 puntos de red** en un diseño de conectividad institucional.  
> **70 % menos de tamaño** en los PDF que optimicé en la Universidad de Magallanes.

## Proyectos

### 01 · De escaneos a comprobantes con texto buscable

**Austral Nexxa SpA · Servicio para la Municipalidad de San Gregorio · 2026**

`Python` `Ubuntu` `Fish` `OpenCV` `Tesseract OCR` `PyMuPDF`

**El problema.** Los lotes de escaneo contenían comprobantes de ingresos y egresos de distintos años, con formularios de tamaños y formatos diferentes. Había que reconocer dónde empezaba cada comprobante, reunir sus páginas y conservar firmas, timbres y anotaciones durante la limpieza de imágenes.

**Mi aporte.** Participé en la ejecución técnica junto con los operadores de escaneo. Definí requisitos a partir de muestras reales y desarrollé, con asistencia de IA, un programa en Python que adapté y depuré mediante pruebas sucesivas. Coordiné el paso de los lotes entre escaneo, procesamiento, revisión y entrega.

**Cómo funcionaba el proceso**

1. **Preparación de imágenes.** Corregí orientación, inclinación, márgenes y sombras. Ajusté el tamaño y la posición de formularios repetidos para que se pudieran comparar entre páginas.
2. **Reconocimiento.** Configuré Tesseract y OCRmyPDF para obtener texto buscable. Combiné expresiones regulares principales y auxiliares para detectar el inicio de los comprobantes.
3. **Clasificación.** Automaticé la separación y el nombre de los PDF. Organicé la salida por tipo documental, año y archivador.
4. **Trazabilidad.** Generé índices de Excel, registros CSV, manifiestos e informes HTML para comprobar la correspondencia entre archivos y páginas.
5. **Entrega.** Preparé el inventario, el informe de entrega y el certificado de eliminación de copias de trabajo.

**Inventario final del equipo**

| Indicador | Resultado |
|---|---:|
| Hojas físicas | 110.326 |
| Páginas digitales | 114.137 |
| Archivos PDF | 8.862 |
| Carpetas de archivadores | 205 |
| Volumen documental | 256,225 GB |

La entrega del 7 de diciembre de 2026 incluyó comprobantes de 2015 a 2020 y de 2025.

<details>
<summary><strong>Decisiones técnicas, rendimiento y tratamiento de la información</strong></summary>

- **Procesamiento local.** Los documentos municipales se procesaron en equipos Linux sin enviarlos a servicios de procesamiento en la nube.
- **Recuperación de tareas.** Incorporé reutilización de resultados en caché y mecanismos para reanudar ejecuciones interrumpidas sin repetir etapas costosas. También trabajé con procesamiento paralelo.
- **Control visual.** Probé la detección de páginas en blanco y ajusté la limpieza de bordes y caracteres para conservar anotaciones y otros elementos relevantes.
- **Criterios de salida.** El proyecto especificaba RGB de 24 bits, 300 dpi, formato Folio vertical, texto buscable y PDF/A-2b. El índice de entrega registró la conformidad de los 8.862 PDF según los controles internos del proyecto.
- **Otras herramientas.** NumPy, Ghostscript, veraPDF, openpyxl y JSON.

</details>

### 02 · Conectividad y soporte en cinco edificios

**Universidad de Magallanes · 2022–2025**

`Redes LAN y Wi-Fi` `Monitoreo` `Soporte a usuarios`

Administré infraestructura tecnológica para **más de 100 funcionarios y 30 aulas** distribuidas en cinco edificios. El trabajo combinaba la atención diaria de incidencias con la planificación de mejoras para la universidad.

- Diseñé una red institucional de **182 puntos** y participé en la implementación de infraestructura de conectividad.
- Desarrollé herramientas para monitorear la infraestructura y automaticé tareas de soporte.
- Coordiné proyectos de modernización, redacté procedimientos y capacité a funcionarios en el uso de los recursos tecnológicos.

### 03 · Optimización de archivos PDF y gestión documental

**Universidad de Magallanes · 2018–2019**

`Bash` `Debian` `Alfresco`

Mientras trabajaba en digitalización, escribí scripts en Bash para automatizar el procesamiento de archivos. Logré **reducir en un 70 % el tamaño de los PDF** tratados e implementé Alfresco sobre Debian para gestionar documentación institucional.

---

## Experiencia

### Austral Nexxa SpA · Desarrollo y operación de software documental

**12 de noviembre – 6 de diciembre de 2026** · Magallanes

Trabajé para Austral Nexxa en el servicio de digitalización municipal. Mi responsabilidad abarcó el análisis de errores, el desarrollo asistido por IA, las pruebas con escaneos reales y la preparación de los controles de entrega.

### Uber e inDrive · Conductor profesional independiente

**Marzo – diciembre de 2026** · Punta Arenas

Trabajé por cuenta propia en el transporte de pasajeros con un taxi arrendado. Organicé mis jornadas, planifiqué los recorridos y atendí directamente a los pasajeros de ambas plataformas.

