## 임철건 · Cheolgun Lim

**원인을 직접 재현하고, 수치로 확인될 때까지 검증하는 풀스택 · 백엔드 · 모바일 앱 개발자입니다.**

React·React Native 클라이언트부터 NestJS·FastAPI 백엔드, PostgreSQL·Redis 튜닝, 배포·복구까지 끝까지 설계하고 검증합니다.
AI가 코드를 빠르게 만드는 시대일수록 **무엇을 안 만들지 고르는 판단**, **계약 경계 설계**, **실측과 자동화 회귀 테스트**에 집중합니다.

[![Portfolio](https://img.shields.io/badge/Portfolio-eouleoul827.github.io-3182F6?style=flat-square&logo=googlechrome&logoColor=white)](https://eouleoul827.github.io)
[![Email](https://img.shields.io/badge/Email-shfurtjdrhd827%40gmail.com-191F28?style=flat-square&logo=gmail&logoColor=white)](mailto:shfurtjdrhd827@gmail.com)
![Cert](https://img.shields.io/badge/자격-정보처리기사%20·%20투자자산운용사-0CA678?style=flat-square)
![Location](https://img.shields.io/badge/Jeonju%2C%20KR-전주대%20스마트미디어학과%20(3.9%2F4.5)-6B7684?style=flat-square)

---

### 대표 프로젝트

#### 01. Fellomo (펠로모) · `Private (비공개 출시 준비)` · 1인 전 계층 설계·구현
외국인 유학생이 자기 모국어로 쓰고 읽는 **7개 언어 자동번역 캠퍼스 커뮤니티**입니다.
React Native(iOS·Android) 앱, NestJS 11 백엔드(`24모듈 · 49엔티티 · 313마이그레이션`), React 어드민 웹과 AWS 배포·비용 통제를 단독 설계·구현했습니다.

<table>
  <tr>
    <td width="24%" align="center">
      <img src="assets/fellomo-home-1117.png" alt="Fellomo 최신 홈 화면" width="180" />
      <br /><sub>최신 홈 · LineIcon 탭바</sub>
    </td>
    <td width="24%" align="center">
      <img src="assets/fellomo-chat-1117.png" alt="Fellomo 7개 언어 실시간 그룹 채팅" width="180" />
      <br /><sub>7개 언어 실시간 채팅</sub>
    </td>
    <td width="52%" valign="top">
      <br />
      <strong>주요 검증 성과 (비공개 · 실사용자 0명 기준 로컬 실측)</strong>
      <ul>
        <li><strong>다중 인스턴스 WS·Redis 안정화</strong>: <code>pubClient/subClient</code> 분리 및 <code>enableReadyCheck: false</code>, HTTP·WS 단일 키 검증 통일, Lua 슬라이딩 윈도우 Rate Limit — <code>534 Jest + 665 앱 테스트</code> · 읽음 확인 <code>30,000건</code> 전달 검증</li>
        <li><strong>10만 건 로컬 실측으로 과설계 배제</strong>: Kafka·샤딩 대신 <code>DomainOutbox + BullMQ</code> 채택 · BullMQ 대기 <code>5,622ms → 6ms (-99.9%)</code> · 피드 COUNT <code>592.7ms → 162.6ms (-72.6%)</code></li>
        <li><strong>복구 리허설 &amp; 비용 통제</strong>: 실제 6개 스키마 DB·Redis 백업 스냅샷 로컬 복원 검증, 비공개 기간 AWS ECS <code>scale-to-zero</code> 및 롤백 매니페스트 구성</li>
      </ul>
      <p><a href="https://eouleoul827.github.io/#projects">→ 인터랙티브 포트폴리오에서 4화면·아키텍처 자세히 보기</a></p>
    </td>
  </tr>
</table>

---

#### 02. [MoodWall (무드월)](https://github.com/eouleoul827/moodwall) · `Public` · 학부 연구생 4인 팀 (2026.10 – 2026.12)
전주대학교 도서관 **대형 LED 전광판(`2046×768`, NovaStar TU15Pro)**과 연동되는 실시간 익명 감정 공유 서비스입니다.
**감정 분석 AI 모델을 제외한 백엔드·DB·React 3앱 핵심 프론트·현장 배포 전반**을 주도했습니다 *(전체 브랜치 비머지 43/60 커밋 · 추가 코드 95%)*.

<table>
  <tr>
    <td width="73%" align="center" valign="top">
      <img src="assets/moodwall-display-real.png" alt="MoodWall 2046x768 LED 전광판 실제 구동 화면" width="100%" />
      <br /><sub>대형 LED 전광판 (<code>/display</code>) — 전주대 실시간 날씨 하늘 · 제이제이 컬러 QR · 7감정 무드 예보</sub>
    </td>
    <td width="27%" align="center" valign="top">
      <img src="assets/moodwall-student-real.png" alt="MoodWall 학생 QR 제출 실제 화면" width="100%" />
      <br /><sub>학생 QR 제출 (<code>/student</code>)</sub>
    </td>
  </tr>
</table>

- **1만 건 스냅샷 조회 93% 단축 (`21.215ms → 1.494ms`)**: 로컬 PostgreSQL 17.8 합성 10,000건 `EXPLAIN ANALYZE` 기반 부분 인덱스(`0003_ambient_order.py`) + 2단계 PK 조회 적용 (`COUNT`·깊은 `OFFSET`의 `O(n)` 한계까지 문서화)
- **4인 팀 계약 경계 & 무중단 운영**: `OpenAPI 3.1 · JSON Schema` 계약 CI(`verify_contracts.py`)로 팀원의 감정 모델 교체(SLM → Gemini → Claude Haiku) 영향을 격리하고, `/display` 오류 비노출·완료 ACK 캐시·비개발자 원클릭 실행기 구축 (`48 pytest` · `16 Vitest` · GitHub Actions CI 통과)

---

### 핵심 문제해결 요약

| # | 프로젝트 | 문제 및 해결 | 검증 결과 |
| :---: | :---: | :--- | :--- |
| **1** | Fellomo | 다중 인스턴스 WebSocket 누락 · Redis 재연결 충돌 · JWT 회전 불일치 해결 | `534 Jest · 665 앱 · 3만 건` |
| **2** | Fellomo | 출시 전 10만 건 로컬 실측으로 Kafka 배제 · DB·큐 병목 규명 · 6스키마 스냅샷 복구 | `큐 5,622ms → 6ms (-99.9%)` |
| **3** | MoodWall | 1만 건 전광판 스냅샷 조회 병목 해소 (부분 인덱스 + 2단계 PK 조회) | `21.2ms → 1.49ms (-93%)` |
| **4** | MoodWall | 4인 팀 OpenAPI 계약 주도 및 교내 저속망·대형 LED 무중단 운영 구조 구축 | `코드 95% · 48 pytest · CI` |

---

### 기술 스택 & 일하는 기준

| 영역 | 주요 기술 |
| :--- | :--- |
| **Backend** | `NestJS 11` · `FastAPI` · `Node.js` · `TypeScript` · `Python` |
| **Client** | `React 19` · `React Native (Expo)` · `TanStack Query` |
| **Data · Realtime · Ops** | `PostgreSQL 17` · `Redis (ioredis·Lua)` · `Socket.IO` · `SSE` · `BullMQ` · `Procrastinate` · `Docker` · `AWS` |

1. **과설계보다 실측 먼저** — 유저 0명 단계에 근거 없는 분산 기술을 붙이지 않고, 10만 건 로컬 실측과 실행 계획으로 단계에 맞는 구조를 선택합니다.
2. **AI 하네스 설계 · 직접 검증** — `AGENTS.md`·가드 훅·계약 CI로 변경 경계를 묶고, 부하 실측과 자동화 회귀 테스트를 통과한 코드만 병합합니다.
3. **현장에서 안 깨지는 경계** — 신분증 원본 미저장(해시), 공개 전광판 오류 비노출, 6스키마 백업 로컬 복원처럼 사고 지점을 출시 전에 먼저 차단합니다.
