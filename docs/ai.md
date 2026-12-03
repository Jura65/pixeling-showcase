# AI · 스킬 · 연결 — Pixeling Desktop

[← 포트폴리오로](../README.md)

신규 Pixeling의 AI 쪽은 프로젝트 리더인 제가 주도했습니다. Pixeling Desktop은 AI 회사 네 곳의 공식 실행 파일을 한 대화 화면에 묶고, 그 위에 Pixeling이 만든 플러그인 · 스킬 · 앱 도구를 네 AI 모두에 얹습니다. 전달하는 방식은 AI마다 다르고, 앱 도구는 조건에 따라 실리는 것이 다릅니다(아래 '앱 도구' 절). 아래 숫자는 2026-12-01 `main` 코드에서 기계적으로 센 값입니다.

| 무엇 | 수 |
|---|---:|
| 한 화면에서 쓰는 AI | 4곳 (OpenAI · Claude · Gemini · Grok) |
| Pixeling 플러그인 | 16개 |
| AI 스킬 | 268개 (플러그인 안 267개 + 앱이 직접 설치하는 1개) |
| AI가 부를 수 있는 앱 도구(MCP 서버 7개) | 165개 |
| 코드가 연결하는 바깥 회사 · 서비스 · 자료원 | 91곳 |

## 네 AI를 잇는 방법

| AI | 쓰는 방식 | 연결 |
|---|---|---|
| OpenAI | ChatGPT 계정(여러 개, 창마다 다른 계정) 또는 API 키 | 앱이 고정한 Codex CLI 0.166의 **Codex App Server**를 자식 프로세스로 띄우고 JSON-RPC로 대화 · 턴 · 승인 · 실시간 이벤트를 받습니다. |
| Claude | Claude 구독 또는 Anthropic 키 | 직접 만든 연결 다리 **pixeling-claude**가 공식 Claude Code를 stream-json으로 띄워 App Server와 같은 모양으로 바꿉니다. |
| Gemini | Gemini API 키(여러 개, 창마다 다른 키) | 연결 다리 **pixeling-gemini**가 Gemini CLI를 ACP로 띄웁니다. |
| Grok | Grok Build 로그인 | 연결 다리 **pixeling-grok**가 공식 Grok Build를 ACP로 띄웁니다. |

- 모델 ID 앞머리(`claude:` · `gemini:` · `grok:`)와 대화 ID로 요청을 나눠 보내고, 대화 목록은 하나로 합칩니다. 다리는 공식 실행 파일을 고치지 않습니다.
- **계정과 키**: ChatGPT 계정은 최대 50개, Claude · Grok 프로필은 회사마다 20개까지 둡니다. OpenAI 계정의 보관 사본은 Windows DPAPI · macOS 키체인 금고에 두고, 지금 쓰는 계정만 Codex의 `auth.json`에 둡니다. Claude · Grok 로그인은 각 공식 CLI가 두는 자리(프로필 폴더, macOS의 Claude는 키체인)에 그대로 둡니다. API 키도 같은 방식의 금고에 두고, 사용자가 켜면 개인 Google Drive에 암호화해 동기화합니다(기본 꺼짐 · 지금은 테스트 계정만). 평상시 요청에는 호스트가 키를 대신 붙여 화면에 키 원문을 보내지 않고, 사용자가 키 보기 · 수정을 고르거나 대화에서 자기 키를 보여 달라고 할 때만 원문을 꺼냅니다.
- **사용 한도**: OpenAI는 5시간 · 주간 한도와 재설정 시각, Claude는 모델 턴을 쓰지 않는 사용량 조회로 같은 표시를 합니다.
- **샌드박스와 승인**: 권한은 읽기 전용 · 작업 폴더 · 승인 후 실행 · 전체 권한 네 단계입니다. 다른 AI의 셸 명령은 작업 폴더 모드에서 Codex 샌드박스로 돌려 쓰기를 대화 · 임시 폴더로 묶고 네트워크를 막습니다. 승인 후 실행 모드는 승인한 명령도 샌드박스 안에서 돌리고, 사람이 그 호출을 따로 허락했을 때만 밖에서 돌립니다. 전체 권한 모드는 샌드박스 없이 돌리고, 읽기 전용 모드는 셸 명령을 거절합니다. AI가 앱 단추를 누를 때 결제 단추는 누르지 않고, 지우기 · 밖으로 올리기 · 설치 같은 단추는 앱이 확인 카드로 따로 묻습니다. 컴퓨터 조작은 앱마다 사람이 정한 허락(항상 허용 · 묻기 · 막기)을 따릅니다. 사람이 권한을 넓게 맡긴 범위(전체 권한 모드에서 다른 대화 지우기, 승인한 YouTube 업로드의 마지막 저장 등)는 앱이 이어서 처리합니다. 대화마다 켜는 '나 대신 승인'도 있습니다.
- **로컬 모델**: Ollama · LM Studio가 깔려 있으면 찾아서 보여 줍니다(대화 공급자로 쓰는 기능은 아직 없습니다).

### 이으며 맞춘 것

네 AI 를 한 화면에 붙이고 나서 제가 맞춘 일입니다. 날짜는 2026년입니다.

