<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img alt="이장완 (JangWan Lee) — CTO · Head of R&D · AI Systems Architect" src="./assets/header-light.svg" width="100%">
</picture>

> [!IMPORTANT]
> **Full Portfolio (5대 대표 의사결정 사례 · 아키텍처 도식 · 입사 후 첫 90일 로드맵)**
> 👉 **[https://jangwan.github.io](https://jangwan.github.io)**

---

### Engineering Philosophy

- **설계 · 검증 게이트 우선**: 요구사항·아키텍처·검증 게이트(`PROCEED`, `/api-verify`)를 통과하지 않은 코드는 프로덕션에 올리지 않습니다.
- **오케스트레이션 · 전담 권한 분리**: 사람 조직이든 AI 에이전트 조직이든 역할·권한 분리와 원본 보호 안전장치가 출발점입니다.
- **정량 PoC 기반 의사결정**: 격리 환경에서 비용과 정확도를 실측하며, 이득이 없는 도구는 과감히 보류합니다.

---

### 직접 배포·검증한 라이브 프로젝트 (Vercel 4종)

규칙(`AGENTS.md`, `CLAUDE.md`)을 먼저 세우고 결제·웹 보안 헤더·운영 모니터링까지 직접 끝까지 배포 검증한 프로젝트입니다.

| 프로젝트 | 시니어 검증 포인트 | 링크 |
| :--- | :--- | :--- |
| **IndiePost AI (Product Blog Posting)** | **Toss 빌링키 `AES-256-GCM` 암호화 · 정기결제/환불/연체 유예 · 14개 결제 테이블 · 웹훅 멱등성** 구현 | [Live](https://vs-pa8-04-product-blog-posting.vercel.app) · [Repo](https://github.com/JangWan/vs-pa8-04_product-blog-posting) |
| **Prompt Market** | **11단계 결제 상태 머신 · DB 금액 교차 검증 · 요청별 동적 `nonce` CSP · 이중 RBAC** 구현 | [Live](https://vb-pt2-ch5-prompmarket.vercel.app) · [Repo](https://github.com/JangWan/vb-pt2-ch5-prompmarket) |
| **SuperNext** | **무코드 멀티 DB(Supabase↔Neon) 전환 · PostgreSQL 카탈로그 8종 병렬 진단 대시보드** 구현 | [Live](https://vb-pa8-02-supernext.vercel.app) · [Repo](https://github.com/JangWan/vb-pa8-02-supernext) |
| **Meeting AI** | **AssemblyAI STT → Gemini 2.5 Flash 서버 프록시 · 배포 버전(KST 빌드 타임) 추적** 구현 | [Live](https://vb-ch4-03-meeting-ai.vercel.app) · [Repo](https://github.com/JangWan/vb-ch4-03-meeting-ai) |

---

### Core Focus

- **AI 에이전트 오케스트레이션 · 업무 자동화**: 15역할 AI 에이전트 분리·검증 체계(4개월 변경 505건·문서 540건 표준화, 보안 사고 0건), GCP 자체 호스팅 n8n(43개 워크플로우) & FastAPI/Docker API 표준 플랫폼
- **멀티클라우드 · 폐쇄망 인프라 · 보안**: NCloud·AWS·대기업/공공 폐쇄망 온프레미스(배포 17대·도메인 74개·진단 41항목), ISMS·ISO27001, Kubernetes GPU 스케줄링(Kueue·Volcano·Kubeflow)
- **무중단 결제 아키텍처 · 조직 총괄**: 23년 PG·결제 무중단 이중화, Struts2→Spring Boot 점진적 현대화, 기업부설연구소장(CTO)·개발조직 총괄
