# 저장소 30개

[← 포트폴리오로](../README.md)

코드는 모두 비공개입니다. 커밋은 "내 커밋 / 전체"로 적었습니다. 제 커밋에는 제가 쓴 AI 코딩 에이전트의 커밋이 들어 있고, 전체에는 함께한 개발자 · 오픈소스 원작자 · 자동화 봇의 커밋까지 들어 있습니다.

<!-- all-branches:start -->
**모든 브랜치까지 센 제 커밋** — 2026-12-01 19:46 기준 · GitHub 에 푸시한 모든 브랜치 · 태그 · PR 머리, 지운 브랜치와 강제 푸시로 덮인 끝은 GitHub 활동 기록에서 되살려 셌습니다. 같은 변경이 리베이스 · 스쿼시로 두 번 잡힌 것을 빼면 약 29,827개입니다. 푸시 15,506번은 제 계정 셋(eho2887 · eho28877-pixel · Jura65)의 저장소 활동 기록 수(브랜치 만들기 포함), 브랜치 624개는 활동 기록에 한 번이라도 나온 (저장소 × 브랜치 이름) 수입니다.

| 저장소 | 기본 브랜치의 제 커밋 | 모든 브랜치 · PR · 지운 브랜치의 제 커밋 | 기본 브랜치 밖에만 있는 제 커밋 |
|---|---:|---:|---:|
| pixeling | 13,525 | 13,788 | 263 |
| pix | 11,568 | 12,485 | 917 |
| ve-native | 2,376 | 2,631 | 255 |
| pixeling-mobile | 478 | 478 | 0 |
| pixagent-cloud | 181 | 195 | 14 |
| pixeling-preset-editor | 162 | 162 | 0 |
| pixeling-operation | 142 | 142 | 0 |
| pixeling-plugins | 117 | 117 | 0 |
| pixflow | 112 | 115 | 3 |
| pixeling-qna | 85 | 114 | 29 |
| pixgrok | 113 | 113 | 0 |
| pixagent-discovery | 82 | 82 | 0 |
| pixeling-gemini | 75 | 79 | 4 |
| pixwhisk | 77 | 77 | 0 |
| pixeling-grok | 76 | 76 | 0 |
| pixeling-claude | 64 | 66 | 2 |
| pixeling-monitor | 55 | 55 | 0 |
| pixeling-desktop-landing | 52 | 52 | 0 |
| finder | 35 | 35 | 0 |
| pixeling-kakao-engine | 28 | 28 | 0 |
| pixeling-guide | 18 | 18 | 0 |
| pixeling-filmcraft | 10 | 10 | 0 |
| pixagent-outputs | 7 | 7 | 0 |
| pixeling-downloads | 6 | 6 | 0 |
| pixeling-kakao-web | 4 | 4 | 0 |
| pixagent-sources | 3 | 3 | 0 |
| pixeling-kakao-data | 3 | 3 | 0 |
| pixtok | 3 | 3 | 0 |
| pixagent-billing | 2 | 2 | 0 |
| pixtagram | 1 | 1 | 0 |
| **합계(같은 커밋은 한 번)** | **29,460** | **30,947** | |
<!-- all-branches:end -->

## 신규 Pixeling

제가 비즈니스 모델을 만들어 대표 승인을 받고 시작해 프로젝트 리더로 이끈 신규 Pixeling의 저장소입니다. 데스크톱 본체와 AI 연결 다리 · 클라우드 · 폰 앱 · 운영 도구 · 랜딩이 여기에 듭니다.

### pixeling
주력 제품 Pixeling Desktop 본체 · 2026-09-08 ~ 12-01 · 커밋 13,525 / 13,943 · 공개 릴리스 173번