- **다리 셋 잇기(09-19 ~ 11-24)**: 09-19 ~ 20 이틀에 Gemini(설치본 연결 1.0.47 · 도구 연결 1.0.48) · Claude(1.0.51) · Grok(1.0.53)을 이어 AI가 넷이 됐습니다. 09-23 Claude · Grok 내장 셸을 빼고 Codex 샌드박스 셸 하나를 셋이 함께 쓰게 했고, 도구 하나를 부르려 연 임시 대화가 MCP 서버를 전부 띄우던 누수는 서버마다 도우미 대화 하나로 막았습니다(로그인하지 않은 비교 프로필의 동기화 재시도에서 2분 사이 Node 프로세스 12 → 20개). 새 모델이 안 보이던 것은 하루 한 번 `claude update` 와 동봉 Codex 0.159.1로 풀었고, 11-12 Claude의 '승인 후 실행'이 묻지 않고 거절하던 것을 고쳤습니다(다리 테스트 145 → 193). 11-24 Gemini 연결을 API 키 방식으로 통일하기로 정하고 구현을 시작했습니다.
- **컴퓨터 사용을 하루에 짓고, 과잉은 원인부터(10-07 ~ 14)**: 10-07 하루에 1.0.163으로 눈 · 손 도구를 Pixeling이 직접 갖고 GPT · Claude · Grok이 함께 쓰게 했습니다(앱마다 허락 3단, Esc 멈춤, 자기 창 막기). 10-13 검색 요청에도 브라우저가 불필요하게 열리는 사례를 조사해, 제품 지침 · 도구 설명 · 대화 문맥 전달을 함께 고치고 매 턴 사용자의 화면 도구 설정을 반영하게 했습니다(1.0.178). 10-14 맥은 Windows 도우미와 같은 줄 프로토콜의 Swift 도우미로 냈습니다(1.0.179).
- **입력창 음성(10-22 구현, 10-23 1.0.196 출시)**: 먼저 공개 소스(openai/codex rust-v0.161.0)로 음성은 실험 API `thread/realtime/*` 뿐이고 WebRTC 여야 ChatGPT 로그인으로 되며 받아쓰기 메서드는 없음을 확인한 뒤, 음성 채팅 V1 ~ V19 · 받아쓰기 D1 ~ D5 체크리스트를 네 갈래로 동시에 지었습니다(100파일 +21,475줄, 검토 MUST 3 · SHOULD 17 고침). 받아쓰기는 모든 AI 연결에서 이 PC 의 무료 whisper 가 기본이고 소리는 남기지 않으며, 음성 채팅은 WebRTC · GPT-Live 입니다. 테스트는 목(mock) 마이크 · 목 호스트로만 했습니다.
- **받아쓰기 다시 짓기 · GPU 가속(12-02 ~ 03, `main` · 릴리스 전)**: 받아쓰기 조사로 세운 고칠 순서대로 앱 안 Ctrl+Shift+D, 말하는 동안 구간 전사와 미리 보기 줄, 같은 녹음으로 다시 시도, 시작한 초안에만 넣기, 유료 엔진 두 번 결제 막기를 넣었습니다. 12-03 에는 NVIDIA PC 에서 첫 받아쓰기 뒤 공식 whisper CUDA 판과 turbo 모델을 뒤에서 받아 다음 회차부터 GPU 로 돌립니다. 같은 한국어 40문장으로 잰 내용 오류율은 7.03% → 3.31%, 걸린 시간은 2.7초 → 1.1초(RTX 5060)이고, NVIDIA 가 없으면 지금처럼 CPU small 입니다.
- **AI 손이 넘지 못하는 선**: 수는 작업 노트의 확인 · 테스트 기록이고, `main` 여부는 git 으로 확인했습니다(12-02 기준).
  - 권한 가드(11-13 ~ 15 · `main`): '모두 허용' 같은 넓은 권한은 켠 대화에만 걸리고, 넓히는 것은 사람이 누를 때만입니다. 이전 버전에서 올라오면 칸마다 min(칸, 옛 전역)으로 옮깁니다. 리뷰 여덟 차례, 변이 26/26 → 51/51.
  - 민감 칸(11-21 · 22 · `main`): 비밀번호 · API 키 · 일회용 코드 · 카드 · 보안 코드 칸에는 AI 가 쓰지 않습니다. 판정 표 302꼴, 변이 94/94.
  - 카드 번호 가림(11-13 · `main`): 세 벌로 흩어져 있던 가림을 `card_mask.mjs` 하나로 모았습니다. 실제 글 9,900만 자에 돌려 새로 가린 자리는 0이었습니다.
  - 결제 · 송금 하한(11-26 · 브랜치, `main` 전): 권한 · 피처 플래그와 무관하게 거절하고 사람에게 넘깁니다. 거짓 거절 22 → 1.
  - 다른 회사 AI 로 가는 길(11-06 ~ 07 · 브랜치에만): 사용자 말과 파일이 다른 회사 AI 로 가는 모든 길에 같은 확인 카드를 둡니다. 출처를 필수 인자로 두어 호출 지점 76곳을 검사하고 144 조합을 대조했습니다. 제 결정으로 아직 `main` 반영 전입니다.

## 플러그인 16개

플러그인 하나를 네 AI가 함께 읽습니다. 앱은 플러그인 저장소의 고정 사본(버전과 파일 지문을 잠근 것)을 상태 폴더에 준비해, OpenAI는 App Server 마켓으로, Claude는 Claude Code 플러그인 마켓으로, Gemini는 확장 설치로, Grok은 Grok Build 플러그인으로 각각 등록합니다. 플러그인 화면에서는 OpenAI 공개 스킬과 Google 공식 Gemini 확장 46개도 찾아 설치할 수 있습니다.

| 플러그인 | 하는 일 | 스킬 |
|---|---|---:|
| pixeling | Pixeling 계정의 영상 작업 · 강의를 대화에서 이어서 | 5 |
| pixeling-studio | 저장한 프리셋 · 에디터 · 등록한 API 키로 앱에서 영상 제작 | 3 |
| shorts-planner | 주제를 60초 세로 영상 기획으로 | 1 |
| subtitle-polish | 한국어 자막을 읽기 좋게 | 1 |
| pixeling-design | 브랜드 규칙과 쓰임새별 규격에 맞춘 이미지 · 브랜드 디자인 | 18 |
| pixeling-dev-platform | 앱 · 백엔드 · 배포 · AI 기능 개발 | 30 |
| pixeling-dev-quality | 코드 검토 · 재현 · 자동 테스트 · 보안 | 19 |
| pixeling-dev-web | 웹앱 · 게임 · 3D 화면 | 24 |
| pixeling-growth | 콘텐츠 조사 · 게시 준비 · 채널 성장 | 21 |
| pixeling-jarvis | 말로 앱과 컴퓨터에 일을 맡기기 | 18 |
| pixeling-office | 문서 · 표 · 발표 · 데이터 보고서 | 25 |
| pixeling-pro-domains | 금융 · 연구 · 노무 · 통신 같은 전문 분야 | 26 |
| pixeling-productivity | 일정 · 메일 · 파일 · 회의 정리 | 16 |
| pixeling-ui-design | 웹 · 앱 화면 설계와 고치기 | 24 |
| pixeling-video | 장면 설계부터 자막 · 음성 · 렌더 · 납품 검사까지 | 23 |
| pixeling-writing | 글쓰기 · 말투 · 번역 · 교정 | 13 |
| **합계** | | **267** |

## 스킬 268개 전체

스킬 문서의 본문은 공개하지 않고, 이름과 하는 일만 적었습니다.
### `pixeling` · 5개

| 스킬 ID | 무엇을 어떻게 해 주나 |
|---|---|
| `jobs` | 사용자의 영상 제작 작업을 찾아 진행 상태·후보·결과를 확인한다. |
| `learning-search` | 수강 가능한 강의에서 질문의 근거와 해당 재생 시각을 찾는다. |
| `longtoshort-refine` | 롱투숏·원테이크 결과의 후보 자막, 제목 번역, 댓글 등을 다듬는다. |
| `meokguri-design` | 먹구리형 영상의 프리셋, 자막 크기, 위치와 도입 문구를 조정한다. |
| `textcreative` | 유튜브 원본을 제작 소스로 준비하고 텍스트 창작형 숏폼의 브리프를 만든다. |


### `pixeling-studio` · 3개

| 스킬 ID | 무엇을 어떻게 해 주나 |
|---|---|
| `api-generate` | 앱에 등록한 서비스 키를 찾아 이미지·영상·음성을 생성한다. |
| `editor-render` | 에디터 템플릿에 장면·글·소리를 넣고 쇼츠 파일로 렌더한다. |
| `preset-video` | 현재 대화에 연결된 저장 프리셋과 지원 기능을 읽어 영상을 만든다. |


### `shorts-planner` · 1개 / `subtitle-polish` · 1개

| 플러그인 | 스킬 ID | 무엇을 어떻게 해 주나 |
|---|---|---|
| `shorts-planner` | `shorts-plan` | 한 주제를 약 60초짜리 세로 영상의 도입·전개·장면 계획으로 만든다. |
| `subtitle-polish` | `subtitle-polish` | 한국어 자막을 뜻 단위로 나누고 줄 길이·띄어쓰기·맞춤법을 고친다. |


### `pixeling-design` · 18개

