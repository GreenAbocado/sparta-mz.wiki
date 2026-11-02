
# [Get All Customer] 고객 목록 조회

기본 정보

| 항목 | 내용 |
|---|---|
| Method | GET |
| URL | `/customers` |
| 설명 | 고객 목록을 조회하며, 검색어와 고객 상태에 따른 필터링 및 페이징, 정렬 기능 제공 |
| 인증 | 필요 |

Request
- Header

| 이름 | 값 | 필수 | 설명 |
|---|---|---|---|
| Cookie | `JSESSIONID=?` | O | 세션 정보 |

- Query Parameter

| 이름 | 타입 | 필수 | 기본값 | 설명 |
|---|---|---|---|---|
| keyword | String | X | - | 고객 이름 또는 이메일 검색 |
| page | int | X | 1 | 페이지 번호 |
| size | int | X | 10 | 페이지당 조회할 고객 수 |
| sortBy | String | X | id | 정렬 기준 (`id`, `name`, `email`, `phone`, `status`, `createdAt`, `modifiedAt`) |
| sortOrder | String | X | asc | 정렬 순서 (`asc`, `desc`) |

Response

- 성공 (상태 코드: **200 OK**)

**페이지 응답**

| 필드 | 타입 | 설명 |
|---|---|---|
| content | List<CustomerResponse> | 고객 목록 |
| currentPage | int | 현재 페이지 번호 |
| pageSize | int | 페이지당 조회 개수 |
| totalElements | long | 전체 고객 수 |
| totalPages | int | 전체 페이지 수 |

**CustomerResponse**

| 필드 | 타입 | 설명 |
|---|---|---|
| id | Long | 고객 ID |
| name | String | 고객 이름 |
| email | String | 이메일 |
| phone | String | 전화번호 |
| status | CustomerStatus | 고객 상태 |
| createdAt | LocalDateTime | 가입일 |
| modifiedAt | LocalDateTime | 고객 정보 수정일 |

성공 예시

```json
{
  "content": [
    {
      "id": 1,
      "name": "고객1",
      "email": "customer@example.com",
      "phone": "01012345678",
      "status": "ACTIVE",
      "createdAt": "2026-10-28T10:00:00",
      "modifiedAt": "2026-10-28T10:00:00"
    }
  ],
  "currentPage": 1,
  "pageSize": 10,
  "totalElements": 25,
  "totalPages": 3
}
```

---

# [Get Customer] 고객 상세 조회

기본 정보

| 항목 | 내용 |
|---|---|
| Method | GET |
| URL | `/customers/{customerId}` |
| 설명 | 특정 고객 정보를 조회 |
| 인증 | 필요 |

Request
- Header

| 이름 | 값 | 필수 | 설명 |
|---|---|---|---|
| Cookie | `JSESSIONID=?` | O | 세션 정보 |

- Path Variable

| 이름 | 타입 | 설명 |
|---|---|---|
| customerId | Long | 조회할 고객 ID |

Response

- 성공 (상태 코드: **200 OK**)

| 필드 | 타입 | 설명 |
|---|---|---|
| id | Long | 고객 ID |
| name | String | 고객 이름 |
| email | String | 이메일 |
| phone | String | 전화번호 |
| status | CustomerStatus | 고객 상태 |
| createdAt | LocalDateTime | 가입일 |
| modifiedAt | LocalDateTime | 고객 정보 수정일 |

성공 예시

```json
{
  "id": 1,
  "name": "고객1",
  "email": "customer@example.com",
  "phone": "01012345678",
  "status": "ACTIVE",
  "createdAt": "2026-10-28T10:00:00",
  "modifiedAt": "2026-10-28T10:00:00"
}
```

---

# [Update Customer] 고객 정보 수정

기본 정보

| 항목 | 내용 |
|---|---|
| Method | PATCH |
| URL | `/customers/{customerId}` |
| 설명 | 특정 고객의 정보 수정 (name, phone, email) |
| 인증 | 필요 |

Request
- Header

| 이름 | 값 | 필수 | 설명 |
|---|---|---|---|
| Cookie | `JSESSIONID=?` | O | 세션 정보 |
| Content-Type | `application/json` | O | 요청 데이터 형식 |

- Path Variable

| 이름 | 타입 | 설명 |
|---|---|---|
| customerId | Long | 수정할 고객 ID |

- Body

| 필드 | 타입 | Validation | 설명 |
|---|---|---|---|
| name | String | `@NotBlank` | 고객 이름 |
| email | String | `@NotBlank`, `@Email` | 고객 이메일 |
| phone | String | `@NotBlank`, `@Pattern` | 고객 전화번호 |

요청 예시

```json
{
  "name": "고객1",
  "email": "customer@example.com",
  "phone": "010-1234-5678"
}
```

Response

- 성공 (상태 코드: **200 OK**)

| 필드 | 타입 | 설명 |
|---|---|---|
| id | Long | 고객 ID |
| name | String | 고객 이름 |
| email | String | 이메일 |
| phone | String | 전화번호 |
| status | CustomerStatus | 고객 상태 |
| createdAt | LocalDateTime | 가입일 |
| modifiedAt | LocalDateTime | 고객 정보 수정일 |

