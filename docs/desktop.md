# Pixeling Desktop 전체 기능

[← 포트폴리오로](../README.md)

말로 설명하면 영상이 만들어지는 데스크톱 스튜디오입니다. 2026-09-08 첫 커밋, 2026-09-17 1.0.0 공개, 2026-11-30 1.3.6까지 공개 릴리스 173번. Windows와 macOS(Apple Silicon · Intel)에서 돌고, 공개 Codex App Server 위에 직접 만든 화면과 Electron 호스트를 올렸습니다.

<p align="center"><img src="../assets/demo/make.webp" width="100%" alt="한 줄 요청으로 영상을 만드는 장면"></p>

## 만들기

| 화면 | 하는 일 |
|---|---|
| 대화로 제작 | 만들고 싶은 영상을 말로 설명하면 AI가 작업 폴더에서 직접 만듭니다. 작업 과정 · 명령 · 바뀐 파일이 보이고, 결과 영상은 대화 안에서 바로 재생 · 다운로드합니다. 홈의 "지금 뜨는 영상"에서 하나를 고르면 같은 짜임으로 만듭니다. |
| 프리셋 | 마음에 든 영상의 제작 기준(규격 · 자막 · 글꼴 · 효과음)을 저장해 새 대화에 그대로 씁니다. 고른 프리셋은 메시지마다 제작 기준으로 따라가고, 공식 프리셋 · 내 프리셋 · 공용 프리셋에서 고릅니다. 프리셋을 쓰는 대본 작가 흐름도 있습니다. |
| 원테이크 | 유튜브 링크 하나로 편집 구성을 읽고, 가장 닮은 프리셋을 골라 줍니다. |
| 기획실 | 잘되는 쇼츠 링크 · 내 영상 · 아이디어 한 줄로 기획안 3개를 받고, 기획안을 직접 고친 뒤 소재를 찾고 디자인을 입혀 완성합니다. |
| 노래형 | 노래 링크 하나로 원문 · 발음 · 뜻 가사 영상을 만들고(언어판 여럿), 소재 영상의 볼거리를 후렴에 맞춰 붙입니다. |
| 인별 사진형 | 인물 이름 하나로 사진 · 영상 카드가 넘어가는 사연 쇼츠를 동시에 3편 만들고, 다 되면 채널에 자동으로 올립니다. |
| 3D 자동화 | 링크나 주제 하나로 AI가 대본을 쓰고 Blender를 조작해 3D 쇼츠와 메이킹 영상을 만듭니다. |
| 유통 자동화 | 등록한 해외 채널의 새 영상을 감지해 같은 구성으로 우리 그림체 · 한국어 영상으로 다시 만들어 자동으로 올립니다. |
| 짜집기 자동화 | 채널의 새 영상을 감지해 같은 구성 · 같은 컷 · 같은 편집으로 소재만 바꾼 영상을 만들어 올립니다. |
| 썸네일 편집기 | 유통 자동화가 만든 썸네일의 글자 · 글꼴 · 색 · 자리를 고치고, AI에게 말로 고쳐 달라고 합니다. |
| SNS 이미지 만들기 | 사진 · AI 배경으로 SNS 이미지와 게시 문구를 만듭니다. |
| 제휴 콘텐츠 | 상품 정보로 스레드 · 블로그 글과 쇼핑 쇼츠를 만듭니다. |
| 픽셀링 스튜디오 | 타임라인에서 영상 · 글 · 효과 · 소리를 겹쳐 편집하고, Pixeling 결과를 층으로 열어 고칩니다. |
| 픽셀링 오피스 | 말하면 AI가 보고서 · 회의록(녹음 · 영상에서) · 표 · 발표 자료 · 카드뉴스 · 썸네일을 만들고 Word · 한글 · Excel · PPT · PDF로 저장합니다. |
| 예약 | 정해 둔 때에 AI 작업과 영상 · 카드뉴스 제작을 시작합니다. 대화 안 예약(그 대화로 돌아옴)과 단독 예약(회차마다 새 대화 · 프로젝트 · 폴더), 주기와 반복 규칙(RRULE), 모델 · 추론 강도 · 권한 지정, 채팅방별 영상 수 · 한도 · 키, 진행률 · 취소 · 재시도 · 실행 기록, YouTube 업로드 예약(제목 · 설명 · 해시태그를 AI가 작성). |

