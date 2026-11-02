# [Register Admin] 관리자 회원가입

기본 정보
| 항목 | 내용 |
|---|---|
| Method | POST |
| URL | `/admins/register` |
| 설명 | 새로운 관리자 계정 등록 |
| 인증 | 불필요 |

Request

- Header

| 이름 | 값 | 필수 | 설명 |
|---|---|---|---|
| Content-Type | application/json | O | 요청 본문 데이터 |

- Body

| 필드 | 타입 | Validation | 설명 |
|---|---|---|---|
| name | String | `@NotBlank` | 관리자 이름 |
| email | String | `@NotBlank`, `@Email` | 관리자 이메일 |
| password | String | `@NotBlank`, `@Size(min=8)` | 비밀번호 (8자 이상) |
| phone | String | `@Pattern` | 전화번호 (010-XXXX-XXXX) |
| role | AdminRole | `@NotNull` | 관리자 역할 |

**Request 예시**

```json
{
  "name": "홍길동",
  "email": "admin@example.com",
  "password": "password123",
  "phone": "010-1234-5678",
  "role": "OPERATION"
}
```

Response

- 성공 (201 Created)

| 필드 | 타입 | 설명 |
|---|---|---|
| id | Long | 관리자 고유 ID |
| email | String | 이메일 |
| name | String | 이름 |
| role | AdminRole | 관리자 역할 |

**Response 예시**

```json
{
  "id": 1,
  "email": "admin@example.com",
  "name": "홍길동",
  "role": "OPERATION"
}
```
---

# [Login Admin] 관리자 로그인

기본 정보

| 항목 | 내용 |
|---|---|
| Method | POST |
| URL | `/admins/login` |
| 설명 | 관리자 로그인 |
| 인증 | 불필요 |

Request

- Header

| 이름 | 값 | 필수 | 설명 |
|---|---|---|---|
| Content-Type | application/json | O | 요청 본문 데이터 |

- Body

| 필드 | 타입 | Validation | 설명 |
|---|---|---|---|
| email | String | `@NotBlank`, `@Email` | 관리자 이메일 |
| password | String | `@NotBlank`, `@Size(min=8)` | 비밀번호 (8자 이상) |

**Request 예시**

```json
{
  "email": "admin@example.com",
  "password": "password123"
}
```

Response

- 성공 (200 OK)

| 필드 | 타입 | 설명 |
|---|---|---|
| id | Long | 관리자 고유 ID |
| adminRole | AdminRole | 관리자 역할 |

**Response 예시**

```json
{
  "id": 1,
  "adminRole": "SUPER"
}
```
---

# [Logout Admin] 관리자 로그아웃

기본 정보

| 항목 | 내용 |
|---|---|
| Method | POST |
| URL | `/admins/logout` |
| 설명 | 관리자 로그아웃 |
| 인증 | 필요 |

Request

- Header

| 이름 | 값 | 필수 | 설명 |
|---|---|---|---|
| Cookie | JSESSIONID=? | O | 로그인 시 발급받은 세션 쿠키 |

Response

- 성공 (200 OK)

응답 본문 없음

---

# [Get All Admins] 관리자 전체 조회

기본 정보

| 항목 | 내용 |
|---|---|
| Method | GET |
| URL | `/admins` |
| 설명 | 관리자 목록 조회 및 검색 |
| 인증 | 필요 (SUPER 관리자) |

- Request

- Header

| 이름 | 값 | 필수 | 설명 |
|---|---|---|---|
| Cookie | JSESSIONID=? | O | 로그인 시 발급받은 세션 쿠키 |

- Query Parameter

| 이름 | 타입 | 필수 | 기본값 | 설명 |
|---|---|---|---|---|
| keyword | String | X | - | 관리자 이름 또는 이메일 검색 |
| page | int | X | 1 | 조회할 페이지 번호 (1 이상) |
| size | int | X | 10 | 페이지당 데이터 개수 |
| sortBy | String | X | createdAt | 정렬 기준 (createdAt, name, email, role, status) |
| sortOrder | String | X | asc | 정렬 순서 (asc, desc) |
| role | AdminRole | X | - | 관리자 역할 필터 (SUPER, OPERATION, CS) |
| status | AdminStatus | X | - | 관리자 상태 필터 (PENDING, ACTIVE, REJECTED, SUSPENDED, INACTIVE) |

