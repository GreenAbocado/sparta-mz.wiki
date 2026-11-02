
# [Register Product] 상품 등록

기본 정보

| 항목 | 내용 |
|---|---|
| Method | POST |
| URL | `/products` |
| 설명 | 상품명, 카테고리, 가격 등 상품 정보를 등록 |
| 인증 | 필요 |

Request
- Header

| 이름 | 값 | 필수 | 설명 |
|---|---|---|---|
| Cookie | `JSESSIONID=?` | O | 세션 정보 |
| Content-Type | `application/json` | O | 요청 데이터 형식 |

- Body

| 필드 | 타입 | Validation | 설명 |
|---|---|---|---|
| name | String | `@NotBlank`, `@Size(max = 100)` | 상품명 |
| category | String | `@NotBlank` | 상품 카테고리 |
| price | Long | `@NotNull`, `@PositiveOrZero` | 가격 |
| stock | Integer | `@NotNull`, `@PositiveOrZero` | 재고 |
| setAsDiscontinued | Boolean | `@NotNull` | 단종 판단 여부 |

요청 예시

```json
{
  "name": "상품",
  "category": "ELECTRONICS",
  "price": 102000,
  "stock": 1,
  "setAsDiscontinued": true
}
```

Response

- 성공 (상태 코드: **201 Created**)

| 필드 | 타입 | 설명 |
|---|---|---|
| id | Long | 상품 ID |
| name | String | 상품명 |
| category | ProductCategory | 카테고리 |
| price | Long | 상품 가격 |
| stock | Integer | 재고 수량 |
| status | ProductStatus | 상품 상태 |
| createdAt | LocalDateTime | 상품 등록일 |
| modifiedAt | LocalDateTime | 상품 수정일 |
| registeredBy | RegisteredByResponse | 등록자 |

- RegisteredByResponse

| 필드 | 타입 | 설명 |
|---|---|---|
| id | Long | 관리자 ID |
| registeredBy | String | 등록자 이름 |
| email | String | 등록자 이메일 |

성공 예시

```json
{
  "id": 4,
  "name": "상품",
  "category": "ELECTRONICS",
  "price": 102000,
  "stock": 1,
  "status": "DISCONTINUED",
  "createdAt": "2026-10-30T17:51:38.4161194",
  "modifiedAt": "2026-10-30T17:51:38.4161194",
  "registeredBy": {
    "id": 1,
    "registeredBy": "superadmin",
    "email": "superadmin@super.com"
  }
}
```

---

# [Get Product List] 상품 목록 조회

기본 정보

| 항목 | 내용 |
|---|---|
| Method | GET |
| URL | `/products` |
| 설명 | 전체 상품 목록을 조회하며, 검색 및 조건별 필터링, 페이징, 정렬 기능 제공 |
| 인증 | 필요 |

Request
- Header

| 이름 | 값 | 필수 | 설명 |
|---|---|---|---|
| Cookie | `JSESSIONID=?` | O | 세션 정보 |

- Query Parameter

| 이름 | 타입 | 필수 | 기본값 | 설명 |
|---|---|---|---|---|
| keyword | String | X | - | 상품 검색 키워드 |
| page | int | X | 1 | 페이지 번호 |
| size | int | X | 10 | 페이지당 조회할 상품 수 |
| sortBy | String | X | id | 정렬 기준 (`id`, `name`, `category`, `price`, `stock`, `status`, `createdAt`, `modifiedAt`) |
| sortOrder | String | X | asc | 정렬 순서 (`asc`, `desc`) |
| category | String | X | - | 카테고리별 필터 |
| status | String | X | - | 상태별 필터링 |

Response

- 성공 (상태 코드: **200 OK**)

**페이지 응답**

| 필드 | 타입 | 설명 |
|---|---|---|
| content | List<ProductResponse> | 상품 목록 |
| currentPage | int | 현재 페이지 번호 |
| pageSize | int | 페이지당 조회 개수 |
| totalElements | long | 전체 상품 수 |
| totalPages | int | 전체 페이지 수 |

**ProductResponse**

| 필드 | 타입 | 설명 |
|---|---|---|
| id | Long | 상품 ID |
| name | String | 상품명 |
| category | ProductCategory | 카테고리 |
| price | Long | 상품 가격 |
| stock | Integer | 재고 수량 |
| status | ProductStatus | 상품 상태 |
| createdAt | LocalDateTime | 상품 등록일 |
| modifiedAt | LocalDateTime | 상품 수정일 |
| registeredBy | RegisteredByResponse | 등록자 |

성공 예시

