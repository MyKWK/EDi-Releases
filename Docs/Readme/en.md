<p align="center">
  <a href="../../README.md">简体中文</a> &nbsp;·&nbsp; <a href="zh-Hant.md">繁體中文</a> &nbsp;·&nbsp; <strong>English</strong> &nbsp;·&nbsp; <a href="ja.md">日本語</a> &nbsp;·&nbsp; <a href="ko.md">한국어</a><br>
  <a href="es.md">Español</a> &nbsp;·&nbsp; <a href="fr.md">Français</a> &nbsp;·&nbsp; <a href="de.md">Deutsch</a> &nbsp;·&nbsp; <a href="pt.md">Português</a> &nbsp;·&nbsp; <a href="ru.md">Русский</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="dark.webp">
  <img src="light.webp" width="100%" alt="EDi · Write and preview in the same Markdown file">
</picture>

<p align="center">
  <sub><a href="light.webp">Daylight</a> &nbsp; / &nbsp; <a href="dark.webp">Nightfall</a> &nbsp; · &nbsp; The cover and animations combine offscreen Mac views with glass effects from the design.</sub>
</p>

<p align="center">
  <a href="https://github.com/MyKWK/EDi-Releases/releases/latest/download/EDi-macOS-arm64.dmg"><strong>↓ Download for Mac · DMG</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/MyKWK/EDi-Releases/releases/latest">Release notes</a> &nbsp;·&nbsp;
  <a href="https://github.com/MyKWK/EDi-Releases/releases/latest/download/EDi-macOS-arm64.dmg.sha256">SHA-256</a>
  <br>
  <sub>macOS 26+ &nbsp; · &nbsp; Apple Silicon &nbsp; · &nbsp; arm64</sub>
</p>

> **iCloud sync**　Sign in with the same Apple Account and enable iCloud Drive to sync projects and documents automatically.

For a first install or an upgrade from 0.3.0, open the DMG and drag `edi.app` to Applications. Starting with 0.4.0, click the download icon at the bottom left of the sidebar to check for updates. After installation, EDi reopens your document at the same reading position with your selection restored.

## Write and preview in the same Markdown file

<p align="center">
  <a href="coast.webp"><img src="coast.webp" width="49%" alt="A coastal journal with an illustration, a quote and a checklist"></a>
  <a href="tides.webp"><img src="tides.webp" width="49%" alt="Tidal observations with a typeset equation and a table"></a>
  <br>
  <sub>Mac reading view. Open either screenshot at full resolution.</sub>
</p>

<kbd>⌘</kbd> <kbd>N</kbd> &nbsp; **Create a document**

Type `/` at the start of a line to insert an image, a LaTeX equation or a Mermaid diagram. Equations and diagrams render offline.

<kbd>⇧</kbd> <kbd>⌘</kbd> <kbd>E</kbd> &nbsp; **Switch between editing and preview**

Check the layout in place. Press the shortcut again to keep writing.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="format-still.webp">
  <img src="format.gif" width="100%" alt="Icons lift as the pointer moves across the floating formatting bar">
</picture>

<p align="center"><sub>Icons lift as the pointer moves across the floating formatting bar &nbsp; · &nbsp; <a href="format-still.webp">Still preview</a></sub></p>

## Find a passage by the sound of the tide

<kbd>⌘</kbd> <kbd>K</kbd> &nbsp; **Search this project**

Type a phrase, select a match and press Return to jump to the passage. You can also tap Shift twice to open search.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="search-still.webp">
  <img src="search.webp" width="100%" alt="Search for 潮声 (the sound of the tide), choose a result over the frosted page and return to the passage">
</picture>

<p align="center"><sub>Search for 潮声 (the sound of the tide), choose a result over the frosted page and return to the passage &nbsp; · &nbsp; <a href="search-still.webp">Still preview</a></sub></p>

## Optional AI revisions

AI is off by default. Once you configure a model, select a passage to request a rewrite. EDi sends the whole document to your chosen provider for context by default. You can send just the selection instead. Changes are applied only after you confirm.