Response

- 성공 (200 OK)

| 필드 | 타입 | 설명 |
|---|---|---|
| content | List<AdminResponse> | 관리자 목록 |
| currentPage | int | 현재 페이지 |
| pageSize | int | 페이지 크기 |
| totalElements | long | 전체 데이터 개수 |
| totalPages | int | 전체 페이지 수 |

**AdminResponse**

| 필드 | 타입 | 설명 |
|---|---|---|
| id | Long | 관리자 고유 ID |
| name | String | 이름 |
| email | String | 이메일 |
| phone | String | 전화번호 |
| status | AdminStatus | 관리자 상태 |
| role | AdminRole | 관리자 역할 |
| createdAt | LocalDateTime | 가입일 |
| approvedAt | LocalDateTime | 승인일 |
| rejectedAt | LocalDateTime | 거부일 |
| rejectionReason | String | 거부 사유 |

**Response 예시**

```json
{
  "content": [
    {
      "id": 2,
      "name": "운영A",
      "email": "a@test.com",
      "phone": "010-1111-1111",
      "status": "PENDING",
      "role": "OPERATION",
      "createdAt": "2026-10-30T12:17:15",
      "approvedAt": null,
      "rejectedAt": null,
      "rejectionReason": null
    }
  ],
  "currentPage": 1,
  "pageSize": 10,
  "totalElements": 1,
  "totalPages": 1
}
```
---

# [Get Admin] 관리자 단건 조회

기본 정보
| 항목 | 내용 |
|---|---|
| Method | GET |
| URL | `/admins/{id}` |
| 설명 | 특정 관리자 정보 조회 |
| 인증 | 필요 (SUPER 관리자) |

- Request

- Header

| 이름 | 값 | 필수 | 설명 |
|---|---|---|---|
| Cookie | JSESSIONID=? | O | 로그인 시 발급받은 세션 쿠키 |

- Path Variable

| 이름 | 타입 | 설명 |
|---|---|---|
| id | Long | 조회할 관리자의 고유 ID |

Response

- 성공 (200 OK)

| 필드 | 타입 | 설명 |
|---|---|---|
| id | Long | 관리자 고유 ID |
| name | String | 이름 |
| email | String | 이메일 |
| phone | String | 전화번호 |
| status | AdminStatus | 관리자 상태 |
| role | AdminRole | 관리자 역할 |
| createdAt | LocalDateTime | 가입일 |
| approvedAt | LocalDateTime | 승인일 |
| rejectedAt | LocalDateTime | 거부일 |
| rejectionReason | String | 거부 사유 |

**Response 예시**

```json
{
  "approvedAt": null,
  "createdAt": "2026-10-30T16:56:16.259882",
  "email": "admin1@example.com",
  "id": 3,
  "name": "홍길동",
  "phone": "010-1234-5678",
  "rejectedAt": null,
  "rejectionReason": null,
  "role": "CS",
  "status": "PENDING"
}
```
---

# [Update Admin] 관리자 수정

기본 정보
| 항목 | 내용 |
|---|---|
| Method | POST |
| URL | `/admins/{id}` |
| 설명 | 관리자의 이름, 이메일, 전화번호 수정 |
| 인증 | 필요 |

- Request

- Header

| 이름 | 값 | 필수 | 설명 |
|---|---|---|---|
| Content-Type | application/json | O | 요청 본문 데이터 |
| Cookie | JSESSIONID=? | O | 로그인 시 발급받은 세션 쿠키 |

- Path Variable

| 이름 | 타입 | 설명 |
|---|---|---|
| id | Long | 수정할 관리자의 고유 ID |

- Body

