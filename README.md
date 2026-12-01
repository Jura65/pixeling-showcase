<p align="center">
  <img src="assets/timeline.png" width="100%" alt="Pixeling 작업 타임라인: 2025년 12월부터 2026년 12월까지 저장소 30개의 기간, 공개 릴리스 323번, 하루 커밋 수">
</p>

# Pixeling 포트폴리오

**Pixeling**은 말로 설명하면 영상이 만들어지는 AI 영상 제작 서비스입니다. 2025년 12월 31일 첫 커밋부터 지금까지 웹 플랫폼, Windows · macOS 데스크톱 앱, 네 AI 회사를 잇는 연결 다리, 영상 렌더 엔진, 폰 앱, 운영 도구까지 저장소 30개를 기획하고 만들고 출시하고 운영했습니다.

- **기간** 2025-12-31 ~ 2026-12-01
- **저장소** 30개 — 코드는 비공개이고, 이 저장소에는 소개와 화면만 있습니다
- **커밋** 본인 29,033개 — 본인이 쓴 AI 코딩 에이전트의 커밋 포함, 함께한 개발자 · 오픈소스 원작자 · 자동화 봇의 커밋 제외
- **공개 릴리스** Pixeling Desktop 173번(1.0.0 → 1.3.6), 구 Pixeling 데스크톱 150번(v0.1.0 → v26.0.62)
- **플랫폼** Windows, macOS(Apple Silicon · Intel), 웹, iPhone · Android
- **테스트 파일** Pixeling Desktop 4,296개, 구 Pixeling 3,979개

