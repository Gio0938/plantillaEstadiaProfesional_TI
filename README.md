# 📄 Plantilla Oficial en LaTeX: Proyecto de Estadía Profesional (UPPuebla)

Repositorio que contiene la plantilla base en **LaTeX** y la guía de estructura documental para la elaboración del reporte de **Estadía Profesional** de la carrera de **Ingeniería en Tecnologías de la Información** de la **Universidad Politécnica de Puebla (UPPuebla)**.

Este repositorio está diseñado como una estructura minimalista y lista para compilar en **Overleaf**, concentrando toda la configuración y redacción del documento en un único archivo principal (`main.tex`).

## 🎯 Propósito del Repositorio

Proporcionar a los estudiantes próximos a realizar su estadía profesional un formato estandarizado en **LaTeX** que cumpla con los lineamientos académicos, metodológicos y de presentación exigidos por la universidad, facilitando la gestión automática de índices, citas y formato tipográfico sin lidiar con configuraciones complejas de múltiples archivos.

* **Institución:** Universidad Politécnica de Puebla (Juan C. Bonilla, Puebla, México).
* **Programa Educativo:** Ingeniería en Tecnologías de la Información.
* **Área temática del CONACYT:** VII - Ingenierías y tecnologías.

## 📁 Estructura del Repositorio

```text
📦 plantilla-estadia-uppuebla/
├── 📄 main.tex          # Archivo principal: configuración, portada, capítulos y contraportada
├── 📄 references.bib    # Base de datos bibliográfica en formato BibTeX
├── 🖼️ logo.png          # Logotipo oficial de la Universidad Politécnica de Puebla
└── 📂 figuras/          # Carpeta para almacenar las imágenes, diagramas y capturas del proyecto
```

## 🗂️ Estructura del Documento (`main.tex`)

El archivo `main.tex` contiene todas las secciones exigidas por la normativa de la carrera:

1. **Portada Oficial:** Incluye logotipos institucionales, título del proyecto, área temática del CONACYT (VII: Ingenierías y tecnologías), datos del estudiante, asesores (técnico y académico), ubicación y fecha de término de cuatrimestre.
2. **Resumen:** Síntesis ejecutiva del trabajo (máximo 3,000 palabras; se recomienda no exceder de una página y redactarlo al finalizar el proyecto).
3. **Índices:**
   * Índice general (con capítulos y subsecciones).
   * Índice de figuras (numeración independiente).
   * Índice de tablas (numeración independiente).
4. **Capítulo 1. Introducción:**
   * *1.1. Descripción del problema o necesidad.*
   * *1.2. Justificación* (respondiendo a preguntas clave sobre impacto, relevancia y herramientas).
   * *1.3. Objetivo General y Específicos* (redactados con verbos operativos y criterios medibles).
5. **Capítulo 2. Metodología y herramientas:**
   * *2.1. Metodología empleada* (fundamentación teórica y fases).
   * *2.2. Herramientas tecnológicas* (características, ventajas, desventajas y justificación de uso).
6. **Capítulo 3. Resultados:** Evidencia detallada del cumplimiento de cada etapa planteada en la metodología, apoyada con imágenes y diagramas.
7. **Capítulo 4. Conclusiones y recomendaciones:** Hallazgos principales, validación del cumplimiento de objetivos, aportación a la empresa/sociedad y recomendaciones para trabajos futuros.
8. **Capítulo 5. Anexos *(Opcional)*:** Documentos sustentatorios numerados por letras (A, B, C...). *Nota: Si se incluye código fuente, debe formatearse en fuente Courier New tamaño 8 o 10. Si no se utiliza esta sección, debe eliminarse también del índice.*
9. **Capítulo 6. Referencias bibliográficas:** Fuentes consultadas generadas a partir de `references.bib`.
10. **Contraportada:** Cierre institucional con datos del proyecto y aviso de licencia Creative Commons.

## 📋 Lineamientos y Reglas Importantes

Al utilizar esta plantilla, toma en cuenta las siguientes restricciones establecidas en el documento:

* **Fuentes Bibliográficas (`references.bib`):** No se aceptarán trabajos que contengan **más del 50% de referencias de internet**. La mayoría de las citas deben provenir de libros (físicos o electrónicos), artículos de revistas o congresos. Las citas en el texto (especialmente en el Capítulo 2) se vinculan mediante `\cite{clave}`.
* **Formato de Código en Anexos:** Si se incluye código en el apartado de Anexos dentro de `main.tex`, debe formatearse estrictamente con letra **Courier New** (o monoespaciada) en tamaño **8 o 10 puntos**.
* **Uso de Secciones Opcionales:** Si el proyecto no requiere el apartado de *Anexos*, este deberá comentarse o eliminarse de `main.tex` para que no aparezca en el índice general.

## 🚀 Cómo usar esta plantilla (LaTeX en Overleaf)

1. Descarga este repositorio como un archivo `.zip` (botón **Code** > **Download ZIP**).
2. Inicia sesión en [Overleaf](https://www.overleaf.com/).
3. Haz clic en **New Project** > **Upload Project** y selecciona el archivo `.zip` descargado.
4. Asegúrate de que en el menú lateral izquierdo (**Menu** > **Main document**) esté seleccionado `main.tex`.
5. Edita los datos de la portada, el resumen, el contenido de cada capítulo y la contraportada directamente dentro de `main.tex`, guardando tus imágenes dentro de `figuras/`.
6. Agrega tus fuentes bibliográficas en `references.bib` y haz clic en **Recompile** (usando el compilador `pdfLaTeX`) para generar el PDF.

### 📑 Generación Automática de Índices

La plantilla utiliza los comandos nativos de LaTeX dentro de `main.tex` para construir y actualizar automáticamente la paginación de todos los índices al compilar:

* **Índice General:** Se genera mediante `\tableofcontents` a partir de las etiquetas de jerarquía como `\chapter{...}`, `\section{...}` y `\subsection{...}`. *(Si deseas que una sección no aparezca en el índice, agrega un asterisco, por ejemplo: `\chapter*{Resumen}`)*.
* **Índice de Figuras:** Se genera mediante `\listoffigures`. Guarda tus imágenes dentro de la carpeta `figuras/` e insértalas usando el entorno `figure` con su respectiva etiqueta `\caption{Descripción de la figura}` para que aparezcan numeradas automáticamente.
* **Índice de Tablas:** Se genera mediante `\listoftables`. Toda tabla creada dentro de un entorno `table` que incluya `\caption{Descripción de la tabla}` se agregará de forma automática.

> **Nota:** En Overleaf, tras agregar nuevas secciones, figuras o tablas, puede ser necesario presionar **Recompile** dos veces consecutivas para que los números de página se sincronicen correctamente.

## 📄 Licencia

Este documento y la plantilla asociada se distribuyen bajo los términos de la **Licencia 2.5 Creative Commons (CC-BY-NC-ND 2.5 MX)** — *Atribución-NoComercial-SinDerivadas 2.5 México*.