| 필드 | 타입 | Validation | 설명 |
|---|---|---|---|
| name | String | `@NotBlank` | 수정할 이름 |
| email | String | `@NotBlank`, `@Email` | 수정할 이메일 |
| phone | String | `@NotBlank`, `@Pattern` | 수정할 전화번호 |

**Request 예시**

```json
{
  "name": "홍길동이였던것",
  "email": "wasemail@example.com",
  "phone": "010-9999-9999"
}
```

Response

- 성공 (200 OK)

| 필드 | 타입 | 설명 |
|---|---|---|
| id | Long | 관리자 고유 ID |
| name | String | 이름 |
| email | String | 이메일 |
| phone | String | 전화번호 |
| role | AdminRole | 관리자 역할 |
| status | AdminStatus | 관리자 상태 |
| approvedAt | LocalDateTime | 승인일 |
| rejectedAt | LocalDateTime | 거부일 |
| rejectionReason | String | 거부 사유 |

**Response 예시**

```json
{
  "approvedAt": null,
  "email": "wasemail@example.com",
  "id": 3,
  "name": "홍길동이였던것",
  "phone": "010-9999-9999",
  "rejectedAt": null,
  "rejectionReason": null,
  "role": "CS",
  "status": "PENDING"
}
```
---

# [Update Admin Role] 관리자 역할 수정

기본 정보

| 항목 | 내용 |
|---|---|
| Method | PUT |
| URL | `/admins/{id}/role` |
| 설명 | 관리자 역할 수정 |
| 인증 | 필요 (SUPER 관리자) |

Request

- Header

| 이름 | 값 | 필수 | 설명 |
|---|---|---|---|
| Content-Type | application/json | O | 요청 본문 데이터 |
| Cookie | JSESSIONID=? | O | 로그인 시 발급받은 세션 쿠키 |

- Path Variable

| 이름 | 타입 | 설명 |
|---|---|---|
| id | Long | 역할을 수정할 관리자의 ID |

- Body

| 필드 | 타입 | Validation | 설명 |
|---|---|---|---|
| role | AdminRole | `@NotNull` | 변경할 관리자 역할 |

**Request 예시**

```json
{
  "role": "CS"
}
```

Response

- 성공 (200 OK)

| 필드 | 타입 | 설명 |
|---|---|---|
| id | Long | 관리자 고유 ID |
| role | AdminRole | 변경된 관리자 역할 |

**Response 예시**

```json
{
  "id": 3,
  "role": "CS"
}
```

---

# [Update Admin Status] 관리자 상태 수정

기본 정보

| 항목 | 내용 |
|---|---|
| Method | PUT |
| URL | `/admins/{id}/status` |
| 설명 | 관리자 상태 수정 |
| 인증 | 필요 (SUPER 관리자) |

Request

- Header

| 이름 | 값 | 필수 | 설명 |
|---|---|---|---|
| Content-Type | application/json | O | 요청 본문 데이터 |
| Cookie | JSESSIONID=? | O | 로그인 시 발급받은 세션 쿠키 |

- Path Variable

| 이름 | 타입 | 설명 |
|---|---|---|
| id | Long | 수정할 관리자의 고유 ID |

- Body
| 필드 | 타입 | Validation | 설명 |
|---|---|---|---|
| status | AdminStatus | `@NotNull` | 변경할 관리자 상태 |

**Request 예시**

```json
{
  "status": "ACTIVE"
}
```

Response

- 성공 (200 OK)

| 필드 | 타입 | 설명 |
|---|---|---|
| id | Long | 관리자 고유 ID |
| status | AdminStatus | 변경된 관리자 상태 |
| rejectionReason | String | 거절 사유 |

**Response 예시**

```json
{
  "id": 2,
  "rejectionReason": null,
  "status": "ACTIVE"
}
```
---

# [Delete Admin] 관리자 삭제

기본 정보
| 항목 | 내용 |
|---|---|
| Method | DELETE |
| URL | `/admins/{id}` |
| 설명 | 관리자 삭제 |
| 인증 | 필요 (SUPER 관리자) |

