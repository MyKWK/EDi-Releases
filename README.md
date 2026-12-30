<p align="center">
  <strong>简体中文</strong> &nbsp;·&nbsp; <a href="Docs/Readme/zh-Hant.md">繁體中文</a> &nbsp;·&nbsp; <a href="Docs/Readme/en.md">English</a> &nbsp;·&nbsp; <a href="Docs/Readme/ja.md">日本語</a> &nbsp;·&nbsp; <a href="Docs/Readme/ko.md">한국어</a><br>
  <a href="Docs/Readme/es.md">Español</a> &nbsp;·&nbsp; <a href="Docs/Readme/fr.md">Français</a> &nbsp;·&nbsp; <a href="Docs/Readme/de.md">Deutsch</a> &nbsp;·&nbsp; <a href="Docs/Readme/pt.md">Português</a> &nbsp;·&nbsp; <a href="Docs/Readme/ru.md">Русский</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="Docs/Readme/dark.webp">
  <img src="Docs/Readme/light.webp" width="100%" alt="EDi · 在同一份 Markdown 文稿里写作和预览">
</picture>

<p align="center">
  <sub><a href="Docs/Readme/light.webp">日光</a> &nbsp; / &nbsp; <a href="Docs/Readme/dark.webp">夜色</a> &nbsp; · &nbsp; 首图和动图根据 Mac 离屏界面与设计稿合成。</sub>
</p>

<p align="center">
  <a href="https://github.com/MyKWK/EDi-Releases/releases/latest/download/EDi-macOS-arm64.dmg"><strong>↓ 下载 Mac 版 · DMG</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/MyKWK/EDi-Releases/releases/latest">版本说明</a> &nbsp;·&nbsp;
  <a href="https://github.com/MyKWK/EDi-Releases/releases/latest/download/EDi-macOS-arm64.dmg.sha256">SHA-256</a>
  <br>
  <sub>macOS 26+ &nbsp; · &nbsp; Apple Silicon &nbsp; · &nbsp; arm64</sub>
</p>

> **iCloud 同步**　使用同一 Apple 账户并开启 iCloud 云盘后，EDi 会自动同步项目与文稿。

首次安装或从 0.3.0 升级时，打开 DMG，将 `edi.app` 拖到「应用程序」。从 0.4.0 起，点击 Mac 侧栏左下角的下载图标即可检查更新。安装后会重新打开当前文稿，恢复阅读位置和选区。

## 在同一份 Markdown 文稿里写作和预览

<p align="center">
  <a href="Docs/Readme/coast.webp"><img src="Docs/Readme/coast.webp" width="49%" alt="海岸手记里的图片、引文与待办"></a>
  <a href="Docs/Readme/tides.webp"><img src="Docs/Readme/tides.webp" width="49%" alt="潮汐观测中的公式与表格"></a>
  <br>
  <sub>Mac 阅读模式截图，点击可查看原图。</sub>
</p>

<kbd>⌘</kbd> <kbd>N</kbd> &nbsp; **新建一篇文稿**

在行首输入 `/`，插入图片、LaTeX 公式或 Mermaid 图表。公式与图表可离线渲染。

<kbd>⇧</kbd> <kbd>⌘</kbd> <kbd>E</kbd> &nbsp; **切换编辑与预览**

在同一篇文稿里检查排版，再按一次继续写。

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="Docs/Readme/format-still.webp">
  <img src="Docs/Readme/format.gif" width="100%" alt="指针滑过悬浮格式条，图标随之轻轻抬起">
</picture>

<p align="center"><sub>指针滑过悬浮格式条，图标随之轻轻抬起 &nbsp; · &nbsp; <a href="Docs/Readme/format-still.webp">静态预览</a></sub></p>

## 搜「潮声」，回到那段手记

<kbd>⌘</kbd> <kbd>K</kbd> &nbsp; **搜索当前项目**

输入关键词，选中结果后按回车跳到原文。也可以轻按两次 Shift 打开搜索。

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="Docs/Readme/search-still.webp">
  <img src="Docs/Readme/search.webp" width="100%" alt="输入「潮声」，在逐渐雾化的正文上方选择搜索结果，跳回原文">
</picture>

<p align="center"><sub>输入「潮声」，在逐渐雾化的正文上方选择搜索结果，跳回原文 &nbsp; · &nbsp; <a href="Docs/Readme/search-still.webp">静态预览</a></sub></p>

## 可选的 AI 改稿

AI 默认关闭。启用并配置模型后，选中一段文字即可请求改写。默认会将全文作为上下文发送给所选服务。你可以改为只发送选区，确认后才会写回。