Electron 독립 호스트, 직접 만든 화면(React 19 · Vite 8 · TypeScript · Tailwind v4), 프리셋 런타임, 로컬 서비스(결과물 · 예약 · 미디어 · API 키 금고 · 샌드박스), 설치본 · 서명 · 패치 업데이트, 클라우드 서비스(AI 게이트웨이, 계정 identity, 폰 중계, SNS 자동화, 고객지원)를 한 저장소에 둡니다. 화면과 기능 전체는 [desktop.md](desktop.md). 테스트 파일 4,332개.

### pixeling-claude · pixeling-gemini · pixeling-grok
AI 연결 다리 · 2026-09-19 ~ 12-01 · 커밋 64 · 75 · 76 (모두 제 커밋)

공식 Claude Code(stream-json), Gemini CLI(ACP), Grok Build(ACP)를 Codex App Server와 같은 JSON-RPC 모양으로 바꿔, Pixeling의 대화 화면 · 승인 카드 · 대화 목록을 그대로 쓰게 합니다. 공식 실행 파일은 고치지 않고 자식 프로세스로 띄우며, 로그인과 키는 각 회사의 공식 방식 그대로입니다. 각 회사의 이용 규정을 근거와 날짜로 README에 남기고 그 안에서 설계했습니다(예: Claude는 수정하지 않은 Claude Code에 사용자가 자기 구독으로 로그인). Pixeling 설치본은 다리를 고정 사본으로 싣고 저장소와 맞춥니다. Node.js, 실행 의존성 없음(Gemini는 CLI를 처음 연결할 때 고정 버전으로 받아 sha512 확인).

### pixeling-plugins
플러그인 마켓 · 2026-10-11 ~ 11-25 · 커밋 117 / 117

플러그인 폴더 하나를 OpenAI(Codex) · Anthropic(Claude Code) · Google(Gemini CLI) · xAI(Grok Build) 네 AI가 같이 읽습니다. Google 공식 Gemini CLI 확장 목록도 만들어 함께 싣고, 데스크톱 앱은 커밋 하나를 고정 사본으로 실어 AI마다 로컬 마켓으로 등록합니다. 사용자는 앱의 플러그인 화면에서 설치 · 켜기 · 끄기 · 지우기를 합니다.

### pixeling-preset-editor
프리셋 렌더 엔진 · 2026-09-28 ~ 10-20 · 커밋 162 / 162

AI가 쓴 `project.json`을 같은 입력이면 같은 프레임으로 렌더하는 엔진 · CLI(`validate` · `frame` · `render` · `probe` · `sound`). 미리보기 · 출력 · AI 확인 프레임이 같은 순수 함수와 Skia(CanvasKit WASM)를 쓰고, 폰트는 sha256으로 고정, 한글 띄어쓰기 줄바꿈을 직접 구현, 문제는 JSON 경로와 한국어 문장으로 돌려줍니다. TypeScript, zod, ffmpeg. 골든 프레임 비교로 검증합니다.

### pixeling-filmcraft
FilmCraft 개조 버전(Pixeling Ezitor) · 2026-10-16 · 커밋 10 / 1,963

MIT · Apache-2.0 오픈소스 영상 편집기 FilmCraft(Rust · WebAssembly)를 Pixeling 안에서 쓰도록 고친 버전. 호스트 다리, 한글 글꼴과 한국어 기본, 웹 빌드의 WebAssembly SIMD, 브라우저 하드웨어 H.264 인코더(WebCodecs) 내보내기와 BT.709 색 표기, Pixeling 디자인 토큰 입히기를 직접 커밋했습니다. 원작자 커밋 1,953개는 원래 이름 그대로입니다.

### pixagent-outputs
결과물 관리 모듈 · 2026-09-14 ~ 09-15 · 커밋 7 / 7

영상 · 사진 추가(원본 보존 로컬 복사 · 중복 확인), 검색 · 분류 · 정렬, 한글 조합 입력 검색, 대표 프레임 · 썸네일 캐시(최대 256개 · 24 MiB), 작업 캘린더, 미리보기, 버전 충돌을 확인하는 이름 변경, 복원 가능한 휴지통, AI 결과물 등록용 로컬 MCP 도구, "만든 채팅 열기". 지금은 데스크톱 앱 안으로 옮겨졌습니다.