| 스킬 ID | 무엇을 어떻게 해 주나 |
|---|---|
| `design-banner-poster` | 목적과 실제 크기를 정해 배너·포스터·전단·초대장 등의 시안을 만든다. |
| `design-brand-check` | 시안의 색, 서체, 로고, 문구를 브랜드 규칙과 대조한다. |
| `design-brand-kit` | 채널이나 가게의 성격을 정리하고 색·서체·말투 등 브랜드 기준을 만든다. |
| `design-campaign` | 한 콘셉트를 여러 채널에 쓸 캠페인 디자인 세트로 전개한다. |
| `design-card-news` | 넘겨 보는 게시물의 순서·문구·그림·캡션을 함께 만든다. |
| `design-critique` | 썸네일·포스터·슬라이드 등에서 읽기 어려운 곳을 짚고 수정 근거를 준다. |
| `design-free-assets` | 재사용 가능한 사진·아이콘·로고·글꼴을 찾고 출처를 정리한다. |
| `design-illustration` | 선택한 화풍에 맞춰 일관된 일러스트나 인쇄용 그림을 만든다. |
| `design-image-generate` | AI로 그림을 만들거나 기존 이미지의 배경·사물·조명을 고친다. |
| `design-mascot-character` | 마스코트의 외형·색·성격을 정하고 변형본을 관리한다. |
| `design-mockup` | 로고나 디자인을 상품·패키지·휴대폰 등의 사용 예시에 입힌다. |
| `design-photo-edit` | 여러 사진의 밝기·색온도·채도를 맞춰 한 묶음으로 보정한다. |
| `design-product-shots` | 상품 사진의 배경과 구성을 손질해 판매용 사진·상세페이지 이미지를 만든다. |
| `design-revise` | 말·메모·표시된 시안에서 수정 요청을 읽어 디자인에 반영한다. |
| `design-social-formats` | 완성한 디자인을 피드·스토리·썸네일 등 게시 규격별로 재배치한다. |
| `design-template-bulk` | 표의 행마다 이름·내용을 채워 수료증·명찰 같은 디자인을 일괄 제작한다. |
| `design-thumbnail` | 서로 다른 썸네일을 만들고 휴대폰 목록 크기로 줄여 비교한다. |
| `design-translate` | 디자인 속 문구를 번역하고 새 글의 길이에 맞춰 배치를 다듬는다. |


### `pixeling-dev-platform` · 30개

| 스킬 ID | 무엇을 어떻게 해 주나 |
|---|---|
| `aiapp-agents` | 서비스 안에서 도구를 쓰는 AI 에이전트의 작업 흐름을 설계·구현·평가한다. |
| `aiapp-ai-sdk-chat` | 앱에 AI 채팅, 구조화된 응답, 도구 호출·검색 기능을 붙인다. |
| `aiapp-mcp-apps` | 서비스나 API를 AI가 사용할 수 있도록 MCP 서버·앱 인터페이스를 만든다. |
| `aiapp-skill-builder` | 반복 업무 방식을 재사용 가능한 스킬 문서와 플러그인으로 정리한다. |
| `aiapp-skill-eval` | 만든 스킬·플러그인을 평가해 문제와 수정 순서를 제시한다. |
| `app-android` | Kotlin·Jetpack Compose 앱을 만들고 에뮬레이터에서 흐름을 확인한다. |
| `app-desktop` | Electron·Tauri·WinUI로 데스크톱 앱과 설치 경로를 만든다. |
| `app-expo-release` | EAS 설정으로 Expo 앱을 빌드하고 스토어 제출·업데이트를 준비한다. |
| `app-expo-rn` | Expo·React Native로 휴대폰 화면과 이동 구조를 구현한다. |
| `app-flutter` | Flutter 앱을 구현하고 플랫폼별 배포용 파일을 준비한다. |
| `app-ios` | Swift·SwiftUI로 iOS 화면을 만들고 시뮬레이터에서 진단한다. |
| `app-macos` | SwiftUI·AppKit 앱을 빌드하고 실행·로그·테스트로 문제를 찾는다. |
| `app-store-release` | 완성한 앱의 등록 정보·파일을 앱스토어와 플레이스토어 등에 제출할 형태로 준비한다. |
| `backend-architecture` | 서비스 규모와 흐름에 맞게 서버 구조·API 경계를 설계한다. |
| `backend-auth` | 로그인과 인증을 붙이고 서버에서 사용자 신원을 검증한다. |
| `backend-baas` | Supabase·Firebase를 이용해 DB·인증·저장소·서버 함수를 구성한다. |
| `backend-database` | 데이터 모델·마이그레이션을 설계하고 느린 쿼리를 측정·개선한다. |
| `backend-durable-workflows` | 긴 처리나 여러 단계 작업이 중단 후에도 이어지도록 설계한다. |
| `backend-payments-korea` | 토스페이먼츠·포트원 결제 상태와 웹훅을 서버에서 처리한다. |
| `backend-payments-stripe` | Stripe를 사용하는 해외 결제·구독의 서버 연동을 구현한다. |
| `backend-privacy-ops` | 국내 개인정보 처리 요구사항을 서비스 저장·운영 방식과 대조한다. |
| `backend-shopify` | Shopify CLI로 앱·확장을 만들고 쇼핑몰 연동을 점검한다. |
| `deploy-ci` | 빌드·테스트·배포 파이프라인을 구성하고 실패 원인을 찾는다. |
| `deploy-cloud` | AWS·Google Cloud·Azure·네이버 클라우드에서 필요한 배포 구성을 정한다. |
| `deploy-cloudflare` | Workers와 저장소 등 Cloudflare 제품을 골라 서비스를 배포·운영한다. |
| `deploy-containers` | Docker 이미지·Compose 구성을 만들고 컨테이너 배포를 준비한다. |
| `deploy-domains-dns` | 도메인과 DNS·인증서·메일 인증을 설정하고 응답을 확인한다. |
| `deploy-observability` | 로그·오류·분산 추적·지표로 운영 상태를 살필 수 있게 만든다. |
| `deploy-paas` | Netlify·Render·Railway·Fly.io 같은 플랫폼에 서비스를 올린다. |
| `deploy-vercel` | Vercel 프로젝트·팀·환경 변수를 연결하고 배포를 관리한다. |


### `pixeling-dev-quality` · 19개