- Request

- Header

| 이름 | 값 | 필수 | 설명 |
|---|---|---|---|
| Cookie | JSESSIONID=? | O | 로그인 시 발급받은 세션 쿠키 |

- Path Variable

| 이름 | 타입 | 설명 |
|---|---|---|
| id | Long | 삭제할 관리자의 고유 ID |

Response

- 성공 (204 No Content)

응답 본문 없음

---

# [Approve Admin] 관리자 가입 승인

기본 정보

| 항목 | 내용 |
|---|---|
| Method | PUT |
| URL | `/admins/{id}/approve` |
| 설명 | 승인 대기(PENDING) 관리자를 활성(ACTIVE) 상태로 변경하고 승인일 기록 |
| 인증 | 필요 (SUPER 관리자) |

- Request

- Header

| 이름 | 값 | 필수 | 설명 |
|---|---|---|---|
| Cookie | JSESSIONID=? | O | 로그인 세션 |

- Path Variable

| 이름 | 타입 | 설명 |
|---|---|---|
| id | Long | 승인할 관리자 ID |

Response

- 성공 (200 OK)

| 필드 | 타입 | 설명 |
|---|---|---|
| id | Long | 관리자 ID |
| name | String | 이름 |
| email | String | 이메일 |
| phone | String | 전화번호 |
| status | AdminStatus | 변경된 상태 (ACTIVE) |
| role | AdminRole | 관리자 역할 |
| createdAt | LocalDateTime | 가입일 |
| approvedAt | LocalDateTime | 승인일 |
| rejectedAt | LocalDateTime | 거부일 |
| rejectionReason | String | 거부 사유 |

**Response 예시**

```json
{
  "id": 2,
  "name": "운영A",
  "email": "a@test.com",
  "phone": "010-1111-1111",
  "status": "ACTIVE",
  "role": "OPERATION",
  "createdAt": "2026-10-30T12:10:02",
  "approvedAt": "2026-10-30T12:12:40",
  "rejectedAt": null,
  "rejectionReason": null
}
```

---

# [Reject Admin] 관리자 가입 거부

기본 정보
| 항목 | 내용 |
|---|---|
| Method | PUT |
| URL | `/admins/{id}/reject` |
| 설명 | 승인 대기(PENDING) 관리자를 거부(REJECTED) 상태로 변경하고 거부일 및 사유 기록 |
| 인증 | 필요 (SUPER 관리자) |

Request

- Header

| 이름 | 값 | 필수 | 설명 |
|---|---|---|---|
| Content-Type | application/json | O | 요청 본문 데이터 |
| Cookie | JSESSIONID=? | O | 로그인 세션 |

- Path Variable

| 이름 | 타입 | 설명 |
|---|---|---|
| id | Long | 거부할 관리자 ID |


- Body

| 필드 | 타입 | Validation | 설명 |
|---|---|---|---|
| rejectionReason | String | `@NotBlank`, `@Size(max=255)` | 거부 사유 (255자 이하) |

**Request 예시**

```json
{
  "rejectionReason": "제출 정보 불충분"
}
```

Response

- 성공 (200 OK)

| 필드 | 타입 | 설명 |
|---|---|---|
| id | Long | 관리자 ID |
| name | String | 이름 |
| email | String | 이메일 |
| phone | String | 전화번호 |
| status | AdminStatus | 변경된 상태 (REJECTED) |
| role | AdminRole | 관리자 역할 |
| createdAt | LocalDateTime | 가입일 |
| approvedAt | LocalDateTime | 승인일 |
| rejectedAt | LocalDateTime | 거부일 |
| rejectionReason | String | 거부 사유 |

**Response 예시**

```json
{
  "id": 3,
  "name": "CS관리자",
  "email": "cs@test.com",
  "phone": "010-2222-2222",
  "status": "REJECTED",
  "role": "CS",
  "createdAt": "2026-10-30T12:17:15",
  "approvedAt": null,
  "rejectedAt": "2026-10-30T12:17:59",
  "rejectionReason": "제출 정보 불충분"
}
```

