<p align="center">
  <img src="assets/editorial/cover.webp" width="100%" alt="Pixeling — Say it, and it becomes video. 말하면, 영상이 됩니다. 지금의 Pixeling Desktop 홈 화면">
</p>

# Pixeling 포트폴리오

**Pixeling**은 말로 설명하면 영상이 만들어지는 AI 영상 제작 서비스입니다. 2025년 12월 31일 첫 커밋부터 지금까지 웹 플랫폼, Windows · macOS 데스크톱 앱, 네 AI 회사를 잇는 연결 다리, 영상 렌더 엔진, 폰 앱, 운영 도구까지 저장소 30개를 기획하고 만들고 출시하고 운영했습니다.

- **기간** 2025-12-31 ~ 2026-12-01
- **저장소** 30개 — 코드는 비공개이고, 이 저장소에는 소개와 화면만 있습니다
- **커밋** 본인 29,033개 — 본인이 쓴 AI 코딩 에이전트의 커밋 포함, 함께한 개발자 · 오픈소스 원작자 · 자동화 봇의 커밋 제외
- **공개 릴리스** Pixeling Desktop 173번(1.0.0 → 1.3.6), 구 Pixeling 데스크톱 150번(v0.1.0 → v26.0.62)
- **Pixeling Desktop 규모** 화면 주소 74개 · 도구 25개 · AI 스킬 268개 · AI가 부르는 앱 도구 165개 · 바깥 연결 91곳 · 시험 파일 4,318개
- **플랫폼** Windows, macOS(Apple Silicon · Intel), 웹, iPhone · Android