| 스킬 ID | 무엇을 어떻게 해 주나 |
|---|---|
| `eng-architecture` | 코드 구조를 읽고 자주 함께 바뀌는 로직과 모듈 경계를 정리한다. |
| `eng-code-review` | 변경분에서 실제 동작을 깨뜨릴 문제를 찾아 근거를 붙인다. |
| `eng-codebase-docs` | 저장소 구조와 코드를 설명하는 문서를 작성하고 구현과의 차이를 찾는다. |
| `eng-debugging` | 버그·멈춤·테스트 실패를 재현하고 관찰 결과로 원인을 좁힌다. |
| `eng-git-commit-pr` | 변경을 검토 가능한 커밋·브랜치·PR로 정리한다. |
| `eng-merge-release` | 병합·리베이스 충돌을 해결하고 버전·태그·릴리스를 확인한다. |
| `eng-plan-execute` | 명세나 이슈를 구현·검증 가능한 작업으로 나누어 수행한다. |
| `eng-prototype` | 설계 질문 하나를 검증할 작은 시제품을 만든다. |
| `eng-review-response` | 리뷰 의견을 코드와 대조해 수정하거나 근거를 갖춰 답한다. |
| `eng-tdd` | 실패하는 테스트를 먼저 쓰고 통과시키면서 기능이나 수정을 구현한다. |
| `qa-accessibility-audit` | 실제 화면을 접근성 기준에 맞춰 점검하고 문제를 기록한다. |
| `qa-accessibility-fix` | 확인된 접근성 문제를 고치고 화면 읽기 동작을 정리한다. |
| `qa-frontend-debug` | 브라우저·Electron 화면을 직접 조작해 기능과 표시 문제를 진단한다. |
| `qa-test-suite` | 테스트 범위를 정하고 자동 테스트와 간헐적 실패를 정비한다. |
| `qa-web-quality-audit` | 주요 페이지의 속도·품질을 기기와 상태별로 측정한다. |
| `sec-code-review` | 사용자 저장소 변경을 방어 관점에서 검토하고 보안 결함을 정리한다. |
| `sec-findings-fix` | 보안 발견 사항을 분류하고 수정·검증·보고로 연결한다. |
| `sec-supply-chain` | 의존성·이미지·설치 스크립트와 저장소의 비밀값 노출을 점검한다. |
| `sec-threat-model` | 서비스의 자산과 신뢰 경계를 정리하고 방어 우선순위를 세운다. |


### `pixeling-dev-web` · 24개

| 스킬 ID | 무엇을 어떻게 해 주나 |
|---|---|
| `web-app-scaffold` | 빈 폴더에서 웹앱·대시보드·예약·쇼핑 화면의 기초를 만든다. |
| `web-build-tooling` | Vite·패키지·모노레포 등 웹 프로젝트의 빌드 환경을 구성한다. |
| `web-component-libraries` | React 부품 라이브러리를 선택·연동하거나 필요한 부품을 직접 만든다. |
| `web-css-effects` | 특정 시각 효과를 브라우저 호환성과 접근성을 고려해 CSS로 구현한다. |
| `web-data-viz` | 데이터에 맞는 차트·시각화를 웹앱에 구현하고 검증한다. |
| `web-frontend-foundations` | 상태 관리, 부품 분리, 폴더 구조 등 프론트엔드 기초를 설계한다. |
| `web-game-assets` | 브라우저 게임용 이미지·3D 모델·이펙트를 준비하고 최적화한다. |
| `web-game-foundations` | 게임의 핵심 흐름과 구조를 만들고 모바일 대응·배포를 준비한다. |
| `web-game-qa` | 게임을 브라우저에서 돌려 조작성·오류·성능 문제를 찾는다. |
| `web-game-systems` | 전투·상태·규칙 같은 게임 시스템을 데이터 중심으로 구현한다. |
| `web-globe-physics` | 웹 화면에 회전 지구본이나 2D 물리 장면을 넣는다. |
| `web-gsap` | GSAP 타임라인으로 웹 애니메이션을 만들고 성능을 다듬는다. |
| `web-motion-build` | 화면 변화의 목적에 맞춰 전환·애니메이션을 구현한다. |
| `web-motion-review` | CSS·Motion·GSAP 애니메이션의 속도·연속성·사용성을 검토한다. |
| `web-nextjs` | Next.js App Router의 화면·데이터·로딩 경계를 구현한다. |
| `web-react` | React 컴포넌트·훅을 작성하고 렌더링 성능을 개선한다. |
| `web-react-router` | React Router의 경로, 데이터 로딩, 양식 처리를 구성한다. |
| `web-scroll-storytelling` | 이야기의 장면 순서를 스크롤과 연동해 웹페이지로 만든다. |
| `web-shader-backgrounds` | 셰이더·WebGL·WebGPU로 배경과 포인터 효과를 구현한다. |
| `web-static-docs` | Markdown 기반 문서 사이트·도움말·기술 블로그를 만든다. |
| `web-svelte` | Svelte 5 컴포넌트와 SvelteKit 앱을 개발·수정한다. |
| `web-tailwind-styling` | Tailwind·UnoCSS·daisyUI로 화면 스타일과 규칙을 구성한다. |
| `web-threejs` | Three.js의 장면·카메라·렌더러로 웹 3D 화면을 만든다. |
| `web-vue-nuxt` | Vue 3·Nuxt 화면을 구현하고 상태·라우팅 문제를 진단한다. |


### `pixeling-growth` · 21개

| 스킬 ID | 무엇을 어떻게 해 주나 |
|---|---|
| `growth-ad-creatives` | 광고 플랫폼과 규격에 맞춰 문구·이미지 등 광고 소재를 기획한다. |
| `growth-ad-tracking` | 광고 픽셀·전환 API 등 웹·앱의 전환 측정 구성을 점검한다. |
| `growth-channel-analysis` | 내 유튜브 채널과 경쟁 채널의 공개 지표를 비교해 개선점을 찾는다. |
| `growth-comment-replies` | 댓글·DM을 분류하고 상황에 맞는 답장 초안을 쓴다. |
| `growth-content-calendar` | 채널·주제·일정을 맞춰 월간 또는 분기 콘텐츠 달력을 만든다. |
| `growth-landing-page` | 신청·구매 같은 목표에 맞춰 랜딩 페이지와 가격 페이지를 구성한다. |
| `growth-naver-blog` | 검색어와 독자의 관심을 반영해 네이버 블로그·티스토리 글을 작성한다. |
| `growth-performance-report` | 채널·광고 성과를 주간·월간·캠페인 보고서로 정리한다. |
| `growth-platform-policy` | 게시 전 광고 표시·콘텐츠 규정·플랫폼 정책을 점검한다. |
| `growth-publish-upload` | 영상·이미지·문구를 플랫폼별 업로드 꾸러미로 준비한다. |
| `growth-social-posts` | 피드·스토리·스레드 등 게시 위치에 맞는 소셜 문구를 만든다. |
| `growth-sponsor-kit` | 채널 자료를 미디어킷·협찬 제안서·단가표로 구성한다. |
| `growth-web-seo` | 사이트 구조와 내용을 살펴 검색·AI 검색 노출을 점검한다. |
| `growth-youtube-discovery` | 뜨는 영상·키워드·포맷을 조사해 잘된 영상의 공통점을 찾는다. |
| `growth-youtube-seo` | 영상 제목·설명·태그·챕터·고정 댓글을 검색과 시청 맥락에 맞춘다. |
| `research-fact-check` | 콘텐츠의 사실 주장을 골라 출처와 대조한다. |
| `research-inspiration` | 참고할 디자인·콘텐츠를 출처와 날짜가 있는 묶음으로 정리한다. |
| `research-library` | 논문·책·보고서를 선별하고 인용 정보와 참고문헌을 정리한다. |
| `research-originality` | 글·그림·영상이 참고작을 얼마나 닮았는지 구체적으로 검토한다. |
| `research-synthesis` | 사용자가 가진 문서와 노트에서 공통점·차이·결론을 뽑는다. |
| `research-web` | 웹의 1차 자료를 중심으로 출처 있는 답·비교표·보고서를 만든다. |


### `pixeling-jarvis` · 18개

