# 만능통역 (Universal Translator)

공항 현장에서 마주 보고 쓰는 만국어 통역 웹앱입니다. 설치 없이 브라우저에서 바로 열리고, 홈 화면에 추가하면 앱처럼 쓸 수 있습니다.

## 주소

- 앱: https://thinktree-jhs.github.io/universal-translator/
- 저장소: https://github.com/Thinktree-Jhs/universal-translator

## 기능

- 두 사람이 마주 보는 화면(상/하단 분할)으로 대화 통역
- 기본 모드: 별도 키 없이 동작하는 무료 번역 API 사용
- AI 모드(선택): 설정에서 본인의 Gemini API 키를 넣으면 더 자연스러운 번역
  - 키는 브라우저(localStorage)에만 저장되며, 서버로 전송되거나 저장소에 포함되지 않습니다.
- PWA 지원: 홈 화면에 추가하면 전체 화면 앱처럼 실행, 오프라인 시 캐시된 화면 표시

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 앱 본체 (HTML/CSS/JS 단일 파일) |
| `manifest.json` | PWA 매니페스트 |
| `sw.js` | 서비스 워커 (오프라인 캐시) |
| `icon.svg` | 앱 아이콘 |

## 배포

GitHub Pages (`main` 브랜치 루트) 로 정적 배포됩니다. 파일을 수정해 `main`에 푸시하면 몇 분 안에 반영됩니다.
