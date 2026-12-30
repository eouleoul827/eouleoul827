### 임철건 (Cheolgun Lim)

**프로덕트 엔지니어** · 전주대학교 스마트미디어학과 (2027.02 졸업 예정)  
현장 조건에 안 맞으면 만들어 둔 구조도 다시 설계하고, 화면 동작부터 서버 장애 방어·AI 자동 검증까지 직접 확인해 고칩니다.  
포트폴리오: [eouleoul827.github.io](https://eouleoul827.github.io) · 이메일: shfurtjdrhd827@gmail.com

---

#### 대표 프로젝트

**1. [Fellomo (펠로모)](https://eouleoul827.github.io/#fellomo)** — `1인 개발 · 2026.08–` · [코드 발췌 ↗](https://github.com/eouleoul827/fellomo-core-samples)  
한국 대학 외국인 유학생과 한국 학생을 위한 7개 언어 자동번역 커뮤니티입니다. 앱·서버·관리자 웹을 단독 개발하고 AWS ECS 운영 배포 및 Google Play 심사 통과까지 마쳤습니다(2027년 개강 시점 공개).

<p>
  <img src="assets/fellomo-home-1227.png" alt="Fellomo 홈 화면" width="175" />
  <img src="assets/fellomo-detail-1229.png" alt="Fellomo 번역 게시글 상세" width="175" />
  <img src="assets/fellomo-group-1229.png" alt="Fellomo 7개 언어 그룹 채팅" width="175" />
</p>

- **현장 확인 인증 피벗**: 전주대 국제교류과 직접 방문으로 입국 후 2달간 외국인등록증 미발급을 확인하고, 신분증 OCR·인증 코드 25,425줄을 폐기해 이메일 + 학교 서류 단일 인증으로 재설계 ([상세 ↗](https://eouleoul827.github.io/#fellomo-auth))
- **비동기 게시글 검수 파이프라인**: Transactional Outbox · 낙관적 락(`revision`) · Redis Lua Circuit Breaker · LLM 예산 선차감(글 검수비 101원 → 18원)으로 유실·수정 경합·비용 폭주 차단, 로컬 부하 테스트 대기 p95 `5.6초 → 6ms` ([상세 ↗](https://eouleoul827.github.io/#fellomo-pipeline))
- **AI 제재 권한 분리 · 독립 2회 검증**: 정답 527건 실험(정상 오탐 76/263) 기반 계정 3일 정지 → 글 1건 임시 가림 축소, AI에 제재 실행 코드 미연결 ([상세 ↗](https://eouleoul827.github.io/#fellomo-ai))
- **AI 협업 · 1인 운영 자동화**: Claude Code·Codex 작성/검토 분리 + 훅·CI 자동 차단, 1인 운영 안전망 구축 ([상세 ↗](https://eouleoul827.github.io/#workflow))

<br />

**2. [MoodWall (무드월)](https://github.com/eouleoul827/moodwall)** — `학부 연구생 4인 팀 · 2026.10–12` · [사례 보기 ↗](https://eouleoul827.github.io/#moodwall)  
전주대학교 도서관 대형 LED 전광판(2046×768 · 8m×3m)에서 학기 중 실제 운영한 실시간 익명 감정 공유 서비스입니다. 백엔드·DB·OpenAPI CI·프론트 최적화와 현장 배포를 담당했습니다.

<p>
  <img src="assets/moodwall-led-photo.jpg" alt="전주대 도서관 MoodWall 실제 대형 LED 현장" width="280" />
  <img src="assets/moodwall-spotlight-real.png" alt="MoodWall 글 등록 시 15초 단독 재생 화면" width="280" />
</p>

- **5분 회전 서명 QR · 공개 HTTPS 배포**: 연구책임자의 교내 한정·인프라 무료 제약을 지키기 위해 학번 인증 대신 5분 교체·10분 만료 겹침 서명 QR로 설득하고, 도서관 PC 1대를 Docker Compose + Tailscale Funnel로 배포해 학교 Wi-Fi·모바일 데이터 구분 없이 참여 가능하게 구성 ([상세 ↗](https://eouleoul827.github.io/#moodwall-qr))
- **실운영 Docker DNS 타임아웃 격리**: 학기 중 검수 24건 중 10건의 4초 타임아웃 실패를 운영 PC 컨테이너 내부 계측(`4.0초·8.5초 실패 → 12.1초`)으로 추적해, 인바운드 터널은 유지한 채 `worker` 컨테이너만 학교 DNS에 직결(`0.14~0.23초`)해 해소 ([상세 ↗](https://eouleoul827.github.io/#moodwall-dns))
- **구형 전광판 렌더링 최적화**: 도서관 전광판 저사양 브라우저 프레임 지연 개선 (`848ms → 188ms`) ([상세 ↗](https://eouleoul827.github.io/#moodwall-led))

---

#### 주요 기술 및 자격

- **Backend**: TypeScript, Node.js, NestJS, Python, FastAPI, WebSocket
- **Client**: React, React Native (Expo)
- **DB · Infra**: PostgreSQL, Redis, Docker, AWS, GitHub Actions
- **AI**: Gemini · Claude API, Cloud Vision, 자동화 워크플로우
- **자격**: 정보처리기사 (2026.09) · 컴퓨터활용능력 1급 (2022.09)