---

# [Get Admin Profile] 관리자 프로필 조회

### 기본 정보

| 항목 | 내용 |
|---|---|
| Method | GET |
| URL | `/admins/profile` |
| 설명 | 로그인한 관리자 본인의 정보 조회 |
| 인증 | 필요 |

Request

- Header

| 이름 | 값 | 필수 | 설명 |
|---|---|---|---|
| Cookie | JSESSIONID=? | O | 로그인 세션의 관리자 ID를 기준으로 조회 |

Response

- 성공 (200 OK)

| 필드 | 타입 | 설명 |
|---|---|---|
| id | Long | 관리자 ID |
| name | String | 이름 |
| email | String | 이메일 |
| phone | String | 전화번호 |
| status | AdminStatus | 관리자 상태 (PENDING, ACTIVE, REJECTED, SUSPENDED, INACTIVE) |
| role | AdminRole | 관리자 역할 (SUPER, OPERATION, CS) |
| createdAt | LocalDateTime | 가입일 |
| approvedAt | LocalDateTime | 승인일 |
| rejectedAt | LocalDateTime | 거부일 |
| rejectionReason | String | 거부 사유 |

**Response 예시**

```json
{
  "id": 3,
  "name": "CS관리자",
  "email": "cs@test.com",
  "phone": "010-2222-2222",
  "status": "REJECTED",
  "role": "CS",
  "createdAt": "2026-10-30T12:17:15",
  "approvedAt": null,
  "rejectedAt": "2026-10-30T12:17:59",
  "rejectionReason": "제출 정보 불충분"
}
```

---

# [Update Admin Profile] 관리자 프로필 수정

기본 정보
| 항목 | 내용 |
|---|---|
| Method | PUT |
| URL | `/admins/profile` |
| 설명 | 로그인한 관리자 본인의 프로필 수정 |
| 인증 | 필요 |

Request

- Header

| 이름 | 값 | 필수 | 설명 |
|---|---|---|---|
| Content-Type | application/json | O | 요청 본문 데이터 |
| Cookie | JSESSIONID=? | O | 로그인 시 발급받은 세션 쿠키 |

- Path Variable

- Body

| 필드 | 타입 | Validation | 설명 |
|---|---|---|---|
| name | String | `@NotBlank` | 수정할 이름 |
| email | String | `@NotBlank`, `@Email` | 수정할 이메일 |
| phone | String | `@NotBlank`, `@Pattern` | 수정할 전화번호 |

**Request 예시**

```json
{
  "name": "홍길동이였던것",
  "email": "wasemail@example.com",
  "phone": "010-8888-8888"
}
```

Response

- 성공 (200 OK)

| 필드 | 타입 | 설명 |
|---|---|---|
| id | Long | 관리자 고유 ID |
| name | String | 이름 |
| email | String | 이메일 |
| phone | String | 전화번호 |
| role | AdminRole | 관리자 역할 |
| status | AdminStatus | 관리자 상태 |
| createdAt | LocalDateTime | 가입일 |
| approvedAt | LocalDateTime | 승인일 |
| rejectedAt | LocalDateTime | 거부일 |
| rejectionReason | String | 거부 사유 |

**Response 예시**

```json
{
  "approvedAt": "2026-10-30T19:45:01.01009",
  "createdAt": "2026-10-30T19:42:57.117014",
  "email": "wasemail@example.com",
  "id": 5,
  "name": "홍길동이였던것",
  "phone": "010-8888-8888",
  "rejectedAt": null,
  "rejectionReason": null,
  "role": "OPERATION",
  "status": "ACTIVE"
}
```

---

# [Update Admin Password] 관리자 비밀번호 변경

 기본 정보
| 항목 | 내용 |
|---|---|
| Method | PUT |
| URL | `/admins/profile/password` |
| 설명 | 로그인한 관리자 본인의 비밀번호 변경 |
| 인증 | 필요 |

