---
trigger: always_on
---

# 프로젝트 코딩 가이드라인 (Coding Guidelines)

본 가이드라인은 Java 21 및 Spring Boot 4.0.2 환경에서 팀의 코드 일관성을 유지하고, 유지보수가 용이한 고품질 소프트웨어를 개발하기 위한 표준입니다.

---

## 1. 기술 스택 (Tech Stack)
- **Language**: Java 21 (Record, Switch Expression, Var, Text Blocks 적극 활용)
- **Framework**: Spring Boot 4.0.2 (Spring AI, Spring Security 포함)
- **Build**: Maven

---

## 2. 아키텍처 규칙 (Strict Layered Architecture)

모든 모듈은 엄격한 계층화 구조를 따르며, 계층 간의 침범을 허용하지 않습니다.

- **구조**: `Controller` → `IService (Interface)` → `ServiceImpl` → `Repository`
- **비즈니스 로직**: 모든 로직은 반드시 `ServiceImpl`에만 존재해야 합니다.
    - **Controller**: 요청/응답 변환(DTO <-> Entity), HTTP 상태 코드 제어만 담당.
    - **Repository**: 데이터베이스 접근(CRUD 및 쿼리)만 담당.
- **인터페이스 필수**: Service 계층은 반드시 인터페이스(`IService`)를 선언하고 구현체(`ServiceImpl`)를 작성합니다.
- **DTO 사용 (Strict DTO)**:
    - `Entity`를 절대로 Controller 밖으로 노출하지 않습니다.
    - 모든 데이터 전송은 Java `record`를 사용하여 정의합니다.

---

## 3. MCP Tool vs REST API 설계 전략

AI 에이전트 인터페이스(MCP)와 일반 사용자 인터페이스(REST)의 공존을 위한 전략입니다.

- **공통 로직**: REST API와 MCP Tool이 동일한 기능을 수행한다면, 하나의 `Service` 메서드를 공유하여 호출합니다.
- **로직 분기**: MCP용 전처리/후처리가 필요하거나 비즈니스 성격이 근본적으로 다를 경우:
    - Service 인터페이스 내에 별도의 메서드를 정의합니다.
    - 필요 시 UseCase별로 Service를 분리하여 단일 책임 원칙(SRP)을 준수합니다.

---

## 4. Java 21 및 객체지향/클린 코드 규칙

### 💡 불변성 및 의존성 주입
- **Lombok**: `@Getter`, `@RequiredArgsConstructor`, `@Builder`를 적극 활용합니다.
    - `@Setter`, `@Data`는 객체의 불변성을 해치므로 사용을 금지합니다.
- **Constructor Injection**: 생성자 주입만 허용합니다. (`@Autowired` 필드 주입 금지)
- **Immutability**: 모든 클래스 필드는 기본적으로 `private final`을 지향합니다.

### ☕ Java 21 특화
- **Record**: DTO, VO 등 데이터 클래스는 반드시 `record`를 사용합니다.
- **Var**: 지역 변수는 타입이 명확할 경우 가독성을 위해 `var`를 사용합니다.
- **Text Blocks**: 멀티라인 문자열(SQL, JSON, Prompt 등)은 `"""`를 사용합니다.

### 🧹 가독성 (Clean Code)
- **Short Methods**: 메서드는 하나의 역할만 수행하며, **20~30라인**을 넘지 않도록 합니다.
- **Early Return**: 조건문 중첩을 피하기 위해 Early Return 패턴을 사용합니다.

---

## 5. 명명 규칙 (Naming Convention)

| 구분 | 규칙 | 예시 |
| :--- | :--- | :--- |
| **Interface** | `IMemberService` (또는 `MemberService`) | |
| **Implementation** | `MemberServiceImpl` | |
| **Repository** | `MemberRepository` | |
| **Controller** | `MemberController` / `MemberMcpController` | |
| **DTO (Request)** | `{Domain}Request` | `MemberRequest` |
| **DTO (Response)** | `{Domain}Response` | `MemberResponse` |

---

## 6. 예외 처리 (Exception Handling)
- 예외는 `@RestControllerAdvice`에서 통합 관리합니다.
- 비즈니스 예외는 `CustomException`을 정의하여 명확한 에러 코드와 함께 처리합니다.
- `try-catch`는 로직상 반드시 필요한 경우가 아니면 지양하고, 예외를 상위로 던져 공통 처리기에서 처리하게 합니다.

## 7. 예외 처리 전략 (Exception Handling)

우리는 예외 발생 시 스택 트레이스를 그대로 노출하지 않으며, 정제된 에러 응답을 제공하여 보안과 가독성을 동시에 확보합니다.

### 7.1. 핵심 원칙
- **Try-Catch 최소화**: 비즈니스 로직 내에 불필요한 `try-catch`를 남발하지 않습니다. 예외는 Service에서 던지고, Global Handler에서 일괄 처리합니다.
- **Checked vs Unchecked**: 모든 비즈니스 예외는 `RuntimeException`을 상속받은 **Unchecked Exception**으로 정의합니다. (불필요한 throws 선언 제거)
- **Error Codes**: HTTP 상태 코드만으로는 부족한 상세 에러 정보를 위해 별도의 `ErrorCode` Enum을 관리합니다.

### 7.2. 공통 에러 응답 객체 (Record 활용)
클라이언트에게 일관된 포맷을 제공하기 위해 다음 `record`를 사용합니다.

```java
public record ErrorResponse(
    String code,
    String message,
    LocalDateTime timestamp
) {
    public static ErrorResponse of(ErrorCode errorCode) {
        return new ErrorResponse(errorCode.name(), errorCode.getMessage(), LocalDateTime.now());
    }
}

## 8. 상수 및 엔드포인트 관리 (Constants & Enums)

코드 내의 문자열이나 숫자 등의 하드코딩은 절대 금지하며, 의미 있는 이름을 가진 **Enum**을 통해 중앙 집중 관리합니다.
### 8.1. 패키지 위치
- 모든 공통 Enum 및 상수 클래스는 `com.code.aimcpserver.utils` 폴더 하위의 기능별 패키지에 위치합니다.

### 8.2. 엔드포인트 관리 (Endpoint Enum)
- 외부 API URL이나 서비스간 호출 엔드포인트도 별도 파일(ApiEndpoint.java)로 관리합니다.
---
**Senior Developer's Note:**
> "가이드는 제약이 아니라 약속입니다. 이 약속을 통해 우리는 서로의 코드를 더 빨리 이해하고, 본질적인 비즈니스 가치에 더 집중할 수 있습니다."
> "예외 처리는 시스템의 마지막 방어선입니다. CustomException을 통해 '무엇이 잘못되었는지' 동료 개발자와 클라이언트에게 정확하게 알려주세요. 단순히 RuntimeException을 던지는 것은 직무유기입니다."