```json
{
  "content": [
    {
      "id": 2,
      "name": "상품2",
      "category": "ELECTRONICS",
      "price": 50,
      "stock": 10,
      "status": "DISCONTINUED",
      "createdAt": "2026-10-30T17:59:35.724308",
      "modifiedAt": "2026-10-30T17:59:35.724308",
      "registeredBy": {
        "id": 1,
        "registeredBy": "superadmin",
        "email": "superadmin@super.com"
      }
    },
    {
      "id": 3,
      "name": "상품3",
      "category": "ELECTRONICS",
      "price": 10,
      "stock": 10,
      "status": "DISCONTINUED",
      "createdAt": "2026-10-30T17:59:35.727742",
      "modifiedAt": "2026-10-30T17:59:35.727742",
      "registeredBy": {
        "id": 1,
        "registeredBy": "superadmin",
        "email": "superadmin@super.com"
      }
    },
    {
      "id": 4,
      "name": "상품",
      "category": "ELECTRONICS",
      "price": 102000,
      "stock": 1,
      "status": "DISCONTINUED",
      "createdAt": "2026-10-30T17:59:49.749396",
      "modifiedAt": "2026-10-30T17:59:49.749396",
      "registeredBy": {
        "id": 1,
        "registeredBy": "superadmin",
        "email": "superadmin@super.com"
      }
    }
  ],
  "currentPage": 1,
  "pageSize": 10,
  "totalElements": 3,
  "totalPages": 1
}
```

---

# [Get Product] 상품 상세 조회

기본 정보

| 항목 | 내용 |
|---|---|
| Method | GET |
| URL | `/products/{productId}` |
| 설명 | 상품 ID를 통해 특정 상품의 상세 정보 조회 |
| 인증 | 필요 |

Request
- Header

| 이름 | 값 | 필수 | 설명 |
|---|---|---|---|
| Cookie | `JSESSIONID=?` | O | 세션 정보 |

- Path Variable

| 이름 | 타입 | 설명 |
|---|---|---|
| productId | Long | 조회할 상품 ID |

Response

- 성공 (상태 코드: **200 OK**)

| 필드 | 타입 | 설명 |
|---|---|---|
| id | Long | 상품 ID |
| name | String | 상품명 |
| category | ProductCategory | 카테고리 |
| price | Long | 상품 가격 |
| stock | Integer | 재고 수량 |
| status | ProductStatus | 상품 상태 |
| createdAt | LocalDateTime | 상품 등록일 |
| modifiedAt | LocalDateTime | 상품 수정일 |
| registeredBy | RegisteredByResponse | 등록자 |

성공 예시

```json
{
  "id": 2,
  "name": "상품2",
  "category": "ELECTRONICS",
  "price": 50,
  "stock": 10,
  "status": "DISCONTINUED",
  "createdAt": "2026-10-30T17:59:35.724308",
  "modifiedAt": "2026-10-30T17:59:35.724308",
  "registeredBy": {
    "id": 1,
    "registeredBy": "superadmin",
    "email": "superadmin@super.com"
  }
}
```

---

# [Update Product] 상품 정보 수정

기본 정보

| 항목 | 내용 |
|---|---|
| Method | PATCH |
| URL | `/products/{productId}` |
| 설명 | 상품 ID를 통해 상품명, 카테고리, 가격 등 상품 정보 수정 |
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
| productId | Long | 수정할 상품 ID |

- Body

| 필드 | 타입 | Validation | 설명 |
|---|---|---|---|
| name | String | `@NotBlank`, `@Size(max = 100)` | 상품명 |
| category | String | `@NotBlank` | 상품 카테고리 |
| price | Long | `@NotNull`, `@PositiveOrZero` | 가격 |

요청 예시

```json
{
  "name": "updated name",
  "category": "FOOD",
  "price": 10000000
}
```

Response

- 성공 (상태 코드: **200 OK**)

| 필드 | 타입 | 설명 |
|---|---|---|
| id | Long | 상품 ID |
| name | String | 상품명 |
| category | ProductCategory | 카테고리 |
| price | Long | 상품 가격 |
| stock | Integer | 재고 수량 |
| status | ProductStatus | 상품 상태 |
| createdAt | LocalDateTime | 상품 등록일 |
| modifiedAt | LocalDateTime | 상품 수정일 |
| registeredBy | RegisteredByResponse | 등록자 |

성공 예시

```json
{
  "id": 1,
  "name": "updated name",
  "category": "FOOD",
  "price": 10000000,
  "stock": 10,
  "status": "DISCONTINUED",
  "createdAt": "2026-10-30T18:42:29.087565",
  "modifiedAt": "2026-10-30T18:42:29.087565",
  "registeredBy": {
    "id": 1,
    "registeredBy": "superadmin",
    "email": "superadmin@super.com"
  }
}
```

---

# [Update Product Stock] 상품 재고 수정

기본 정보

| 항목 | 내용 |
|---|---|
| Method | PATCH |
| URL | `/products/{productId}/stock` |
| 설명 | 상품 ID를 통해 특정 상품의 재고 수량 변경 |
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
| productId | Long | 수정할 상품 ID |

- Body

