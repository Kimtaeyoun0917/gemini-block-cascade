# Gemini AI Block Cascade (테트리스)

블록을 쌓아 줄을 지우는 테트리스 게임에 **Gemini AI 코치**가 곁들여진 웹 게임입니다. 저장소에는 데스크톱·모바일 겸용 메인 게임과, 휴대폰용으로 따로 만든 `tetris/` PWA, 안드로이드 WebView 앱 프로젝트 `android/` 가 함께 들어 있습니다.

- 🎮 메인 게임: https://kimtaeyoun0917.github.io/gemini-block-cascade/
- 📱 모바일 테트리스 PWA: https://kimtaeyoun0917.github.io/gemini-block-cascade/tetris/ ([`tetris/README.md`](tetris/README.md))
- 🤖 안드로이드 앱 프로젝트: [`android/README.md`](android/README.md)

## 메인 게임 (`index.html`)

### 주요 기능

- **테트리스 규칙**: 점수·레벨·줄 수 표시, 다음 블록과 HOLD(블록 보관) 미리보기, 레벨이 오를수록 빨라지는 낙하 속도(레벨당 90ms씩 감소, 최저 100ms), 한 번에 지운 줄 수에 따른 점수(1~4줄: 100·300·500·800 × 레벨)
- **조작**: 키보드 ← → 이동, ↓ 한 칸 내리기, ↑/Z/X 회전, Space 즉시 떨어뜨리기, C/Shift 홀드, P 일시정지. 화면 아래 터치 버튼으로도 플레이할 수 있습니다.
- **사운드**: Web Audio API로 효과음을 직접 만들어 재생하고 🔊 버튼으로 켜고 끕니다.
- **일시정지 / 게임 오버** 화면과 **도움말·설정** 모달
- **Gemini AI 코치**: 설정에서 Gemini API 키를 넣으면(브라우저 `localStorage`의 `gemini_api_key`) 게임 시작, TETRIS(4줄) 성공, 점수 1,000점대 돌파, 게임 오버 때 `gemini-2.5-flash` 모델로 짧은 한국어 코멘트를 받아 화면에 보여 줍니다. 키가 없으면 안내 문구만 나오고 게임은 그대로 동작합니다.
- Tailwind CSS·Font Awesome·Google Fonts는 CDN에서 불러옵니다.

### 파일 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 메인 게임 전체(화면·스타일·게임 로직·AI 코멘트) |
| `tetris/` | 휴대폰용 테트리스 PWA(`index.html`, `manifest.json`, `sw.js`, 아이콘, `README.md`) |
| `android/` | `tetris/`를 WebView로 감싼 안드로이드 앱 프로젝트 |

> AI 코치는 브라우저에서 Gemini API를 곧바로 호출하므로, API 키는 이 기기의 브라우저에만 저장되며 소스 코드에는 들어 있지 않습니다.
