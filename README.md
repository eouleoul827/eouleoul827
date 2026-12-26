### 임철건 (Cheolgun Lim)

전주대학교 스마트미디어학과 (2027.02 졸업예정) · 풀스택 · 모바일 앱 개발  
React·React Native 클라이언트부터 NestJS·FastAPI 서버, PostgreSQL·Redis 실시간 처리까지 직접 설계·검증합니다.  
포트폴리오: [eouleoul827.github.io](https://eouleoul827.github.io) · 이메일: shfurtjdrhd827@gmail.com

---

#### 프로젝트

**1. Fellomo (펠로모)** — `1인 개발 · 2026.08– (2027.02 배포 예정)` · [핵심 코드 발췌 (CI 통과) ↗](https://github.com/eouleoul827/fellomo-core-samples)  
한국 대학 외국인 유학생이 자기 모국어로 글을 쓰고 읽는 7개 언어 자동번역 캠퍼스 커뮤니티(NestJS 11, React Native, PostgreSQL, Redis)입니다.

<p>
  <img src="assets/fellomo-home-1227.png" alt="Fellomo 홈 화면" width="175" />
  <img src="assets/fellomo-board-1227.png" alt="Fellomo 자유 게시판" width="175" />
  <img src="assets/fellomo-chat-1227.png" alt="Fellomo 여러 언어로 말하는 그룹 채팅" width="175" />
</p>

- 24개 도메인 모듈 · 50개 엔티티 · 315개 마이그레이션 · 앱 62개 화면(7언어) · 관리자 웹 20페이지 · 백엔드 Jest 534 스펙 + 앱 665 테스트
- 다단계 콘텐츠 모더레이션(0원 로컬 필터 → AI 텍스트·이미지 판정 → Dead Letter 복구), AI 신고 조사(운영자 최종 판단 분리), SSRF/프롬프트 인젝션/Turnstile/App Attest/FORCE RLS/Redis 멱등키/PG 크론 락 등 백엔드 방어 구축
- `Socket.IO` + `@socket.io/redis-adapter` pub/sub 분리(`enableReadyCheck: false`), HTTP·WS JWT `kid` 통일, `rtIndex` 기반 Refresh Token Family Lua 원자화
- 7개 언어 번역 출력 언어 가드(`uz 20/20`)·비용 0원 로컬 추임새 사전·Redis Lua 예산/킬스위치(검수 30% 예약 풀), 국제교류과 담당자 직접 면담 후 재학증명서 학교 인증 전환, 10만 건 로컬 실측(`BullMQ 5,622ms → 6ms`) 및 6스키마 복원 점검

<br />

**2. [MoodWall (무드월)](https://github.com/eouleoul827/moodwall)** — `학부 연구생 4인 팀 · Public · 2026.10–12`  
전주대학교 도서관 대형 LED 전광판(2046×768)에 연동되는 실시간 익명 감정 공유 웹 서비스(FastAPI, React 19, PostgreSQL 17, SSE)입니다.

<p>
  <img src="assets/moodwall-led-photo.jpg" alt="전주대 도서관 MoodWall 실제 대형 LED 현장" width="280" />
  <img src="assets/moodwall-spotlight-real.png" alt="MoodWall 글 등록 시 15초 단독 재생 화면" width="280" />
</p>

- 감정 분석 AI 모델과 3D 배경을 제외한 백엔드·DB·React 3앱 핵심·OpenAPI 계약 CI·LED 현장 배포 담당 (비머지 43/60 커밋, 추가 코드 95%)
- 재학생 제한 vs 가벼운 참여 타협(무인증 + 5분 교체 서명 QR · 유효 10분 고정), 도서관 PC **Docker Compose** 서버화 + `.com` 없는 무료 고정 HTTPS(`Tailscale Funnel`), 비개발자 도서관 직원용 원클릭 실행기 구축
- 합성 1만 건 기준 부분 인덱스 + ID Index Only Scan + 40행 PK 조회로 전광판 스냅샷 조회 `21.215ms → 1.494ms` (-93%)
- 공개 송출(`/display`)·도서관 직원 설정(`/display/setup`) 분리, ViPlex 구형 Chromium 80 호환·2초 compositor 구름 끊김 개선, 백엔드 48 pytest · 프론트 16 Vitest · GitHub Actions CI 통과

---

#### 주요 사용 기술 및 자격

- **Backend**: TypeScript, Node.js, NestJS, Python, FastAPI, WebSocket
- **Client**: React, React Native (Expo), TanStack Query
- **DB · Infra**: PostgreSQL, Redis, Docker, AWS, GitHub Actions
- **Cert**: 정보처리기사(2026.09), 투자자산운용사(2024.06), 컴퓨터활용능력 1급(2022.09)