| 필드 | 타입 | Validation | 설명 |
|---|---|---|---|
| stock | Integer | `@NotNull`, `@PositiveOrZero` | 변경할 재고 수량 |

요청 예시

```json
{
  "stock": 150
}
```

Response

- 성공 (상태 코드: **200 OK**)

| 필드 | 타입 | 설명 |
|---|---|---|
| id | Long | 상품 ID |
| name | String | 상품명 |
| category | ProductCategory | 카테고리 |
| price | Long | 상품 가격 |
| stock | Integer | 재고 수량 |
| status | ProductStatus | 상품 상태 |
| createdAt | LocalDateTime | 상품 등록일 |
| modifiedAt | LocalDateTime | 상품 수정일 |
| registeredBy | RegisteredByResponse | 등록자 |

성공 예시

```json
{
  "id": 1,
  "name": "updated name",
  "category": "FOOD",
  "price": 10000000,
  "stock": 1,
  "status": "DISCONTINUED",
  "createdAt": "2026-10-30T18:42:29.087565",
  "modifiedAt": "2026-10-30T18:42:50.388572",
  "registeredBy": {
    "id": 1,
    "registeredBy": "superadmin",
    "email": "superadmin@super.com"
  }
}
```

---

# [Update Product Status] 상품 판매 상태 변경

기본 정보

| 항목 | 내용 |
|---|---|
| Method | PATCH |
| URL | `/products/{productId}/status` |
| 설명 | 상품 ID를 통해 특정 상품의 판매 상태 변경 |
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
| productId | Long | 수정할 상품 ID |

- Body

| 필드 | 타입 | Validation | 설명 |
|---|---|---|---|
| setAsDiscontinued | Boolean | `@NotNull` | 단종 설정 여부 |

요청 예시

```json
{
  "setAsDiscontinued": false
}
```

Response

- 성공 (상태 코드: **200 OK**)

| 필드 | 타입 | 설명 |
|---|---|---|
| id | Long | 상품 ID |
| name | String | 상품명 |
| category | ProductCategory | 카테고리 |
| price | Long | 상품 가격 |
| stock | Integer | 재고 수량 |
| status | ProductStatus | 상품 상태 |
| createdAt | LocalDateTime | 상품 등록일 |
| modifiedAt | LocalDateTime | 상품 수정일 |
| registeredBy | RegisteredByResponse | 등록자 |

성공 예시

```json
{
  "id": 1,
  "name": "updated name",
  "category": "FOOD",
  "price": 10000000,
  "stock": 1,
  "status": "ON_SALE",
  "createdAt": "2026-10-30T18:42:29.087565",
  "modifiedAt": "2026-10-30T18:49:14.861693",
  "registeredBy": {
    "id": 1,
    "registeredBy": "superadmin",
    "email": "superadmin@super.com"
  }
}
```

---

# [Delete Product] 상품 삭제

기본 정보

| 항목 | 내용 |
|---|---|
| Method | DELETE |
| URL | `/products/{productId}` |
| 설명 | 상품 ID를 통해 특정 상품 삭제 |
| 인증 | 필요 |

Request
- Header

| 이름 | 값 | 필수 | 설명 |
|---|---|---|---|
| Cookie | `JSESSIONID=?` | O | 세션 정보 |

- Path Variable

| 이름 | 타입 | 설명 |
|---|---|---|
| productId | Long | 삭제할 상품 ID |

Response

- 성공 (상태 코드: **200 OK**)

| 필드 | 타입 | 설명 |
|---|---|---|
| productId | Long | 상품 ID |
| name | String | 상품명 |
| deleted | LocalDateTime | 삭제 시간 |

성공 예시

```json
{
  "productId": 1,
  "name": "updated name",
  "deleted": "2026-10-30T18:59:10.9064049"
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
| 500 | G500 | 서버 내부 오류입니다. | 서버 오류 |
| 400 | P001 | 상품 카테고리가 올바르지 않습니다. (사용 가능한 카테고리: ELECTRONICS, CLOTHING, FOOD) | 입력 카테고리 오류 |
| 400 | P003 | 상품 상태가 올바르지 않습니다. (사용 가능한 상태: ON_SALE, SOLD_OUT, DISCONTINUED) | 입력 상태 필터링 오류 |
| 400 | P005 | 지원하지 않는 정렬 기준입니다. (id, name, category, price, stock, status, createdAt, modifiedAt) | 정렬 기준 오류 |
| 404 | P006 | 해당 ID의 상품을 찾을 수 없습니다. | 해당 ID의 상품이 존재하지 않거나 삭제된 경우 |
| 404 | A005 | 해당 ID의 관리자를 찾을 수 없습니다. | 관리자 정보가 없거나 삭제된 경우 |
| 404 | R001 | 리뷰를 찾을 수 없습니다. | 해당 리뷰 ID가 존재하지 않거나 이미 삭제된 경우 |
