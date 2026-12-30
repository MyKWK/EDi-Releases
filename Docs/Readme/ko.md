<p align="center">
  <a href="../../README.md">简体中文</a> &nbsp;·&nbsp; <a href="zh-Hant.md">繁體中文</a> &nbsp;·&nbsp; <a href="en.md">English</a> &nbsp;·&nbsp; <a href="ja.md">日本語</a> &nbsp;·&nbsp; <strong>한국어</strong><br>
  <a href="es.md">Español</a> &nbsp;·&nbsp; <a href="fr.md">Français</a> &nbsp;·&nbsp; <a href="de.md">Deutsch</a> &nbsp;·&nbsp; <a href="pt.md">Português</a> &nbsp;·&nbsp; <a href="ru.md">Русский</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="dark.webp">
  <img src="light.webp" width="100%" alt="EDi · 하나의 Markdown 파일에서 작성하고 미리 보기">
</picture>

<p align="center">
  <sub><a href="light.webp">낮</a> &nbsp; / &nbsp; <a href="dark.webp">밤</a> &nbsp; · &nbsp; 표지와 애니메이션은 Mac의 오프스크린 화면에 디자인 시안의 유리 효과를 합성한 것입니다.</sub>
</p>

<p align="center">
  <a href="https://github.com/MyKWK/EDi-Releases/releases/latest/download/EDi-macOS-arm64.dmg"><strong>↓ Mac용 다운로드 · DMG</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/MyKWK/EDi-Releases/releases/latest">릴리스 노트</a> &nbsp;·&nbsp;
  <a href="https://github.com/MyKWK/EDi-Releases/releases/latest/download/EDi-macOS-arm64.dmg.sha256">SHA-256</a>
  <br>
  <sub>macOS 26+ &nbsp; · &nbsp; Apple Silicon &nbsp; · &nbsp; arm64</sub>
</p>

> **iCloud 동기화**　동일한 Apple 계정으로 로그인하고 iCloud Drive를 켜면 프로젝트와 문서가 자동으로 동기화됩니다.

처음 설치하거나 0.3.0에서 업데이트할 때는 DMG를 열고 `edi.app`을 응용 프로그램 폴더로 드래그하세요. 0.4.0부터는 사이드바 왼쪽 아래의 다운로드 아이콘으로 업데이트를 확인할 수 있습니다. 설치 후 현재 문서가 다시 열리고 읽던 위치와 선택 영역이 복원됩니다.

## 하나의 Markdown 파일에서 작성하고 미리 보기

<p align="center">
  <a href="coast.webp"><img src="coast.webp" width="49%" alt="그림과 인용문, 체크리스트를 담은 바닷가 일지"></a>
  <a href="tides.webp"><img src="tides.webp" width="49%" alt="수식과 표로 정리한 조수 관측 기록"></a>
  <br>
  <sub>Mac 읽기 화면입니다. 스크린샷을 누르면 원본 크기로 볼 수 있습니다.</sub>
</p>

<kbd>⌘</kbd> <kbd>N</kbd> &nbsp; **새 문서 만들기**

줄 맨 앞에 `/`를 입력해 이미지, LaTeX 수식, Mermaid 다이어그램을 삽입하세요. 수식과 다이어그램은 오프라인에서도 표시됩니다.

<kbd>⇧</kbd> <kbd>⌘</kbd> <kbd>E</kbd> &nbsp; **편집과 미리 보기 전환**

현재 문서에서 바로 레이아웃을 확인하고 한 번 더 눌러 이어서 작성하세요.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="format-still.webp">
  <img src="format.gif" width="100%" alt="떠 있는 서식 막대 위로 포인터를 움직이면 아이콘이 살짝 올라옵니다">
</picture>

<p align="center"><sub>떠 있는 서식 막대 위로 포인터를 움직이면 아이콘이 살짝 올라옵니다 &nbsp; · &nbsp; <a href="format-still.webp">정지 화면</a></sub></p>

## ‘潮声’으로 파도 소리가 담긴 구절 찾기

<kbd>⌘</kbd> <kbd>K</kbd> &nbsp; **현재 프로젝트 검색**

검색어를 입력하고 결과를 선택한 뒤 Return 키를 누르면 해당 구절로 이동합니다. Shift 키를 두 번 눌러도 검색을 열 수 있습니다.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="search-still.webp">
  <img src="search.webp" width="100%" alt="‘潮声’을 입력하면 본문이 흐려지고 검색 결과를 선택하면 해당 구절로 이동합니다">
</picture>

<p align="center"><sub>‘潮声’을 입력하면 본문이 흐려지고 검색 결과를 선택하면 해당 구절로 이동합니다 &nbsp; · &nbsp; <a href="search-still.webp">정지 화면</a></sub></p>

## 선택 기능인 AI 문장 다듬기

AI는 기본적으로 꺼져 있습니다. 모델을 설정한 뒤 문장을 선택해 수정을 요청할 수 있습니다. 기본적으로 문맥을 파악할 수 있도록 선택한 서비스에 문서 전체를 전송합니다. 선택한 부분만 보낼 수도 있습니다. 사용자가 확인한 뒤에만 변경 사항이 적용됩니다.