| 스킬 ID | 무엇을 어떻게 해 주나 |
|---|---|
| `jarvis-app-guide` | 하려는 일에 맞는 Pixeling 화면·기능·플러그인을 안내한다. |
| `jarvis-app-navigator` | 앱 화면을 옮기고 대화·프로젝트를 정리하며 화면 요소를 조작한다. |
| `jarvis-app-settings` | 사용자가 말한 테마·색·패널 등 앱 설정을 찾아 바꾼다. |
| `jarvis-catch-up` | 현재 작업과 기록을 읽어 다시 시작할 위치를 알려 준다. |
| `jarvis-computer-operator` | 허용된 컴퓨터 도구로 다른 앱의 창을 보고 조작한다. |
| `jarvis-job-status` | 대화와 제작 작업을 조회해 진행·완료 상태를 모아 준다. |
| `jarvis-memory-profile` | 사용자가 알려 준 채널·브랜드·말투·제작 선호를 정리한다. |
| `jarvis-model-advisor` | 연결된 AI와 작업 요구를 보고 모델과 추론 깊이를 고르는 일을 돕는다. |
| `jarvis-outputs-finder` | 날짜·종류·파일 단서로 결과물 보관함에서 작업을 찾는다. |
| `jarvis-plugin-manager` | 플러그인·스킬을 찾아 설명하고 설치·활성·갱신을 돕는다. |
| `jarvis-safety-guard` | 보내기·게시·결제·삭제 등 사람의 확인이 필요한 동작을 가린다. |
| `jarvis-schedules` | 제작·점검·알림 등의 예약을 만들고 관리한다. |
| `jarvis-screen-reader` | 화면·창·이미지의 글과 상태를 읽어 오류나 다음 단계를 설명한다. |
| `jarvis-second-opinion` | 기획과 결정의 반대 근거를 검토해 실패할 수 있는 부분을 찾는다. |
| `jarvis-task-planner` | 원하는 결과에서 거슬러 단계·담당 도구·완료 증거를 정한다. |
| `jarvis-verify-done` | 완료 주장을 실제 파일·화면·상태와 대조한다. |
| `jarvis-voice-command` | 짧은 말이나 받아쓰기 오류가 섞인 지시를 해석해 실행한다. |
| `jarvis-web-operator` | 허용된 실제 브라우저에서 페이지를 열고 양식·글쓰기 작업을 돕는다. |


### `pixeling-office` · 25개

| 스킬 ID | 무엇을 어떻게 해 주나 |
|---|---|
| `data-analyze` | 엑셀·CSV에서 질문에 맞는 지표를 정하고 데이터를 분석한다. |
| `data-chart` | 비교·추세·구성비에 맞는 차트를 만들고 기존 차트를 검토한다. |
| `data-connected-analytics` | 연결된 제품 분석 서비스나 온라인 표에서 데이터를 읽어 분석한다. |
| `data-dashboard` | 여러 지표를 사용 목적에 맞게 한 대시보드로 묶는다. |
| `data-diagram` | 업무 흐름·결정·조직·일정을 흐름도나 구조도로 표현한다. |
| `data-kpi` | 핵심 지표와 하위 지표를 정의하고 반복 사용할 성과표를 만든다. |
| `data-map-viz` | 지역·위치·경로 데이터를 질문에 맞는 지도로 표현한다. |
| `data-market-sizing` | 가정과 범위를 밝히고 시장·고객 기회의 크기를 추정한다. |
| `data-metric-diagnose` | 정의·집계·구간을 점검해 지표가 변한 이유를 분석한다. |
| `data-notebook` | 분석을 다시 실행할 수 있는 Jupyter·SQL 노트북으로 만든다. |
| `data-quality-check` | 빈값·중복·형식·논리 오류를 찾아 데이터와 결론의 신뢰성을 점검한다. |
| `data-report` | 분석을 의사결정자나 실무자의 목적에 맞는 보고서로 쓴다. |
| `office-business-templates` | 견적서·거래명세서·발주서 등을 정해진 업무 양식으로 만든다. |
| `office-deck-templates` | 사업 리뷰·주간 보고 등 용도별 발표 구조에 자료를 채운다. |
| `office-doc-review` | 문서에 검토 의견을 달고 사용자의 수정 내용을 반영한다. |
| `office-ebook` | 전자책의 독자·구성·원고·표지·출력 파일을 준비한다. |
| `office-excel` | 엑셀 표를 작성·정리하고 계산식과 집계를 구성한다. |
| `office-hwpx` | 공문·기안·품의·안내문 등을 한글 HWPX 문서로 작성·수정한다. |
| `office-legal-docs` | 사실관계와 조건을 정리해 계약서·내용증명·검토 메모의 초안을 만든다. |
| `office-pdf` | PDF 내용을 읽고 페이지 분리·병합·텍스트 처리 등 파일 작업을 한다. |
| `office-report-convert` | 기존 분석 결과를 전달할 보고서·표·발표 형식으로 변환한다. |
| `office-sheet-templates` | 예산·실적·영업 관리처럼 반복하는 업무를 엑셀 양식으로 만든다. |
| `office-slides` | 개요와 자료로 발표 순서를 구성하고 PowerPoint 파일을 만든다. |
| `office-web-slides` | 브라우저에서 넘길 수 있는 HTML 발표 자료를 만든다. |
| `office-word-docs` | 보고서·제안서·안내문·매뉴얼을 Word 문서로 작성한다. |


### `pixeling-pro-domains` · 26개

| 스킬 ID | 무엇을 어떻게 해 주나 |
|---|---|
| `bio-chem-drugs` | 공개 데이터베이스에서 화합물·약물·대사체에 관한 근거를 찾아 정리한다. |
| `bio-genes-expression` | 공개 자료의 유전자 식별자와 발현 데이터셋을 찾아 연결한다. |
| `bio-ngs-dna-epigenomics` | 기존 DNA·후성유전·미생물 군집 데이터의 분석 계획과 결과 정리를 돕는다. |
| `bio-ngs-qc-rnaseq` | 시퀀싱 데이터의 품질과 RNA 발현 분석 결과를 점검한다. |
| `bio-protein-structure` | 공개 자료에서 단백질 서열·기능·구조·상호작용 정보를 모은다. |
| `bio-research-router` | 넓은 생명과학 질문을 대상과 근거 유형별로 나눠 조사 경로를 고른다. |
| `bio-variants-gwas` | 유전 변이와 형질 연관성을 식별자·유전체 버전과 함께 정리한다. |
| `biz-labor-hr` | 한국의 기본 근로 조건을 정리하고 필요한 급여·근로시간 계산을 돕는다. |
| `comms-contact-center` | 대표 전화와 상담 창구에 필요한 흐름·연결 방식을 설계한다. |
| `comms-email-sendgrid` | SendGrid로 가입·주문 메일과 뉴스레터 발송을 구성한다. |
| `comms-sms-messaging` | 문자·알림톡·RCS·WhatsApp 등 고객 메시지 연동을 돕는다. |
| `comms-twilio-ops` | Twilio 계정·발신 설정·테스트 환경을 준비하고 운영 문제를 점검한다. |
| `comms-zoom-platform` | Zoom REST API·웹훅으로 서비스를 연결하고 문제를 진단한다. |
| `comms-zoom-sdk` | Zoom SDK를 이용해 웹·앱 안에 회의나 화상 기능을 넣는다. |
| `fin-bookkeeping` | 은행·카드 자료를 분류해 소규모 사업자의 장부를 정리한다. |
| `fin-company-tearsheet` | 상장기업의 공시와 자료를 출처가 있는 한 장 요약으로 만든다. |
| `fin-earnings-events` | 실적 발표와 예정 사건을 기대치·발표 결과와 함께 분석한다. |
| `fin-investment-memo` | 투자 아이디어를 논지·근거·가치평가·위험이 담긴 메모로 쓴다. |
| `fin-portfolio-thesis` | 보유 종목별 투자 논지와 이를 다시 검토할 지표를 기록한다. |
| `fin-tax-korea` | 개인·크리에이터·프리랜서의 국내 세금 신고 준비 자료를 정리한다. |
| `fin-valuation-models` | 공시 재무자료로 엑셀 가치평가 모델을 만들고 계산을 검토한다. |
| `gov-public-data` | 한국의 공공데이터와 공시 자료를 받아 분석 가능한 표로 정리한다. |
| `life-health-info` | 건강검진 결과 등 한국의 의료·건강 정보를 이해하기 쉬운 말로 설명한다. |
| `life-real-estate` | 주택 계약 전 확인할 등기·계약 서류와 계약 후 절차를 정리한다. |
| `sci-nvidia-gpu-tools` | NVIDIA GPU 환경에서 모델 실행·서빙에 필요한 도구를 고르고 구성한다. |
| `sci-omniverse-simready` | Omniverse·OpenUSD로 시뮬레이션용 3D 자산과 장면을 다룬다. |


