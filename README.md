<div align="center">


# TeacherHub
> 🏆 **2026 AI 상상챌린지 우수상**
>
> 전체 참가자 1,041명 가운데 72명(20팀)이 본선에 진출했고, 티처허브(4팀)는 **본선 20팀 중 3위**를 기록했습니다.

### 선생님을 위한 든든한 AI 업무 파트너
<img width="5760" height="3240" alt="표지" src="https://github.com/user-attachments/assets/f0551afa-bbcc-4f96-b41c-531c6f6830a7" />


**학부모 문의는 안전하게 전달하고, 교사는 판단과 답변에 집중할 수 있도록.**

TeacherHub는 학부모 문의의 개인정보를 보호하고 위험 표현을 분석하여<br/>
교사가 민원 강도에 맞게 안전하게 대응하도록 돕는 AI 기반 교사 지원 서비스입니다.

<br/>

<img src="https://img.shields.io/badge/Java-17-007396?style=flat-square&logo=openjdk&logoColor=white" alt="Java 17" />
<img src="https://img.shields.io/badge/Spring%20Boot-4.1-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot 4.1" />
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
<img src="https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white" alt="Flyway" />
<img src="https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white" alt="Gradle" />
<img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT" />

<br/><br/>

[Service](https://www.teacherhub.co.kr) · [API Docs](http://localhost:8080/swagger-ui/index.html)

</div>

<br/>

## 01. About TeacherHub

### AI가 대신 판단하는 서비스가 아니라, 교사의 판단을 돕는 서비스

학부모 문의는 교사에게 높은 감정적·업무적 부담을 줄 수 있습니다. 특히 개인정보가 포함된 메시지나 위협, 모욕, 부당 요구가 섞인 문의는 내용을 파악하고 적절한 답변을 준비하는 과정 자체가 부담이 됩니다.

TeacherHub는 문의 접수부터 분석, 답변, 관리자 협업까지 하나의 흐름으로 연결합니다. 명확한 규칙은 서버가 결정론적으로 처리하고, 문맥 해석이 필요한 부분에만 LLM을 보조적으로 사용합니다. 중요한 위험 판단과 안전 잠금 해제에는 교사와 관리자의 검토 절차를 둡니다.

<br/>

<div align="center">

| PROTECT | ANALYZE | SUPPORT | REVIEW |
|:---:|:---:|:---:|:---:|
| 🔐 | 🛡️ | ✍️ | 👥 |
| **개인정보 보호** | **위험 표현 분석** | **교사 답변 지원** | **사람의 최종 검토** |
| AI 호출 전<br/>민감정보 마스킹 | Rule과 LLM을 결합한<br/>4단계 위험 분류 | 완충 요약·답변 초안·<br/>대응 가이드 제공 | 교사 재검토와<br/>관리자 승인·공유 |

</div>

<br/>

## 02. Key Features

### 01 — 학부모 문의 및 대화 관리

**문의 작성부터 답변 이후의 추가 대화까지 하나의 민원 흐름으로 관리합니다.**

- 학부모 문의 작성, 수정, 임시저장 및 전송
- 교사별 문의 목록, 상세 내용과 처리 상태 조회
- 교사 답변 이후 학부모 추가 문의와 문의 종료
- 메시지 버전 검사와 교사 답변 멱등성 키를 통한 중복 처리 방지
- 일정 기간 응답이 없는 답변 완료 민원의 자동 종료

민원은 `DRAFT → OPEN → ANSWERED → CLOSED` 상태로 관리되며, 현재 답변 차례를 별도로 기록해 학부모와 교사의 대화 순서를 보호합니다.

<br/>

### 02 — 개인정보 마스킹 및 하이브리드 위험 분석

**민원 원문을 외부 AI에 직접 전달하지 않습니다.**

전화번호, 이메일, 주민등록번호와 민원에 연결된 학생·교사 정보를 먼저 마스킹한 뒤, 규칙 기반 탐지와 LLM 분석 결과를 병합합니다. 같은 위험 태그가 여러 경로에서 감지되어도 중복 점수를 부여하지 않으며, 최종 점수와 등급은 서버 정책으로 계산합니다.

| 위험 단계 | 점수 | 대응 정책 |
|:---:|:---:|---|
| `LOW` | 0–20 | 일반 문의 응대, AI 답변 초안 제공 |
| `MEDIUM` | 21–50 | 완충 요약과 위험 안내, AI 답변 초안 제공 |
| `HIGH` | 51–80 | 생성형 초안 제한, 검증된 공식 템플릿 제공 |
| `EMERGENCY` | 81–100 | 답변 작성 차단, 관리자 검토와 안전 절차 연결 |

<br/>

### 03 — 교사 대응 지원

**교사가 감정적 표현보다 문의의 핵심 내용과 대응 근거에 집중하도록 돕습니다.**

- 위험도가 높은 학부모 메시지의 감정 완충 요약
- Low·Medium 단계의 AI 답변 초안 생성
- High 단계의 제한형 공식 답변 템플릿
- 위험 요소, 판정 근거와 1–7점 교사 검토 기능
- 법령 인용 근거가 불충분한 AI 초안에 대한 경고
- 관리자 공유용 중재 패키지 생성

AI가 생성한 내용은 바로 전송되지 않습니다. 교사가 검토하고 수정한 최종 답변만 학부모에게 전달됩니다.

<br/>

### 04 — 관리자 협업과 감사 이력

**영향이 큰 판단은 한 사람이나 한 번의 AI 응답에만 의존하지 않습니다.**

- Emergency 위험도 하향 시 관리자 승인 요청
- 관리자 공유, 검토 메시지와 처리 상태 관리
- 안전 잠금 유지·해제와 승인·거부 기록
- 민원 상태 변경, 원문 열람, AI 사용과 정책 차단 이벤트 기록
- 저장된 상태와 감사 이벤트의 누락 여부 확인

<br/>

## 03. Safety by Design

TeacherHub 백엔드는 생성형 AI의 편의성보다 개인정보 보호와 안전한 실패를 우선합니다.

| 원칙 | 적용 방식 |
|---|---|
| **Privacy First** | 원문을 마스킹한 뒤 외부 AI 경계로 전달하고, 요청·응답 본문을 로그에 남기지 않습니다. |
| **Rule Before LLM** | 인증·인가, 상태 전이, 점수 계산, Emergency 차단은 서버 규칙으로 처리합니다. |
| **Untrusted AI Output** | AI 응답의 스키마, 허용값, 길이와 근거를 검증한 뒤에만 저장하거나 노출합니다. |
| **Explicit Failure Policy** | 위험 분석 AI 장애는 Rule-only로 전환하고, 완충 요약 실패 시 원문을 자동 노출하지 않습니다. |
| **Human in the Loop** | High·Emergency 판단과 안전 잠금 해제에는 교사 또는 관리자의 검토 절차를 둡니다. |

<br/>

## 04. Tech Stack

<div align="center">

| Category | Technologies |
|:---:|---|
| **Language & Framework** | Java 17, Spring Boot 4.1, Spring MVC |
| **Data** | Spring Data JPA, MySQL, H2 |
| **Migration** | Flyway |
| **Security** | Spring Security, JWT, BCrypt |
| **Validation & Docs** | Bean Validation, Springdoc OpenAPI, Swagger UI |
| **AI Integration** | FastAPI AI Server, Claude, Gemini, RAG |
| **Build & Test** | Gradle, JUnit 5, Spring Boot Test |
| **Infrastructure** | AWS EC2, systemd |

</div>

<br/>

## 05. System Architecture

```mermaid
flowchart LR
    P["학부모"] --> FE["TeacherHub Web"]
    T["교사"] --> FE
    A["관리자"] --> FE

    FE --> API["Spring Boot API"]
    API --> AUTH["인증·권한"]
    API --> COMPLAINT["민원·대화 관리"]
    API --> RISK["위험 분석·안전 정책"]
    API --> DB[("MySQL")]

    RISK --> MASK["개인정보 마스킹"]
    MASK --> RULE["Rule Detector"]
    MASK --> AI["FastAPI AI Server"]
    AI --> LLM["Claude · Gemini · RAG"]
    RULE --> MERGE["결과 병합·점수 계산"]
    AI --> MERGE
    MERGE --> DB

    style API fill:#3F62E8,stroke:#2948C7,color:#FFFFFF
    style MASK fill:#EEF2FF,stroke:#3F62E8,color:#172554
    style MERGE fill:#EEF2FF,stroke:#3F62E8,color:#172554
    style DB fill:#EEF2FF,stroke:#3F62E8,color:#172554
```

Spring Boot는 인증·권한, 민원 상태 전이, 개인정보 마스킹, 위험 점수 계산과 안전 정책의 최종 책임을 가집니다. 별도 FastAPI 서버는 마스킹된 입력만 받아 문맥 분석, 완충 요약과 답변 초안을 생성합니다.

<br/>

## 06. Project Structure

```text
teacherhub
├── docs/                       # API·안전 정책·AI 연동 문서
├── scripts/                    # AI 연동 검증 스크립트
├── src/
│   ├── main/
│   │   ├── java/com/teacherhub/
│   │   │   ├── auth/           # 회원가입·로그인
│   │   │   ├── user/           # 사용자·정책 동의
│   │   │   ├── school/         # 학교·학급·학생 정보
│   │   │   ├── complaint/      # 민원·메시지·답변·템플릿
│   │   │   ├── risk/           # 마스킹·위험 분석·재검토
│   │   │   ├── escalation/     # 관리자 공유·협업
│   │   │   ├── ai/             # 외부 AI 클라이언트·출력 검증
│   │   │   ├── security/       # JWT 인증·인가
│   │   │   └── common/         # 공통 오류 응답
│   │   └── resources/
│   │       ├── db/migration/   # Flyway 마이그레이션
│   │       └── risk/           # 위험 표현 규칙 사전
│   └── test/                   # 단위·통합 테스트
├── build.gradle
└── settings.gradle
```

<br/>

## 07. Getting Started

### Prerequisites

- Java 17
- 운영 환경에서는 MySQL 8 이상
- 하이브리드 AI 기능 사용 시 실행 중인 TeacherHub FastAPI 서버

### Environment Variables

로컬 개발은 `dev` 프로필의 인메모리 H2를 사용합니다. JWT 비밀값은 최소 32바이트 이상의 안전한 값으로 설정합니다.

```env
SPRING_PROFILES_ACTIVE=dev
JWT_SECRET=replace-with-a-secret-key-at-least-32-bytes
AI_SERVER_URL=http://localhost:8000
```

운영 환경에서는 다음 DB 환경변수를 추가합니다.

```env
DB_URL=jdbc:mysql://localhost:3306/teacherhub
DB_USERNAME=teacherhub
DB_PASSWORD=your-database-password
```

### Run

```bash
./gradlew bootRun
```

Windows PowerShell에서는 다음 명령을 사용합니다.

```powershell
.\gradlew.bat bootRun
```

### Test

```bash
./gradlew test
```

실제 AI 모델을 호출하는 검증은 기본 테스트와 분리되어 있습니다.

```bash
AI_SERVER_URL=http://localhost:8000 ./gradlew liveAiTest
```

- Swagger UI: `http://localhost:8080/swagger-ui/index.html`
- Health Check: `http://localhost:8080/health`

<br/>

## 08. API Overview

| Domain | Main Endpoints | Description |
|---|---|---|
| **Auth** | `/auth/signup`, `/auth/login` | 역할별 회원가입과 JWT 로그인 |
| **Parent Complaint** | `/complaints/**` | 민원 작성·분석·전송·추가 문의·종료 |
| **Risk Analysis** | `/risk-analyses/**`, `/risk-tags` | 위험 점수·태그·근거와 수정 제안 조회 |
| **Teacher** | `/teacher/complaints/**` | 민원 조회, 위험도 검토와 답변 작성 |
| **Escalation** | `/teacher/escalations/**`, `/admin/escalations/**` | 교사·관리자 간 민원 공유와 협업 |
| **Emergency Review** | `/admin/emergency-review/**` | Emergency 하향 요청 승인·거부 |

상세 요청·응답 스키마는 실행 후 Swagger UI에서 확인할 수 있습니다.

<br/>



**2026 AI 상상챌린지 · TeacherHub**

*Protect the message. Support the teacher.*

</div>