### pixagent-cloud
Pixeling Cloud · 2026-09-15 ~ 11-30 · 커밋 181 / 181

데스크톱이 cloud.pixeling.io에서 여는 독립 개인 · 회사 파일 서비스. Cloud 웹 화면, API, Neon 스키마, 비공개 Cloudflare R2 연동을 갖고, 데스크톱 저장소와 코드 · 배포 · 데이터를 나누지 않습니다. Next.js, PostgreSQL, S3 API. 테스트 파일 200개.

08-31 구 웹(pix) 안의 독립 앱으로 시작해 09-15 이 저장소로 떼고, 09-17 데스크톱 앱 안으로 들였습니다. 제가 만든 것은 이렇습니다(커밋 본문 · 릴리스 노트로 대조, 요금 값은 싣지 않음).
- **협업**: 구독자 의뢰 → 편집자 제출(남은 용량 안에서 여러 파일 순차 업로드) → '수정 요청' · '검수 완료' 검수, 완료 작업은 읽기 전용으로 보존합니다. 파일 권한은 역할별로 나누고, 권한 · 상태 전이는 서버가 다시 검증합니다.
- **대용량 · 공유**: 256MiB 이상은 R2 멀티파트(서버가 파트 목록 · 최종 크기 검증)로 올리고, 받을 때는 실제 바이트 진행률을 보입니다. 외부 공유 링크는 원본 R2 주소를 감춘 채 서버 서명 토큰 · 짧은 서명 URL · 비밀번호 시도 제한 · 감사 이력으로 엽니다.
- **데스크톱 안**: 1.0.4 에서는 독립 파티션의 웹뷰(guest에 Node 권한 없음)로 Cloud 를 열었고, 10월에는 프로젝트 선반을 앱 화면으로 설계해 10-23 `main`에 반영했습니다. 채팅에는 파일을 올리지 않고 내 클라우드 파일을 5분 읽기 전용 주소로 참조하며(1.0.38), AI 가 사전 분석 워커 없이 ffprobe · ffmpeg 로 원본을 직접 봅니다(1.0.39).

### pixeling-mobile
폰 앱 · 2026-10-22 ~ 12-01 · 커밋 478 / 478 · iPhone 개발 완료(App Store) · Android 진행 중(Google Play 비공개 테스트)

Pixeling Desktop을 밖에서 보고 지시하는 iPhone · Android 리모컨. AI 작업은 PC가 하고 폰은 지켜보고, 답하고, 멈추고, 결과물을 봅니다. PC와 연결하지 않았을 때는 폰 안의 데모 PC로 움직입니다. Expo(SDK 58) · Expo Router · React Native, `@expo/ui` SwiftUI · Liquid Glass · SF Symbols, 중계 서버를 통한 짝 맺기, EAS Update. App Store 1.0.0 이후 iOS · Android 1.0.5까지.

### pixeling-monitor
운영 모니터 · 2026-09-25 ~ 11-02 · 커밋 55 / 55

데스크톱 앱이 남기는 꼬리표 기록(시작 · 업데이트 · 오류)과 사용자가 보낸 진단 보고를 모아, 어느 플랫폼 · 어느 버전에서 무엇이 막혔는지 봅니다. 개요(한 문장 판정, 플랫폼별 상태, 오류 추이), 이슈(영향 순 묶음), 흐름(앱 시작 · 버전마다 업데이트 단계 퍼널), 릴리스 비교, 기록, 기기 이야기, 진단 보고 처리 상태. 기간 · 플랫폼 · 채널 · 이용자 거르개를 주소에 남기고 Ctrl+K로 진단 코드 · 기기를 찾습니다. Next.js, Drizzle, Neon, Recharts, shadcn/ui, Playwright.

