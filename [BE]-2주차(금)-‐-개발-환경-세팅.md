# API 명세 작성

## REST API 규칙

1. 데이터를 주고받을 때 **json** 포맷 사용
    - 응답 헤더 `Content-Type`을 `application/json`으로 지정
2. 엔드포인트에는 동사 대신 **명사**
    - HTTP 메소드들로 동작을 나타내자
    
    ```json
    GET https://mysite.com/**posts**
    POST https://mysite.com/**posts**
    ```
    
3. **복수** 명사 사용
    
    ```json
    https://mysite.com/**posts**/123
    ```
    
4. 에러 핸들링을 위해 **상태 코드** 사용
    - 잘못된 요청에 대한 응답 전송 시, 상황에 맞는 상태 코드 보내기
5. 관계를 보여주기 위해 엔드포인트를 **중첩**해 사용
    - 3단계 이상 중첩 시 가독성 ↓
    
    ```json
    https://mysite.com/posts/{:id}/**comments**
    ```
    
6. 데이터를 받을 때 필터링, 정렬, 페이지 나누기
    - 필요한 데이터만 걸러내서 요청에 대한 부담 ↓
    
    ```json
    https://mysite.com/posts**?tags=javascript**
    ```
    
7. 보안을 위해 **SSL** 명시하기
    - https : SSL이 적용된 것
    
    ```json
    **https**://mysite.com/posts
    ```
    
8. **버전** 명시하기
    - Semantic Versioning 사용
    
    ```json
    https://mysite.com/**v1**/
    ```
    

## 작성 과정 중 어려움

### 모든 알림 읽기 처리 API

우선 **알림** 엔터티가 갖고 있는 속성들은 다음과 같습니다.

- 알림 ID
- 댓글 ID
- 발송 시간
- 읽음 여부

이 중에서 단일 알림 읽기를 처리하기 위해서는 `읽음 여부` 속성값만 `true` 값으로 바꿔주면 되기 때문에 API를 이렇게 작성했습니다.

```json
PATCH /v1/notifications/{:id}
```

그러나 모든 알림 읽기를 처리하기 위해서는 **모든** 알림의 `읽음 여부` 속성값을 변경해줘야 합니다. 이 경우에는 아래와 같이 작성해야 하는데,

```json
PATCH /v1/notifications
```

하나의 엔터티에 PATCH 요청을 보낸다는 일반적인 방법과 맞지 않게 된다. 그렇다고 해서

```json
PATCH /v1/notifications/read-all
```

처럼 작성하면 엔드포인트에 동사를 작성하면 안된다는 규칙에 위베된다. 따라서 우리 팀에서 정한 엔드포인트는 다음과 같이 결정되었다.

```json
PATCH /v1/notifications/all
```

이렇게 작성한다면, 엔드포인트에 동사가 들어가지도 않고 비록 `all`은 알림의 id값이 아니지만 PATCH 메소드를 사용했을 때의 컨벤션을 지킬 수 있게 된다.

### 모든 통화 단위 목록 조회 API

기존에 설계한 DB에 따르면 통화 단위는 각 **국가**의 단일 속성으로만 가지고 있었던 정보였다. 그러나, 상품 등록 단계에서 가격을 입력할 때 모든 통화 단위 목록을 보여주기로 했었기에 해당 기능을 구현하기 위한 API가 필요해졌다.

이를 위해서 통화 단위만 따로 조회하는 방법이 없을까 고민했고, 그 결과 국가 DB와 통화 DB를 나누게 되었다. 이유는 EUR 화폐와 같이 동일한 화폐 단위를 여러 국가에서 사용하는 경우가 있어 통화 DB를 독립적으로 두고 국가 DB와 1:n 관계로 두는 것이 더 맞다고 생각해서였다. 이처럼 DB를 분리하니 통화 단위 목록을 조회하는 API가 깔끔하게 나올 수 있었다.

```json
GET /v1/currencies
```

# h2 및 Swagger 연결

## 개요

- h2 database 연결 설정
- swagger 연결 설정

## `application.properties`

- **형식**: `key=value` 형식으로 구성된다.
- **장점**:
    - **단순성**: 간단한 키-값 쌍으로 구성되어 있어 이해하기 쉽다.
    - **호환성**: 자바 환경에서 오랫동안 사용되어 왔으며, 많은 개발자에게 친숙하다.
    - **지원**: 스프링의 `@PropertySource` 어노테이션을 통해 쉽게 사용할 수 있다.
- **단점**:
    - **가독성**: 복잡한 계층 구조를 표현하기 어렵다.
    - **반복성**: 동일한 접두사를 가진 키가 여러 번 반복될 수 있다.
- 기존 `application.properties`

```
spring.application.name=klkl
spring.datasource.url=jdbc:h2:mem:klkldb;
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.jpa.hibernate.ddl-auto=create
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console
```

## `application.yaml`

- **형식**: 계층적 구조를 가지며, 들여쓰기를 통해 계층을 표현한다.
- **장점**:
    - **가독성**: 계층적 구조로 인해 복잡한 설정을 더 직관적으로 표현할 수 있다.
    - **유연성**: 리스트, 맵 등 다양한 데이터 구조를 쉽게 표현할 수 있다.
    - **다중 프로파일**: 하나의 파일 내에서 여러 프로파일을 정의할 수 있다.
- **단점**:
    - **호환성**: `@PropertySource` 어노테이션과 함께 사용할 수 없다.
    - **복잡성**: 단순한 설정에는 오히려 과도할 수 있다.
- `application.yaml`

```yaml
spring:
  profiles:
    include:
      - h2
      - swagger

  application:
    name: klkl
```

- `application-h2.yaml`

