# 나만의 북마크 저장소 — 학습 로드맵
### Spring Boot + Vue.js + MySQL + 간편인증(OAuth2) + AI 활용

---

## 0. 프로젝트 목표 정의

| 항목 | 내용 |
|---|---|
| 목적 | Spring Boot / Vue.js / MySQL 학습 + 실사용 가능한 북마크 앱 완성 |
| 학습 방식 | AI를 적극 활용하되, "왜 이렇게 되는지" 직접 이해하고 넘어가기 |
| 최종 산출물 | 배포된 개인용 북마크 웹앱 (카카오/구글 로그인 지원) |
| 예상 기간 | 8~10주 (하루 1~2시간 기준) |

---

## 1. AI를 "제대로" 활용하는 원칙 (가장 중요)

AI를 쓰면서 학습 효과를 극대화하려면 다음 원칙을 지키는 게 핵심입니다.

### ✅ 이렇게 활용하세요
- **코드를 받으면 반드시 한 줄씩 이해하고 넘어가기** — "이 코드가 뭘 하는지 설명해줘"를 습관화
- **막힐 때 바로 정답 요청 X** — 먼저 에러 메시지로 직접 검색 → 안 되면 AI에게 원인 분석 요청
- **개념은 AI에게 설명 받고, 직접 손으로 타이핑** — 복붙보다 타이핑하면서 손에 익히기
- **"왜 이 방식이 더 나은가?"를 항상 질문** — 예: "왜 Service 계층을 따로 두나요?"
- **직접 만든 후 AI에게 리뷰 요청** — "이 코드 개선점 있어?" 방식으로 코드 리뷰 습관화

### ❌ 이건 피하세요
- 전체 기능을 통째로 AI에게 생성시키고 이해 없이 붙여넣기
- 에러가 나면 무조건 "고쳐줘"만 반복하기 (원인 파악 생략)
- 개념 설명 없이 코드만 받기

### 추천 워크플로우
```
1. 이번 주 배울 개념을 먼저 검색/AI에게 설명 요청 (개념 이해)
2. 직접 최소한의 코드로 시도해보기 (막혀도 OK)
3. 막힌 부분만 AI에게 질문 (전체 대신 부분적으로)
4. 완성 후 AI에게 코드 리뷰 & 개선점 요청
5. 배운 개념을 한 줄로 정리 (노션/깃허브 README 등에 기록)
```

---

## 2. 전체 로드맵 (8~10주)

### Phase 1. 환경 설정 & 기초 (1주차)

**목표**: 개발 환경 세팅, Spring Boot / Vue 프로젝트 초기 구조 이해, MySQL 연동까지 확인

- [ ] Java 17+, Spring Boot 프로젝트 생성 (start.spring.io) — 의존성에 `Spring Data JPA`, `MySQL Driver` 포함
- [ ] Docker로 MySQL 컨테이너 실행 (또는 로컬 설치) — `docker run --name bookmark-db -e MYSQL_ROOT_PASSWORD=xxxx -p 3306:3306 -d mysql:8`
- [ ] MySQL Workbench 등으로 DB 생성 확인 (`bookmark_db` 스키마 생성)
- [ ] `application.yml`에 MySQL 연결 정보 설정 (`spring.datasource.url`, `username`, `password`)
- [ ] Node.js, Vue 3 프로젝트 생성 (Vite 기반 추천)
- [ ] IntelliJ / VS Code 세팅
- [ ] Git 저장소 생성, 초기 커밋
- [ ] "Hello World" API ↔ Vue 화면에 데이터 뿌려보기 (연결 확인용)
- [ ] 간단한 테스트 Entity 하나 저장해보고 MySQL Workbench에서 실제로 데이터 들어갔는지 확인 (연결 검증)

**배우는 것**: 프로젝트 구조, REST API 기본 개념, Vue 컴포넌트 기초, CORS 개념, Docker 기초, 실제 RDBMS 연결 설정

