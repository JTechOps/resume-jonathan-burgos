
    
  
<p align="center">
  <img src="./retrato.png" width="172" alt="Retrato de Jonathan Burgos">
</p>

<h1 align="center">Jonathan Haysan Burgos Saldivia</h1>
<p align="center">
  <strong>Ingeniero de Ejecución en Administración</strong><br>
  Gestión de operaciones · Tecnología · Transformación digital
</p>
<p align="center">
  Punta Arenas, Magallanes, Chile · <a href="mailto:jonathanburgoss@outlook.com">jonathanburgoss@outlook.com</a>
</p>

---

## Perfil profesional

Combino mi formación en administración y computación para organizar el trabajo entre personas, equipos y sistemas. En la Universidad de Magallanes pasé de digitalizar documentos a coordinar proyectos de modernización y gestionar el soporte informático en cinco edificios.

En Austral Nexxa coordiné el flujo de trabajo desde el escaneo hasta la entrega de comprobantes municipales. También desarrollé, con apoyo de IA, el software que permitió separar los comprobantes y verificar qué páginas correspondían a cada archivo.

**Me interesa coordinar operaciones y proyectos tecnológicos** donde pueda participar tanto en la planificación como en la implementación y el seguimiento de resultados.

### Resultados destacados

| Alcance | Trabajo realizado |
|---:|---|
| **114.137 páginas** | Procesamiento documental junto al equipo de Austral Nexxa. |
| **182 puntos** | Diseño de una red institucional para la Universidad de Magallanes. |
| **Más de 100 funcionarios** | Administración de infraestructura que también daba servicio a 30 aulas. |
| **70 % de reducción** | Disminución del tamaño de los PDF tratados con scripts en Bash. |

## Áreas de trabajo

**Gestión y operaciones**  
Planifico etapas de trabajo, defino requisitos con muestras reales y preparo controles de calidad, inventarios e informes de entrega.

**Transformación digital**  
Identifico tareas repetitivas y desarrollo herramientas para procesar documentos por lotes. Pruebo las soluciones con casos difíciles, como formularios que cambian de tamaño o tienen firmas cerca de los bordes.

**Infraestructura tecnológica**  
Diseño redes, administro sistemas y desarrollo herramientas de monitoreo. Documento procedimientos y capacito a quienes utilizan los equipos.

**Operaciones en terreno**  
Mi experiencia incluye la observación de seguridad en una planta industrial y el transporte profesional de pasajeros. Cuento además con formación en instalaciones eléctricas de baja tensión.

---

## Proyectos destacados

### 01 · Digitalización de comprobantes municipales

**Austral Nexxa SpA · Municipalidad de San Gregorio · 2026**

**El desafío.** Un lote escaneado podía contener varios comprobantes de ingresos y egresos. Para consultar uno de ellos había que identificar su primera página, reunir sus páginas y conservar firmas, timbres y anotaciones.

**Mi responsabilidad.** Coordiné con los operadores las etapas de escaneo, procesamiento, revisión y entrega. Analicé errores en muestras reales, definí los requisitos del programa, desarrollé y depuré la solución en Python con asistencia de IA.

**El resultado.** El equipo entregó 8.862 PDF con texto buscable, organizados por tipo documental, año y archivador. Preparé los índices en Excel y los registros que permitían contrastar los archivos con las páginas procesadas. Los documentos municipales se procesaron localmente en Linux.

<details>
<summary><strong>Ver el flujo de trabajo y los controles de calidad</strong></summary>

```mermaid
flowchart TD
    A["Escaneo por lotes"] --> B["Corrección de imágenes"]
    B --> C["OCR y separación de comprobantes"]
    C --> D["Revisión de archivos y páginas"]
    D --> E["Índices, inventario y entrega"]
    classDef proceso fill:#103D50,color:#FFFFFF,stroke:#103D50
    classDef control fill:#914B2A,color:#FFFFFF,stroke:#914B2A
    class A,B,C,E proceso
    class D control
```

1. **Preparación de imágenes.** Corregí orientación, inclinación, márgenes y sombras. Ajusté el tamaño y la posición de formularios repetidos para que se pudieran comparar entre páginas.
2. **Reconocimiento.** Configuré Tesseract y OCRmyPDF para obtener texto buscable. Combiné expresiones regulares principales y auxiliares para detectar el inicio de los comprobantes.
3. **Clasificación.** Automaticé la separación y el nombre de los PDF. Organicé la salida por tipo documental, año y archivador.
4. **Trazabilidad.** Generé índices de Excel, registros CSV, manifiestos e informes HTML para comprobar la correspondencia entre archivos y páginas.
5. **Cierre.** Preparé el inventario, el informe de entrega y el certificado de eliminación de copias de trabajo.

**Inventario final del equipo**

| Indicador | Resultado |
|---|---:|
| Hojas físicas | 110.326 |
| Páginas digitales | 114.137 |
| Archivos PDF | 8.862 |
| Carpetas de archivadores | 205 |
| Volumen documental | 256,225 GB |

La entrega del 7 de diciembre de 2026 incluyó comprobantes de 2015 a 2020 y de 2025.

</details>

<details>