```yaml
spring:
  # H2 Setting Info (H2 Console에 접속하기 위한 설정정보 입력)
  h2:
    console:
      enabled: true  # H2 Console을 사용할지 여부 (H2 Console은 H2 Database를 UI로 제공해주는 기능)
      path: /h2-console  # H2 Console의 Path  # Database Setting Info (Database를 H2로 사용하기 위해 H2연결 정보 입력)
  datasource:
    driver-class-name: org.h2.Driver
    url: jdbc:h2:mem:klkldb
    username: sa
    password:
  jpa:
    database-platform: org.hibernate.dialect.H2Dialect
    hibernate:
      ddl-auto: create
    properties:
      hibernate:
        show-sql: true
        format-sql: true
```

- `application-swagger.yaml`

```yaml
spring:
  springdoc:
    swagger-ui:
      tags-sorter: alpha
      operations-sorter: method
      path: /swagger-ui/index.html
      disable-swagger-default-url: true
      display-query-params-without-oauth2: true
      doc-expansion: none
      urls-primary-name: KLKL API DOCS
    api-docs:
      path: /api-docs
    default-consumes-media-type: application/json;charset=UTF-8
    default-produces-media-type: application/json;charset=UTF-8
    paths-to-match:
      - /v1/**
```

## properties대신 yaml 파일을 사용하는 이유

### `properties`의 단점

- 단순한 `key=value`형태는 가독성이 떨어진다.
- 앞으로 늘어날 다양한 설정들을 관리하기 힘들다고 판단

### `yaml`의 장점

- yaml 파일의 계층구조를 가독성 향상
- 분리된 설정파일들로 관리하기 용이 하다.

## `yaml`파일을 사용하면서 고려해야하는 점

- `@PropertySource` 어노테이션을 직접적으로 사용할 수 없다.
- 이는 스프링 프레임워크가 `@PropertySource` 어노테이션을 통해 `YAML` 파일을 로드하는 것을 지원하지 않기 때문이다.

### `@PropertySource`대안

1. `@ConfigurationProperties` 사용
    - `@ConfigurationProperties` 어노테이션을 사용하면 `YAML` 파일의 계층적 구조를 객체로 바인딩할 수 있다. 이는 복잡한 설정을 관리하는 데 매우 유용하다.
2. `Environment` 객체 사용
    - `Environment` 객체를 사용하여 `YAML` 파일의 값을 직접 가져올 수 있다. 이는 `@Value` 어노테이션과 함께 사용할 수 있다.
3. `@Value` 어노테이션 사용
    - `@Value` 어노테이션을 사용하여 `YAML` 파일의 값을 필드에 직접 주입할 수 있다.

### 결론

> `YAML` 파일을 사용하는 경우 `@PropertySource` 어노테이션을 직접 사용할 수 없다.
`@ConfigurationProperties`, `Environment` 객체, `@Value` 어노테이션 등을 활용하여 동일한 기능을 구현할 수 있다.
이러한 방법들은 `YAML` 파일의 계층적 구조를 효율적으로 관리하고, 설정 값을 스프링 빈에 주입하는 데 유용하다.
> 

## application-h2.yaml 설정

### **1. H2 Console 설정**

```yaml
spring:
  # H2 Setting Info (H2 Console에 접속하기 위한 설정정보 입력)
  h2:
    console:
      enabled: true  # H2 Console을 사용할지 여부 (H2 Console은 H2 Database를 UI로 제공해주는 기능)
      path: /h2-console  # H2 Console의 Path  # Database Setting Info (Database를 H2로 사용하기 위해 H2연결 정보 입력)
```

- **enabled: true**
    - `true`로 설정되어 있어 H2 콘솔을 사용할 수 있다. H2 콘솔은 웹 브라우저를 통해 H2 데이터베이스에 접속하여 쿼리를 실행하고 데이터를 관리할 수 있는 UI를 제공한다.
- **path: /h2-console**
    - `/h2-console`로 설정되어 있어 H2 콘솔에 접속하기 위한 URL 경로를 지정한다. 예를 들어, `http://localhost:8080/h2-console`로 접속할 수 있다.

### **2. 데이터베이스 연결 설정**

```yaml
  datasource:
    driver-class-name: org.h2.Driver
    url: jdbc:h2:mem:klkldb
    username: sa
    password:
```

- **driver-class-name: org.h2.Driver**
    - `org.h2.Driver`로 설정되어 있어 H2 데이터베이스 드라이버를 사용한다.
- **url: jdbc:h2:mem:klkldb**
    - `jdbc:h2:mem:klkldb`로 설정되어 있어 인메모리 H2 데이터베이스를 사용한다. 데이터베이스 이름은 `klkldb`이다.
- **username: sa**
    - `sa`로 설정되어 있어 기본 사용자 이름을 사용한다.
- **password**
    - 비어 있어 기본적으로 비밀번호가 설정되지 않는다.

### **3. JPA 설정**

```yaml
  jpa:
    database-platform: org.hibernate.dialect.H2Dialect
    hibernate:
      ddl-auto: create
    properties:
      hibernate:
        show-sql: true
        format-sql: true
```

- **database-platform: org.hibernate.dialect.H2Dialect**
    - `org.hibernate.dialect.H2Dialect`로 설정되어 있어 H2 데이터베이스에 맞는 Hibernate 방언을 사용한다.
- **hibernate.ddl-auto: create**
    - `create`로 설정되어 있어 애플리케이션이 시작될 때마다 데이터베이스 스키마를 새로 생성합니다. 이는 주로 개발 및 테스트 환경에서 사용된다.
- **hibernate.show-sql: true**
    - `true`로 설정되어 있어 실행되는 SQL 쿼리를 콘솔에 출력한다.
- **hibernate.format-sql: true**
    - `true`로 설정되어 있어 출력되는 SQL 쿼리를 보기 좋게 포맷팅한다.

## application-swagger.yaml 설정

### **1. springdoc.swagger-ui 설정**

```yaml
spring:
  springdoc:
    swagger-ui:
      tags-sorter: alpha
      operations-sorter: method
      path: /swagger-ui/index.html
      disable-swagger-default-url: true
      display-query-params-without-oauth2: true
      doc-expansion: none
      urls-primary-name: KLKL API DOCS

```