### pixagent-discovery
Discovery 웹앱 · 2026-09-15 ~ 10-22 · 커밋 82 / 82

트렌딩 쇼츠 · 채널 요약 · 뉴스 · Instagram · TikTok 순위를 보는 독립 웹앱. 데스크톱 앱은 전용 Electron webview 로 열고(웹에 넣을 때는 iframe 계약으로 테마 메시지를 주고받음), 운영 DB를 전용 읽기 계정으로 조회하며, 공개 조회 API는 로그인 없이 공개 필드만 내보냅니다. Next.js, PostgreSQL, Turborepo, Playwright, WebdriverIO. 테스트 파일 339개.

### pixeling-operation
Pixeling Operation · 2026-09-16 ~ 10-15 · 커밋 142 / 142

온라인 사업의 작업 기록과 YouTube 공식 성과를 한곳에서 보는 독립 앱. 빈 작업 공간에서 시작해 예시 데이터는 골라서 엽니다. Tauri, Vite, PGlite, Google API.

### pixeling-desktop-landing
데스크톱 랜딩 · 2026-10-15 ~ 10-19 · 커밋 52 / 52

Pixeling Desktop을 소개하고 받게 하는 한 쪽짜리 사이트. 랜딩을 잡지 한 권처럼 짠 에디토리얼 버전(표지 → 여는 글 · 차례 → 장 여섯 → 부록 셋 → 뒷표지 → 판권)과 "AI 티 금지" 목록을 계약으로 두었습니다. 목(mock) 호스트에서 재연한 앱 둘러보기 녹화, Pixeling 프리셋으로 만든 결과물 예시, Codex Desktop 에서 만든 AI 영상 세 편(상영관)을 실었습니다. Next.js, Tailwind v4, Lenis.

### pixeling-guide
가이드 북 · 2026-11-24 ~ 11-30 · 커밋 18 / 18

pixeling.io/guide의 영상 가이드 북. 정적 웹과 한국어 자막 영상, 지정된 계정만 쓰는 관리자 게시(MP4 · ZIP 업로드, 제목 · 분류 · 설명 · 목차, 미리보기에서 표지 고르기), 서버가 매 요청 활성 계정 · 이메일 확인 · 세션 버전을 검증합니다.

### pixeling-kakao-engine · pixeling-kakao-web · pixeling-kakao-data
카톡 정리 · 2026-10-07 ~ 12-01 · 커밋 28 / 28 · 4 / 583 · 3 / 617

맥에서 감시 · 추출한 카카오톡 단톡방 대화를 하루 단위로 나눠 공지 · 일정 / 핵심 팁 / Q&A / 자료 정리본으로 만드는 엔진(24시간 동작, Node.js 의존성 없음, 닫힌 날을 골라 정리 → 검사 → 저장). 개인정보 사진 · 문서는 넣지 않습니다. 엔진은 앱이 읽는 정리 결과를 비공개 저장소(kakao-data)에, 웹에 공개하는 범위(사람은 역할로만, 원문 · 실명 없음)만 공개 저장소(kakao-web)에 올리고, app.pixeling.io/kakao와 데스크톱의 카톡 정리 화면이 그것을 읽습니다. 두 저장소의 나머지 커밋은 엔진 봇의 자동 게시입니다.

### pixeling-downloads
자료실 서버 · 2026-10-02 · 커밋 6 / 6

픽셀링 자체 자료실 화면이 쓰는 독립 API 서버. 화면 · 파일 선택 · 저장은 데스크톱 저장소에 두고, 이 저장소는 서버만 맡아 앱 출시와 배포를 나눴습니다. Node.js, Cloudflare R2(S3 API), Vercel.

### pixagent-sources
카톡 지식 색인 · 2026-09-18 · 커밋 3 / 3