Request

- Header

| 이름 | 값 | 필수 | 설명 |
|---|---|---|---|
| Content-Type | application/json | O | 요청 본문 데이터 |
| Cookie | JSESSIONID=? | O | 로그인 시 발급받은 세션 쿠키 |

- Body

| 필드 | 타입 | Validation | 설명 |
|---|---|---|---|
| currentPassword | String | `@NotBlank` | 현재 비밀번호 |
| newPassword | String | `@NotBlank`, 최소 8자 | 변경할 비밀번호 |

**Request 예시**

```json
{
  "currentPassword": "password123",
  "newPassword": "newpassword123"
}
```

Response

- 성공 (200 OK)

응답 본문 없음
---

## 공통 에러 코드

| HTTP 상태 | 에러 코드 | 메시지 | 설명 |
|---|---|---|---|
| 400 Bad Request | G001 | 요청 형식이 잘못되었습니다. | Enum 등 요청 형식 오류 |
| 400 Bad Request | G002 | 입력값 검증에 실패하였습니다. | 필수값 누락 및 입력값 검증 실패 |
| 401 Unauthorized | G005 | 인증에 실패하였습니다. | 로그인하지 않은 경우 |
| 409 Conflict | G006 | 세션이 강제 만료되었습니다. 다시 로그인 해주세요. | 역할 변경 또는 관리자 삭제로 세션이 만료된 경우 |
| 403 Forbidden | G007 | 관리자 인가에 실패하였습니다. | 필요한 관리자 권한이 없는 경우 |
| 409 Conflict | A001 | 이미 사용 중인 이메일입니다. | 중복 이메일 |
| 404 Not Found | A005 | 해당 ID의 관리자를 찾을 수 없습니다. | 관리자가 존재하지 않거나 삭제된 경우 |
| 409 Conflict | A007 | 이미 승인된 관리자입니다. | 이미 승인된 관리자 |
| 409 Conflict | A008 | 이미 거부된 관리자입니다. | 이미 거부된 관리자 |
| 400 Bad Request | A009 | 현재 상태에서는 가입 승인이 불가능합니다. | 승인할 수 없는 관리자 상태 |
| 400 Bad Request | A010 | 현재 상태에서는 가입 거부가 불가능합니다. | 거부할 수 없는 관리자 상태 |
| 400 Bad Request | A012 | 비밀번호가 일치하지 않습니다. | 현재 비밀번호 불일치 |
| 403 Forbidden | A013 | 비활성화된 관리자입니다. | INACTIVE 상태의 관리자 |
| 403 Forbidden | A014 | 가입이 거부된 관리자입니다. | REJECTED 상태의 관리자 |
| 403 Forbidden | A015 | 승인 대기 중인 관리자입니다. | PENDING 상태의 관리자 |
| 403 Forbidden | A016 | 정지된 관리자입니다. | SUSPENDED 상태의 관리자 |
| 400 Bad Request | A017 | 예상하지 못한 관리자 상태입니다. | 처리할 수 없는 관리자 상태 |
| 400 Bad Request | A018 | 페이지 번호와 페이지 크기는 1 이상이어야 합니다. | 잘못된 페이징 값 |
| 400 Bad Request | A019 | 지원하지 않는 정렬 기준입니다. | 허용되지 않은 정렬 필드 |
| 400 Bad Request | A020 | 정렬 순서는 asc 또는 desc만 가능합니다. | 잘못된 정렬 방향 |
| 400 Bad Request | A021 | SUPER 관리자는 직접 가입할 수 없습니다. | SUPER 역할로 가입 요청 |
| 403 Forbidden | A022 | 본인 또는 SUPER 관리자를 대상으로 해당 작업을 수행할 수 없습니다. | 본인 또는 다른 SUPER 관리자 대상 작업 |
| 400 Bad Request | A023 | 이전에 사용한 비밀번호는 사용할 수 없습니다. | 현재 비밀번호와 새 비밀번호가 동일한 경우 |