- **tags-sorter: alpha**
    - Swagger UI에서 태그를 알파벳 순서로 정렬한다.
- **operations-sorter: method**
    - Swagger UI에서 API 작업을 HTTP 메소드 순서로 정렬한다.
- **path: /swagger-ui/index.html**
    - Swagger UI에 접근할 수 있는 경로를 `/swagger-ui/index.html`로 설정한다. 기본적으로 `http://localhost:8080/swagger-ui/index.html`로 접근할 수 있다.
- **disable-swagger-default-url: true**
    - 기본 Swagger URL을 비활성화한다. 이는 기본 API 문서 경로를 사용하지 않도록 설정합니다.
- **display-query-params-without-oauth2: true**
    - OAuth2 인증 없이도 쿼리 파라미터를 표시한다.
- **doc-expansion: none**
- Swagger UI에서 문서의 기본 확장 상태를 설정한다. `none`으로 설정하면 모든 항목이 기본적으로 접혀 있다.
- **urls-primary-name: KLKL API DOCS**
    - Swagger UI의 기본 문서 이름을 `KLKL API DOCS`로 설정한다.

### **2. springdoc.api-docs 설정**

- **path: /api-docs**
    - API 문서의 경로를 `/api-docs`로 설정한다. 기본적으로 `http://localhost:8080/api-docs`로 접근할 수 있다.

### **3. 기본 미디어 타입 설정**

- **default-consumes-media-type: application/json;charset=UTF-8**
    - API가 소비하는 기본 미디어 타입을 `application/json;charset=UTF-8`로 설정한다.
- **default-produces-media-type: application/json;charset=UTF-8**
    - API가 생성하는 기본 미디어 타입을 `application/json;charset=UTF-8`로 설정한다.

### **4. paths-to-match 설정**

- **paths-to-match:**
    - `/v1/**` 경로에 매칭되는 모든 API 경로를 문서화한다. 이는 `/v1/`로 시작하는 모든 API 엔드포인트를 포함한다.

## application.yaml 설정

```yaml
spring:
  profiles:
    include:
      - h2
      - swagger

  application:
    name: klkl
```

1. spring.profiles.include
    - **설명**: `spring.profiles.include` 설정은 다른 프로파일들을 현재 활성화된 프로파일에 포함시키는 역할을 한다.
    - **사용된 프로파일**:
        - `h2`: H2 데이터베이스를 사용하기 위한 프로파일이다.
        - `swagger`: Swagger를 사용하여 API 문서를 자동화하기 위한 프로파일이다.
2. spring.application.name
    - **설명**: `spring.application.name` 설정은 애플리케이션의 이름을 지정한다.
    - **값**: `klkl`
        - 이 값은 스프링 부트 애플리케이션이 실행될 때 애플리케이션의 이름으로 사용된다. 이는 주로 로깅이나 모니터링 도구에서 애플리케이션을 식별하는 데 사용된다.

# 디렉토리 구조 결정

## DDD 패턴 설계

프로젝트 기획 단계에서 API 명세와 함께 역할을 분담 하였으므로 도메인 별로 나누게 되면서 자연스럽게 DDD(Domain Driven Design) 패턴으로 설계 하기로 하였다.

## 디렉토리 구조

### 전체 구조

```
└── src
    ├── main
    │   ├── java
    │   │   └── taco
    │   │       └── klkl
    │   │           ├── ApiApp.java
    │   │           ├── SampleApi.java
    │   │           ├── domain
    │   │           │   ├── coupon
    │   │           │   │   ├── controller
    │   │           │   │   ├── service
    │   │           │   │   ├── dao
    │   │           │   │   ├── domain
    │   │           │   │   ├── dto
    │   │           │   │   └── exception
    │   │           │   ├── member
    │   │           │   │   ├── controller
    │   │           │   │   ├── service
    │   │           │   │   ├── dao
    │   │           │   │   ├── domain
    │   │           │   │   ├── dto
    │   │           │   │   └── exception
    │   │           │   └── model
    │   │           │       ├── Address.java
    │   │           │       ├── Email.java
    │   │           │       └── Name.java
    │   │           ├── global
    │   │           │   ├── common
    │   │           │   │   ├── request
    │   │           │   │   └── response
    │   │           │   ├── config
    │   │           │   │   ├── SwaggerConfig.java
    │   │           │   │   ├── properties
    │   │           │   │   ├── resttemplate
    │   │           │   │   └── security
    │   │           │   ├── error
    │   │           │   │   ├── ErrorResponse.java
    │   │           │   │   ├── GlobalExceptionHandler.java
    │   │           │   │   └── exception
    │   │           │   └── util
    │   │           └── infra
    │   │               ├── email
    │   │               └── sms
    │   │                   ├── AmazonSmsClient.java
    │   │                   ├── SmsClient.java
    │   │                   └── dto
    │   └── resources
    │       ├── application-dev.yaml
    │       ├── application-local.yaml
    │       ├── application-prod.yaml
    │       └── application.yaml
```

### domain

```
├── domain
│   ├── member
│   │   ├── controller
│   │   │   └── MemberController.java
│   │   ├── service
│   │   │   ├── MemberProfileService.java
│   │   │   ├── MemberSearchService.java
│   │   │   ├── MemberSignUpRestService.java
│   │   │   └── MemberSignUpService.java
│   │   ├── dao
│   │   │   ├── MemberFindDao.java
│   │   │   ├── MemberPredicateExecutor.java
│   │   │   ├── MemberRepository.java
│   │   │   ├── MemberSupportRepository.java
│   │   │   └── MemberSupportRepositoryImpl.java
│   │   ├── domain
│   │   │   ├── Member.java
│   │   │   └── ReferralCode.java
│   │   ├── dto
│   │   │   ├── request
│   │   │   │   ├── MemberProfileUpdate.java
│   │   │		│		└── SignUpRequest.java
│   │   │   └── response
│   │   │				└── MemberResponse.java
│   │   └── exception
│   │       ├── EmailDuplicateException.java
│   │       ├── EmailNotFoundException.java
│   │       └── MemberNotFoundException.java
│   └── model
│       ├── Address.java
│       ├── Email.java
│       └── Name.java
```