> 💡 **왜 처음부터 MySQL인가?**
> H2는 설정이 편하지만 "서버 재시작하면 데이터 날아감", "실제 DB와 미묘하게 다른 동작(방언 차이)"이 있어서 나중에 전환할 때 오히려 헷갈릴 수 있어요. 처음부터 MySQL로 가면 Docker 다루는 법, 커넥션 설정, 실제 DB 툴(Workbench) 사용법을 초반에 익히게 되어 이후 단계가 더 매끄럽습니다. 대신 1주차에 Docker/DB 설치가 추가되니 시간이 조금 더 걸릴 수 있어요.

---

### Phase 2. 북마크 CRUD — 백엔드 (2주차)

**목표**: MySQL 기반으로 기본 CRUD API 완성

- [ ] Entity 설계: `Bookmark(id, url, title, memo, createdAt)`
- [ ] Repository, Service, Controller 계층 구현
- [ ] REST API 설계
  - `POST /api/bookmarks` — 생성
  - `GET /api/bookmarks` — 목록 조회
  - `GET /api/bookmarks/{id}` — 상세 조회
  - `PUT /api/bookmarks/{id}` — 수정
  - `DELETE /api/bookmarks/{id}` — 삭제
- [ ] Postman/Thunder Client로 API 테스트

**배우는 것**: JPA 기본, 계층형 아키텍처(Controller-Service-Repository), REST 설계 원칙

---

### Phase 3. 북마크 CRUD — 프론트엔드 연결 (3주차)

**목표**: Vue에서 API 호출해서 화면에 그리기

- [ ] Axios로 API 연동
- [ ] 북마크 목록 화면 (리스트 컴포넌트)
- [ ] 북마크 추가/수정 폼
- [ ] 삭제 확인 및 처리
- [ ] 간단한 상태 관리 (Pinia 도입)

**배우는 것**: Vue 컴포넌트 통신(props/emit), Axios 비동기 처리, Pinia 상태관리 기초

---

### Phase 4. 태그 기능 + 관계 매핑 (4주차)

**목표**: 태그 기능 추가하며 연관관계 매핑(N:M) + N+1 문제를 직접 겪고 해결해보기

- [ ] Tag Entity 추가
- [ ] 중간 엔티티 `BookmarkTag` 직접 설계 (`@ManyToMany` 대신 `@OneToMany`+`@ManyToOne` 조합으로, 실무 표준 방식)
- [ ] 태그별 필터링 API
- [ ] Vue에서 태그 선택 UI 구현
- [ ] MySQL Workbench에서 실제 테이블 관계(중간 테이블) 직접 확인해보기
- [ ] **N+1 문제 일부러 겪어보기**: `hibernate.show_sql: true` 켜고, 북마크 목록 조회 시 태그를 반복문에서 접근했을 때 쿼리가 몇 번 나가는지 로그로 직접 확인
- [ ] **Fetch Join으로 해결**: `LEFT JOIN FETCH` 쿼리로 바꾼 뒤, 쿼리가 1번으로 줄어드는 것을 다시 로그로 확인
- [ ] (선택) `@BatchSize`, DTO 직접 조회 방식도 비교해보기

**배우는 것**: 연관관계 매핑(N:M → 중간 엔티티로 1:N+N:1 분해), 지연 로딩(Lazy Loading) 원리, N+1 문제의 발생 원인과 해결 방법, 실제 DB에서 JOIN 쿼리 눈으로 확인하기

> 💡 **학습 포인트**: N+1 문제는 미리 피하기보다 "직접 겪어보고 로그로 원인을 확인한 뒤 해결"하는 경험이 훨씬 오래 남습니다. 페이징(Pageable)과 Fetch Join을 함께 쓸 때 생기는 이슈는 7주차(검색/페이징) 단계에서 자연스럽게 다시 만나게 됩니다.

---

### Phase 5. 간편인증(OAuth2) 로그인 (5~6주차)

**목표**: 카카오/구글 로그인 + JWT 발급

**5주차: 기본 인증 흐름 이해**
- [ ] Spring Security 기본 개념 학습 (Filter Chain)
- [ ] `spring-boot-starter-oauth2-client` 설정
- [ ] 카카오 개발자센터 앱 등록 (Client ID/Secret 발급)
- [ ] `CustomOAuth2UserService` 구현 (소셜 정보 → 우리 회원 정보 변환)

