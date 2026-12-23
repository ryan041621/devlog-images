![12월 2주차 회고록](https://raw.githubusercontent.com/ryan041621/devlog-images/main/retrospectives/2026-12/week-02-cover.png)

## 2026.12.09 \~ 2026.12.15 2주(5일)

- 6일차 : [https://velog.io/@ryana/Day-06](https://velog.io/@ryana/Day-06)

- 7일차 : [https://velog.io/@ryana/Day-07](https://velog.io/@ryana/Day-07)

- 8일차 : [https://velog.io/@ryana/Day-08](https://velog.io/@ryana/Day-08)

- 9일차 : [https://velog.io/@ryana/Day-09](https://velog.io/@ryana/Day-09)

- 10일차 : 공가(결석) [https://velog.io/@ryana/Day-10](https://velog.io/@ryana/Day-10)

---

## 1. 지난 일주일 동안 가장 인상 깊었던 배움에는 뭐가 있었지?

- GitHub

- FastAPI 를 이용한 API 개발.

- docs 문서화 및 테스트

## 2. 그 배움까지 다가가는데 어떤 어려움이 있었지?

- 파이썬 기초에서 메인.py 내 기능들을 다른 .py 파일로 기능별 나누는데 import 및 다른 파일에서 함수 받아오는 게 갑자기 어려워졌다.

## 3. 그 과정에서 나는 무엇을 깨달았고, 어떤 감정/생각이 들었었지?

- 막상 수업 들을땐 이해가 갔지만 직접 코딩할때는 다시 막연해지는게 복습하여 내것으로 만드는게 절실해 보인다.

- 코딩은 혼자하지 않고 팀단위로 이루어지는 것 같다. GitHub를 이용한 코드 동기화가 신선했다.

## 4. 결과적으로, 현재 나의 상태는?

- 수업은 잘 따라가고 있다고 생각 했지만, 직접 파이썬을 개발해볼때는 공부/복습이 절실히 필요하다

- 깃허브는 커밋/푸쉬/풀이 이제 능숙해젔다.

## 5. 이 상태에서 다음 일주일을 더 잘 보내려면 어떻게 해야 할까?

- 파이썬 기초 다시한번 복습하기

- 특히 파이썬에서 동기/비동기 설계에 대한 코딩법

- 다음주는 결석 없기!

---

## 6. 교육과정 정리

### Day 06. GitHub 및 FastAPI 개발 환경 구축

[**https://velog.io/@ryana/Day-06**](https://velog.io/@ryana/Day-06)

**2026년 12월 9일 (수) · DEV-101 / WEB-101**

| 대단원           | 세부 학습 내용          |
| ------------- | ----------------- |
| 원격 저장소        | GitHub Repository |
| 저장소 연동        | remote, clone     |
| 코드 동기화        | push, pull, fetch |
| 코드 병합         | merge, 충돌 해결      |
| 작업 관리         | stash, reset      |
| 버전관리 제외       | .gitignore        |
| FastAPI 개발 환경 | 가상환경 생성 및 패키지 설치  |
| API 서버 개발     | FastAPI 객체, 엔드포인트 |
| 서버 실행         | fastapi dev       |
| API 문서화       | Swagger UI, /docs |

**학습 목표:** GitHub를 활용하여 소스코드의 변경 이력을 관리하고 원격 저장소와 동기화하며, Python 기반의 FastAPI 웹 API 서버를 구축할 수 있다.

**실습:** GitHub 원격 저장소 연동, 소스코드 commit·push·pull, 코드 충돌 해결, FastAPI 개발 환경 구축 및 첫 번째 API 서버 실행.

---

### Day 07. HTTP 통신 및 REST API 기초

[**https://velog.io/@ryana/Day-07**](https://velog.io/@ryana/Day-07)

**2026년 12월 10일 (목) · WEB-101**

| 대단원         | 세부 학습 내용                      |
| ----------- | ----------------------------- |
| FastAPI 개론  | 프레임워크 특징, 자동 문서화              |
| 웹 통신        | HTTP Request, Response        |
| HTTP 메서드    | GET, POST, PUT, PATCH, DELETE |
| HTTP 상태 코드  | 200, 201, 404, 422            |
| API 라우팅     | URL과 처리 함수 연결                 |
| 경로 파라미터     | Path Parameter                |
| 쿼리 파라미터     | Query Parameter               |
| API 테스트     | Swagger UI                    |
| AI 서비스 아키텍처 | Frontend, Backend, DB, 추론 엔진  |
| 인프라 개론      | Docker, Kubernetes, Nginx     |

**학습 목표:** 웹서비스의 HTTP 통신 구조와 REST API의 기본 개념을 이해하고, FastAPI를 활용하여 다양한 API 엔드포인트를 설계하고 구현할 수 있다.

**실습:** 도서 목록 조회 API, 개별 도서 조회 API, 도서 검색 API, 서버 상태 확인 API 개발 및 Swagger UI를 활용한 API 테스트.

---

### Day 08. 데이터 모델링 및 AI 활용 API 개발

[**https://velog.io/@ryana/Day-08**](https://velog.io/@ryana/Day-08)

**2026년 12월 11일 (금) · WEB-101**

| 대단원       | 세부 학습 내용               |
| --------- | ---------------------- |
| 데이터 검증    | 입력 데이터 타입 및 제약조건       |
| API 예외처리  | HTTPException          |
| 데이터 모델링   | Pydantic               |
| 기본 데이터 모델 | BaseModel              |
| 클래스 상속    | 기존 모델의 필드 및 속성 재사용     |
| 필드 제약조건   | Field, 범위, 길이, 기본값 설정  |
| 응답 모델     | response_model         |
| 데이터 중복 방지 | 중복 검사, 409 Conflict    |
| 사용자 정의 검증 | field_validator        |
| AI 활용 코딩  | 요구사항 기반 코드 생성          |
| 프롬프트 설계   | 작업 범위, 규칙, 금지사항, 출력 형식 |
| 코드 검증     | 정상·비정상 입력, 기존 기능 검증    |

**학습 목표:** Pydantic을 활용하여 데이터의 유효성을 검증하는 안정적인 API를 개발하고, AI를 활용하여 기존 프로그램의 기능을 확장할 수 있다.

**실습:** 도서 등록 API 개발, 입력 데이터 검증, 도서 리뷰 등록 및 조회 기능 추가, AI 프롬프트를 활용한 기존 소스코드 기능 확장 및 테스트.

---

### Day 09. 비동기 처리, 외부 API 연동 및 테스트

[**https://velog.io/@ryana/Day-09**](https://velog.io/@ryana/Day-09)

**2026년 12월 14일 (월) · WEB-102**

| 대단원         | 세부 학습 내용                 |
| ----------- | ------------------------ |
| 웹 UI        | HTML, JavaScript         |
| 클라이언트 통신    | Fetch API                |
| 비동기 프로그래밍   | async, await             |
| UI 상태 관리    | 대기, 요청, 완료, 오류           |
| 외부 API 연동   | Google Books API, 날씨 API |
| HTTP 클라이언트  | httpx                    |
| 외부 데이터 가공   | 응답 데이터 매핑                |
| 장애 대응       | Timeout, Fallback        |
| 외부 API 오류처리 | 502, 504                 |
| API 문서화     | OpenAPI, Docstring       |
| API 테스트 자동화 | Postman, 환경변수, 테스트 스크립트  |

**학습 목표:** 외부 서비스와 연동되는 비동기 백엔드를 구축하고 외부 서비스 장애에 대응할 수 있다.

**실습:** 외부 도서 검색 API 연동, 타임아웃 처리, 대체 데이터 반환, Postman API 테스트.

---

### Day 10. CRUD 완성 및 백엔드 모듈화

[**https://velog.io/@ryana/Day-10**](https://velog.io/@ryana/Day-10)

**2026년 12월 15일 (화) · WEB-102**

**출석 여부: 공가(결석) / 12월 16일 복습**

| 대단원       | 세부 학습 내용                      |
| --------- | ----------------------------- |
| API 모듈화   | APIRouter                     |
| 프로젝트 구조   | main.py, routers, database.py |
| 모듈 간 연결   | import, 함수 및 클래스 참조           |
| 라우터 관리    | include_router(), prefix      |
| 라우팅 우선순위  | 정적 경로와 동적 경로                  |
| 전체 데이터 수정 | PUT                           |
| 부분 데이터 수정 | PATCH                         |
| 데이터 삭제    | DELETE                        |
| 부분 수정 모델  | BookUpdate, exclude_unset     |
| 파일 기반 저장소 | JSON                          |
| 데이터 영속성   | 서버 재시작 후 데이터 유지               |
| 소스코드 비교   | git diff                      |
| 통합 기능 검증  | CRUD 테스트                      |

**학습 목표:** 유지보수가 가능한 백엔드 프로젝트 구조를 설계하고 데이터 등록, 조회, 수정, 삭제 및 저장 기능을 구현할 수 있다.

**실습:** 도서 관리 REST API 완성, 기능별 Python 파일 분리, JSON 파일을 활용한 데이터 저장 및 서버 재시작 후 데이터 유지 검증.

**특이사항:** 당일 공가로 수업에 참석하지 못하여 12월 16일 수업 소스코드와 기존 소스코드를 비교하며 복습하였다.