- `controller` : 컨트롤러에 대한 클래스로 구성된다.
- `service` : 서비스에 대한 클래스로 구성된다.
- `dao` : DAO 객체에 대한 클래스로 구성된다.
- `domain` : 도메인 엔티티에 대한 클래스로 구성된다. 특정 도메인에만 속하는 `Embeddable`, `Enum` 같은 클래스도 구성될 수 있다.
- `dto` : 주로 Request, Response 객체들로 구성된다.
- `exception` : 해당 도메인이 발생시키는 Exception으로 구성된다.
- `model` : Domain Entity 객체들이 공통적으로 사용할 객체들로 구성된다. 대표적으로 `Embeddable` 객체, `Enum` 객체 등이 있다.

### global

```
├── global
│   ├── common
│   │   ├── request
│   │   └── response
│   │       └── Existence.java
│   ├── config
│   │   ├── SwaggerConfig.java
│   │   ├── properties
│   │   ├── resttemplate
│   │   │   ├── RestTemplateClientHttpRequestInterceptor.java
│   │   │   ├── RestTemplateConfig.java
│   │   │   └── RestTemplateErrorHandler.java
│   │   └── security
│   ├── error
│   │   ├── ErrorResponse.java
│   │   ├── GlobalExceptionHandler.java
│   │   └── exception
│   │       ├── BusinessException.java
│   │       ├── EntityNotFoundException.java
│   │       ├── ErrorCode.java
│   │       └── InvalidValueException.java
│   └── util
```

- `common` : 공통으로 사용되는 Value 객체들로 구성됩니다. 페이징 처리를 위한 Request, 공통된 응답을 주는 Response 객체들이 있다.
- `config` : 스프링 각종 설정들로 구성된다.
- `error` : 예외 핸들링을 담당하는 클래스로 구성됩니다. Exception Guide에서 설명했던 코드들이 있다.
- `util` : 유틸성 클래스들이 위치한다.

### util

```
└── infra
    ├── email
    └── sms
        ├── AmazonSmsClient.java
        ├── KtSmsClient.java
        ├── SmsClient.java
        └── dto
            └── SmsRequest.java

```

infra 디렉터리는 인프라 스트럭처 관련된 코드들로 구성됩니다. 인프라 스트럭처는 대표적으로 이메일 알림, SMS 알림 등 외부 서비스에 대한 코드들이 존재합니다. 그렇기 때문에 domain, global에 속하지 않습니다. global로 볼 수는 있지만 이 계층도 잘 관리해야 하는 대상이기에 별도의 디렉터리 했습니다.

인프라 스트럭처는 대체성을 강하게 갔습니다. SMS 메시지를 보내는 클라이언트를 국내 사용자에게는 KT SMS, 해외 사용자에게는 Amazon SMS 클라이언트를 이용해서 보낼 수 있습니다.

만약 국내 서비스만 취급한다고 하더라도 언제 다른 플랫폼으로 변경될지 모르니 이런 인프라 스트럭처는 기계적으로 인터페이스를 두고 개발하는 것이 좋습니다. 이런 측면에서 infra 디렉터리로 분리 시켜 관련 코드들을 모았습니다.

# Global Response 세팅

## 개요

- 일관된 Errordh와 Response를 제공.
- `ErrorCode`, `ErrorResponse`, `GlobalExceptionHandler`, `GlobalResponse`, `GlobalResponseAdvice` 클래스를 정의
- 해당 클래스들에 대한 Test code 작성.

## 왜 일관된 Error를 제공해야하는가?

- Error를 class를 이용해 일관되게 제공하지 않는다면 ErrorCode를 그 때 마다 정의하고 Error에 관한 Response를 제공해야 하기 때문에 후에 유지 보수에 좋지 않은 코드가 된다.
- 또한 Spring에서 제공하는 Exception을 그대로 사용하게 된다면, log를 분석 시 정확한 오류를 잡기 어려워지고 한정적인 에러처리를 할 수 밖에 없다.

## 어떻게 일관된 Error를 제공할 것인가?

### `ErrorCode`

```java
package taco.klkl.global.error.exception;

import ...

@Getter
@AllArgsConstructor
public enum ErrorCode {
	// Common
	METHOD_ARGUMENT_INVALID(HttpStatus.BAD_REQUEST, "C010", "유효하지 않은 method 인자 입니다."),
	METHOD_NOT_ALLOWED(HttpStatus.METHOD_NOT_ALLOWED, "C011", "지원하지 않는 HTTP method 입니다."),
	INTERNAL_SERVER_ERROR(HttpStatus.INTERNAL_SERVER_ERROR, "C012", "서버에 문제가 발생했습니다. 관리자에게 문의해주세요."),

	// User

	// Product

	// Like

	// Comment

	// Region

	// Category

	// Filter

	// Notification

	// Search
	;

	private final HttpStatus status;
	private final String code;
	private final String message;
}

```

- BE팀에서 정한 에러코드를 Enum으로 작성.
    - Error Code 확인을 쉽게 하기 위해 ‘C010’와 같은 규칙으로 코드를 정의함.
    - 각자 정의한 message를 한 곳에서 관리하기 쉽게 하기 위해 Enum class로 작성.
    - 이 후 맡은 도메인에 따라 Error code를 추가해 나갈 계획.

### `GlobalErrorExceptionHandler`