카카오톡 대화 내보내기를 정리 → 가명화 · 마스킹 → 묶음 → LLM 증류해 `knowledge/index.json`을 만들고, 앱은 그 파일만 읽어 결정 · 사실 · 질문답 · 할 일 · 원리 · 하이라이트를 보여 줍니다. 계약(필드 · 파일 모양)은 문서 하나가 단일 출처입니다. 예시 데이터는 모두 지어낸 것입니다.

### pixagent-billing
구독 · 결제 서비스 · 2026-09-16 · 커밋 2 / 2

독립 구독 · 결제 서비스의 결제 코어와 개발 DB 기준선. 독립 Neon 프로젝트에 초기 스키마를 적용하고, 구독 상태 머신과 결제 트랜잭션을 구현했습니다. Next.js, Drizzle, PGlite 테스트.

## 구 Pixeling

### pix
웹 플랫폼과 Tauri 데스크톱 · 2025-12-31 ~ 2026-11-30 · 커밋 11,568 / 13,549 · 공개 릴리스 150번

app.pixeling.io의 모노레포. 영상 제작 파이프라인(원테이크 · 롱투숏 1 · 2 · TC · 노래형 · 먹구리형 · 랭킹형 · 영화 · 드라마 쇼츠 · 프리미엄 롱폼), 커뮤니티(픽셀광장 · 수익인증), 커머스(픽셀마켓), 학습(Academy · RAG 워커), 피드백 로드맵, 관리자, Tauri 데스크톱 앱. 함께한 개발자와 만든 저장소입니다. 전체 작업은 [pix.md](pix.md).

데스크톱 시기에도 이 서버를 이었습니다. 11-27 에는 특정 제작 흐름을 여는 데 계정 전체에 관리자 등급을 주지 않고, 그 기능 하나의 권한 키만 명시해 지급하게 했습니다(커밋 2, 11-17 폰 연결 권한 키와 같은 길). 이 권한으로 여는 데스크톱 쪽 전용 제작 작업실(커밋 7)은 브랜치에만 있고 릴리스에 실리지 않았으며, 실제 공급자를 통한 제작 · 정산은 확인되지 않았습니다.

### ve-native
Pixeling Studio · 2026-04-09 ~ 07-31 · 커밋 2,376 / 2,376

웹뷰가 아닌 네이티브 데스크톱 영상 편집기. Rust(18만여 줄) + Slint, 무거운 미디어 작업을 브라우저 밖으로. 타임라인 정밀도 · 지원 번들 비식별 처리 같은 검증 스크립트를 셸 · Python으로 갖췄습니다.

### pixeling-qna
QnA 챗봇 · 2026-06-22 ~ 08-26 · 커밋 85 / 85

메인 앱에 `/widget` 라우트를 iframe으로 띄우는 Notion 스타일 플로팅 QnA 챗봇. Next.js 16(App Router), React 19, TypeScript.

구 웹(pix, 함께한 개발자와 만든 저장소)이 사용자 id 를 HMAC 으로 서명해 넘기고, 답 서버(Next.js 16 · AI SDK v6)가 그 서명을 확인합니다. 제가 만든 것은 도구 호출(계정 개인화 · 실시간 요금 · 수강권 진단 · 상담 넘기기 티켓), 가이드 문서 126 → 202 재동기화한 RAG 와 문서가 실제로 답하는지 보는 근거 신뢰도 판정, 운영자가 승인한 것만 다시 가르치는 학습 루프, 구 웹에서 상담 티켓과 대화 기록을 보고 처리하는 QnA 운영 화면입니다. 검색 결과 수를 8개에서 5개로 줄여 입력 토큰을 약 21% 줄인 뒤 4개로 맞췄고, 짧은 후속 질문은 직전 대화로 질의를 넓혀 두 검색 결과를 합쳤습니다. 커밋 제목으로 대조했고, 비용 · 할당 값과 장애 내용은 싣지 않았습니다.

## 브라우저 확장과 초기 실험

