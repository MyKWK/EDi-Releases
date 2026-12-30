<p align="center">
  <a href="../../README.md">简体中文</a> &nbsp;·&nbsp; <a href="zh-Hant.md">繁體中文</a> &nbsp;·&nbsp; <a href="en.md">English</a> &nbsp;·&nbsp; <a href="ja.md">日本語</a> &nbsp;·&nbsp; <a href="ko.md">한국어</a><br>
  <strong>Español</strong> &nbsp;·&nbsp; <a href="fr.md">Français</a> &nbsp;·&nbsp; <a href="de.md">Deutsch</a> &nbsp;·&nbsp; <a href="pt.md">Português</a> &nbsp;·&nbsp; <a href="ru.md">Русский</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="dark.webp">
  <img src="light.webp" width="100%" alt="EDi · Escribe y consulta la vista previa en el mismo archivo Markdown">
</picture>

<p align="center">
  <sub><a href="light.webp">Día</a> &nbsp; / &nbsp; <a href="dark.webp">Noche</a> &nbsp; · &nbsp; La portada y las animaciones combinan vistas de Mac renderizadas fuera de pantalla con el efecto de cristal del diseño.</sub>
</p>

<p align="center">
  <a href="https://github.com/MyKWK/EDi-Releases/releases/latest/download/EDi-macOS-arm64.dmg"><strong>↓ Descargar para Mac · DMG</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/MyKWK/EDi-Releases/releases/latest">Notas de la versión</a> &nbsp;·&nbsp;
  <a href="https://github.com/MyKWK/EDi-Releases/releases/latest/download/EDi-macOS-arm64.dmg.sha256">SHA-256</a>
  <br>
  <sub>macOS 26+ &nbsp; · &nbsp; Apple Silicon &nbsp; · &nbsp; arm64</sub>
</p>

> **Sincronización con iCloud**　Inicia sesión con la misma cuenta de Apple y activa iCloud Drive para sincronizar proyectos y documentos automáticamente.

Para instalar por primera vez o actualizar desde 0.3.0, abre el DMG y arrastra `edi.app` a Aplicaciones. A partir de 0.4.0, pulsa el icono de descarga en la esquina inferior izquierda de la barra lateral para buscar actualizaciones. Tras la instalación, EDi vuelve a abrir el documento y restaura la posición de lectura y la selección.

## Escribe y consulta la vista previa en el mismo archivo Markdown

<p align="center">
  <a href="coast.webp"><img src="coast.webp" width="49%" alt="Diario de la costa con ilustración, cita y lista de tareas"></a>
  <a href="tides.webp"><img src="tides.webp" width="49%" alt="Observaciones de la marea con una ecuación y una tabla"></a>
  <br>
  <sub>Vista de lectura en Mac. Abre las capturas para verlas a tamaño completo.</sub>
</p>

<kbd>⌘</kbd> <kbd>N</kbd> &nbsp; **Crear un documento**

Escribe `/` al principio de una línea para insertar una imagen, una fórmula de LaTeX o un diagrama de Mermaid. Las fórmulas y los diagramas se muestran sin conexión.

<kbd>⇧</kbd> <kbd>⌘</kbd> <kbd>E</kbd> &nbsp; **Alternar entre edición y vista previa**

Comprueba el diseño sin salir del documento. Vuelve a pulsar el atajo para seguir escribiendo.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="format-still.webp">
  <img src="format.gif" width="100%" alt="Los iconos se elevan al pasar el puntero por la barra de formato flotante">
</picture>

<p align="center"><sub>Los iconos se elevan al pasar el puntero por la barra de formato flotante &nbsp; · &nbsp; <a href="format-still.webp">Imagen fija</a></sub></p>

## Encuentra un pasaje por el sonido de la marea

<kbd>⌘</kbd> <kbd>K</kbd> &nbsp; **Buscar en el proyecto actual**

Escribe una frase, selecciona un resultado y pulsa Retorno para ir al pasaje. También puedes pulsar Mayús dos veces para abrir la búsqueda.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="search-still.webp">
  <img src="search.webp" width="100%" alt="Al buscar «潮声», el texto se difumina. Elige un resultado para volver al pasaje.">
</picture>

<p align="center"><sub>Al buscar «潮声», el texto se difumina. Elige un resultado para volver al pasaje. &nbsp; · &nbsp; <a href="search-still.webp">Imagen fija</a></sub></p>

## Revisión opcional con IA

La IA está desactivada de forma predeterminada. Tras configurar un modelo, selecciona un fragmento para solicitar una revisión. Por defecto, EDi envía el documento completo al servicio elegido como contexto. Puedes enviar solo la selección. Los cambios se aplican cuando los confirmas.