**6주차: JWT 통합**
- [ ] 소셜 로그인 성공 후 자체 JWT(Access/Refresh Token) 발급
- [ ] JWT 검증 Filter 구현
- [ ] Vue에서 로그인 버튼 → 리다이렉트 → 토큰 저장 흐름 구현
- [ ] `Bookmark`에 `userId` 추가 → 사용자별 데이터 분리

**배우는 것**: OAuth2 흐름, JWT 원리, Spring Security Filter Chain, 인증/인가 개념

---

### Phase 6. 실전 기능 추가 (7주차)

**목표**: 실사용 가능한 수준으로 다듬기

- [ ] URL 메타데이터 자동 추출 (Jsoup로 title, 썸네일 파싱)
- [ ] 검색 기능 (제목/메모 기반)
- [ ] 정렬 (최신순/즐겨찾기순)
- [ ] 페이징 처리 (`Pageable`)
- [ ] 예외 처리 (`@RestControllerAdvice`로 공통 에러 응답)

**배우는 것**: 외부 API 호출, 예외처리 패턴, 페이징/검색 쿼리 최적화

---

### Phase 7. 다듬기 & 배포 (8~9주차)

**목표**: 실제로 접속 가능한 서비스로 완성

- [ ] Vue 빌드 + Spring Boot 정적 리소스로 통합 배포 (or 분리 배포)
- [ ] 간단한 CI/CD (GitHub Actions 등)
- [ ] 클라우드 배포 (AWS EC2 / Railway / Render 등 무료/저비용 옵션)
- [ ] HTTPS 설정
- [ ] README 작성 (프로젝트 정리, 포트폴리오용)

**배우는 것**: 배포 파이프라인, 환경변수 관리, 프론트-백엔드 통합/분리 배포 방식

---

### Phase 8. 심화 (선택, 10주차~)

시간 여유가 있다면:
- [ ] Redis로 Refresh Token 관리
- [ ] 테스트 코드 작성 (JUnit, Vue Test Utils)
- [ ] Swagger로 API 문서화
- [ ] 다크모드, 반응형 UI 개선
- [ ] 브라우저 확장 프로그램 연동 (고급)

---

## 3. 주차별 체크리스트 요약

| 주차 | 핵심 목표 | 주요 기술 |
|---|---|---|
| 1주 | 환경 설정 | Spring Boot, Vue 초기화 |
| 2주 | 백엔드 CRUD | JPA, REST API |
| 3주 | 프론트 연동 | Axios, Pinia |
| 4주 | 태그 기능 | 연관관계 매핑 |
| 5주 | OAuth2 기초 | Spring Security |
| 6주 | JWT 통합 | 인증/인가 |
| 7주 | 실전 기능 | Jsoup, 검색/페이징 |
| 8~9주 | 배포 | CI/CD, 클라우드 |
| 10주~ | 심화 | Redis, 테스트코드 |

---

## 4. 막혔을 때 대응 순서

1. 에러 메시지 그대로 검색 (스택오버플로우/공식문서)
2. 기능을 최소 단위로 쪼개서 원인 좁히기
3. AI에게 **"이 에러가 왜 발생하는지"** 물어보기 (정답 코드 X, 원인 이해 우선)
4. 원인 이해 후 직접 수정 시도
5. 그래도 안 되면 AI에게 수정된 코드 요청 + 왜 그렇게 고쳤는지 설명 요청

---

## 5. 각 주차 시작 전 AI에게 던지면 좋은 질문 예시

- "이번 주에 [OAuth2 기본 흐름]을 배울 건데, 핵심 개념을 그림 그리듯 설명해줘"
- "지금 짠 태그 조회 코드에서 N+1 문제가 발생하는지 로그를 보고 판단해줘"
- "내가 작성한 이 Entity 설계, 문제 없는지 리뷰해줘"
- "이 에러 메시지가 뜨는데, 원인이 뭘까? 정답 코드보다 원인이 궁금해"
- "지금까지 만든 코드에서 실무 관점에서 개선할 부분 있어?"