원테이크 · 기획실 · 인별 사진형 · 짜집기 자동화 · SNS 이미지 만들기 · 제휴 콘텐츠는 운영진이 먼저 검증하는 단계이고, 나머지는 이용 권한이 있는 사용자에게 열려 있습니다.

<table>
<tr>
<td width="50%"><img src="../assets/screens/presets.webp" alt="프리셋"><br><sub>프리셋 — 짜임을 골라 바로 시작</sub></td>
<td width="50%"><img src="../assets/screens/publish_meta.webp" alt="업로드 예약"><br><sub>업로드 예약 — 제목과 설명을 AI가 쓰고 사람이 고침</sub></td>
</tr>
<tr>
<td><img src="../assets/screens/office.webp" alt="픽셀링 오피스"><br><sub>픽셀링 오피스 — 말하면 만들어지는 문서와 디자인</sub></td>
<td><img src="../assets/demo/presets.webp" alt="프리셋으로 시작"><br><sub>공식 프리셋으로 새 채팅 시작</sub></td>
</tr>
</table>

## 결과 · 자료

| 화면 | 하는 일 |
|---|---|
| 결과물 | 완성 영상과 파일을 검색 · 달력 · 프로젝트로 정리하고 휴지통에서 되살립니다. "만든 채팅 열기"로 그 영상을 만든 대화로 돌아갑니다. |
| 클라우드 | 내 파일과 접근이 허용된 회사 파일을 관리합니다(cloud.pixeling.io). 프로젝트는 개인 Cloud에 암호화 백업하고 다른 기기에서 되살립니다. |
| 다운로드 자료 | 가이드와 양식을 찾아 내려받습니다. 자체 자료실 서버를 씁니다. |
| 메모리 | Pixeling 전체에서 배운 것(운영진이 작업하며 가르친 원칙 · 사례 · 습관 · 금기)을 보고 고치고, 성적표로 잽니다. |

## 찾기

| 화면 | 하는 일 |
|---|---|
| 리스트업 | YouTube · TikTok · Instagram 채널과 프로필의 공개 영상을 조건별로 모으고, 채널 보관함 · 폴더 · CSV로 정리해 예약 작업으로 이어 갑니다. |
| 디스커버리 | 요즘 뜨는 쇼츠 · 채널 · 뉴스 · SNS 트렌드를 한곳에서 찾고 분석합니다. |
| NexLev 영상 검색 | 입력창에서 `@넥스레브`로 열어 주제 · 급상승 · 비슷한 영상 기준에 길이 · 조회수 · 형식 · 기간을 조합해 찾습니다. |

## 운영

| 화면 | 하는 일 |
|---|---|
| 현황 | 대화 · 결과물 · 사용 한도 · AI 연결 · 예약을 위젯 판 하나에서 봅니다. 끌어서 바꾼 배치는 다음에도 그대로입니다. |
| 오퍼레이션 | 채널 운영 할 일과 수익 · 비용을 관리합니다. |
| 프로젝트 자동화 | 프로젝트에 등록한 채널의 새 영상을 약 10분마다 감지해 숏폼 제작으로 이어 갑니다. |
| 카드뉴스 SNS 게시 | Instagram · Threads에 이미지 1~10장과 본문을 바로 또는 예약해 게시합니다(운영진 시험 단계). |
| Instagram 자동화 DM | 키워드 조건으로 공개 답글과 DM을 보내는 캠페인을 만들고 운영합니다(운영진 시험 단계, 발송 없는 댓글 테스트 포함). |