**바로 가기** — [Pixeling Desktop](#pixeling-desktop) · [구 Pixeling](#구-pixeling--웹-플랫폼과-tauri-데스크톱) · [브라우저 확장과 초기 실험](#브라우저-확장과-초기-실험) · [저장소 30개](#저장소-30개) · [기술 스택](#기술-스택) · [일하는 방식](#일하는-방식)

상세 문서 — [Pixeling Desktop 전체 기능](docs/desktop.md) · [구 Pixeling 전체 작업](docs/pix.md) · [저장소 30개 하나씩](docs/repositories.md)

<br>

## Pixeling Desktop

> 2026-09-08 ~ 지금 · 커밋 13,755개 (본인 13,328) · 공개 릴리스 173번 · Windows, macOS

만들고 싶은 영상을 말로 설명하면 AI가 사용자의 PC 작업 폴더에서 직접 만들고, 결과 영상은 대화 안에서 바로 재생됩니다. OpenAI · Claude · Gemini · Grok을 한 대화 화면에서 쓰고, 채널 규격은 프리셋으로 고정하고, 결과물 · 예약 · 채널 운영까지 앱 하나에서 합니다.

<p align="center">
  <img src="assets/demo/make.webp" width="100%" alt="한 줄 요청으로 조선 야담 영상을 만들어 대화 안에서 재생하는 장면">
</p>

<table>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/screens/home_dark.webp"><img src="assets/screens/home_light.webp" alt="홈 화면 — 무엇을 만들까요?"></picture><br><sub><b>홈</b> — 한 줄 요청으로 시작. 왼쪽에 만들기 · 찾기 · 운영 메뉴와 네 AI 선택</sub></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/screens/conversation_dark.webp"><img src="assets/screens/conversation_light.webp" alt="대화 화면 — 만든 영상을 대화와 오른쪽 패널에서 재생"></picture><br><sub><b>대화</b> — 작업 과정과 결과 영상을 대화 안과 오른쪽 패널에서 바로 확인</sub></td>
</tr>
<tr>
<td><picture><source media="(prefers-color-scheme: dark)" srcset="assets/screens/accounts_dark.webp"><img src="assets/screens/accounts_light.webp" alt="계정 설정 — 여러 계정과 사용 한도"></picture><br><sub><b>계정</b> — AI 계정 여러 개, 창마다 다른 계정, 사용 한도 표시</sub></td>
<td><picture><source media="(prefers-color-scheme: dark)" srcset="assets/screens/commands_dark.webp"><img src="assets/screens/commands_light.webp" alt="입력창 명령 메뉴"></picture><br><sub><b>입력창</b> — <code>/</code> 명령과 스킬, <code>@</code> 파일 멘션, 작업 중 보낸 글은 대기열로</sub></td>
</tr>
<tr>
<td><img src="assets/screens/outputs.webp" alt="결과물 화면"><br><sub><b>결과물</b> — 완성 영상과 파일을 검색 · 달력 · 프로젝트로 정리</sub></td>
<td><img src="assets/screens/presets.webp" alt="프리셋 화면"><br><sub><b>프리셋</b> — 채널 규격과 제작 방식을 저장해 다시 쓰기</sub></td>
</tr>
<tr>
<td><img src="assets/screens/publish_meta.webp" alt="업로드 예약 — 제목과 설명"><br><sub><b>업로드 예약</b> — AI가 쓴 제목 · 설명 · 해시태그로 YouTube 예약 게시</sub></td>
<td><img src="assets/screens/operation.webp" alt="오퍼레이션 화면"><br><sub><b>오퍼레이션</b> — 채널 운영 할 일과 수익 · 비용 관리</sub></td>
</tr>
<tr>
<td><img src="assets/screens/discovery.webp" alt="디스커버리 화면"><br><sub><b>디스커버리</b> — 요즘 뜨는 쇼츠 · 채널 · 뉴스 · SNS 트렌드</sub></td>
<td><img src="assets/screens/office.webp" alt="픽셀링 오피스 화면"><br><sub><b>픽셀링 오피스</b> — 말로 보고서 · 회의록 · 표 · 발표 자료 · 카드뉴스 만들기</sub></td>
</tr>
<tr>
<td><picture><source media="(prefers-color-scheme: dark)" srcset="assets/screens/listup_dark.webp"><img src="assets/screens/listup_light.webp" alt="리스트업 화면"></picture><br><sub><b>리스트업</b> — YouTube · TikTok · Instagram 공개 영상을 조건별로 모으기</sub></td>
<td><img src="assets/screens/result.webp" alt="프리셋으로 만든 조선 야담 영상 결과"><br><sub><b>프리셋 결과</b> — 공식 프리셋으로 만든 2분 57초 1080p 영상</sub></td>
</tr>
</table>

### 화면과 기능

| 묶음 | 화면 |
|---|---|
| 만들기 | 대화로 제작, 프리셋, 원테이크, 기획실, 노래형, 인별 사진형, 3D 자동화, 유통 자동화, 짜집기 자동화, 썸네일 편집기, SNS 이미지 만들기, 제휴 콘텐츠, 픽셀링 스튜디오(타임라인 편집기), 픽셀링 오피스, 예약 |
| 결과 · 자료 | 결과물, 클라우드, 다운로드 자료, 메모리 |
| 찾기 | 리스트업, 디스커버리 |
| 운영 | 현황(위젯 대시보드), 오퍼레이션 |
| 배우기 | 픽셀러닝(강의 보기와 강의 질문), 전자책 작업실, 카톡 정리 |
| 대화와 AI | 네 AI 한 화면, 여러 계정 · 창마다 다른 계정, API 키 금고, 음성 채팅 · 받아쓰기, 컴퓨터 사용(AI가 PC 앱 조작), 여러 창 · 오른쪽 패널(파일 · 브라우저 · 터미널 · 바뀐 파일 · PDF · 오피스 문서), 플러그인, 프로젝트 자동화, 카드뉴스 SNS 게시, Instagram 자동화 DM |
| 플랫폼 | 서명된 패치 업데이트, 폰 앱 연결, 운영 기록 · 진단 보고, 고객지원 화면, Pixeling 계정 |

화면마다 하는 일은 [docs/desktop.md](docs/desktop.md)에 하나씩 적었습니다.

### 구조

<p align="center"><img src="assets/architecture.png" width="100%" alt="Pixeling Desktop 구조도"></p>

### 풀어낸 문제

- **네 AI를 한 화면에.** Claude Code · Gemini CLI · Grok Build 같은 공식 CLI를 Codex App Server와 같은 JSON-RPC 모양으로 바꾸는 연결 다리 3종을 따로 만들었습니다. 그래서 대화 화면, 승인 카드, 대화 목록을 네 AI가 함께 씁니다. 다리는 공식 실행 파일을 고치지 않고 자식 프로세스로 띄우며, 로그인과 키는 각 회사의 공식 방식 그대로 씁니다.
- **계정과 키는 그 PC에만.** AI 계정 로그인 정보와 API 키는 Windows DPAPI · macOS 키체인 금고에만 두고 서버로 보내지 않습니다. 토큰 원문은 화면(renderer)에 오지 않고, 다른 AI가 부르는 셸 명령은 Codex 샌드박스에 가둬 대화의 작업 폴더 안에서만 돕니다.
- **늘 똑같이 나오는 렌더.** 프리셋 렌더 엔진은 `frame = render(project, t)` 순수 함수 하나로 미리보기 · 출력 · AI 확인 프레임을 같은 Skia(CanvasKit WASM)로 그립니다. 폰트는 sha256으로 고정해 Windows와 macOS에서 픽셀이 같고, 한글은 띄어쓰기 기준 줄바꿈을 직접 구현했습니다. 검증 오류는 AI가 바로 고칠 수 있게 JSON 경로와 문장으로 돌려줍니다.
- **가벼운 업데이트, 한 번의 릴리스.** ed25519로 서명한 카탈로그와 파일별 sha256 매니페스트로 바뀐 파일만 받습니다. Windows 연속 12번 업데이트의 중앙값은 3.4 MB로, 설치 파일(468.7 MB)의 0.7%였습니다(2026-09-23 측정). 태그 하나를 올리면 CI가 검증, macOS 두 판 빌드 · 서명 · 공증, Windows Authenticode 서명 빌드까지 같은 릴리스로 게시합니다. 출시 첫 주에는 7일 동안 105번을 내보냈습니다.
- **모르는 설정은 막기.** 앱이 사용자 프로필에 쓰는 파일(훅, MCP 등록, 프리셋 연결)은 정확한 모양으로만 알아보고, 알 수 없으면 보내기를 막습니다. 모양을 바꿀 때는 이전 릴리스에서 올라오는 업그레이드 시험을 함께 둡니다. 한 번의 업데이트 사고에서 얻은 규칙입니다.
- **빠른 화면.** 직접 만든 화면(React 19 + Vite)은 메뉴 이동 27~37 ms, 첫 글자 표시 0.30초, Codex App Server 기동 140 ms였습니다(2026-09-23 측정).

### 만든 영상

Pixeling으로 만든 영상의 앞부분입니다.

<table>
<tr>
<td width="24%" valign="top"><img src="assets/results/coffee.webp" alt="3D 캐릭터 쇼츠 — 커피 머신한테 성질내면 생기는 일"><br><sub>3D 캐릭터 쇼츠 (세로 1080×1920)</sub></td>
<td width="38%" valign="top"><img src="assets/results/yadam.webp" alt="조선 야담 — 공식 프리셋"><br><sub>조선 야담 (공식 프리셋, 1920×1080)</sub><br><br><img src="assets/results/film.webp" alt="뉴욕 여행 영화"><br><sub>뉴욕 여행 영화 3분 (1080p, 한국어 자막)</sub></td>
<td width="38%" valign="top"><img src="assets/demo/presets.webp" alt="프리셋을 골라 바로 시작하는 장면"><br><sub>공식 프리셋을 골라 새 채팅으로 시작</sub></td>
</tr>
</table>

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/brand/pixie_faces_dark.webp"><img src="assets/brand/pixie_faces_light.webp" width="100%" alt="마스코트 픽시의 표정 — 반가워요, 아야!, 그만 눌러요, 흑흑"></picture>
  <br><sub>마스코트 <b>픽시</b>. 홈 화면의 픽시를 누를 때마다 표정이 바뀌고, 한동안 두면 다시 웃습니다.</sub>
</p>

<br>

## 구 Pixeling — 웹 플랫폼과 Tauri 데스크톱

> 2025-12-31 ~ 2026-11-30 · 커밋 13,549개 (본인 11,571, 공동 개발자와 함께) · Tauri 데스크톱 릴리스 150번 · app.pixeling.io

Pixeling의 첫 제품입니다. pnpm · Turborepo 모노레포 하나에 웹 앱, API 존, 관리자, 커뮤니티, 결제, 학습 플랫폼, Tauri 데스크톱 앱까지 담았습니다. 2026년 8월 기준으로 HTTP API 라우트 파일 717개, Vercel 프로젝트 17개로 운영했습니다.

- **영상 제작 파이프라인** — 원테이크(유튜브 링크 · 영상으로 쇼츠 일괄 제작), 롱투숏 1(긴 영상에서 하이라이트 추출), 롱투숏 2(스토리 재배열), TC(텍스트 창작형), 노래형, 먹구리형, 랭킹형, 영화 · 드라마 쇼츠, 프리미엄 롱폼. 다국어 댓글과 메타, 편집 프리뷰 스튜디오, CapCut 내보내기, Claude · MCP 커넥터, 출고 전 자동 검수(얼굴 대조와 삽화 대체).
- **커뮤니티와 커머스** — 픽셀광장(리치 에디터, 팔로우, 알림, 라이브 채팅 수다방), 수익인증 게시판, 픽셀마켓(스토어 4개와 1:1 큐레이팅, PortOne V2 · 카카오페이 · PayPal 결제와 월 정산, 판매자 온보딩과 검수), 다운로드 자료실.
- **학습과 지원** — Pixeling Academy(비디오 학습 플랫폼, 강의 질문에 답하는 RAG 워커), 통합 AI 챗봇, 피드백 로드맵(공개 피드백 2,687건 관리)과 문의를 모으는 운영 확장, 카톡 정리 공개 페이지.
- **백엔드와 운영** — 공용 서버 패키지(세션 인증, 레이트리밋, 기능 플래그, 과금 엔진, AI 게이트웨이, R2, STT · TTS), Python 영상 처리 서버, Cloudflare STT 프록시, 픽셀시트(영상 링크 수집 미니시트와 Chrome 확장), 보안 감사, 외부 API와 키 관리 인벤토리.
- **Tauri 데스크톱** — Windows · macOS · Linux 서명 빌드, `latest.json` 자동 업데이트와 단계별 공개 승격, 사용자마다 다르게 도는 문제를 잡는 런타임 정합성 진단.

같은 시기에 만든 **Pixeling Studio**(Rust + Slint 네이티브 영상 편집기, 커밋 2,376개)와 **QnA 챗봇**(Notion 스타일 플로팅 챗봇)도 이 시기의 작업입니다. 전체 목록은 [docs/pix.md](docs/pix.md)에 있습니다.

<br>

## 브라우저 확장과 초기 실험

> 2026-01 ~ 2026-05 · 저장소 6개

<table>
<tr>
<td width="25%" valign="top"><img src="assets/extensions/pixgrok.png" alt="PixGrok 확장 화면"><br><sub><b>PixGrok</b> — 캐릭터 캐스팅부터 Grok 이미지 · 영상 자동 생성까지</sub></td>
<td width="25%" valign="top"><img src="assets/extensions/pixflow_reference.png" alt="PixFlow 레퍼런스 화면"><br><sub><b>PixFlow</b> — Google Flow 스토리보드 자동화</sub></td>
<td width="25%" valign="top"><img src="assets/extensions/pixflow_script.png" alt="PixFlow 대본 분석 화면"><br><sub><b>PixFlow</b> — 대본을 장면으로 나눠 이미지 생성</sub></td>
<td width="25%" valign="top"><img src="assets/extensions/pixelsheet_mini.png" alt="픽셀시트 미니시트"><br><sub><b>픽셀시트</b> — 영상 링크를 카테고리별로 모으는 미니시트</sub></td>
</tr>
</table>

PixGrok, PixWhisk(대본 → AI 씬 분할 → Whisk 이미지 → 스토리보드), PixFlow, PixTok(TikTok 미디어 저장), Pixtagram(Instagram 영상 HD 다운로드)은 Chrome 확장이고, finder는 밈 · 영상 검색 웹앱(Next.js · Prisma · Puppeteer)입니다. 이 실험들에서 쌓은 영상 수집 · 장면 분할 · 이미지 생성 흐름이 뒤의 웹 플랫폼과 데스크톱 앱으로 이어졌습니다.

<br>

## 저장소 30개

| 저장소 | 무엇 | 기간 | 커밋 (본인/전체) |
|---|---|---|---:|
| **Pixeling Desktop** | | | |
| pixeling | 데스크톱 앱 본체 — Electron 호스트, 자체 화면, 프리셋 엔진, 설치본 · 업데이트, 클라우드 서비스 | 2026-09-08 ~ 12-01 | 13,328 / 13,755 |
| pixeling-claude | Claude 연결 다리 — 공식 Claude Code(stream-json)를 Codex App Server 모양으로 | 09-20 ~ 11-30 | 64 / 64 |
| pixeling-gemini | Gemini 연결 다리 — Gemini CLI(ACP)를 Codex App Server 모양으로 | 09-19 ~ 11-29 | 74 / 74 |
| pixeling-grok | Grok 연결 다리 — 공식 Grok Build(ACP)를 Codex App Server 모양으로 | 09-20 ~ 11-29 | 76 / 76 |
| pixeling-plugins | 플러그인 마켓 — 폴더 하나를 네 AI가 함께 읽음 | 10-11 ~ 11-25 | 117 / 117 |
| pixeling-preset-editor | `project.json`을 쇼츠로 늘 똑같이 렌더하는 엔진 · CLI | 09-28 ~ 10-20 | 162 / 162 |
| pixeling-filmcraft | 오픈소스 영상 편집기 FilmCraft를 Pixeling에 맞게 고친 판(Ezitor) | 10-16 | 13 / 1,963 |
| pixagent-outputs | 영상 · 사진 결과물 관리 모듈과 로컬 MCP 도구 | 09-14 ~ 09-15 | 7 / 7 |
| pixagent-cloud | 데스크톱이 여는 개인 · 회사 파일 서비스(cloud.pixeling.io) | 09-15 ~ 11-30 | 181 / 181 |
| pixeling-mobile | 폰 앱 — PC와 짝을 맺어 지켜보고 답하고 멈추는 리모컨 | 10-22 ~ 11-30 | 471 / 471 |
| pixeling-monitor | 앱 기록 · 진단 보고 운영 대시보드 | 09-25 ~ 11-02 | 55 / 55 |
| pixagent-discovery | 트렌딩 쇼츠 · 채널 · 뉴스 · SNS 순위 Discovery 웹앱 | 09-15 ~ 10-22 | 82 / 82 |
| pixeling-operation | 온라인 사업의 작업 기록과 YouTube 성과를 한곳에서 | 09-16 ~ 10-15 | 142 / 142 |
| pixeling-desktop-landing | 데스크톱 앱 소개 · 다운로드 랜딩(에디토리얼 판) | 10-15 ~ 10-19 | 52 / 52 |
| pixeling-guide | 영상 가이드 북과 관리자 게시(pixeling.io/guide) | 11-24 ~ 11-30 | 18 / 18 |
| pixeling-kakao-engine | 카톡 정리 엔진 — 단톡방 대화를 하루 정리본으로 | 10-07 ~ 11-26 | 28 / 28 |
| pixeling-kakao-web | 카톡 정리 공개 범위 저장소(app.pixeling.io/kakao) | 10-07 ~ 11-30 | 4 / 578 |
| pixeling-kakao-data | 카톡 정리 엔진이 만든 정리 결과 저장소(앱이 읽는 것만) | 10-07 ~ 12-01 | 3 / 611 |
| pixeling-downloads | 자체 자료실 API 서버 | 10-02 | 6 / 6 |
| pixagent-sources | 카톡 대화 → 가명화 · 마스킹 → LLM 증류 지식 색인 | 09-18 | 3 / 3 |
| pixagent-billing | 독립 구독 · 결제 서비스 | 09-16 | 2 / 2 |
| **구 Pixeling** | | | |
| pix | 웹 플랫폼과 Tauri 데스크톱 모노레포 | 2025-12-31 ~ 2026-11-30 | 11,571 / 13,549 |
| ve-native | Pixeling Studio — Rust + Slint 네이티브 영상 편집기 | 04-09 ~ 07-31 | 2,148 / 2,376 |
| pixeling-qna | Notion 스타일 플로팅 QnA 챗봇 | 06-22 ~ 08-26 | 85 / 85 |
| **브라우저 확장과 초기 실험** | | | |
| pixgrok | 캐릭터 캐스팅 → Grok 이미지 · 영상 자동 생성 확장 | 01-11 ~ 05-28 | 113 / 172 |
| pixwhisk | 대본 → 씬 분할 → Whisk 이미지 → 스토리보드 확장 | 02-19 ~ 03-04 | 77 / 79 |
| pixflow | Google Flow 스토리보드 자동화 확장 | 03-05 ~ 05-28 | 112 / 112 |
| pixtok | TikTok 미디어 저장 확장 | 03-11 ~ 04-14 | 3 / 3 |
| pixtagram | Instagram 영상 HD 다운로드 확장 | 04-14 | 1 / 1 |
| finder | 밈 · 영상 검색 웹앱 | 01-13 ~ 01-21 | 35 / 35 |

본인 커밋과 전체가 다른 곳은 함께한 개발자(pix, ve-native), 출발점이 된 다른 개발자의 확장(pixgrok), FilmCraft 원작자들(pixeling-filmcraft), 정리본을 자동으로 올리는 봇(pixeling-kakao-web · pixeling-kakao-data · pixeling)의 커밋입니다. 저장소마다 자세한 설명은 [docs/repositories.md](docs/repositories.md)에 있습니다.

<br>

## 기술 스택

| 영역 | 쓴 것 |
|---|---|
| 데스크톱 | Electron, Tauri, Rust, Slint, Node.js, Windows DPAPI · macOS 키체인, Authenticode 서명, Developer ID 공증 |
| 화면 | React 19, TypeScript, Vite 8, Tailwind CSS v4, Radix UI · shadcn/ui, Apps SDK UI, Expo(React Native) · SwiftUI(`@expo/ui`) |
| 웹 · 서버 | Next.js, pnpm · Turborepo, better-auth, Drizzle, PostgreSQL(Neon), Cloudflare R2, Upstash, Vercel, Python 영상 처리 서버 |
| AI | Codex App Server, Claude Code, Gemini CLI, Grok Build, ACP · JSON-RPC, MCP, Vercel AI Gateway, Gemini, Deepgram, Groq Whisper, ElevenLabs, Typecast |
| 영상 | ffmpeg, CanvasKit(Skia WASM), WebCodecs, Blender 자동화, CapCut 내보내기 |
| 결제 | PortOne V2, 카카오페이, PayPal |
| 품질 · 배포 | node:test, Vitest, Playwright, Biome, GitHub Actions, 서명 카탈로그(ed25519), EAS Update |

<br>

## 일하는 방식

- **AI 코딩 에이전트를 지휘해 만들었습니다.** Claude Code, Codex, Antigravity 같은 에이전트 여러 개를 동시에 돌리며 설계 · 구현 · 검토를 나눠 맡겼고, 무엇을 만들고 언제 내보낼지는 직접 정했습니다. 커밋 기록에 에이전트 이름이 그대로 남아 있습니다.
- **시험이 통과해도 실제 창에서 다시 봅니다.** 화면을 바꾸면 실제 개발 창을 띄워 열린 메뉴, 키보드, Escape, 좁은 창까지 확인합니다. 테스트 파일은 Pixeling Desktop 4,296개, 구 Pixeling 3,979개입니다.
- **작업마다 기록을 남깁니다.** 작업 기록을 Obsidian 볼트에 남겨, 다음 작업과 다른 개발자가 그대로 이어받게 했습니다.
- **사용자의 계정과 데이터를 먼저 지킵니다.** 키는 기기에만, 비밀 값은 화면 밖에, 모르는 설정은 막기 — 이 원칙을 코드와 시험으로 지켰습니다.

<br>

## 코드 열람

코드는 비공개 저장소에 있습니다. 확인이 필요하시면 GitHub로 연락해 주세요. 열람 권한을 드리겠습니다.

<sub>이 저장소의 글과 그림은 모두 저작권이 있으며, 허락 없이 복제 · 배포 · 재사용할 수 없습니다. 자세한 내용은 [LICENSE](LICENSE)를 보세요.</sub>
