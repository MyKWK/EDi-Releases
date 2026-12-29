<p align="center">
  <a href="../../README.md">简体中文</a> &nbsp;·&nbsp; <a href="zh-Hant.md">繁體中文</a> &nbsp;·&nbsp; <a href="en.md">English</a> &nbsp;·&nbsp; <strong>日本語</strong> &nbsp;·&nbsp; <a href="ko.md">한국어</a><br>
  <a href="es.md">Español</a> &nbsp;·&nbsp; <a href="fr.md">Français</a> &nbsp;·&nbsp; <a href="de.md">Deutsch</a> &nbsp;·&nbsp; <a href="pt.md">Português</a> &nbsp;·&nbsp; <a href="ru.md">Русский</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="dark.webp">
  <img src="light.webp" width="100%" alt="EDi · 同じ Markdown ファイルで執筆とプレビューを切り替える">
</picture>

<p align="center">
  <sub><a href="light.webp">昼</a> &nbsp; / &nbsp; <a href="dark.webp">夜</a> &nbsp; · &nbsp; カバーとアニメーションは Mac のオフスクリーン描画にデザイン稿のガラス効果を合成したものです。</sub>
</p>

<p align="center">
  <a href="https://github.com/MyKWK/EDi-Releases/releases/latest/download/EDi-macOS-arm64.dmg"><strong>↓ Mac 版をダウンロード · DMG</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/MyKWK/EDi-Releases/releases/latest">リリースノート</a> &nbsp;·&nbsp;
  <a href="https://github.com/MyKWK/EDi-Releases/releases/latest/download/EDi-macOS-arm64.dmg.sha256">SHA-256</a>
  <br>
  <sub>macOS 26+ &nbsp; · &nbsp; Apple Silicon &nbsp; · &nbsp; arm64</sub>
</p>

> **インストールの前に**　この DMG 版では書類を Mac に保存します。iCloud 同期には対応していません。アプリはアドホック署名のみで、Apple の公証を受けていないため、初回起動時に macOS によってブロックされる場合があります。

DMG を開き、`edi.app` を「アプリケーション」にドラッグします。iCloud 同期に対応したバージョンをお使いの場合は、既存のアプリを上書きしないでください。

## 同じ Markdown ファイルで執筆とプレビューを切り替える

<p align="center">
  <a href="coast.webp"><img src="coast.webp" width="49%" alt="海辺の手記に挿入した挿絵、引用、チェックリスト"></a>
  <a href="tides.webp"><img src="tides.webp" width="49%" alt="数式と表を使った潮位の観測記録"></a>
  <br>
  <sub>Mac の閲覧画面です。画像をクリックすると原寸で表示できます。</sub>
</p>

<kbd>⌘</kbd> <kbd>N</kbd> &nbsp; **書類を新規作成**

行頭で `/` を入力すると、画像、LaTeX 数式、Mermaid 図を挿入できます。数式と図はオフラインでも表示できます。

<kbd>⇧</kbd> <kbd>⌘</kbd> <kbd>E</kbd> &nbsp; **編集とプレビューを切り替える**

その場でレイアウトを確認し、もう一度押すと執筆に戻れます。

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="format-still.webp">
  <img src="format.gif" width="100%" alt="フローティング書式バーにポインタを合わせるとアイコンが軽く浮き上がる">
</picture>

<p align="center"><sub>フローティング書式バーにポインタを合わせるとアイコンが軽く浮き上がる &nbsp; · &nbsp; <a href="format-still.webp">静止画</a></sub></p>

## 「潮声」であの一節を探す

<kbd>⌘</kbd> <kbd>K</kbd> &nbsp; **現在のプロジェクトを検索**

キーワードを入力し、検索結果を選んで Return を押すと、該当箇所に移動します。Shift を 2 回押しても検索を開けます。

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="search-still.webp">
  <img src="search.webp" width="100%" alt="「潮声」と入力すると本文がぼやけ、手前の検索結果を選ぶと該当箇所に戻る">
</picture>

<p align="center"><sub>「潮声」と入力すると本文がぼやけ、手前の検索結果を選ぶと該当箇所に戻る &nbsp; · &nbsp; <a href="search-still.webp">静止画</a></sub></p>

## AI による書き換え（任意）

AI は初期設定ではオフです。モデルを設定した後、文章を選んで書き換えを依頼できます。通常は文脈を伝えるために書類の全文が指定したサービスに送信されます。選択範囲だけを送信することもできます。変更は確認後に反映されます。