<table>
<tr>
<td width="50%"><img src="../assets/screens/operation.webp" alt="오퍼레이션"><br><sub>오퍼레이션</sub></td>
<td width="50%"><img src="../assets/screens/discovery.webp" alt="디스커버리"><br><sub>디스커버리</sub></td>
</tr>
<tr>
<td><img src="../assets/screens/outputs.webp" alt="결과물"><br><sub>결과물</sub></td>
<td><img src="../assets/screens/chat.webp" alt="뉴욕 여행 영화를 만든 대화"><br><sub>3분짜리 뉴욕 여행 영화를 만든 대화</sub></td>
</tr>
</table>

## 배우기

| 화면 | 하는 일 |
|---|---|
| 픽셀러닝 | 내 강의를 보고, 강의 내용에 대해 질문합니다. 노트 · 계획 · 연습 · 배지까지. |
| 전자책 작업실 | 책을 바탕으로 소재와 프리셋을 만듭니다. |
| 카톡 정리 | 단톡방 대화를 하루씩 공지 · 핵심 팁 · Q&A로 정리하고, 고급 정보와 놓친 질문을 모아 봅니다. 카톡 정리 엔진이 맥에서 만든 정리본을 읽습니다. |

## 대화와 AI

- **AI 네 곳, 한 화면** — OpenAI(Codex) · Claude · Gemini · Grok을 같은 대화 화면에서. 사용 한도와 크레딧은 각 회사가 알려 주는 만큼 보여 줍니다.
- **계정 여러 개, 창마다 다른 계정** — 계정을 추가 · 전환하고, 창마다 다른 계정으로 동시에 일합니다. 다른 계정 창은 그 계정의 엔진을 따로 띄웁니다.
- **API 키 금고** — 키는 이 PC 금고(Windows DPAPI · macOS 키체인) 하나에. AI가 키를 등록 · 삭제하려 하면 확인 창을 띄우고, 키를 잠깐 보여 줄 때도 창이 가려지면 바로 숨깁니다.
- **똑똑한 입력창** — `/` 명령 · 스킬, `@` 파일 멘션, 컨텍스트 계기판과 압축, 붙여넣기 · 끌어다 놓기, 작업 중에 보낸 글은 대기열로.
- **음성 채팅과 받아쓰기** — 말로 대화하고, 입력창에 받아쓰기로 적습니다.
- **컴퓨터 사용** — AI가 PC의 앱을 직접 조작하고, 그 화면을 오른쪽 AI 화면 판에서 보여 줍니다. 질문이나 확인이 필요하면 "내 차례" 판으로 묻고, 사람이 승인해야 하는 일은 승인 카드로 멈춥니다.
- **여러 창과 오른쪽 패널** — 창마다 다른 대화와 계정. 패널에서 파일 · 브라우저 · 터미널 · 바뀐 파일 · PDF · 오피스 문서를 바로 엽니다.
- **빠른 대화 · 작은 창 · 단축키, 작업 관리자 · 활동 패널, 대화 제목 메뉴 · 알림 설정, 대화 공유 링크.**
- **플러그인** — 네 AI에 스킬 · 도구를 더하는 꾸러미를 찾고 넣습니다. 폴더 하나를 네 AI가 함께 읽는 플러그인 마켓(pixeling-plugins)을 고정 사본으로 싣습니다.
- **안전한 실행** — Claude · Gemini · Grok이 부르는 셸 명령은 Codex 샌드박스에 넣어 대화의 작업 폴더 안에서만 돌립니다.
- **Pixeling Browser** — 앱과 이어지는 Chrome 확장(웹 스토어 등록 준비).

## 플랫폼