```java
package taco.klkl.global.error;

import ...

@Slf4j
@RestControllerAdvice
@RequiredArgsConstructor
public class GlobalExceptionHandler extends ResponseEntityExceptionHandler {

	@Override
	protected ResponseEntity<Object> handleMethodArgumentNotValid(
		MethodArgumentNotValidException ex,
		HttpHeaders headers,
		HttpStatusCode statusCode,
		WebRequest request
	) {
		log.error("MethodArgumentNotValid : {}", ex.getMessage(), ex);
		final ErrorCode errorCode = ErrorCode.METHOD_ARGUMENT_INVALID;
		final ErrorResponse errorResponse = ErrorResponse.of(errorCode.getCode(), errorCode.getMessage());
		final GlobalResponse globalResponse = GlobalResponse.error(errorCode.getCode(), errorResponse);
		return ResponseEntity.status(errorCode.getStatus()).body(globalResponse);
	}

	@Override
	protected ResponseEntity<Object> handleHttpRequestMethodNotSupported(
		HttpRequestMethodNotSupportedException ex,
		HttpHeaders headers,
		HttpStatusCode status,
		WebRequest request
	) {
		log.error("HttpRequestMethodNotSupported : {}", ex.getMessage(), ex);
		final ErrorCode errorCode = ErrorCode.METHOD_NOT_ALLOWED;
		final ErrorResponse errorResponse = ErrorResponse.of(errorCode.getCode(), errorCode.getMessage());
		final GlobalResponse globalResponse = GlobalResponse.error(errorCode.getCode(), errorResponse);
		return ResponseEntity.status(errorCode.getStatus()).body(globalResponse);
	}

	@Override
	protected ResponseEntity<Object> handleExceptionInternal(
		Exception ex,
		Object body,
		HttpHeaders headers,
		HttpStatusCode statusCode,
		WebRequest request
	) {
		log.error("ExceptionInternal : {}", ex.getMessage(), ex);
		final ErrorCode errorCode = ErrorCode.INTERNAL_SERVER_ERROR;
		final ErrorResponse errorResponse = ErrorResponse.of(errorCode.getCode(), errorCode.getMessage());
		final GlobalResponse globalResponse = GlobalResponse.error(errorCode.getCode(), errorResponse);
		return ResponseEntity.status(errorCode.getStatus()).body(globalResponse);
	}

	@ExceptionHandler(CustomException.class)
	public ResponseEntity<Object> handleCustomException(CustomException ex) {
		log.error("CustomException : {}", ex.getMessage(), ex);
		final ErrorCode errorCode = ex.getErrorCode();
		final ErrorResponse errorResponse = ErrorResponse.of(errorCode.getCode(), errorCode.getMessage());
		final GlobalResponse globalResponse = GlobalResponse.error(errorCode.getCode(), errorResponse);
		return ResponseEntity.status(errorCode.getStatus()).body(globalResponse);
	}

	@ExceptionHandler(Exception.class)
	public ResponseEntity<Object> handleException(Exception ex) {
		log.error("InternalServerError : {}", ex.getMessage(), ex);
		final ErrorCode errorCode = ErrorCode.INTERNAL_SERVER_ERROR;
		final ErrorResponse errorResponse = ErrorResponse.of(errorCode.getCode(), errorCode.getMessage());
		final GlobalResponse globalResponse = GlobalResponse.error(errorCode.getCode(), errorResponse);
		return ResponseEntity.status(errorCode.getStatus()).body(globalResponse);
	}
}

```

- `@RestControllerAdvice` 어노테이션.
    - `@ControllerAdivce` 와 `@ResponseBody`(JSON으로 body생성)의 기능을 합한 어노테이션
    - `@ExceptionHandler` 는 특정 매서드가 try, catch 구문을 사용하지 않고 예외처리를 할 수 있게 함.
        
        → 하지만 Controller안에서 한정적으로 사용되기 때문에 반복적인 예외처리 매서드가 생길 가능성이 높음.
        
            또한 Controller가 예외처리 구문도 처리해야 하기 때문에 단일책임 원칙을 위배할 수 있음.
        
    - 그에 반해`@ControllerAdivce` 는 `@Controller` 선언 지점에서 발생한 Response(여기선 예외 Response)을 전역적으로 작동 할 수 있게 함.
        
        → Spring AOP를 이용해 Controller에서 예외처리를 직접 처리 하지않고 ExceptionHandler로 처리할 수 있음.
        
        ```
        💡 AOP(**Aspect-Oriented Programming**) 란?
        
        관점 지향 프로그래밍이란 뜻으로 횡단 관심사(클래스 내부에서 반복적으로 등장하는 코드들 로그, 보안, 예외처리와 같은 부분들)을 하나의 모듈로 분리를 허용하는 프로그래밍 기법. 
        코드내에서 추가 동작(Advice)을 추가하여 비지니스 로직에 관련이 없는 부분을 따로 모듈화 할 수 있음.
        
        ☞ 코드의 가독성과 수정의 용이성이 월등히 높아지기 때문에 사용.
        
        횡단 관심사를 나누지 않고 log를 각각의 매서드나 class에서 직접 구현할 경우 log의 변경사항이 있을 경우 수정 사항을 다 적용해줘야하는 반면 AOP를 이용할 경우 log를 관리하는 클래스만 수정하면 된다.
        
        또한 보안이나 로그, 예외처리 같은 부분은 코드의 가독성을 해칠 수 있기 때문에 이 부분을 분리한다면 가독성도 향상 될 수 있다.
        
        ```
        