### `pixeling-productivity` · 16개

| 스킬 ID | 무엇을 어떻게 해 주나 |
|---|---|
| `work-chat-digest` | 내보낸 카카오톡 대화에서 공지·결정·날짜별 핵심 내용을 뽑는다. |
| `work-checklists` | 사람이 직접 해야 하는 복잡한 절차를 따라 하기 쉬운 목록으로 만든다. |
| `work-cloud-drive` | 연결되거나 접근 가능한 Drive·Dropbox·OneDrive·Pixeling 파일을 찾아 정리한다. |
| `work-customer-support` | 고객 문의를 분류하고 상황에 맞는 응대 초안을 만든다. |
| `work-daily-briefing` | 일정·할 일·자료에서 오늘 확인할 항목을 한 화면으로 정리한다. |
| `work-file-organizer` | 이름·형식·날짜·내용으로 PC 파일을 찾고 정리한다. |
| `work-inbox` | 전달받은 메일이나 내보낸 메일 파일을 읽고 분류·정리한다. |
| `work-knowledge-base` | 조사·회의·업무에서 얻은 내용을 다시 찾을 수 있는 노트로 만든다. |
| `work-meeting-notes` | 녹음·영상·받아쓴 글에서 결정 사항과 담당이 있는 회의록을 만든다. |
| `work-meeting-prep` | 회의의 목표·참석자·원하는 결정을 바탕으로 사전 자료를 구성한다. |
| `work-spec-to-tasks` | 대화나 기획서를 명세·계획·실행할 일 목록으로 바꾼다. |
| `work-todo-planner` | 흩어진 할 일을 모아 마감과 우선순위를 정한다. |
| `work-tracker-ops` | 연결된 Notion·Linear·GitHub 보드의 일감을 실제 진행에 맞춘다. |
| `work-tracker-setup` | 업무 보드의 구조·상태·분류를 새로 만들거나 정비한다. |
| `work-triage` | 여러 창구의 요청을 분류하고 우선순위·담당·다음 행동을 정리한다. |
| `work-weekly-report` | 완료한 작업과 근거를 모아 주간 보고서를 작성한다. |


### `pixeling-ui-design` · 24개

| 스킬 ID | 무엇을 어떻게 해 주나 |
|---|---|
| `ui-ai-image-direction` | AI로 웹·앱 화면 시안을 만들고 구현에 쓸 시각 기준을 정리한다. |
| `ui-color` | 화면의 중립색·주색·상태색과 대비 기준을 설계한다. |
| `ui-critique` | 렌더된 화면을 보고 사용자에게 영향이 큰 문제부터 짚는다. |
| `ui-design-brief` | 대상 사용자·목적·원하는 인상을 한 장 디자인 브리프로 만든다. |
| `ui-design-canvas-sync` | 디자인 캔버스에서 내보낸 결과와 실제 코드를 대조해 맞춘다. |
| `ui-design-system` | 색·글자·부품 토큰을 조직해 코드 기반 디자인 시스템을 만든다. |
| `ui-direction-shift` | 기존 화면의 대비·규모·강조를 조절해 원하는 분위기로 바꾼다. |
| `ui-edge-states` | 빈 화면·로딩·오류·첫 사용 등 실제 이용 상태를 설계한다. |
| `ui-explain-interface` | 화면과 코드의 근거로 인터페이스나 시각 효과의 작동 방식을 설명한다. |
| `ui-figma-build` | Figma에 화면, 부품 변형, 변수와 스타일을 구성한다. |
| `ui-figma-to-code` | Figma 화면·부품·동작을 대상 프로젝트 코드로 옮긴다. |
| `ui-flow-audit` | 가입·결제·예약 같은 여러 화면의 흐름에서 사용자가 막힐 부분을 찾는다. |
| `ui-frontend-direction` | 서비스 성격에 맞는 화면의 시각 방향과 구현 기준을 정한다. |
| `ui-guidelines-review` | 화면 코드를 인터페이스 지침과 프로젝트 디자인 규칙에 대조한다. |
| `ui-landing-build` | 랜딩·소개·행사 페이지를 구현하고 실제 화면을 확인한다. |
| `ui-layout` | 읽는 순서와 정보의 관계에 맞춰 배치·그룹·여백을 조정한다. |
| `ui-polish` | 완성 단계 화면의 간격·정렬·시각적 균형을 다듬는다. |
| `ui-reference-to-code` | 사용 권한이 있는 시안·참고 화면을 실제 인터페이스로 구현한다. |
| `ui-style-dark-tech` | 어두운 작업 화면과 계기판에 맞는 색·표면·타이포그래피를 구성한다. |
| `ui-style-expressive` | 개성이 드러나는 화면 스타일을 선택하고 표현 강도를 조정한다. |
| `ui-style-light-editorial` | 밝은 배경·격자·타이포그래피를 중심으로 정돈된 화면을 만든다. |
| `ui-typography` | 한글을 포함한 글꼴·크기·행간·위계 체계를 정한다. |
| `ui-user-research` | 사용자 의견과 행동 근거에서 실제 디자인 문제를 정리한다. |
| `ui-variants-prototype` | 한 화면 요소를 서로 다른 시안으로 만들어 비교할 수 있게 한다. |


### `pixeling-video` · 23개