확장들은 따로 놀지 않았습니다. 2026-01 ~ 05 에 구 Pixeling 웹(함께한 개발자와 만든 저장소)의 캐릭터 캐스팅에서 확장을 거쳐 편집기까지 한 제작 사슬로 이었습니다(PixGrok 은 다른 개발자의 확장에서 출발).
- **잇기**: 02-11 웹 앱이 externally_connectable 로 확장에 직접 말하게 해 중간 브리지를 없앴고, PixWhisk · PixFlow 는 대본 → 장면 → 이미지를 PixGrok 호환 JSON 으로 내보내며, PixGrok 은 Grok 영상 생성의 완료를 readyState · 재생성 단추 · 문구 3중으로 확인합니다. 04-23 VE 가 PixFlow SRT 자막을, 05-27 ve-native 가 Pix JSON ZIP 을 가져왔습니다.
- **페이지 자동화**: MutationObserver 이벤트 감지로 고정 지연을 없애고, keepalive 알람으로 긴 파이프라인 중 서비스 워커를 유지하고(02-13), chrome.storage 10MB 한도는 IndexedDB 이미지 저장소로 넘었습니다(02-24). PixFlow 레퍼런스 이미지 참조율은 레퍼런스 모드에 짧은 한국어 행동 프롬프트를 넣어 0% → 83%(커밋 제목 기준, 03-05).

### pixgrok
PixGrok · 2026-01-11 ~ 05-28 · 커밋 113 / 172

Pixeling 캐릭터 캐스팅 → Grok 이미지 · 영상 자동 생성 Chrome 확장(파이프라인 모드). 생성된 영상의 마지막 프레임을 다음 생성의 입력으로 이어 끊김 없는 영상을 만드는, 다른 개발자의 확장(Grok Imagine Loop Extension)에서 출발해 넓혔습니다.

### pixwhisk
PixWhisk · 2026-02-19 ~ 03-04 · 커밋 77 / 79

대본 → AI 씬 분할 → Whisk 이미지 자동 생성 → 스토리보드 → PixGrok 연동 Chrome 확장.

### pixflow
PixFlow · 2026-03-05 ~ 05-28 · 커밋 112 / 112

Google Flow에서 AI 이미지 생성 스토리보드를 자동화하는 Chrome 확장. 레퍼런스(그림체 · 캐릭터 · 전역 배경), 대본을 장면으로 나누는 분석(Gemini), Flow 이미지 자동 생성, HTML · JSON 내보내기. 테스트 파일 14개.

### pixtok
PixTok · 2026-03-11 ~ 04-14 · 커밋 3 / 3

TikTok 페이지에서 접근 가능한 미디어를 개인 작업용으로 저장하는 확장(Vite). 웹 스토어 제출 문서까지 준비했습니다.

### pixtagram
Pixtagram · 2026-04-14 · 커밋 1 / 1

인스타그램 릴스 · 영상 HD 원클릭 다운로드 Chrome 확장.

### finder (원래 저장소 이름 `-`)
밈 · 영상 검색 웹앱 · 2026-01-13 ~ 01-21 · 커밋 35 / 35

Next.js, Prisma, NextAuth, Puppeteer(서버리스 Chromium), YouTube 자막 추출, Tesseract OCR, Gemini · Claude API로 밈과 영상을 찾는 웹앱. Vercel 배포까지 했습니다.

## Pixeling 밖

### creimake
Creimake · 2025-11-24 ~ 2026-01-27 · 기본 브랜치 커밋 1,471 / 1,471

AI 캐릭터를 만들어 대화하고 다른 사람의 캐릭터를 리믹스하는 소셜 웹 서비스. Pixeling과 따로 만든 비공개 저장소입니다. Next.js 15, Supabase(Postgres · Auth · RLS · Realtime), Claude 스트리밍, OpenAI 임베딩, Vercel. 기능 · 구조 · 데이터는 [creimake.md](creimake.md)에 있습니다.