성공 예시

```json
{
  "id": 1,
  "name": "고객1",
  "email": "customer@example.com",
  "phone": "01012345678",
  "status": "ACTIVE",
  "createdAt": "2026-10-28T10:00:00",
  "modifiedAt": "2026-10-28T10:00:00"
}
```

---

# [Update Customer Status] 고객 상태 변경

기본 정보

| 항목 | 내용 |
|---|---|
| Method | PATCH |
| URL | `/customers/{customerId}/status` |
| 설명 | 특정 고객의 상태 변경 |
| 인증 | 필요 |

Request
- Header

| 이름 | 값 | 필수 | 설명 |
|---|---|---|---|
| Cookie | `JSESSIONID=?` | O | 세션 정보 |
| Content-Type | `application/json` | O | 요청 데이터 형식 |

- Path Variable

| 이름 | 타입 | 설명 |
|---|---|---|
| customerId | Long | 수정할 고객 ID |

- Body

| 필드 | 타입 | Validation | 설명 |
|---|---|---|---|
| status | String | `@NotBlank` | 변경할 고객 상태 |

요청 예시

```json
{
  "status": "INACTIVE"
}
```

Response

- 성공 (상태 코드: **200 OK**)

| 필드 | 타입 | 설명 |
|---|---|---|
| id | Long | 고객 ID |
| name | String | 고객 이름 |
| email | String | 이메일 |
| phone | String | 전화번호 |
| status | CustomerStatus | 고객 상태 |
| createdAt | LocalDateTime | 가입일 |
| modifiedAt | LocalDateTime | 고객 정보 수정일 |

성공 예시

```json
{
  "id": 1,
  "name": "고객1",
  "email": "customer@example.com",
  "phone": "01012345678",
  "status": "INACTIVE",
  "createdAt": "2026-10-28T10:00:00",
  "modifiedAt": "2026-10-28T10:00:00"
}
```

---

# [Delete Customer] 고객 삭제

기본 정보

| 항목 | 내용 |
|---|---|
| Method | DELETE |
| URL | `/customers/{customerId}` |
| 설명 | 특정 고객 삭제 |
| 인증 | 필요 |

Request
- Header

| 이름 | 값 | 필수 | 설명 |
|---|---|---|---|
| Cookie | `JSESSIONID=?` | O | 세션 정보 |

- Path Variable

| 이름 | 타입 | 설명 |
|---|---|---|
| customerId | Long | 삭제할 고객 ID |

Response

- 성공 (상태 코드: **200 OK**)

| 필드 | 타입 | 설명 |
|---|---|---|
| customerId | Long | 고객 ID |
| name | String | 고객 이름 |
| deleted | LocalDateTime | 삭제 시간 |

성공 예시

```json
{
  "customerId": 1,
  "name": "김민준",
  "deleted": "2026-10-30T17:44:05.160465"
}
```

---

# 공통 에러 코드

| HTTP 상태 | 에러 코드 | 메시지 | 발생 상황 |
|---|---|---|---|
| 400 | G001 | 요청 형식이 잘못되었습니다. | 경로 변수 타입 변환 실패 또는 요청 형식 오류 |
| 400 | G002 | 입력값 검증에 실패하였습니다. | 요청 데이터 검증 오류 (Bean Validation) |
| 404 | G003 | URL 경로가 잘못되었습니다. | 존재하지 않는 URL 경로 요청 |
| 405 | G004 | HTTP 메서드가 잘못되었습니다. | 지원하지 않는 HTTP 메서드 요청 |
| 401 | G005 | 인증에 실패하였습니다. | 인증되지 않은 사용자 요청 |
| 401 | G006 | 세션이 강제 만료되었습니다. 다시 로그인 해주세요. | 세션 강제 만료 |
| 403 | G007 | 관리자 인가에 실패하였습니다. | 관리자 인가 실패 |
| 400 | G008 | 정렬 순서는 asc 또는 desc만 가능합니다. | 정렬 순서 오류 |
| 400 | G009 | 유효하지 않은 상태입니다. (ACTIVE, INACTIVE, SUSPENDED) | 고객 상태 입력 오류 |
| 500 | G500 | 서버 내부 오류입니다. | 서버 오류 |
| 400 | C001 | 유효하지 않은 상태입니다. (ACTIVE, INACTIVE, SUSPENDED) | 정의되지 않은 CustomerStatus 값을 전달한 경우 |
| 400 | C002 | 지원하지 않는 정렬 기준입니다. (id, name, email, phone, status, createdAt, modifiedAt) | 정렬 기준 입력 오류 |
| 404 | C003 | 해당 ID의 고객 정보를 찾을 수 없습니다. | 해당 ID의 고객이 존재하지 않거나 삭제된 경우 |
| 409 | C005 | 이미 사용 중인 이메일입니다. | 중복 이메일 검증 |
