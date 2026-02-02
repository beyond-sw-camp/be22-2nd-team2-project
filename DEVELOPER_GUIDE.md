# 🧑‍💻 Next Page Developer Guide

본 가이드는 **Next Page** 프로젝트의 개발자들이 참고할 수 있는 **아키텍처, 기능 명세, 개발 가이드** 문서입니다.

**문서 구조:**

- **PART 1: 공통 (Common)** - 프로젝트 전반에 적용되는 규칙과 요구사항
- **PART 2: AS-IS (Monolithic)** - 초기 단일 애플리케이션 아키텍처
- **PART 3: TO-BE (MSA)** - Microservices Architecture 전환 (현재 운영)

---

# 📑 Table of Contents

## PART 1: 공통 (Common)

1. [Coding Conventions & Patterns](#part-1-1-coding-conventions--patterns)
2. [기능 요구사항](#part-1-2-기능-요구사항)
3. [도메인 모델 & ERD](#part-1-3-도메인-모델--erd)
4. [API Testing Guide](#part-1-4-api-testing-guide)

## PART 2: AS-IS (Monolithic Architecture)

1. [Monolithic 구조 개요](#part-2-1-monolithic-구조-개요)
2. [Monolithic 실행 방법](#part-2-2-monolithic-실행-방법)
3. [Monolithic 패키지 구조](#part-2-3-monolithic-패키지-구조)

## PART 3: TO-BE (MSA Architecture) ✅ 현재 운영

1. [MSA 전환 개요](#part-3-1-msa-전환-개요)
2. [MSA 아키텍처 구조](#part-3-2-msa-아키텍처-구조)
3. [MSA 실행 방법](#part-3-3-msa-실행-방법)
4. [서비스별 상세 가이드](#part-3-4-서비스별-상세-가이드)
5. [Monolithic → MSA 전환 상세](#part-3-5-monolithic--msa-전환-상세)
6. [MSA 개발 가이드](#part-3-6-msa-개발-가이드)

---

# PART 1: 공통 (Common)

프로젝트 전반에 적용되는 코딩 규칙, 요구사항, 도메인 설계를 다룹니다.

---

## PART 1-1. Coding Conventions & Patterns

### 1-1-1. CQRS Pattern (Command Query Responsibility Segregation)

**모든 아키텍처(Monolithic/MSA)에서 일관되게 적용**

#### Command (쓰기)

- **책임:** 데이터 상태를 변경하는 모든 로직
- **기술 스택:** JPA + Hibernate
- **위치:** `command` 패키지
- **특징:**
  - Entity의 비즈니스 메서드를 통해 상태 변경 (Setter 지양)
  - Transaction 관리
  - Domain Logic 포함

```java
// Command 예시
@Service
@Transactional
public class BookService {
    public void createBook(CreateBookRequest request) {
        Book book = Book.builder()
            .title(request.getTitle())
            .writerId(SecurityUtil.getCurrentUserId())
            .build();
        bookRepository.save(book);
    }
}
```

#### Query (읽기)

- **책임:** 데이터 조회 (화면 표시, 통계, 검색)
- **기술 스택:** MyBatis
- **위치:** `query` 패키지
- **특징:**
  - 복잡한 JOIN, 통계 쿼리 최적화
  - DTO 직접 매핑으로 성능 향상
  - 읽기 전용 (`@Transactional(readOnly = true)`)

```java
// Query 예시
@Service
@Transactional(readOnly = true)
public class BookQueryService {
    public List<BookDto> getBookList(BookSearchCriteria criteria) {
        return bookMapper.findBooksByCriteria(criteria);
    }
}
```

### 1-1-2. WebSocket Convention

- **Prefix:**
  - 클라이언트 → 서버: `/app/*`
  - 서버 → 클라이언트: `/topic/*`
- **Payload:** 모든 메시지는 JSON 포맷
- **예시:**

  ```javascript
  // 클라이언트 전송
  stompClient.send("/app/typing", {}, JSON.stringify({bookId: 1, nickname: "홍길동"}));

  // 서버 구독
  stompClient.subscribe("/topic/typing", (message) => {
      console.log(JSON.parse(message.body));
  });
  ```

### 1-1-3. Security Utils

```java
// 현재 로그인한 사용자 ID 획득 (Monolithic/MSA 모두 사용)
Long userId = SecurityUtil.getCurrentUserId();
String email = SecurityUtil.getCurrentUserEmail();
```

**주의:** 하드코딩된 ID 대신 반드시 동적 ID 사용

### 1-1-4. Resilience Patterns (Circuit Breaker)

**MSA 환경에서의 장애 전파 방지**

- **기술:** Resilience4j
- **적용:** Feign Client 호출 부
- **설정 예시 (`application.yml`):**

```yaml
resilience4j:
  circuitbreaker:
    instances:
      memberService:
        registerHealthIndicator: true
        slidingWindowSize: 10
        failureRateThreshold: 50
        waitDurationInOpenState: 5s
```

- **Fallback 패턴:**
  - 타 서비스 장애 시 기본값 반환 ("Unknown User", 빈 리스트 등)
  - 예외를 그대로 던지지 않고 부드러운 실패(Graceful Degradation) 처리

---

## PART 1-2. 팀원 및 역할 분담 (수정됨)

| 이름 | 포지션 | 담당 도메인 & 핵심 역할 |
|:---:|:---:|:---|
| **정진호** | **Team Leader** | **🏛 Core & Architecture**<br>- 프로젝트 아키텍처 설계 (CQRS, WebSocket, MSA 전환)<br>- 실시간 타이핑 및 알림 시스템 구현<br>- `Story` 애그리거트 상태/순서 제어 로직<br>**✍️ Writing & Query**<br>- 문장 작성(Append) 및 유효성 검사<br>- 동적 쿼리(MyBatis) 기반 조회/검색 최적화 |
| **김태형** | **Sub Leader** | **🔐 Member & Auth**<br>- Spring Security + JWT 인증/인가 시스템<br>- **Soft Delete** 및 **관리자 승인제** 적용<br>- 실시간 유효성 검증 로직 및 마이페이지<br>- MSA: member-service 구축 및 Internal API 제공 |
| **정병진** | **Developer** | **❤️ Reaction & Support**<br>- **개추/비추(Thumb Up/Down)** 투표 시스템<br>- 계층형 댓글(대댓글) 구조 설계 및 구현<br>- 관리자 권한(댓글/유저 관리) 기능 구현<br>- MSA: reaction-service 구축 및 양방향 Feign 통합 |
| **최현지** | **Document Manager** | **📄 Documentation & QA**<br>- 프로젝트 문서화 및 리드미(README) 관리<br>- API 명세 및 개발자 가이드 최신화<br>- 전체 기능 QA 및 시나리오 점검 |

---

## PART 1-5. 요구사항 정의서

 > **Note:** 상세 기능 명세 및 비기능 요구사항은 [README.md - PART 1-5 상세 요구사항 정의서](../README.md#part-1-5-상세-요구사항-정의서-detailed-requirements)에 통합 관리됩니다.

 ---
---

## PART 1-3. 도메인 모델 & ERD

### 핵심 도메인 엔티티

#### 1. User (회원)

- **PK:** `user_id`
- **UK:** `user_email`, `user_nicknm`
- **Soft Delete:** `user_status` (ACTIVE/DELETED), `left_at`
- **역할:** `user_role` (USER/ADMIN)

#### 2. Book (소설)

- **PK:** `book_id`
- **FK:** `writer_id` (User), `category_id` (Category)
- **상태:** `status` (WRITING/COMPLETED)
- **순서 제어:** `current_sequence`, `max_sequence`, `last_writer_user_id`

#### 3. Sentence (문장)

- **PK:** `sentence_id`
- **FK:** `book_id` (Book), `writer_id` (User)
- **순서:** `sequence_no`

#### 4. Comment (댓글)

- **PK:** `comment_id`
- **FK:** `book_id` (Book), `writer_id` (User), `parent_id` (Comment - 대댓글)
- **Soft Delete:** `deleted_at`

#### 5. Vote (투표)

- **BookVote:** 소설에 대한 투표
- **SentenceVote:** 문장에 대한 투표
- **제약:** 1인 1투표 (`UNIQUE KEY`)

### ERD (Entity Relationship Diagram)

 > **Note:** ERD는 [README.md - ERD 설계](../README.md#part-1-6-erd-설계) 또는 [MSA_IMPLEMENTATION_COMPLETE.md](../next-page-msa/MSA_IMPLEMENTATION_COMPLETE.md)를 참고하세요.

 ---

## PART 1-4. API Testing Guide

### 방법 1: Swagger UI ✅ 권장

**Monolithic:**

- URL: `http://localhost:8080/swagger-ui/index.html`

**MSA:**

- Gateway: `http://localhost:8000` (통합 라우팅)
- Member Service: `http://localhost:8081/swagger-ui.html`
- Story Service: `http://localhost:8082/swagger-ui.html`
- Reaction Service: `http://localhost:8083/swagger-ui.html`

### 방법 2: IntelliJ HTTP Client

**파일 위치:**

- Monolithic: `next-page/http/api-test.http`
- MSA: `next-page-msa/http/api-test.http`

**사용법:**

1. IntelliJ에서 `.http` 파일 열기
2. `Run` 버튼(▶️) 클릭하여 요청 전송
3. 환경 변수로 JWT 토큰 자동 관리

**예시:**

```http
### 1. 회원가입
POST http://localhost:8000/api/auth/signup
Content-Type: application/json

{
  "userEmail": "test@example.com",
  "userPw": "password123",
  "userNicknm": "테스터"
}

### 2. 로그인
POST http://localhost:8000/api/auth/login
Content-Type: application/json

{
  "userEmail": "test@example.com",
  "userPw": "password123"
}

> {%
  client.global.set("accessToken", response.body.data.accessToken);
%}

### 3. 소설 생성 (JWT 필요)
POST http://localhost:8000/api/books
Authorization: Bearer {{accessToken}}
Content-Type: application/json

{
  "title": "테스트 소설",
  "categoryId": "THRILLER",
  "maxSequence": 10
}
```

---

# PART 2: AS-IS (Monolithic Architecture)

초기 버전의 단일 애플리케이션 아키텍처 (2025.12.23 ~ 2026.01.10)

---

## PART 2-1. Monolithic 구조 개요

### 아키텍처 다이어그램

```
┌─────────────────────────────────────┐
│