| 스킬 ID | 무엇을 어떻게 해 주나 |
|---|---|
| `audio-music-sfx` | 영상 길이와 박자에 맞춰 배경음악·효과음을 고르고 목소리와 섞는다. |
| `audio-recording-cleanup` | 녹음의 잡음·음량·깨짐을 측정하고 듣기 좋게 보정한다. |
| `audio-sound-design` | 앱이나 영상의 동작에 맞는 효과음을 설계하고 소리 재생 코드를 검토한다. |
| `audio-transcribe` | 영상·녹음의 말을 지원되는 경로로 받아쓰고 정리한다. |
| `audio-voiceover` | 대본과 선택한 음성 서비스를 이용해 내레이션을 만든다. |
| `video-ai-shot-director` | 장면별 영상·이미지 생성 요청을 설계하고 사용할 결과를 고른다. |
| `video-code-video` | HTML·CSS·React 등으로 영상을 구성하고 MP4로 렌더한다. |
| `video-data-to-video` | 차트·지도·순위·연표 데이터를 움직이는 영상으로 만든다. |
| `video-editor-render` | 앱 에디터의 템플릿과 장면·자막·소리를 조합해 영상을 만든다. |
| `video-faceless` | 얼굴 없이 내레이션과 자료 화면으로 진행되는 영상을 구성한다. |
| `video-highlight-cut` | 긴 영상의 대사·소리·장면을 보고 하이라이트를 잘라낸다. |
| `video-longform-plan` | 롱폼 영상의 도입·챕터·시청 흐름을 구성안으로 만든다. |
| `video-motion-titles` | 타이틀·키네틱 자막·로고·이름표의 모션을 만든다. |
| `video-platform-export` | 완성 영상을 게시할 플랫폼의 비율·규격에 맞춰 출력한다. |
| `video-preset-make` | 현재 대화에 연결한 Pixeling 프리셋의 제작 기준으로 영상을 만든다. |
| `video-qa-check` | 영상 파일의 규격과 재생·화면·오디오 상태를 게시 전에 점검한다. |
| `video-reference-analysis` | 참고 영상의 장면 구성과 편집 방식을 분석해 제작 브리프를 만든다. |
| `video-screen-tutorial` | 단계별 대본과 화면 녹화로 사용법·강의·기능 시연 영상을 만든다. |
| `video-script-writer` | 쇼츠·롱폼·광고·강의에 읽힐 내레이션 대본을 쓴다. |
| `video-shorts-plan` | 플랫폼과 시청 흐름을 고려해 세로 숏폼의 제작 계획을 짠다. |
| `video-slides-to-video` | 발표 자료의 페이지와 내레이션을 맞춰 설명 영상으로 바꾼다. |
| `video-subtitles` | 자막을 만들고 시간·번역·표시를 조정해 영상에 입힌다. |
| `video-website-promo` | 실제 웹사이트·앱의 기능과 화면으로 소개·출시 영상을 만든다. |


### `pixeling-writing` · 13개

| 스킬 ID | 무엇을 어떻게 해 주나 |
|---|---|
| `write-business-letter` | 목적·수신자에 맞춰 업무 메일이나 격식 있는 생활 문서를 쓴다. |
| `write-copywriting` | 광고·상품·브랜드에 쓸 짧은 문구를 여러 안으로 작성한다. |
| `write-doc-refresh` | 반복 수정으로 낡아진 문서를 현재 정보와 일관된 구조로 다시 쓴다. |
| `write-my-voice` | 사용자의 글 표본에서 문체를 파악해 같은 말투로 새 글을 쓴다. |
| `write-natural-korean` | 저자의 말투를 살리면서 번역투와 어색한 한국어 표현을 고친다. |
| `write-plain-korean` | 어려운 설명을 독자가 한 번에 이해할 수 있는 우리말로 다시 쓴다. |
| `write-proofread` | 맞춤법·띄어쓰기·문장부호·숫자 표기를 교정한다. |
| `write-reader-fit` | 독자의 시간·집중도·목적에 맞게 글의 길이와 형식을 바꾼다. |
| `write-term-finder` | 사용자가 풀어 설명한 개념에 맞는 전문 용어를 찾는다. |
| `write-tighten` | 뜻과 근거를 유지하면서 군말과 반복을 줄인다. |
| `write-tone-shift` | 내용은 유지하고 높임말·문서체 등 말투를 바꾼다. |
| `write-translate-localize` | 다른 언어로 옮기고 대상 독자에게 자연스러운 표현으로 다듬는다. |
| `write-ux-copy` | 단추·도움말·오류·빈 화면·확인 창에 들어갈 문구를 작성한다. |



### 앱이 직접 설치하는 스킬 · 1개

| 스킬 ID | 무엇을 어떻게 해 주나 |
|---|---|
| `pixagent-api-keys` | 이 PC에 등록한 API 키를 찾아 등록 · 교체 · 이름 변경 · 켜고 끄기 · 삭제 · 사용을 돕습니다. 앱이 설치하고, 사용자가 고친 사본은 지문으로 알아보고 덮어쓰지 않습니다. |

이 밖에 디자인 대화 안에서 고르는 제작 지침 6개(모션 연출, 모션 기법, 캐릭터 동작 · 표정, 인체 캐릭터, 발표 구성, 출력 전 검수)가 코드에 들어 있습니다.

## 앱 도구(MCP) 165개

AI가 앱을 직접 다루도록 앱이 내주는 도구입니다. 165개는 운영체제 · 턴 종류 · 연결 · 계정 권한마다 실리는 도구를 모두 합친 수이고, 한 대화에 한꺼번에 뜨지는 않습니다. 예를 들어 macOS는 화면 도우미가 없으면 컴퓨터 도구 가운데 웹 작업 도구만 받고, YouTube 게시 도구는 게시 전용 턴에만 실립니다. 앱 화면 · 컴퓨터 도구는 OpenAI가 App Server의 동적 도구로, 나머지 AI는 MCP 다리로 받습니다. 프리셋 도구는 OpenAI에도 별도 MCP 서버로 등록하고, 셸 도구 2개는 다리로 도는 AI에만 줍니다.

도구는 MCP 서버 7개에서 나옵니다. 이 PC에서 도는 서버 6개(결과물 · 프리셋 · API 키 · 에디터 · 앱 도구 · 셸)와 원격 Pixeling 계정 서버(`pix_services`) 1개입니다. 앱 도구 서버(`pixagent_app`)는 기본 · YouTube Studio 전용(`--studio`) · Pixeling 계정 중계(`--pixeling`) · 강의 중계(`--learning`) 네 모드로 따로 띄웁니다.