- `ResponseEntityExceptionHandler` 를 상속받은 `GlobalExceptionHandler` 로 Error Response를 상황에 맞게 처리하려 함.
    1. `handleMethodArgumentNotValid`
        1. GET, POST 등의 매서드의 인자값이 유효하지 않을경우 해당 ErrorResponse를 GlobalResponse에 전달하는 매서드.
        2. `ResponseEntityExceptionHandler` 의 매서드를 Overriding 하여 정의한 ErrorCode로 body를 ErrorResponse객체에서 작성하고 마지막으로 `GlobalRespone`로 한 번더 감싸 `ResponseEntity` 를 작성.
    2. `handleHttpRequestMethodNotSupported`
        1. GET, POST, DELETE, PUT, PATCH 등 정의한 매서드 외의 값이 들어오는 경우 처리.
        2. 위와 같이`ResponseEntityExceptionHandler` 에 있는 똑같은 매서드를 Overriding. 
    3. `handleExceptionInternal`
        1. 위의 두 경우 외 `ResponseEntityExceptionHandler` 에 정의 되어 있는 오류들을 InternalError로 처리하는 매서드.
        2. `ResponseEntityExceptionHandler` 클래스를 살펴보면 handle~로 시작하는 모든 매서드들은 내부적으로 `handleExceptionInternal` 를 호출하고 있다. 우리가 지정하지 않은 오류들도 `ErrorResponse`와 `GlobalResponse` 를 이용해 작성하기 위해 Overriding 해주었다.
    4. `handleCustomException`
        - `CustomException`
            - 각 domain를 구현하면서 klkl서버에 임의로 정의된 ErrorCode와 message를 RunTimeException형태로 사용하기 위해 구현한 클래스.
        1. `CustomException` 을 파라 미터로 받기 때문에 `.getErrorCode` 매서드를 이용해 에러코드를 가져 올 수 있다.
        2. 그 후 처리는 위와 동일.
    5. `handleException`
        1. Spring에서 처리할 수 있는 Error이외 자바에서 발생할 수 있는 에러를 처리하기 위해서 만든 매서드.
        2. 내부적으로 InternalServerError로 Error를 변환하여 Response를 작성.

```
💡 `@Slf4j` 어노테이션이란?

- Lombok에서 제공해주는 어노테이션으로 log객체를 생성해 로그 관련 매서드 이용이 가능하다.
- 정확한 에러 log 확인을 위해 임의로 작성한 Error message가 아니라 파라미터로 온 Exception ex의 message를 출력했다.
```

## 왜 일관된 Response를 반환해야 하는가?

- 일관된 Response를 제공하면 클라이언트에서 일관된 객체 타입을 받을 수 있다.
- 에러 Response와 정상 Response를 각각 반환한다면 일관성을 헤치게 된다.
- Response를 일관되게 관리해야 이후 유지보수에 용이하다.
    - 따로 관리한다면 에러에 관련된 Response가 변경된다면 에러 Response를 작성하는 class의 매서드를 다 바꿔줘야 한다.

## 어떻게 일관된 Response를 반환 할 것인가?

### `GlobalResponse`

```java
package taco.klkl.global.response;

import ...

public record GlobalResponse(boolean isSuccess, String code, Object data, LocalDateTime timestamp) {
	public static GlobalResponse ok(String code, Object data) {
		return new GlobalResponse(true, code, data, LocalDateTime.now());
	}

	public static GlobalResponse error(String code, ErrorResponse errorResponse) {
		return new GlobalResponse(false, code, errorResponse, LocalDateTime.now());
	}
}
```

- record class를 사용하여 GlobalResponse를 구현.
    - `GlobalResponse`객체는 생성 후 Immutable해야한다.
    - `GlobalResponse` 클래스는 Response와 관련된 데이터를 보유, 전달한다는 의미를 명시적으로 전달 할 수 있다.
    - `toString`, `hashCode`, `Getter`, `Setter`, `Constructor` 같은 매서드를 직접구현하지 않아도 된다.
- error와 ok를 분류하여 예외 Response와 정상 Response를 한 객체 내에서 처리한다.

## `GlobalResponseAdvice`

```java
package taco.klkl.global.response;

import ...

@RestControllerAdvice(basePackages = "taco.klkl")
public class GlobalResponseAdvice implements ResponseBodyAdvice<Object> {
	@Override
	public boolean supports(
		MethodParameter returnType,
		Class<? extends HttpMessageConverter<?>> converterType
	) {
		return true;
	}

	@Override
	public Object beforeBodyWrite(
		Object body,
		MethodParameter returnType,
		MediaType selectedContentType,
		Class<? extends HttpMessageConverter<?>> selectedConverterType,
		ServerHttpRequest request,
		ServerHttpResponse response
	) {
		ServletServerHttpResponse servletServerHttpResponse = (ServletServerHttpResponse)response;
		HttpServletResponse httpServletResponse = servletServerHttpResponse.getServletResponse();
		int status = httpServletResponse.getStatus();
		HttpStatus resolve = HttpStatus.resolve(status);

		if (resolve == null || body instanceof String) {
			return body;
		}
		if (resolve.is2xxSuccessful()) {
			return GlobalResponse.ok("C000", body);
		}
		return body;
	}
}
```

### `ResponseBodyAdvice`

- Controller가 `@ResponseBody`, `ResponseEntity` 를 반환할 경우 Response에 관한 값을 커스터마이징 할 수 있다.

### `@RestControllerAdvice`

- `ErrorHandler` 때와 마찬가지로 `@Controller` 선언 지점 이후 전역적으로 Response(여기선 정상 Response)를 작성 할 경우에 처리.
- basePackages를 통해 taco.klkl로 적용 범위를 적용해줘야한다.
    - Swagger를 통해 API명세를 할 경우 Swagger의 Response 도 공통 Response 형식으로 바꿔버리기 때문에 문제가 발생할 수 있다.

### `support` 매서드

- 특정 경우에 `GlobalResponseAdvice` 가 적용되도록 하고 싶은 경우 Override를 통해 커스터마이징 할 수 있다.
    - 우리의 경우 모든 응답에 대해 `GlobalResponseAdvice`가 적용되길 원하므로 항상 true를 return해준다.

### `beforeBodyWrite` 매서드