**차례** — [01 데스크톱](#desktop) · [02 만드는 과정](#making) · [03 상영관](#cinema) · [04 독 · MAXING](#dock-maxing) · [05 AI · 연결](#ai) · [06 조사 · 연구](#research) · [07 구 Pixeling](#old-pixeling) · [08 저장소 · 일하는 방식](#repositories)

**상세 문서** — [Pixeling Desktop 전체 화면 · 기능](docs/desktop.md) · [AI · 스킬 268개 · 앱 도구 165개 · 연결 91곳](docs/ai.md) · [조사 · 연구](docs/research.md) · [구 Pixeling 전체 작업](docs/pix.md) · [저장소 30개 하나씩](docs/repositories.md)

<br>

<p align="center">
  <img src="assets/timeline.png" width="100%" alt="Pixeling 작업 타임라인: 2025년 12월부터 2026년 12월까지 저장소 30개의 기간, 공개 릴리스 323번, 하루 커밋 수">
  <br><sub>1년의 기록. 클립은 저장소마다 첫 커밋부터 마지막 커밋까지, 파형은 하루 커밋 수입니다.</sub>
</p>

<br>

<a name="desktop"></a>
<p align="center"><img src="assets/editorial/ch01.webp" width="100%" alt="01 The desktop studio — Pixeling Desktop"></p>

> 2026-09-08 ~ 지금 · 커밋 13,755개 (본인 13,328) · 공개 릴리스 173번 · Windows, macOS

만들고 싶은 영상을 말로 설명하면 AI가 사용자의 PC 작업 폴더에서 직접 만들고, 결과 영상은 대화 안에서 바로 재생됩니다. OpenAI · Claude · Gemini · Grok을 한 대화 화면에서 쓰고, 채널 규격은 프리셋으로 고정하고, 기획 · 제작 · 편집 · 게시 · 채널 운영까지 앱 하나에서 합니다.

<table>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/screens/home_dark.webp"><img src="assets/screens/home_light.webp" alt="홈"></picture><br><sub><b>홈</b> — 한 줄 요청, 최근 대화, 만드는 과정 보기 4편</sub></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/screens/conv_done_dark.webp"><img src="assets/screens/conv_done_light.webp" alt="완성"></picture><br><sub><b>완성</b> — 쓰인 프리셋 · AI · 목소리 · 영상 모델과 비용 출처</sub></td>
</tr>
<tr>
<td><picture><source media="(prefers-color-scheme: dark)" srcset="assets/screens/easy_dark.webp"><img src="assets/screens/easy_light.webp" alt="기획실"></picture><br><sub><b>기획실</b> — 잘되는 쇼츠 하나로 기획안 3개, 디자인 268개</sub></td>
<td><picture><source media="(prefers-color-scheme: dark)" srcset="assets/screens/three_d_dark.webp"><img src="assets/screens/three_d_light.webp" alt="3D 자동화"></picture><br><sub><b>3D 자동화</b> — AI가 Blender를 조작해 3D 쇼츠와 메이킹 영상</sub></td>
</tr>
<tr>
<td><img src="assets/screens/link_make_light.webp" alt="원테이크"><br><sub><b>원테이크</b> — 링크 하나로 그 영상의 편집 구성을 읽어 제작</sub></td>
<td><img src="assets/screens/song_light.webp" alt="노래형"><br><sub><b>노래형</b> — 원문 · 발음 · 뜻 가사 영상, 5개 언어판</sub></td>
</tr>
<tr>
<td><img src="assets/screens/design_books_light.webp" alt="픽셀링 오피스"><br><sub><b>픽셀링 오피스</b> — 말로 보고서 · 발표 · 표 · 카드뉴스 · 전자책</sub></td>
<td><picture><source media="(prefers-color-scheme: dark)" srcset="assets/screens/studio_dark.webp"><img src="assets/screens/studio_light.webp" alt="픽셀링 스튜디오"></picture><br><sub><b>픽셀링 스튜디오</b> — 타임라인 편집기, AI 편집</sub></td>
</tr>
<tr>
<td><img src="assets/screens/longform_light.webp" alt="유통 자동화"><br><sub><b>유통 자동화</b> — 해외 채널 새 영상을 한국어 · 지정 그림체로</sub></td>
<td><img src="assets/screens/listup_light.webp" alt="리스트업"><br><sub><b>리스트업</b> — YouTube · TikTok · Instagram 공개 영상 수집</sub></td>
</tr>
<tr>
<td><img src="assets/screens/presets_real.webp" alt="프리셋"><br><sub><b>프리셋</b> — 공식 · 공용 · 내 프리셋 156개, 고르면 새 채팅에 규격과 제작 방식이 들어감</sub></td>
<td><img src="assets/screens/discovery_real.webp" alt="디스커버리"><br><sub><b>디스커버리</b> — 트렌딩 쇼츠 · 채널 · 커뮤니티 · 뉴스 · 급상승 검색어(내용은 가림)</sub></td>
</tr>
<tr>
<td><picture><source media="(prefers-color-scheme: dark)" srcset="assets/screens/plugins_dark.webp"><img src="assets/screens/plugins_light.webp" alt="플러그인"></picture><br><sub><b>플러그인 · 스킬</b> — 네 AI가 함께 쓰는 플러그인 마켓</sub></td>
<td><picture><source media="(prefers-color-scheme: dark)" srcset="assets/screens/settings_dark.webp"><img src="assets/screens/settings_light.webp" alt="설정"></picture><br><sub><b>설정 · 한눈에</b> — AI 연결, 저장 공간, 색 조합 12개</sub></td>
</tr>
</table>

<sub>화면은 2026-12-01 현재 디자인을 앱의 시험용 가짜 데이터로 띄워 찍었습니다. 프리셋 · 예약 · 디스커버리 · 오퍼레이션 네 화면은 로그인한 실제 개발 창(색 조합 '하늘')에서 찍었고, 남의 썸네일 · 채널 이름 · 글 제목은 흐리게 가렸습니다. 화면 40가지 전부는 <a href="docs/desktop.md">docs/desktop.md</a>에 있습니다.</sub>

### 화면과 기능

| 묶음 | 화면 |
|---|---|
| 만들기 | 대화로 제작, 프리셋, 기획실, 원테이크, 노래형, 인별 사진형, 3D 자동화, 유통 자동화, 짜집기 자동화, 썸네일 편집기, 픽셀링 오피스(문서 · 발표 · 표 · PDF 도구 16개 · 회의록 · 화이트보드 · 전자책), 픽셀링 스튜디오, SNS 이미지 만들기, 제휴 콘텐츠, 예약, 프로젝트 자동화 |
| 결과 · 자료 | 결과물, 클라우드(협업 공간 포함), 다운로드 자료, 메모리 |
| 찾기 | 리스트업, 디스커버리, NexLev 검색, 명령 메뉴(`Ctrl+K`) |
| 운영 | 현황(위젯 10개), 오퍼레이션, YouTube 게시, SNS 게시, Instagram 자동화 DM |
| 배우기 | 픽셀러닝(강의 보기와 강의 근거 질문), 전자책 작업실, 카톡 정리, 가이드 북 |
| 대화와 AI | 네 AI 한 화면, 여러 계정 · 창마다 다른 계정, API 키 금고, 음성 채팅 · 받아쓰기 · TTS, 컴퓨터 사용, 보조 AI, 곁가지 대화, 오른쪽 · 아래 패널 13종(파일 · 브라우저 · 터미널 · 바뀐 파일 · 계획 · 출처 · 결과물 · 프리셋 편집 등), 플러그인 · 스킬, 만드는 과정 보기 |
| 플랫폼 | 서명된 패치 업데이트, 폰 앱 연결, 작은 창 · 빠른 대화 창 · 작업 관리자, 설정 22개 절, 운영 기록 · 진단 보고, 고객지원, Pixeling 계정 · 구독 |

화면마다 하는 일과 상태(출시 · 운영진 시험 · 개발 중)는 [docs/desktop.md](docs/desktop.md)에 하나씩 적었습니다.

<br>

<a name="making"></a>
<p align="center"><img src="assets/editorial/ch02.webp" width="100%" alt="02 Watch it being made — 만드는 과정 4편"></p>

앱 홈의 **만드는 과정 보기**에 들어 있는 네 편입니다. 실제로 만든 영상의 제작 기록(부탁 → 프리셋 읽기 → 대본 · 장면 나누기 → 목소리 → 그림 · 영상 생성 → 렌더 · 검사 → 완성)을 AI 호출 없이 처음부터 다시 재생합니다. 아래는 2026-12-01 현재 디자인에서 '설명 없이 보기'로 끝까지 재생한 화면입니다(1.25배속).

<p align="center">
  <img src="assets/making/yadam.webp" width="100%" alt="쌀 한 되의 거짓말 — (롱폼) 조선 야담 프리셋으로 2분 52초 영상을 만든 과정">
  <br><sub><b>그림 2</b> 「쌀 한 되의 거짓말」 · (롱폼) 조선 야담 · 2분 52초 · 1920×1080<br>부탁 “조선 야담 프리셋으로 ‘쌀 한 되의 거짓말’ 이야기 만들어 줘” → 대본을 장면 10개로 → Typecast 목소리 → 장면마다 그림을 그리고 kie.ai(Grok)로 움직임 → 프리셋으로 렌더 · 검사</sub>
</p>

<table>
<tr>
<td width="33%" valign="top"><img src="assets/making/chalkak.webp" alt="찰칵형 쇼츠를 만든 과정"><br><sub><b>그림 3</b> 「라이더를 불러 세운 군인의 뜻밖의 환영」 · 찰칵형(쇼츠) · 11초 · 1080×1920<br>제목 두 줄과 강조 문구 → ‘찰칵’ 순간에 강조 문구 → 바깥 API 없이 이 PC에서 렌더 · 검사</sub></td>
<td width="33%" valign="top"><img src="assets/making/geo.webp" alt="GeoGlobeTales 쇼츠를 만든 과정"><br><sub><b>그림 4</b> 「트리스탄다쿠냐, 어쩌다 여기까지 왔을까요?」 · GeoGlobeTales 채널(쇼츠) · 1분 9초<br>대본을 한 줄 자막으로 → Typecast ‘준기’ 목소리 → 지도와 인물을 움직여 렌더</sub></td>
<td width="33%" valign="top"><img src="assets/making/movie.webp" alt="영화 TTS+대사 쇼츠를 만든 과정"><br><sub><b>그림 5</b> 「가짜 왕이 외친 진짜 왕의 한마디」 · 영화 tts+대사(쇼츠) · 33초<br>영화 원본에서 구간 고르기 → 해설 목소리와 원래 대사 엮기 → 그래픽 카드로 60fps 굽기</sub></td>
</tr>
</table>

<sub>프리셋 하나가 화면 규격 · 장면 짜임 · 목소리 · 자막 모양을 정해 두고, AI는 이야기만 채웁니다. 같은 프리셋에 주제만 바꾸면 같은 짜임의 다음 편이 나옵니다.</sub>

<br>

### 실제 제작 녹화 — 2026년 10월 판

데스크톱 랜딩(pixeling.io/desktop)에 쓴 실제 앱 녹화입니다. 재생이 아니라 실제로 AI를 돌려 만든 순간이고, 화면은 그때의 디자인(색 조합 '모래')입니다.

<p align="center">
  <img src="assets/landing/story_chat.webp" width="100%" alt="말 한 줄로 뉴욕 배경 3분 영화를 만드는 실제 대화">
  <br><sub><b>그림 6</b> 「움직이는 롱폼 영상 만들어줘, 배경은 뉴욕으로, 이 여성분으로」 — AI가 영상 · 음성 서비스 문서를 직접 읽고, 장면을 만들고, 3분 1080p 영화 「THROUGH HER EYES」를 내레이션판 · 음악판 · 한국어 자막까지 완성(1.5배속)</sub>
</p>

<table>
<tr>
<td width="50%" valign="top"><img src="assets/landing/story_editor.webp" alt="편집기에서 고치기"><br><sub><b>그림 7</b> 완성 영상을 편집기 타임라인에서 그대로 열어 고치기</sub></td>
<td width="50%" valign="top"><img src="assets/landing/story_presets.webp" alt="프리셋으로 시작"><br><sub><b>그림 8</b> 프리셋 「(롱폼) 조선 야담 2」를 붙여 한 줄로 시작</sub></td>
</tr>
<tr>
<td colspan="2" valign="top"><img src="assets/landing/shelf_publish.webp" alt="YouTube 업로드 예약"><br><sub><b>그림 9</b> YouTube 업로드 예약 — 제목 · 설명 · 해시태그를 AI가 영상을 보고 써 주고, 공개 시각을 고르기</sub></td>
</tr>
</table>

<table>
<tr>
<td width="20%" valign="top"><img src="assets/landing/shelf_presets.webp" alt="프리셋"><br><sub>프리셋</sub></td>
<td width="20%" valign="top"><img src="assets/landing/shelf_outputs.webp" alt="결과물"><br><sub>결과물</sub></td>
<td width="20%" valign="top"><img src="assets/landing/shelf_discovery.webp" alt="디스커버리"><br><sub>디스커버리</sub></td>
<td width="20%" valign="top"><img src="assets/landing/shelf_operation.webp" alt="오퍼레이션"><br><sub>오퍼레이션</sub></td>
<td width="20%" valign="top"><img src="assets/landing/shelf_office.webp" alt="픽셀링 오피스"><br><sub>픽셀링 오피스</sub></td>
</tr>
</table>

<br>

<a name="cinema"></a>
<p align="center"><img src="assets/editorial/ch03.webp" width="100%" alt="03 Now showing — 상영관"></p>

Pixeling으로 만든 영상의 앞부분입니다(소리 없이 반복).

<table>
<tr>
<td width="50%" valign="top"><img src="assets/results/yadam.webp" alt="쌀 한 되의 거짓말"><br><sub><b>그림 10</b> 「쌀 한 되의 거짓말」 · (롱폼) 조선 야담 · 2분 52초 · 1920×1080</sub></td>
<td width="50%" valign="top"><img src="assets/results/yadam2.webp" alt="귀신이 같은 외상값"><br><sub><b>그림 11</b> 「귀신이 같은 외상값」 · (롱폼) 조선 야담 2 · 2분 57초 · 1920×1080 · 31컷</sub></td>
</tr>
<tr>
<td valign="top"><img src="assets/results/film.webp" alt="THROUGH HER EYES — 뉴욕 여행 영화"><br><sub><b>그림 12</b> 「THROUGH HER EYES」 · 뉴욕 여행 영화 3분 · 1080p · 한국어 내레이션 · 음악 · 자막</sub></td>
<td valign="top"><img src="assets/results/the_gap.webp" alt="틈 — 아홉째 장면"><br><sub><b>그림 13</b> 「틈(THE GAP)」 아홉째 장면 · 3분 영화 중 12초 · 장면 영상과 목소리를 Seedance 2.5로 함께 생성</sub></td>
</tr>
</table>

<table>
<tr>
<td width="25%" valign="top"><img src="assets/results/coffee.webp" alt="커피 머신한테 성질내면 생기는 일"><br><sub><b>그림 14</b> 3D 캐릭터 쇼츠 · 30초</sub></td>
<td width="25%" valign="top"><img src="assets/results/chalkak.webp" alt="찰칵형 쇼츠"><br><sub><b>그림 15</b> 찰칵형 쇼츠 · 11초</sub></td>
<td width="25%" valign="top"><img src="assets/results/geo.webp" alt="GeoGlobeTales 쇼츠"><br><sub><b>그림 16</b> 지도 이야기 쇼츠 · 1분 9초</sub></td>
<td width="25%" valign="top"><img src="assets/results/movie.webp" alt="영화 해설 쇼츠"><br><sub><b>그림 17</b> 영화 해설 쇼츠 · 33초</sub></td>
</tr>
</table>

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/brand/pixie_faces_dark.webp"><img src="assets/brand/pixie_faces_light.webp" width="100%" alt="마스코트 픽시의 표정 — 반가워요, 아야!, 그만 눌러요, 흑흑"></picture>
  <sub>마스코트 <b>픽시</b>. 홈 화면의 픽시를 누를 때마다 표정이 바뀌고, 한동안 두면 다시 웃습니다.</sub>
</p>

<br>

<a name="dock-maxing"></a>
<p align="center"><img src="assets/editorial/ch04.webp" width="100%" alt="04 Live view & MAXING — 개발 중인 두 기능"></p>

두 기능 모두 개발 창 · 테스트판에서만 열려 있고 정식판에는 아직 내놓지 않았습니다.

<table>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/screens/dock_side6_dark.webp"><img src="assets/screens/dock_side6_light.webp" alt="라이브 뷰 독"></picture><br><sub><b>라이브 뷰 독</b> — 여러 대화와 보조 AI의 브라우저 · 창 · 터미널이 카드로 실시간으로</sub></td>
<td width="50%"><img src="assets/screens/mx_cs14_light.webp" alt="MAXING 제작 기록"><br><sub><b>MAXING</b> — 회사가 다른 유료 AI 넷이 역할을 나눠 맡는 제작 기록(시험 데이터)</sub></td>
</tr>
</table>

- **라이브 뷰 독**은 AI가 일하는 모습을 대화를 떠나지 않고 보는 오른쪽 패널입니다. 원천 13종을 호스트의 보기 중개자가 한 스트림으로 나눠 쓰고, 보이는 만큼만 찍으며(초점 5Hz · 타일 2Hz), 민감한 창은 프레임을 넘기기 전에 가립니다. 카드에 들어가서 말하기, 여러 대화에 한꺼번에 보내기, 결과 모으기, 되감기, 작업 녹화까지 있습니다. 측정 항목 129개짜리 벤치 도구를 함께 만들었습니다.
- **MAXING 모드**는 서로 다른 회사의 유료 AI 둘 이상이 기획 · 대본 · 콘티를 나눠 맡고 서로 검토하는 제작 모드입니다. 지금은 기획부터 길이 어림(00–04단계)까지 실제 AI로 돌고, 촬영분 생성부터 납품(05–10단계)은 연결하는 중입니다. 매 유료 호출 전 재확인, 남은 단계의 최악 비용 계산, 영수증으로 같은 조각을 두 번 사지 않기, 사람만 올릴 수 있는 지출 상한을 먼저 만들었습니다. 설계 원문 17편, 확인 카드 34종.

자세한 내용은 [docs/desktop.md](docs/desktop.md#라이브-뷰-독-개발-중)에 있습니다.

<br>

<a name="ai"></a>
<p align="center"><img src="assets/editorial/ch05.webp" width="100%" alt="05 Four AIs, one screen — AI · 스킬 · 연결"></p>

### 숫자로 보는 AI 연결

| 무엇 | 수 | 내용 |
|---|---:|---|
| AI | 4곳 | OpenAI(Codex App Server), Claude · Gemini · Grok(직접 만든 연결 다리) |
| 플러그인 | 16개 | 디자인, 개발, 성장, 자비스(앱 · 컴퓨터 조작), 오피스, 전문 분야, 생산성, UI 디자인, 영상, 글쓰기 등 — 네 AI가 같은 플러그인을 씁니다 |
| AI 스킬 | 268개 | 쇼츠 기획, 자막 다듬기, 썸네일, 채널 성장, 문서 · 표 · 발표, 번역 · 교정, 코드 검토, 금융 · 연구 등 |
| 앱 도구(MCP) | 165개 | 결과물 · 프리셋 · 에디터, 앱 조작, 오피스 디자인, 스튜디오 편집, Blender, 컴퓨터 사용, YouTube 게시, Pixeling 계정 |
| 바깥 연결 | 91곳 | 생성 AI · 목소리 · 받아쓰기, YouTube · Instagram · Threads, 스톡 · 뉴스 · 커뮤니티 자료원, 3D 자산, 결제 · 메일 · 인프라 |

전체 목록은 [docs/ai.md](docs/ai.md)에 하나도 빼지 않고 적었습니다.

### 구조

<p align="center"><img src="assets/architecture.png" width="100%" alt="Pixeling Desktop 구조도"></p>

### 풀어낸 문제

- **네 AI를 한 화면에.** Claude Code · Gemini CLI · Grok Build 같은 공식 CLI를 Codex App Server와 같은 JSON-RPC 모양으로 바꾸는 연결 다리 3종을 따로 만들었습니다. 그래서 대화 화면, 승인 카드, 대화 목록, 플러그인 16개와 앱 도구 165개를 네 AI가 함께 씁니다. 다리는 공식 실행 파일을 고치지 않고 자식 프로세스로 띄우며, 로그인과 키는 각 회사의 공식 방식 그대로 씁니다.
- **계정과 키는 그 PC에만.** AI 계정 로그인 정보와 API 키는 Windows DPAPI · macOS 키체인 금고에만 두고 서버로 보내지 않습니다. 토큰 원문은 화면(renderer)에 오지 않고, 다른 AI가 부르는 셸 명령은 Codex 샌드박스에 가둬 대화의 작업 폴더 안에서만 돕니다.
- **늘 똑같이 나오는 렌더.** 프리셋 렌더 엔진은 `frame = render(project, t)` 순수 함수 하나로 미리보기 · 출력 · AI 확인 프레임을 같은 Skia(CanvasKit WASM)로 그립니다. 폰트는 sha256으로 고정해 Windows와 macOS에서 픽셀이 같고, 한글은 띄어쓰기 기준 줄바꿈을 직접 구현했습니다. 검증 오류는 AI가 바로 고칠 수 있게 JSON 경로와 문장으로 돌려줍니다.
- **AI가 일하는 모습을 실시간으로.** 독의 보기 중개자는 같은 원천을 여러 창이 볼 때 실제 스트림을 하나로 나눠 쓰고, 보이는 등급(칩 · 줄 · 타일 · 초점)만큼만 찍습니다. 플레이어를 별도 출처 · Worker로 띄워 플레이어가 죽어도 대화는 살아 있게 했습니다.
- **유료 AI 여럿을 돈 사고 없이.** MAXING은 유료 호출마다 의도 → 송신 → 결과를 장부에 적고 받은 답을 영수증 파일로 따로 남겨, 앱이 꺼지거나 저장이 실패해도 같은 조각을 두 번 사지 않습니다.
- **가벼운 업데이트, 한 번의 릴리스.** ed25519로 서명한 카탈로그와 파일별 sha256 매니페스트로 바뀐 파일만 받습니다. Windows 연속 12번 업데이트의 중앙값은 3.4 MB로, 설치 파일(468.7 MB)의 0.7%였습니다(2026-09-23 측정). 태그 하나를 올리면 CI가 검증, macOS 두 판 빌드 · 서명 · 공증, Windows 서명 빌드까지 같은 릴리스로 게시합니다. 출시 첫 주에는 7일 동안 105번을 내보냈습니다.
- **모르는 설정은 막기.** 앱이 사용자 프로필에 쓰는 파일(훅, MCP 등록, 프리셋 연결)은 정확한 모양으로만 알아보고, 알 수 없으면 보내기를 막습니다. 모양을 바꿀 때는 이전 릴리스에서 올라오는 업그레이드 시험을 함께 둡니다. 한 번의 업데이트 사고에서 얻은 규칙입니다.
- **빠른 화면.** 직접 만든 화면(React 19 + Vite)은 메뉴 이동 27~37 ms, 첫 글자 표시 0.30초, Codex App Server 기동 140 ms였습니다(2026-09-23 측정).

<br>

<a name="research"></a>
<p align="center"><img src="assets/editorial/ch06.webp" width="100%" alt="06 What I studied — 조사 · 연구"></p>

만들기 전에 먼저 뜯어보고 쟀습니다. AI 앱들이 대화 · 작업 기록 · 메모리 · 멀티 에이전트 · 컴퓨터 사용 · 권한을 어떻게 다루는지 직접 자료를 뽑고 조사해, 주제별 보고서와 검증 기록으로 남겼습니다(2026-10-26 ~ 11-26). 조사 원문은 다른 회사 제품의 정보를 담고 있어 공개하지 않고, 주제와 규모, 그리고 어느 기능의 설계로 이어졌는지만 적습니다.

- **조사 노트 볼트(Obsidian)** 파일 5,385개 · 노트 1,356개, 18주제 총정리
- **보관 묶음** 14갈래 · ZIP 40개(최신판 33개) · 파일 4,392개 · 573 MB, 묶음마다 SHA-256 보관 목록

| 주제 | 무엇을 조사했나 | 이어진 곳 |
|---|---|---|
| 에이전트 작업 화면 | 채팅 화면 · 작업 타임라인, 대화 안 웹 작업 미리보기(카드 · 도킹 · 플로팅 · 소유권 · 중단 · 복구) | 대화의 작업 기록 카드, 라이브 뷰 독 |
| 제어권 오버레이 | AI와 사람이 화면 제어를 주고받을 때의 표시와 전환 | 컴퓨터 사용의 화면 위 표시 · 넘겨받기 |
| 입력 · 그림 도구 UX | 스케치(펜 · 글 · 도형 · 필압 · 되돌리기), 그림 편집 · 그림 뷰어, 답변 액션 · 대화 메뉴 | 입력창 스케치, 그림 크게 보기, 대화 제목 메뉴 |
| 예약 · 자동화 | 예약 의도 · 시각 · 반복 · 하트비트 · 권한 · 스킬 연결 · 오류 | 예약 화면, 채팅방 예약 · 자동 이어가기 |
| 16 GB PC 최적화 | 렌더링 · 상태 · 에이전트 부하 · 자원 관리 · 합성 측정, 개선 후보 P01–P14 · S01–S10 | 저사양 PC 성능 개선 묶음 |
| 에이전트 메모리 3종 | 세 회사의 메모리 체계(추출 · 통합 · 검색 · 정정 · 망각 · 꿈꾸기 · 장기 메모리 · 압축) | 작업 메모리 화면, 독 설계의 기억 층 |
| 멀티 에이전트 | 모델 자동 배정 · 하위 에이전트 생성 · 메시지 · 대기 · 슬롯 · 중단 · 복구 | 보조 AI, MAXING 역할 배정 |
| 컴퓨터 사용 · 브라우저 | 컴퓨터 액션 · 브라우저 동작 28종 · 권한 · 인증 · 인계 · 취소 · 복구 · 다시 보기, 수용 시험 40개 · 상태 기계 | 컴퓨터 사용 도구 23개 |
| 대량 영상 다운로드 | 실제 176개 URL 성공 스크립트 분석(yt-dlp · FFmpeg · 작업자 5 · 포맷 대체 · 검증), 수용 시험 25개 | 리스트업 · 링크 받기 모듈 |
| 스킬 · 플러그인 | 스킬 원문 1,138개, 공식 스킬 · 플러그인 · 도구 정의, 수용 시험 24개 | 플러그인 16개 · 스킬 268개 |
| 에이전트 알고리즘 | 계획 · 검증 · 문맥 관리 등 고급 알고리즘 정리 | MAXING 설계, 독 · 보조 AI |
| 대화 목록 · 기록 로딩 | 긴 대화 목록과 기록을 빠르게 읽는 방법 | 독의 마지막 턴 읽기, 사이드바 로딩 |
| AI 권한과 '모두 허용' | 세 제품의 권한 단계 · 자동 승인 범위 비교 | 권한 프로필, MAXING '모두 허용'의 경계 |
| 업무형 에이전트 | 업무 기능 · 컴퓨터 사용 · 설치 스킬 · 도구 정의 | 픽셀링 오피스, 컴퓨터 사용 |
| 생성 영상 · 복합 제작 | 생성 영상 플랫폼의 큐 · 에셋 · 협업 · 복구, 협업 · 영상 · 사무 복합 제작 | MAXING 복합 제작 설계, 3D 시네마 연결 |
| CLI 에이전트 | Gemini · Grok CLI의 동작 · MCP 연결 · 복구 | Gemini · Grok 연결 다리 |
| Pixeling 대 기준 앱 대조 | UI · 플랫폼 감사, 깊이 장부 167항목, 차이 목록(10-27 ~ 10-30) | 1.0대 기능 따라잡기 |

자세한 내용은 [docs/research.md](docs/research.md)에 있습니다.

<br>

<a name="old-pixeling"></a>
<p align="center"><img src="assets/editorial/ch07.webp" width="100%" alt="07 Where it started — 구 Pixeling"></p>

> 2025-12-31 ~ 2026-11-30 · 커밋 13,549개 (본인 11,571, 공동 개발자와 함께) · Tauri 데스크톱 릴리스 150번 · app.pixeling.io

Pixeling의 첫 제품입니다. pnpm · Turborepo 모노레포 하나에 웹 앱, API 존, 관리자, 커뮤니티, 결제, 학습 플랫폼, Tauri 데스크톱 앱까지 담았습니다. 2026년 8월 기준으로 HTTP API 라우트 파일 717개, Vercel 프로젝트 17개로 운영했습니다.

- **영상 제작 파이프라인** — 원테이크(유튜브 링크 · 영상으로 쇼츠 일괄 제작), 롱투숏 1(긴 영상에서 하이라이트 추출), 롱투숏 2(스토리 재배열), TC(텍스트 창작형), 노래형, 먹구리형, 랭킹형, 영화 · 드라마 쇼츠, 프리미엄 롱폼. 다국어 댓글과 메타, 편집 프리뷰 스튜디오, CapCut 내보내기, Claude · MCP 커넥터, 출고 전 자동 검수(얼굴 대조와 삽화 대체).
- **커뮤니티와 커머스** — 픽셀광장(리치 에디터, 팔로우, 알림, 라이브 채팅 수다방), 수익인증 게시판, 픽셀마켓(스토어 4개와 1:1 큐레이팅, PortOne V2 · 카카오페이 · PayPal 결제와 월 정산, 판매자 온보딩과 검수), 다운로드 자료실.
- **학습과 지원** — Pixeling Academy(비디오 학습 플랫폼, 강의 질문에 답하는 RAG 워커), 통합 AI 챗봇, 피드백 로드맵(공개 피드백 2,687건 관리)과 문의를 모으는 운영 확장, 카톡 정리 공개 페이지.
- **백엔드와 운영** — 공용 서버 패키지(세션 인증, 레이트리밋, 기능 플래그, 과금 엔진, AI 게이트웨이, R2, STT · TTS), Python 영상 처리 서버, Cloudflare STT 프록시, 픽셀시트(영상 링크 수집 미니시트와 Chrome 확장), 보안 감사, 외부 API와 키 관리 인벤토리.
- **Tauri 데스크톱** — Windows · macOS · Linux 서명 빌드, `latest.json` 자동 업데이트와 단계별 공개 승격, 사용자마다 다르게 도는 문제를 잡는 런타임 정합성 진단.

같은 시기에 만든 **Pixeling Studio**(Rust + Slint 네이티브 영상 편집기, 커밋 2,376개)와 **QnA 챗봇**(Notion 스타일 플로팅 챗봇)도 이 시기의 작업입니다. 전체 목록은 [docs/pix.md](docs/pix.md)에 있습니다.

### 브라우저 확장과 초기 실험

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

<a name="repositories"></a>
<p align="center"><img src="assets/editorial/ch08.webp" width="100%" alt="08 Thirty repositories — 저장소 30개 · 기술 · 일하는 방식"></p>

### 저장소 30개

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

### 기술 스택

| 영역 | 쓴 것 |
|---|---|
| 데스크톱 | Electron, Tauri, Rust, Slint, Node.js, Windows DPAPI · macOS 키체인, Authenticode 서명, Developer ID 공증 |
| 화면 | React 19, TypeScript, Vite 8, Tailwind CSS v4, Radix UI · shadcn/ui, Apps SDK UI, Expo(React Native) · SwiftUI(`@expo/ui`) |
| 웹 · 서버 | Next.js, pnpm · Turborepo, better-auth, Drizzle, PostgreSQL(Neon), Cloudflare R2, Upstash, Vercel, Python 영상 처리 서버 |
| AI | Codex App Server, Claude Code, Gemini CLI, Grok Build, ACP · JSON-RPC, MCP, Vercel AI Gateway, Gemini, Deepgram, Groq Whisper, ElevenLabs, Typecast |
| 영상 | ffmpeg, CanvasKit(Skia WASM), WebCodecs, Blender 자동화, Roblox Studio, CapCut 내보내기 |
| 결제 | PortOne V2, 카카오페이, PayPal |
| 품질 · 배포 | node:test, Vitest, Playwright, Biome, GitHub Actions, 서명 카탈로그(ed25519), EAS Update |

### 일하는 방식

- **AI 코딩 에이전트를 지휘해 만들었습니다.** Claude Code, Codex, Antigravity 같은 에이전트 여러 개를 동시에 돌리며 설계 · 구현 · 검토를 나눠 맡겼고, 한 모델이 만든 것은 다른 모델이 따로 확인하게 했습니다. 무엇을 만들고 언제 내보낼지는 직접 정했습니다. 커밋 기록에 에이전트 이름이 그대로 남아 있습니다.
- **시험이 통과해도 실제 창에서 다시 봅니다.** 화면을 바꾸면 실제 개발 창을 띄워 열린 메뉴, 키보드, Escape, 좁은 창까지 확인합니다. 테스트 파일은 Pixeling Desktop 4,318개, 구 Pixeling 3,979개입니다.
- **작업마다 기록을 남깁니다.** 작업 기록을 Obsidian 볼트에 남겨, 다음 작업과 다른 개발자가 그대로 이어받게 했습니다.
- **사용자의 계정과 데이터를 먼저 지킵니다.** 키는 기기에만, 비밀 값은 화면 밖에, 모르는 설정은 막기 — 이 원칙을 코드와 시험으로 지켰습니다.

### 코드 열람

코드는 비공개 저장소에 있습니다. 확인이 필요하시면 GitHub로 연락해 주세요. 열람 권한을 드리겠습니다.

<sub>이 저장소의 글과 그림은 모두 저작권이 있으며, 허락 없이 복제 · 배포 · 재사용할 수 없습니다. 자세한 내용은 [LICENSE](LICENSE)를 보세요.</sub>