- **설치와 업데이트** — Windows는 `Pixeling-Setup-<버전>.exe`(Authenticode 서명), macOS는 Apple Silicon · Intel `.dmg`(Developer ID 서명 · 공증). 업데이트는 ed25519로 서명한 카탈로그에서 받고, "업데이트가 준비됐습니다 · 다시 시작"을 누를 때만 바뀝니다(강제 업데이트 없음).
- **바뀐 파일만 받는 패치** — 파일마다 sha256을 적은 서명 매니페스트로 이전 판에 없는 파일만 받고 나머지는 하드링크로 채웁니다.
- **릴리스 한 번에 두 플랫폼** — `v<버전>` 태그를 올리면 CI가 검증 · draft · macOS 두 판 빌드 · 서명 · 공증, Windows 서명 빌드를 같은 릴리스로 게시하고, 업데이트 서버에서 세 판(windows-x64 · darwin-arm64 · darwin-x64)이 모두 새 버전을 받는지 확인합니다. 베타 태그는 베타 채널로 나갑니다.
- **폰 앱** — iPhone · Android 리모컨 앱(pixeling-mobile)이 중계 서버를 거쳐 PC와 짝을 맺고, PC가 하는 AI 작업을 지켜보고 답하고 멈추고 결과물을 봅니다.
- **운영 기록과 진단 보고** — 시작 · 업데이트 · 오류를 꼬리표 기록으로 남기고, 사용자는 진단 보고를 보냅니다. 운영 모니터(pixeling-monitor)에서 플랫폼 · 판별로 무엇이 막혔는지 봅니다.
- **고객지원 화면과 Pixeling 계정** — 앱 안 고객지원, Pixeling 계정 · 이용권 확인(identity 서비스), Pixeling AI 게이트웨이.

## 구조

<p align="center"><img src="../assets/architecture.png" width="100%" alt="구조도"></p>

화면, 호스트, 엔진 세 층입니다. 자체 화면(`desktop/app`)은 호스트 계약만 쓰고, 독립 호스트(Electron 메인 프로세스)가 창 · 프로필 · 계정 · 로컬 서비스를 맡습니다. 엔진은 동봉한 Codex App Server와, 그와 같은 모양으로 말하는 연결 다리(Claude · Gemini · Grok)입니다.

## 원칙

- **계정은 이 기기에만.** AI 계정 로그인 정보와 API 키는 이 기기에만 암호화해 두고 중앙 서버에 보관하지 않습니다.
- **비밀은 화면 밖에.** 토큰 · 쿠키 · 키 원문은 화면(renderer)에 오지 않습니다.
- **다른 AI는 가둬서.** Claude · Gemini · Grok의 셸 명령은 Codex 샌드박스로 작업 폴더 안에서만 돕니다.
- **모르는 설정은 막습니다.** 앱이 사용자 프로필에 쓰는 파일은 정확한 모양으로만 알아보고, 알 수 없으면 보내기를 막습니다. 모양을 바꿀 때는 이전 릴리스에서 올라오는 업그레이드 시험을 둡니다.
- **우리 제품으로만.** 설치 파일에 다른 회사의 화면 번들을 넣지 않고, 다른 제품인 척해서 막힌 서비스에 들어가지 않습니다.
- **서명된 것만 받습니다.** 업데이트는 서명된 카탈로그와 매니페스트를 확인하고, 설치 파일은 Authenticode · Developer ID 공증을 거칩니다.

## 숫자

2026-09-23(1.0.106) 시점에 실제로 돌려 잰 값입니다.

<picture><source media="(prefers-color-scheme: dark)" srcset="../assets/bench/bench_summary_dark.webp"><img src="../assets/bench/bench_summary_light.webp" width="100%" alt="숫자로 보는 Pixeling"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="../assets/bench/bench_patch_updates_dark.webp"><img src="../assets/bench/bench_patch_updates_light.webp" width="100%" alt="업데이트 크기"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="../assets/bench/bench_ui_speed_dark.webp"><img src="../assets/bench/bench_ui_speed_light.webp" width="100%" alt="화면 속도"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="../assets/bench/bench_releases_dark.webp"><img src="../assets/bench/bench_releases_light.webp" width="100%" alt="7일 동안 105번 릴리스"></picture>

