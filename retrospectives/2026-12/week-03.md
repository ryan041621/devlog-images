![12월 3주차 회고록](https://raw.githubusercontent.com/ryan041621/devlog-images/main/retrospectives/2026-12/week-03-cover.png)

## 2026.12.16 ~ 2026.12.22 3주(5일)
- 11일차 : https://velog.io/@ryana/Day-11
- 12일차 : https://velog.io/@ryana/Day-12
- 13일차 : https://velog.io/@ryana/Day-13
- 14일차 : https://velog.io/@ryana/Day-14
- 15일차 : https://velog.io/@ryana/Day-15

---

## 1. 지난 일주일 동안 가장 인상 깊었던 배움에는 뭐가 있었지?
- DB, SQL, Supabase

## 2. 그 배움까지 다가가는데 어떤 어려움이 있었지?
- 데이터베이스 ERD, 논리구성적 설계에 대한 카디날리티 설정. 그런 관계형 데이터베이스를 다루는 SQL 문.

## 3. 그 과정에서 나는 무엇을 깨달았고, 어떤 감정/생각이 들었었지?
- FastAPI 를 이용해 하나의 API 마다 관계된 DB 데이터를 추가/삭제 하는법.
- 이때까지 웹/앱 서비스에 대한 호출과정 데이터베이스에 대한 처리내용 등 생각해본적이 없었는데.. 시야가 달라지니 참 복잡하고도 많은 리소스가 투입되겠다 싶다. 나도 관련해서 서비스를 만들어보고 싶다.

## 4. 결과적으로, 현재 나의 상태는?
- 파이썬 간단한 코드 리뷰. 깃허브, 슈퍼베이스 도구 활용법

## 5. 이 상태에서 다음 일주일을 더 잘 보내려면 어떻게 해야 할까?
- 점점 복잡해지는 학습내용에.. 조금더 블로그 리뷰를 잘쓰고 관련하여 복습

---

## 6. 교육과정 정리

### Day 11. UV 개발 환경 구축 및 생성형 AI

**https://velog.io/@ryana/Day-11**

**2026년 12월 16일 (수)**

| 대단원 | 세부 학습 내용 |
|---|---|
| 프로젝트 환경 관리 | uv 설치 및 프로젝트 초기화 |
| Python 버전 관리 | uv python pin |
| 패키지 관리 | uv add, pandas |
| 가상환경 관리 | .venv, uv sync |
| 프로그램 실행 | uv run |
| 배포 환경 구성 | requirements.txt, uv export |
| 생성형 AI 개론 | 생성형 AI와 LLM의 관계 |
| LLM 생성 원리 | 다음 토큰 예측 및 샘플링 |
| LLM 학습 과정 | Pre-training, SFT, Alignment |
| AI 환각 현상 | Hallucination 및 검증 방법 |
| 주요 AI 모델 | OpenAI, Anthropic, Google |
| 토큰 및 비용 | 토크나이저, API 사용 비용 |
| 생성 제어 | Temperature, Top-P, Top-K |
| 출력 및 재현성 | Max Output Tokens, Seed, Stop Sequences |

**학습 목표:** uv를 활용하여 Python 개발 환경과 의존성을 관리하고, 생성형 AI의 동작 원리와 모델별 특성 및 비용 관리 방법을 이해한다.

**실습:** uv 기반 가상환경 구축 및 복원, pandas 실행, Transformer Explainer를 활용한 토큰 확률 관찰, 프롬프트 단축에 따른 토큰 및 비용 절감 계산, 생성 파라미터 비교.

---

### Day 12. LLM API 활용 및 데이터베이스 개론

**https://velog.io/@ryana/Day-12**

**2026년 12월 17일 (목)**

| 대단원 | 세부 학습 내용 |
|---|---|
| LLM 실행 환경 | 클라우드 API, 로컬 LLM |
| LLM 아키텍처 | Application, LLM API, LLM |
| 추론 처리 과정 | 입력 처리, 프롬프트, 추론, 출력 |
| API 구성 요소 | Endpoint, Authentication, Request, Response |
| API 호출 방식 | REST API, SDK, LangChain |
| 메시지 역할 | System, User, Assistant |
| 상태 관리 | Stateless |
| 대화 처리 | Single-turn, Multi-turn |
| 컨텍스트 관리 | Context Window, 토큰 사용량 |
| 데이터베이스 개론 | 데이터 저장 및 공동 활용 |
| 데이터 모델링 | 중복 최소화, 일관성, 확장성 |
| DBMS | PostgreSQL, MySQL, Oracle, MongoDB |
| 데이터베이스 유형 | 관계형, 계층형, 네트워크형, NoSQL |
| 클라우드 데이터베이스 | Supabase |

**학습 목표:** LLM API의 요청 및 응답 구조와 대화 이력 관리 방식을 이해하고, 데이터베이스의 기본 개념과 데이터 모델링의 필요성을 파악한다.

**실습:** REST 및 SDK 호출 방식 비교, 싱글턴·멀티턴 대화 구현, 대화 횟수에 따른 토큰 사용량 측정 및 pandas를 활용한 결과 분석.

---

### Day 13. 관계형 데이터베이스 및 SQL

**https://velog.io/@ryana/Day-13**

**2026년 12월 18일 (금)**

| 대단원 | 세부 학습 내용 |
|---|---|
| SQL 개론 | Structured Query Language |
| 기본키 및 외래키 | PRIMARY KEY, FOREIGN KEY |
| 데이터 제약조건 | NOT NULL, UNIQUE, DEFAULT, CHECK |
| 데이터 정의어 | DDL, CREATE, ALTER, DROP, TRUNCATE |
| 데이터 조작어 | DML, INSERT, UPDATE, DELETE |
| 데이터 질의어 | DQL, SELECT |
| 데이터 제어어 | DCL, GRANT, REVOKE |
| 트랜잭션 제어어 | TCL, COMMIT, ROLLBACK, SAVEPOINT |
| 관계형 테이블 구성 | users, conversations, messages |
| 테이블 조인 | JOIN, LEFT JOIN |
| NULL 데이터 조회 | IS NULL |
| 다중 테이블 조회 | 3개 테이블 JOIN |
| 데이터 집계 | COUNT, GROUP BY |
| 데이터 정렬 | ORDER BY |
| 서브쿼리 | Subquery, IN, 상관 서브쿼리 |

**학습 목표:** 관계형 데이터베이스의 테이블 구조와 데이터 무결성 제약조건을 이해하고, SQL을 활용하여 여러 테이블의 데이터를 조회하고 집계할 수 있다.

**실습:** 사용자·대화·메시지 테이블 생성, 외래키 설정, 대화가 없는 사용자 조회, 대화별 메시지 수 집계, 다중 테이블 조인 및 서브쿼리 작성.

---

### Day 14. FastAPI와 Supabase 연동

**https://velog.io/@ryana/Day-14**

**2026년 12월 21일 (월)**

| 대단원 | 세부 학습 내용 |
|---|---|
| 백엔드 개발 환경 | uv sync, 프로젝트 구성 |
| 환경변수 관리 | .env, SUPABASE_URL, SERVICE_ROLE_KEY |
| 데이터베이스 연동 | Supabase Client |
| API 서버 구성 | FastAPI, Uvicorn |
| 서버 상태 확인 | Health Check |
| 데이터 모델링 | Pydantic, BaseModel |
| 요청 및 응답 모델 | Create, Update, Out |
| 데이터 유효성 검증 | EmailStr, Field, UUID |
| API 모듈화 | APIRouter, include_router |
| 데이터 등록 | POST, insert() |
| 데이터 조회 | GET, select(), eq(), order() |
| 데이터 수정 | PATCH, update() |
| API 예외처리 | HTTPException, 404, 409 |
| 데이터베이스 권한 | GRANT, service_role |
| 오류 분석 | PostgreSQL 42501 권한 오류 |

**학습 목표:** FastAPI와 Supabase를 연동하여 데이터베이스 기반의 REST API를 개발하고, 데이터 검증 및 접근 권한을 관리할 수 있다.

**실습:** 사용자 등록 및 목록 조회 API 구현, 대화 제목 수정 API 개발, UUID 데이터 처리, 이메일 중복 검사, 데이터베이스 권한 오류 분석 및 해결.

---

### Day 15. Supabase Auth 및 데이터베이스 접근 제어

**https://velog.io/@ryana/Day-15**

**2026년 12월 22일 (화)**

| 대단원 | 세부 학습 내용 |
|---|---|
| 사용자 인증 | Supabase Auth |
| 계정 데이터 관리 | auth.users, profiles |
| 비밀번호 보안 | Password Hashing |
| 인증 기능 구성 | 이메일 인증, 비밀번호 재설정, 소셜 로그인 |
| 토큰 기반 인증 | Access Token, Bearer Token |
| 사용자 식별 | 사용자 ID, 토큰 서명 |
| 회원가입 처리 | sign_up() |
| 로그인 처리 | sign_in_with_password() |
| 데이터베이스 자동화 | Trigger, profiles 데이터 생성 |
| 행 단위 접근 제어 | RLS, Row Level Security |
| API 키 관리 | anon Key, service_role Key |
| 인증 모델 설계 | SignupRequest, LoginRequest, TokenResponse |
| 인증 라우터 구성 | APIRouter, auth Router |
| 인증 예외처리 | HTTP 400, 401 |
| 인증 기능 테스트 | 계정 생성, 로그인, Access Token 확인 |

**학습 목표:** Supabase Auth를 활용하여 회원가입 및 로그인 기능을 구현하고, 토큰 기반 인증과 RLS를 통한 데이터베이스 접근 제어 방식을 이해한다.

**실습:** 회원가입 및 로그인 요청·응답 모델 작성, 인증 API 개발, FastAPI 인증 라우터 등록, 사용자 계정 생성 및 로그인 테스트, Access Token 발급 확인.
