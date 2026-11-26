# 코드 컨벤션

> Confluence 원본: [코드 컨벤션](https://tlals0028.atlassian.net/wiki/x/BIBYAQ)

## 1. Repository 메서드명
- 기본 CRUD 네이밍은 다음 5가지를 표준으로 사용합니다.
  - `find`, `findAll`, `add`, `update`, `delete`
- **논리 삭제**를 수행하더라도 Repository의 삭제 메서드명은 `delete...`로 유지합니다.

## 2. 도메인 · 공통 코드 컨벤션
- **일시(DateTime) 타입**: Java에서 일시 필드는 `LocalDateTime`을 사용합니다.
- **도메인 클래스명**: 단일 테이블에 매핑되는 클래스명에는 `VO`를 붙이지 않습니다.

## 3. DTO 명명 규칙 (2026-11-26)

| 용도 | 이름 패턴 | 적용 예시 |
| :--- | :--- | :--- |
| 생성 요청 | `Create{대상}Request` | `CreateGreenhouseRequest`, `CreateCultivationDiaryRequest` |
| 수정 요청 | `Update{대상}Request` | `UpdateGreenhouseRequest`, `UpdateMemberProfileRequest` |
| 상태 변경 요청 | `{행위}{대상}Request` | `EndCultivationPlanRequest` |
| 목록 검색 조건 | `{대상}SearchRequest` | `CultivationPlanSearchRequest`, `EnvironmentHistorySearchRequest` |
| 단건 응답 | `{대상}Response` | `GreenhouseResponse`, `MemberProfileResponse` |
| 목록·상세 응답 필드가 다를 때 | `{대상}SummaryResponse`, `{대상}DetailResponse` | `CultivationDiarySummaryResponse`, `CultivationDiaryDetailResponse` |

## 4. Spring Boot 환경 설정 참고

### `application.yml`
```yaml
server:
  port: ${SERVER_PORT}
spring:
  application:
    name: ModooOnsil
  datasource:
    driver-class-name: ${DB_DRIVER_NAME}
    url: ${DB_URL}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
  thymeleaf:
    prefix: classpath:/templates/
    suffix: .html
    cache: false
    check-template-location: true
  config:
    import: optional:file:.env[.properties]
mybatis:
  mapper-locations: classpath:mappers/**/*.xml
  configuration:
    map-underscore-to-camel-case: true
```

### `.env` 예시 (실제 비밀값은 커밋하지 않음)
```env
SERVER_PORT=8881
DB_DRIVER_NAME=org.mariadb.jdbc.Driver
DB_URL=jdbc:mariadb://127.0.0.1:3306/mydb?characterEncoding=UTF-8
DB_USERNAME=<DB_USERNAME>
DB_PASSWORD=<DB_PASSWORD>
```

## 5. 논의 사항
- 회원의 내정보 조회 시 컨트롤러에서 `memberId`를 입력으로 받습니다.
- 예외 처리 방식: 기본 Exception 처리 우선 적용 (커스텀 Exception 및 Adapter 구현 방식은 Controller 구현 완료 후 논의).