| 항목 | 값 |
|---|---|
| 패치 크기(Windows, 연속 12번) | 중앙값 3.40 MB · 평균 3.03 MB · 최소 1.16 MB · 최대 5.10 MB, 설치 파일을 통째로 다시 받은 업데이트 0번 |
| 화면 속도 | 메뉴 이동 27 · 31 · 37 ms, 대화 열기 95 ms, 첫 글자 300 ms, LCP 360 ms |
| Codex App Server 기동 | 140 ms (5번 범위 136 ~ 150 ms) |
| 출시 첫 주 | 1.0.0(9/17) → 1.0.106(9/23), 릴리스 105번 |

지금(2026-12-01) 기준 테스트 파일은 4,296개입니다.

## 연결 다리 세 개

| 다리 | 엔진 | 방식 |
|---|---|---|
| pixeling-claude | Anthropic 공식 Claude Code | 수정하지 않은 `claude`를 자식 프로세스로 띄워 Agent SDK와 같은 stream-json으로 대화. 각 사용자가 자기 구독 · 콘솔로 로그인 |
| pixeling-gemini | Google 공식 Gemini CLI | ACP 모드(`gemini --acp`, JSON-RPC over stdio), API 키. CLI는 설치 파일에 싣지 않고 처음 연결할 때 고정 버전을 받아 sha512로 확인 |
| pixeling-grok | xAI 공식 Grok Build | ACP 모드(`grok agent stdio`). SuperGrok · X Premium+ 구독이나 xAI API 키 |

세 다리 모두 Pixeling 쪽에는 Codex App Server와 같은 모양으로 말해서, 화면 · 승인 카드 · 대화 목록을 그대로 씁니다. 실행 의존성 없이 Node 내장 모듈만 씁니다(Gemini는 CLI를 받아 씀).

## 프리셋 렌더 엔진

AI가 쓴 `project.json`을 쇼츠 영상으로 늘 똑같이 렌더하는 엔진 · CLI(pixeling-preset-editor)입니다. AI 기능은 없고, 대본 · 이미지 · TTS는 데스크톱의 AI가 준비합니다.

- 렌더러 하나: `frame = render(project, t)` 순수 함수를 미리보기 · 출력 · AI 확인 프레임이 함께 씁니다(Skia, CanvasKit WASM).
- 결정적: 폰트 파일은 sha256으로 고정하고 없으면 실패, 무작위는 프로젝트 `seed`로만.
- 한글 띄어쓰기 줄바꿈 · 줄당 글자 수 · 자동 축소를 직접 구현.
- 문제는 한국어 문장 + JSON 경로(`problems[]`)로 돌려줘 AI가 스스로 고칩니다.
- 새 네이티브 바이너리 없이(canvaskit.wasm 약 7MB) 데스크톱의 서명 · 업데이트 흐름에 그대로 얹힙니다.
- 설계 전에 구 Pixeling의 생성기 네 개와 Pixeling Studio(Rust)의 렌더 구조를 분석해, 미리보기와 출력이 어긋나던 원인을 피했습니다.

## 편집기: FilmCraft 개조판(Pixeling Ezitor)

MIT · Apache-2.0 오픈소스 영상 편집기 FilmCraft를 Pixeling 안에서 쓰도록 고친 판입니다. 호스트 다리, 한글 글꼴 · 한국어 기본, 웹 빌드의 WebAssembly SIMD, 브라우저 하드웨어 H.264 인코더(WebCodecs) 내보내기와 BT.709 색 표기, Pixeling 디자인 토큰 입히기를 직접 커밋했습니다(13개). 원작자들의 커밋 1,950개는 원래 이름으로 남아 있습니다.
