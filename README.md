# Board

Spring Boot 4 로 만든 게시판입니다. 로그인은 board 가 하지 않고 IdP(OpenID Connect 인증 서버)에 맡깁니다.
board 는 IdP 가 주는 계정 식별자 하나만 받고, 게시판에서 쓸 닉네임은 board 에서 정합니다.

- 데모: https://board.pigeonkim.dev
- 로그인을 맡는 IdP: https://idp.pigeonkim.dev
- IdP 설명 저장소: https://github.com/pigeonkim-dev/sso-idp-overview

## 기능
<<<<<<< Updated upstream
- 회원가입 / 로그인 — Spring Security 세션 기반
- 게시글 CRUD (작성·조회·수정·삭제) + 소프트 삭제(Delete 플래그)
- 댓글 작성·수정·삭제, 게시글별 댓글 허용 설정 + 소프트 삭제(Delete 플래그)
- 게시글 목록 페이지네이션
- TailWind 기반 디자인
=======

- IdP 로그인(OIDC Authorization Code), 첫 로그인 때 닉네임 정하기
- 조용한 로그인: IdP 에 이미 로그인돼 있으면 메인에 들어오는 것만으로 board 에도 로그인
- back-channel 로그아웃 받기: IdP 에서 로그아웃하면 board 세션도 끊김
- 게시글 작성·조회·수정·삭제, 목록 페이지(10개씩), 삭제는 상태값으로 표시(소프트 삭제)
- 댓글 작성·수정·삭제, 글마다 댓글 허용 여부 설정, 소프트 삭제
- 내 프로필 보기·수정(닉네임, 소개 256자)
- 화면: Thymeleaf, Tailwind CSS 4

## IdP 연동

### 로그인을 IdP 에 맡기는 구조

board 는 비밀번호도 이메일도 저장하지 않습니다. Spring Security OAuth2 Client 의 `oauth2Login` 으로 IdP 에 로그인을 맡기고,
scope 는 `openid` 하나만 요청합니다. board 가 받는 것은 ID 토큰의 `sub`(계정의 공개 식별자, UUID) 하나입니다.

1. 로그인이 필요한 화면에 들어오면 `/login` 을 거쳐 IdP 로그인 화면으로 갑니다.
2. IdP 에서 로그인하고 돌아오면 `BoardOidcUserService` 가 `sub` 로 board 회원을 찾습니다.
3. 처음 온 사람은 `/signup` 에서 닉네임을 정합니다. 가입 전에 글쓰기 같은 회원 화면에 들어가면 `/signup` 으로 보내고, 가려던 주소는 기억해 둡니다.
4. 가입이 끝나면 세션의 로그인 정보를 새로 만들어(`LoginRefresher`), 다시 로그인하지 않아도 회원 권한이 바로 적용됩니다.

테이블도 이 경계를 따릅니다. `members` 에는 IdP 식별자(`public_id`)와 역할만, `profiles` 에는 닉네임(중복 불가)과 소개를 둡니다.

### 조용한 로그인 (prompt=none)

메인(`/`)에 처음 온 비로그인 방문자를 `prompt=none` 을 붙여 IdP 로 한 번 보냅니다.

- IdP 에 이미 로그인돼 있으면 화면 없이 board 에도 로그인되고 메인으로 돌아옵니다.
- 로그인돼 있지 않으면 IdP 가 `login_required` 로 돌려보내고, board 는 오류 화면 없이 메인을 그대로 보여 줍니다.
- 같은 브라우저에서 되풀이하지 않도록 시도 표시 쿠키를 3분 동안 둡니다.

구성: `SilentLoginFilter`(메인 방문을 시도 주소로 보냄), `SilentLoginAuthorizationRequestResolver`(IdP 로 가는 요청에 `prompt=none` 추가), `SilentLoginFailureHandler`(`login_required` 면 메인으로).

### back-channel 로그아웃 받기

IdP 에서 로그아웃하면 IdP 가 브라우저를 거치지 않고 board 서버로 logout token(서명된 JWT)을 보냅니다.
board 는 Spring Security 의 `oidcLogout().backChannel()` 로 이를 받아 그 계정의 board 세션을 끊습니다.

### board 에서 로그아웃

board 의 [로그아웃]은 board 세션을 비운 뒤 IdP 로그아웃(end_session)으로 보내고, 끝나면 board 메인으로 돌아옵니다.
>>>>>>> Stashed changes

## 기술 스택

- Java 17, Spring Boot 4.1, Spring MVC
- Spring Security 7.1 (OAuth2 Client, OIDC)
- Spring Data JPA, Flyway, PostgreSQL
- Thymeleaf, Tailwind CSS 4 (Gradle 빌드 중에 CSS 생성)
- JUnit 5, Mockito, Spring Security Test

## 모듈 구조

```
board-core         도메인 엔티티, 서비스, 리포지토리, Flyway 마이그레이션. 웹을 모른다
board-web-common   웹 공통 부품: OIDC 로그인 주체, 로그인 화면, 전역 예외 처리, 공통 시큐리티 부품
board-web-user     게시판 사이트: 컨트롤러, 화면, 시큐리티 설정, 조용한 로그인
```

## 설계 결정

- **개인 정보를 받지 않는다**: IdP 에서 받는 것은 `sub` 하나뿐입니다. 이름과 이메일을 저장하지 않습니다.
- **회원과 프로필 분리**: 인증에 필요한 것(`members`)과 화면에 보이는 것(`profiles`)을 나눴습니다.
- **소프트 삭제**: 게시글과 댓글을 지우지 않고 `PostStatus`/`CommentStatus`(ACTIVE, DELETED)로 표시합니다.
- **예외 한 종류**: 업무 예외는 `BusinessException` 과 `ErrorCode` 로 던지고, `@ControllerAdvice` 의 `GlobalExceptionHandler` 가 오류 화면으로 바꿉니다.
- **서비스 호출 로깅은 AOP**: `ServiceLogAdvice` 가 서비스 계층 호출과 실패를 기록하고 예외는 삼키지 않습니다.
- **스키마는 Flyway 가 관리**: Hibernate 는 검증(`ddl-auto: validate`)만 합니다. OSIV 는 껐습니다.
- **계층 분리**: Controller, Service(`@Transactional`), Repository. 서비스는 엔티티 대신 결과 객체(`*Result`)를 돌려줍니다.

## 실행 방법

필요한 것: JDK 17, PostgreSQL, Node.js(npm, Tailwind 빌드용), OIDC IdP(`board-client` 클라이언트 등록).

DB 접속 정보, IdP 주소, 클라이언트 비밀은 저장소에 넣지 않고 git 에서 빠진 `application-dev.yml` 에 둡니다.

```bash
./gradlew :board-web-user:bootRun
```

http://127.0.0.1:8080

## 테스트

```bash
./gradlew test
```

테스트는 41개입니다.

- 단위 테스트 13개: 서비스(게시글, 댓글, Mockito), OIDC 로그인 주체
- `@SpringBootTest` 28개: 로그인, 가입, 게시글, back-channel 로그아웃, 조용한 로그인 등

`@SpringBootTest` 는 로컬 PostgreSQL 의 `board_test` DB 와 환경 변수 `DB_USERNAME` 이 필요합니다. IdP 는 띄우지 않아도 됩니다.