| 묶음 | 수 | 도구 |
|---|---:|---|
| 결과물 | 3 | `save_generated_media` `list_media_outputs` `get_output_download` |
| 프리셋 | 1 | `pixeling_presets` — 바깥 동작 3개(상태 · 만들기 · 부르기) 가운데 '부르기'로 안쪽 도구 12개를 고릅니다: 엔진 도구 8개(프리셋 렌더 · 초안 고치기 · 글꼴 등록 · 글꼴 찾기 · 틀 초안 저장 · 틀 초안 되돌리기 · 틀 렌더 · 틀 찾기)와 공통 도구 4개(검증된 결과 찾기 · API 요구 · 내용 검토 · 소재 방식) |
| 프리셋 에디터 | 4 | `editor_templates` `editor_validate` `editor_frame` `editor_render` |
| API 키 | 15 | 키 목록 · 연결 상태 · 바깥 API 요청 · Kie 그림 올리기 · 결과 받기 · Typecast 목소리 복제 · Voicebox TTS, 키 저장 · 이름 변경 · 켜고 끄기 · 삭제 요청 등 관리 8개 |
| 앱 조작 | 8 | `app_navigate` `app_state` `app_settings` `app_threads` `app_schedules` `app_start_chat` `app_projects` `app_ui` |
| 앱 기능 부르기 | 27 | 디스커버리 · 디자인 시작 · 회의록 · 오피스 파일 · 파일 비교 · 스튜디오로 열기 · PDF · 전자책 · 브랜드, 다운로드 자료 · 결과물 · 카톡 정리 · YouTube · 대본 추출 · 목소리 · 대화 설정, 프리셋 · 작가 · 디자인 · 대화 공유 · 클라우드 · 책장 · 프로젝트 자동화 · 계정 · 협업 |
| 파일 · 대화 · 음성 · 책 | 7 | 파일 열기 · 터미널 읽기 · 클라우드 자산 읽기 · 열기 · 목소리 고르기 · TTS 만들기 · 전자책 쪽 읽기 |
| 독 보기 | 1 | `app_view` — 독 카드를 읽고 허용된 카드를 열고 닫습니다(개발 중 기능) |
| Blender | 6 | `blender_live_open` `blender_live_scene` `blender_live_run` `blender_live_view` `blender_live_save` `blender_live_render` |
| 오피스 디자인 | 22 | 읽기 · 지침 · 쓰기 · 고치기 · 보기 · 자료 · 검수 · 내보내기 · 표 · 메일 초안 · 일정 파일 · PDF · 문서 병합 · 한글 양식 · 신구대조표 · 책 · 책 홍보 · 배경 처리, 모션 쓰기 · 관리 · 고치기 · 보기 |
| 픽셀링 스튜디오 | 6 | `studio_read` `studio_edit` `studio_frame` `studio_speak` `studio_image` `studio_find` |
| 컴퓨터 사용 | 23 | 브라우저 · 창 · 화면 · 앱 찾기와 열기, 소리 · 미디어 키 · 시작 앱 · 클립보드 · 창 초점 · 이동, 스크린샷 · 접근성 트리 읽기 · 조작, 클릭 · 끌기 · 스크롤 · 글 입력 · 키 · 기다리기, 사람 확인 · 넘겨주기 |
| YouTube 게시 | 12 | 게시 전용 대화에서만 실리는 Studio 탭 보기 · 누르기 · 영상 첨부 · 세부정보 채우기 · 광고 적합성 · 수익 창출 · 저장 · 마치기 |
| Pixeling 계정 | 28 | 롱투숏 1 · 2, 원테이크, 텍스트 창작형, 먹구리형, 영화 · 드라마형 작업 조회 · 후보 추가 · 번역 · 댓글, 강의 검색 · 구간 읽기 · 목록 |
| 셸 | 2 | 다리에서 명령 실행(승인 모드에서만 샌드박스 밖 실행이 하나 더) |
| **합계** | **165** | |

앱이 MCP 클라이언트가 되어 바깥 서버도 씁니다. NexLev(YouTube 색인 검색 3개 도구), Roblox Studio(3D 자동화에서 11개 도구), 사용자가 추가한 HTTP · stdio 서버(OAuth · 토큰 인증, MCP 앱 화면 포함)입니다.

## 바깥 연결 91곳

코드에서 이름과 쓰임을 확인한 연결처입니다. 쓰는 사람이 직접 연결하는 계정 · 키가 필요한 곳이 많습니다.

세는 규칙: 회사 · 서비스 단위로 한 곳씩 셉니다. 한 회사의 여러 서비스는 한 곳입니다(Google의 Gemini · YouTube · Drive · News · 로그인 · Google Fonts · 보고서용 Google 호스트 라이브러리는 Google 한 곳, Cloudflare R2 · cdnjs는 Cloudflare 한 곳, TikTok · CapCut은 ByteDance 한 곳, Apple 로그인 · 공증은 Apple 한 곳). 기능 · 인프라 연결처 52곳 + 디스커버리 자료원 카탈로그 35칸에서 Google News 두 칸을 뺀 33곳 + 글꼴 배포처 6곳 = 91곳입니다. 중계 서비스 뒤의 모델 이름(Seedance · Suno 등), 이 PC에서 도는 로컬 모델, 앱에 넣어 둔 소재의 출처, 사용자가 직접 등록하는 API · MCP 서버는 세지 않았습니다.

| 갈래 | 연결처 |
|---|---|
| AI 대화 · 모델 | OpenAI, Anthropic, Google Gemini, xAI, Hugging Face Hub(로컬 받아쓰기 · OCR · 배경 제거 · 깊이 지도 · TTS 모델), Qualcomm AI Hub(로컬 업스케일), TypeSafe JEV(소재 적합도 평가) |
| 그림 · 영상 · 음악 생성 | Kie AI(Seedance · Suno 경로 포함), Higgsfield, fal.ai |
| 목소리 · 받아쓰기 | ElevenLabs(TTS · 받아쓰기 · 음악), Typecast(TTS · 목소리 복제), Speechmatics, Microsoft Edge 음성 |
| 게시 · SNS | YouTube(Data API · Studio 업로드), Meta(Instagram · Threads 게시, Instagram DM), TikTok 공개 목록, CapCut 초안 파일, 카카오(카톡 정리 · 오픈채팅 지원), 네이버(로그인), 쿠팡(제휴 콘텐츠) |
| 찾기 · 자료 | NexLev, Google News, 법제처 국가법령정보(오피스 법령 확인), Pexels, Wikimedia Commons, Algolia(Hacker News), 이라스토야, 디스커버리 자료원 카탈로그 35칸(Google News 국내 · 해외 2칸, 국내 커뮤니티 22곳, BBC · TechCrunch · Techmeme · ScienceAlert · Phys.org · Yahoo · Hacker News · SoraNews24 · Bored Panda · WeSmirch · Reddit 등 해외 11곳 — Reddit은 지금 멈춰 두어 수집에서 빠집니다) |
| 3D | Blender, Roblox Studio, Poly Haven, MakeHuman Community, HuBMAP, NASA Blue Marble, Mesh2Motion, Internet Archive(자산 미러) |
| 계정 · 결제 · 메일 | Google · 네이버 · Apple 로그인, PortOne(구독 결제), Resend(메일), Bunny Stream(강의 영상), Expo Push(폰 알림) |
| 인프라 · 저장 | Google Drive(계정 연결 · 동기화), Cloudflare R2, Neon PostgreSQL, Vercel, Amazon S3(모델 파일), GitHub(플러그인 · 확장 · 도구 받기), npm Registry, PyPI 파일 배포처 |
| 보고서 안 라이브러리 | jsDelivr, cdnjs, UNPKG, esm.sh, Plotly, Tailwind CDN, jQuery CDN, Google 호스트 라이브러리, Google Fonts(두 Google 출처는 Google 한 곳으로 셈) |
| 배포 · 서명 | SSL.com eSigner(Windows 서명), Apple 공증 |
| 글꼴 배포처 | G마켓, 카페24, 에스코어, LINE Seed, 우아한형제들, 경기도 |

Pixeling 자체 서비스(AI 게이트웨이, 계정 · 권한, 폰 중계, 소셜 자동화 중계, 고객지원 등)와 클라우드 · 디스커버리 · 학습 사이트는 바깥 연결 수에 넣지 않았습니다.