- Response Body에 들어갈 값을 `statusCode` 가 200번대 일 경우 `GlobalResponse` 의 `ok` 매서드를 사용하여 Response 객체를 반환한다.
- `statusCode` 가 제공하지 않는 값일 경우 null값이 반환되기에 이 경우 body로 넘어온 값을 그대로 return 한다.
- body가 String으로 넘어왔을 경우도 동일하게 처리.
    
    → 과연 Controller에서 String으로 body를 넘겨줬을 경우 그대로 body를 return 하는게 맞는 것인가..?
    
    → Controller에서 항상 DTO를 반환한다면 해당 문제는 넘어가도 될것으로 사료.
    

## Test Code 작성

### `GlobalExceptionHandlerTest`

```java
package taco.klkl.global.error;

import ...

class GlobalExceptionHandlerTest {

	private GlobalExceptionHandler globalExceptionHandler;

	@BeforeEach
	void setUp() {
		globalExceptionHandler = new GlobalExceptionHandler();
	}

	@Test
	@DisplayName("MethodArgumentNotValidException이 발생한 경우")
	void methodArgumentNotValidOccurred() {
		// given
		MethodArgumentNotValidException exception = mock(MethodArgumentNotValidException.class);
		HttpHeaders headers = new HttpHeaders();
		HttpStatus status = HttpStatus.BAD_REQUEST;
		WebRequest request = mock(WebRequest.class);

		// when
		ResponseEntity<Object> response = globalExceptionHandler.handleMethodArgumentNotValid(
			exception, headers, status, request);

		// then
		assertNotNull(response);
		assertEquals(HttpStatus.BAD_REQUEST, response.getStatusCode());
		assertInstanceOf(GlobalResponse.class, response.getBody());
		GlobalResponse globalResponse = (GlobalResponse)(response.getBody());
		assertInstanceOf(ErrorResponse.class, globalResponse.data());
		ErrorResponse errorResponse = (ErrorResponse)(globalResponse.data());
		assertEquals("C010", errorResponse.code());
		assertEquals("유효하지 않은 method 인자 입니다.", errorResponse.message());
	}

	@Test
	@DisplayName("HttpRequestMethodNotSupported가 발생한 경우")
	void httpRequestMethodNotSupportedOccurred() {
		// given
		HttpRequestMethodNotSupportedException exception = mock(HttpRequestMethodNotSupportedException.class);
		HttpHeaders headers = new HttpHeaders();
		HttpStatus status = HttpStatus.METHOD_NOT_ALLOWED;
		WebRequest request = mock(WebRequest.class);

		// when
		ResponseEntity<Object> response = globalExceptionHandler.handleHttpRequestMethodNotSupported(
			exception, headers, status, request);

		// then
		assertNotNull(response);
		assertEquals(HttpStatus.METHOD_NOT_ALLOWED, response.getStatusCode());
		assertInstanceOf(GlobalResponse.class, response.getBody());
		GlobalResponse globalResponse = (GlobalResponse)(response.getBody());
		assertInstanceOf(ErrorResponse.class, globalResponse.data());
		ErrorResponse errorResponse = (ErrorResponse)(globalResponse.data());
		assertEquals("C011", errorResponse.code());
		assertEquals("지원하지 않는 HTTP method 입니다.", errorResponse.message());
	}

	@Test
	@DisplayName("ExceptionInternal이 발생한 경우")
	void ExceptionInternalOccurred() {
		// given
		Exception exception = new RuntimeException("Test exception");
		HttpHeaders headers = new HttpHeaders();
		HttpStatus status = HttpStatus.INTERNAL_SERVER_ERROR;
		WebRequest request = mock(WebRequest.class);

		// when
		ResponseEntity<Object> response = globalExceptionHandler.handleExceptionInternal(
			exception, null, headers, status, request);

		// then
		assertNotNull(response);
		assertEquals(HttpStatus.INTERNAL_SERVER_ERROR, response.getStatusCode());
		assertInstanceOf(GlobalResponse.class, response.getBody());
		GlobalResponse globalResponse = (GlobalResponse)(response.getBody());
		assertInstanceOf(ErrorResponse.class, globalResponse.data());
		ErrorResponse errorResponse = (ErrorResponse)(globalResponse.data());
		assertEquals("C012", errorResponse.code());
		assertEquals("서버에 문제가 발생했습니다. 관리자에게 문의해주세요.", errorResponse.message());
	}

	@Test
	@DisplayName("CustomException이 발생한 경우")
	void customExceptionOccurred() {
		// given
		CustomException exception = new CustomException(ErrorCode.SAMPLE_ERROR);

		// when
		ResponseEntity<Object> response = globalExceptionHandler.handleCustomException(exception);

		// then
		assertNotNull(response);
		assertEquals(HttpStatus.BAD_REQUEST, response.getStatusCode());
		assertInstanceOf(GlobalResponse.class, response.getBody());
		GlobalResponse globalResponse = (GlobalResponse)(response.getBody());
		assertInstanceOf(ErrorResponse.class, globalResponse.data());
		ErrorResponse errorResponse = (ErrorResponse)(globalResponse.data());
		assertEquals("C999", errorResponse.code());
		assertEquals("샘플 에러입니다.", errorResponse.message());
	}

	@Test
	@DisplayName("Exception이 발생한 경우")
	void handleException() {
		// given
		Exception exception = new RuntimeException("Unexpected exception");

		// when
		ResponseEntity<Object> response = globalExceptionHandler.handleException(exception);

		// then
		assertNotNull(response);
		assertEquals(HttpStatus.INTERNAL_SERVER_ERROR, response.getStatusCode());
		assertNotNull(response.getBody());
		GlobalResponse globalResponse = (GlobalResponse)(response.getBody());
		ErrorResponse errorResponse = (ErrorResponse)(globalResponse.data());
		assertEquals("C012", errorResponse.code());
		assertEquals("서버에 문제가 발생했습니다. 관리자에게 문의해주세요.", errorResponse.message());
	}
}
```

- `handleMethodArgumentNotValid`, `handleHttpRequestMethodNotSupported`, `handleExceptionInternal`, `handleCustomException`, `handleException` 매서드에 각각의 `exception, headers, status, request` 를 인자로 넘겨 준 후 우리가 설정한 ErrorCode값이 반환되는지 테스트.

