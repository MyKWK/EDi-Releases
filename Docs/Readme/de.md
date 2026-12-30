<p align="center">
  <a href="../../README.md">简体中文</a> &nbsp;·&nbsp; <a href="zh-Hant.md">繁體中文</a> &nbsp;·&nbsp; <a href="en.md">English</a> &nbsp;·&nbsp; <a href="ja.md">日本語</a> &nbsp;·&nbsp; <a href="ko.md">한국어</a><br>
  <a href="es.md">Español</a> &nbsp;·&nbsp; <a href="fr.md">Français</a> &nbsp;·&nbsp; <strong>Deutsch</strong> &nbsp;·&nbsp; <a href="pt.md">Português</a> &nbsp;·&nbsp; <a href="ru.md">Русский</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="dark.webp">
  <img src="light.webp" width="100%" alt="EDi · Schreiben und Vorschau in derselben Markdown-Datei">
</picture>

<p align="center">
  <sub><a href="light.webp">Tag</a> &nbsp; / &nbsp; <a href="dark.webp">Nacht</a> &nbsp; · &nbsp; Das Titelbild und die Animationen kombinieren im Hintergrund gerenderte Mac-Ansichten mit Glaseffekten aus dem Entwurf.</sub>
</p>

<p align="center">
  <a href="https://github.com/MyKWK/EDi-Releases/releases/latest/download/EDi-macOS-arm64.dmg"><strong>↓ Für Mac laden · DMG</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/MyKWK/EDi-Releases/releases/latest">Versionshinweise</a> &nbsp;·&nbsp;
  <a href="https://github.com/MyKWK/EDi-Releases/releases/latest/download/EDi-macOS-arm64.dmg.sha256">SHA-256</a>
  <br>
  <sub>macOS 26+ &nbsp; · &nbsp; Apple Silicon &nbsp; · &nbsp; arm64</sub>
</p>

> **iCloud-Synchronisierung**　Melde dich mit demselben Apple Account an und aktiviere iCloud Drive, um Projekte und Dokumente automatisch zu synchronisieren.

Öffne bei der ersten Installation oder beim Update von 0.3.0 die DMG-Datei und ziehe `edi.app` in „Programme“. Ab 0.4.0 kannst du über das Downloadsymbol unten links in der Seitenleiste nach Updates suchen. Nach der Installation öffnet EDi das aktuelle Dokument wieder und stellt Leseposition und Auswahl wieder her.

## Schreiben und Vorschau in derselben Markdown-Datei

<p align="center">
  <a href="coast.webp"><img src="coast.webp" width="49%" alt="Küstentagebuch mit Illustration, Zitat und Checkliste"></a>
  <a href="tides.webp"><img src="tides.webp" width="49%" alt="Gezeitenbeobachtungen mit Formel und Tabelle"></a>
  <br>
  <sub>Leseansicht auf dem Mac. Klicke auf ein Bildschirmfoto für die volle Auflösung.</sub>
</p>

<kbd>⌘</kbd> <kbd>N</kbd> &nbsp; **Dokument erstellen**

Gib am Zeilenanfang `/` ein, um ein Bild, eine LaTeX-Formel oder ein Mermaid-Diagramm einzufügen. Formeln und Diagramme werden auch offline dargestellt.

<kbd>⇧</kbd> <kbd>⌘</kbd> <kbd>E</kbd> &nbsp; **Zwischen Bearbeitung und Vorschau wechseln**

Prüfe das Layout direkt im Dokument. Drücke die Tastenkombination erneut, um weiterzuschreiben.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="format-still.webp">
  <img src="format.gif" width="100%" alt="Die Symbole heben sich beim Überfahren der schwebenden Formatleiste leicht an">
</picture>

<p align="center"><sub>Die Symbole heben sich beim Überfahren der schwebenden Formatleiste leicht an &nbsp; · &nbsp; <a href="format-still.webp">Standbild</a></sub></p>

## Eine Textstelle über das Rauschen der Gezeiten finden

<kbd>⌘</kbd> <kbd>K</kbd> &nbsp; **Aktuelles Projekt durchsuchen**

Gib einen Suchbegriff ein, wähle einen Treffer und drücke die Eingabetaste, um zur Textstelle zu springen. Auch zweimaliges Drücken der Umschalttaste öffnet die Suche.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="search-still.webp">
  <img src="search.webp" width="100%" alt="Suche nach „潮声“. Die Seite wird unscharf. Wähle einen Treffer, um zur Textstelle zu springen.">
</picture>

<p align="center"><sub>Suche nach „潮声“. Die Seite wird unscharf. Wähle einen Treffer, um zur Textstelle zu springen. &nbsp; · &nbsp; <a href="search-still.webp">Standbild</a></sub></p>

## Optionale KI-Überarbeitung

Die KI ist standardmäßig deaktiviert. Richte ein Modell ein und markiere eine Passage, um sie umformulieren zu lassen. Als Kontext sendet EDi standardmäßig das gesamte Dokument an den gewählten Dienst. Du kannst auch nur die Auswahl senden. Änderungen werden erst nach deiner Bestätigung übernommen.