### `GlobalResponseAdviceTest`

```java
package taco.klkl.global.response;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.mockito.Mock;
import org.mockito.MockitoAnnotations;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.http.server.ServerHttpRequest;
import org.springframework.http.server.ServletServerHttpResponse;
import org.springframework.mock.web.MockHttpServletResponse;

class GlobalResponseAdviceTest {

	private GlobalResponseAdvice advice;

	@Mock
	private ServerHttpRequest request;

	@Mock
	private ServletServerHttpResponse response;

	@BeforeEach
	void setUp() {
		MockitoAnnotations.openMocks(this);
		advice = new GlobalResponseAdvice();
	}

	@Test
	@DisplayName("supports 메소드가 항상 true를 반환하는지 확인")
	void testSupports() {
		assertTrue(advice.supports(null, null));
	}

	@Test
	@DisplayName("성공 상태 코드(2xx)에 대해 GlobalResponse 객체를 반환하는지 확인")
	void testBeforeBodyWrite_WithSuccessStatus() {
		// Given
		Object body = new Object();
		MockHttpServletResponse mockResponse = new MockHttpServletResponse();
		mockResponse.setStatus(HttpStatus.OK.value());
		when(response.getServletResponse()).thenReturn(mockResponse);

		// When
		Object result = advice.beforeBodyWrite(body, null, MediaType.APPLICATION_JSON, null, request, response);

		// Then
		assertTrue(result instanceof GlobalResponse);
		GlobalResponse globalResponse = (GlobalResponse)result;
		assertEquals("C000", globalResponse.code());
		assertEquals(body, globalResponse.data());
	}

	@Test
	@DisplayName("오류 상태 코드에 대해 원본 body를 그대로 반환하는지 확인")
	void testBeforeBodyWrite_WithErrorStatus() {
		// Given
		Object body = new Object();
		MockHttpServletResponse mockResponse = new MockHttpServletResponse();
		mockResponse.setStatus(HttpStatus.BAD_REQUEST.value());
		when(response.getServletResponse()).thenReturn(mockResponse);

		// When
		Object result = advice.beforeBodyWrite(body, null, MediaType.APPLICATION_JSON, null, request, response);

		// Then
		assertEquals(body, result);
	}

	@Test
	@DisplayName("body가 String 타입일 때 원본 body를 그대로 반환하는지 확인")
	void testBeforeBodyWrite_WithStringBody() {
		// Given
		String body = "Test String";
		MockHttpServletResponse mockResponse = new MockHttpServletResponse();
		mockResponse.setStatus(HttpStatus.OK.value());
		when(response.getServletResponse()).thenReturn(mockResponse);

		// When
		Object result = advice.beforeBodyWrite(body, null, MediaType.APPLICATION_JSON, null, request, response);

		// Then
		assertEquals(body, result);
	}

	@Test
	@DisplayName("HttpStatus가 null일 때 (즉, 유효하지 않은 상태 코드) 원본 body를 그대로 반환하는지 확인")
	void testBeforeBodyWrite_WithNullHttpStatus() {
		// Given
		Object body = new Object();
		MockHttpServletResponse mockResponse = new MockHttpServletResponse();
		mockResponse.setStatus(999); // Invalid status code
		when(response.getServletResponse()).thenReturn(mockResponse);

		// When
		Object result = advice.beforeBodyWrite(body, null, MediaType.APPLICATION_JSON, null, request, response);

		// Then
		assertEquals(body, result);
	}
}
```

- `support` 매서드가 항상 `true`를 `return` 하는지 확인
    - 테스트 내용 : `Advice` 객체의 `support` 매서드를 호출해 항상 true를 반환하는지 여부 테스트.
    - 고려해 볼 만한 내용 : `Controller`가 `ResponseEntity`를 반환할 경우 `support` 매서드가 항상 `true`를 반환하는지 확인 하는것도 추가하면 좋을 것 같음.
- 성공 `status code`일 경우 `GlobalResponse` 객체를 반환하는 지 테스트.
    - 테스트 내용 : `Mock` 객체를 이용해 가상의 `ServletServerHttpResponse` 를 생성하여 `200_OK` 대입 후. beforeBodyWrite에 인자로 넘겨준 후 반환 값이 `GlobalResponse`객체인지, 지정한 `statusCode` 가 맞는지 등 확인.
    - 고려해 볼만한 내용 : 이것도 `support` 매소드 테스트 내용과 같이 `ResponseEntity` 를 반환할 경우 beforeBodyWrite 함수가 잘 작동하는지 테스트 하는 코드를 추가해도 좋을 것 같다.
- Error가 발생하거나 body가 `String` 타입일 경우 원본 body를 그대로 전달 하는지에 대한 테스트.
    - 테스트 내용 : `ErrorException`이 발생하거나 `Controller` 가 `String` 타입의 body를 반환할 경우 원본`body` 를 그대로 반환하는지 `Mock`을 이용하여 가상의 `Response`를 만드는지 확인.
    - 고려해 볼만한 내용 :
        1. Exception에 대한 처리는 `GlobalExceptionHandler`에서 처리하는데 과연 이 내용을 `GlobalResponseAdvice`에서 테스트를 실핸하는게 맞는가? 해당처리는 존재하지 않는 `ErrorCode`를 받았을때 `null`처리를 된 `HttpStatusCode` 값을 가지고 있는 `response body`를 그대로 반환 하는지에 대한 테스트 하는게 더 맞다고 생각.
        2. Controller에서 String을 전달해줄 경우 해당 body를 그대로 전달하는게 맞는가? 이걸 똑같이 `GlobalResponse` Wrapper로 감싸는게 더 좋지 않을까?

```
💡 @BeforeEach
void setUp() {}

테스트 실행전 필요한 객체들을 생성. `Constructor` 와 비슷한 역할을 한다고 생각하면 됨.
```