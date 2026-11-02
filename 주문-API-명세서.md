# [주문 생성] 주문 생성

기본 정보
| 항목 | 내용 |
|---|---|
| Method | POST |
| URL | `/orders` |
| 설명 | 주문을 생성합니다. |
| 인증 | 필요 |

Request
- Headers
| 이름 | 값 | 필수 | 설명 |
|---|---|---|---|
| Content-Type | `application/json` | O | 요청 바디 본문 |
| Cookie | `JSESSIONID=?` | O | 세션 ID |

- Body

| 필드 | 타입 | 검증 조건 | 설명 |
|---|---|---|---|
| customerId | Long | @NotNull, @Min(1) | 고객 ID |
| productId | Long | @NotNull, @Min(1) | 상품 ID |
| quantity | Integer | @NotNull, @Min(1) | 주문 수량 |

요청 예시

```json
{
  "customerId": 1,
  "productId": 1,
  "quantity": 1
}
```

---

# [Get Orders List] 주문 리스트 조회

기본 정보
| 항목 | 내용 |
| --- | --- |
| Method | GET |
| URL | /orders |
| 설명 | 주문 리스트를 페이지네이션으로 조회합니다. |
| 인증 | 필요 |

Request
- Header
| 이름 | 값 | 필수 | 설명 |
| --- | --- | --- | --- |
| Cookie | JSESSIONID=? | O | 세션 ID |

- Query Parameter
| 이름 | 타입 | 필수 | 기본값 | 설명 |
| --- | --- | --- | --- | --- |
| keyword | String | X | X | 주문번호 또는 고객명 검색 |
| page | Integer | X | 1 | 페이지 번호 |
| size | Integer | X | 10 | 페이지당 조회 개수 |
| sortBy | String | X | createdAt | 정렬 기준 |
| sortOrder | String | X | desc | 정렬 순서 |
| status | String(Enum) | X | X | 주문 상태 |

**요청 예시**

- `GET {{baseUrl}}/orders`
- `GET {{baseUrl}}/orders?keyword=김민준&page=1&size=2&sortBy=totalPrice&sortOrder=asc&status=PREPARING`
- `GET {{baseUrl}}/orders?size=3&status=DELIVERING`

Response
- 성공 (상태 코드: **200 OK**)
| 필드 | 타입 | 설명 |
| --- | --- | --- |
| content | List<OrderResponse> | 주문 요약 리스트 |
| currentPage | int | 현재 페이지 번호 (1-based Index) |
| pageSize | int | 조회할 데이터 개수 |
| totalElements | long | 조건에 맞는 총 데이터 개수 |
| totalPages | int | 전체 페이지 수 |

OrderResponse
| 필드 | 타입 | 설명 |
| --- | --- | --- |
| id | Long | 주문 ID |
| orderNo | String | 주문 번호 |
| customerName | String | 고객 이름 |
| productName | String | 상품 이름 |
| quantity | int | 주문 수량 |
| totalPrice | long | 총 주문 금액 |
| status | String(Enum) | 주문 상태 |
| createdByName | String | 주문 생성 관리자 이름 |
| createdAt | LocalDateTime | 주문 생성 일시 |

성공 예시

```json
{
  "content": [
    {
      "createdAt": "2026-10-30T14:46:37.604031",
      "createdByName": "superadmin",
      "customerName": "이서연",
      "id": 5,
      "orderNo": "260110-124942",
      "productName": "상품1",
      "quantity": 40,
      "status": "PREPARING",
      "totalPrice": 40000
    },
    {
      "createdAt": "2026-10-30T14:46:37.60333",
      "createdByName": "superadmin",
      "customerName": "이서연",
      "id": 4,
      "orderNo": "260110-124921",
      "productName": "상품1",
      "quantity": 40,
      "status": "PREPARING",
      "totalPrice": 40000
    },
    {
      "createdAt": "2026-10-30T14:46:37.602497",
      "createdByName": "superadmin",
      "customerName": "김민준",
      "id": 3,
      "orderNo": "261030-152812",
      "productName": "상품1",
      "quantity": 30,
      "status": "PREPARING",
      "totalPrice": 30000
    },
    {
      "createdAt": "2026-10-30T14:46:37.601361",
      "createdByName": "superadmin",
      "customerName": "김민준",
      "id": 2,
      "orderNo": "261030-052191",
      "productName": "상품1",
      "quantity": 10,
      "status": "PREPARING",
      "totalPrice": 10000
    },
    {
      "createdAt": "2026-10-30T14:46:37.598251",
      "createdByName": "superadmin",
      "customerName": "김민준",
      "id": 1,
      "orderNo": "261030-010239",
      "productName": "상품1",
      "quantity": 5,
      "status": "PREPARING",
      "totalPrice": 5000
    }
  ],
  "currentPage": 1,
  "pageSize": 10,
  "totalElements": 5,
  "totalPages": 1
}
```

---

# [Get Order Detail] 주문 상세 조회

기본 정보
| 항목 | 내용 |
| --- | --- |
| Method | GET |
| URL | /orders/{orderId} |
| 설명 | 주문 단건을 조회합니다. |
| 인증 | 필요 |

Request
- Header
| 이름 | 값 | 필수 | 설명 |
| --- | --- | --- | --- |
| Cookie | JSESSIONID=? | O | 세션 ID |

- Path Variable
| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| orderId | Long | O | 주문 ID |

Response

- 성공 (상태 코드: **200 OK**)
| 필드 | 타입 | 설명 |
| --- | --- | --- |
| orderNo | String | 주문 번호 |
| customerName | String | 고객 이름 |
| customerEmail | String | 고객 이메일 |
| productName | String | 상품 이름 |
| quantity | int | 주문 상품 수량 |
| totalPrice | long | 주문 총 가격 |
| createdAt | LocalDateTime | 주문 생성 일시 |
| status | String(Enum) | 주문 상태 |
| createdByName | String | 주문 생성 관리자 이름 |
| createdByEmail | String | 주문 생성 관리자 이메일 |
| createdByRole | String(Enum) | 주문 생성 관리자 역할 |

**성공 예시**

```json
{
  "orderNo": "261030-010239",
  "customerName": "김민준",
  "customerEmail": "minjun.kim@gmail.com",
  "productName": "상품1",
  "quantity": 5,
  "totalPrice": 5000,
  "createdAt": "2026-10-30T14:51:53.247109",
  "status": "PREPARING",
  "createdByName": "superadmin",
  "createdByEmail": "superadmin@super.com",
  "createdByRole": "SUPER"
}
```
---

# [Update Order Status] 주문 상태 변경

기본 정보
| 항목 | 내용 |
| --- | --- |
| Method | PATCH |
| URL | /orders/{orderId}/status |
| 설명 | 주문 상태를 변경합니다. |
| 인증 | 필요 |

Request

- Header
| 이름 | 값 | 필수 | 설명 |
| --- | --- | --- | --- |
| Cookie | JSESSIONID=? | O | 세션 ID |

- Path Variable
| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| orderId | Long | O | 주문 ID |

Response

- 성공 (상태 코드: **200 OK**)
| 필드 | 타입 | 설명 |
| --- | --- | --- |
| createdAt | LocalDateTime | 주문 생성 일시 |
| createdByName | String | CS 주문 관리자 이름 |
| customerName | String | 고객 이름 |
| id | Long | 주문 ID |
| orderNo | String | 주문 번호 |
| productName | String | 상품명 |
| quantity | int | 주문 수량 |
| status | String(Enum) | 변경된 주문 상태 |
| totalPrice | long | 총 주문 가격 |

**성공 예시**

```json
{
  "createdAt": "2026-10-30T14:51:53.247109",
  "createdByName": "superadmin",
  "customerName": "김민준",
  "id": 1,
  "orderNo": "261030-010239",
  "productName": "상품1",
  "quantity": 5,
  "status": "DELIVERING",
  "totalPrice": 5000
}
```

---

# [Cancel Order] 주문 취소

기본 정보
| 항목 | 내용 |
| --- | --- |
| Method | PATCH |
| URL | /orders/{orderId}/cancel |
| 설명 | 주문을 취소합니다. |
| 인증 | 필요 |

Request

- Header
| 이름 | 값 | 필수 | 설명 |
| --- | --- | --- | --- |
| Content-Type | application/json | O | 요청 바디 본문 |
| Cookie | JSESSIONID=? | O | 세션 ID |

- Path Variable
| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| orderId | Long | O | 주문 ID |

- Body
| 필드 | 타입 | 검증 종류 | 필수 | 설명 |
| --- | --- | --- | --- | --- |
| cancelReason | String | @NotBlank | O | 주문 취소 사유 |

**요청 예시**

```json
{
  "cancelReason": "단순 변심"
}
```

---

# 주문(Order) 도메인 공통 에러 코드

| HTTP 상태 | 에러 코드 | 메시지 | 발생 상황 |
| --- | --- | --- | --- |
| 400 | G001 | 요청 형식이 잘못되었습니다. | JSON 파싱 오류 또는 경로 변수 타입 변환 실패 |
| 400 | G002 | 입력값 검증에 실패하였습니다. | 요청 데이터 및 Query Parameter, Path Variable 유효성 검증 오류 |
| 404 | G003 | URL 경로가 잘못되었습니다. | URL 경로 오류 |
| 405 | G004 | HTTP 메서드가 잘못되었습니다. | 지원하지 않는 HTTP 메서드 요청 |
| 401 | G005 | 인증에 실패하였습니다. | 인증되지 않은 사용자의 요청 |
| 401 | G006 | 세션이 강제 만료되었습니다. 다시 로그인 해주세요. | 세션 강제 만료 |
| 409 | G009 | 이미 존재하거나 처리할 수 없는 데이터입니다. | 데이터베이스 Unique Key 충돌 등 데이터 무결성 제약 조건 위반 |
| 500 | G500 | 서버 내부 오류입니다. | 서버 내부 오류 및 정의되지 않은 클라이언트 예외 |
| 404 | C003 | 해당 ID의 고객을 찾을 수 없습니다. | 주문 생성 시 고객 ID에 해당하는 고객이 없거나 삭제된 경우 (Soft Delete 포함) |
| 409 | C004 | 현재 고객 상태로는 주문할 수 없습니다. | 고객 상태가 INACTIVE 또는 SUSPENDED인 경우 |
| 404 | P004 | 해당 ID의 상품을 찾을 수 없습니다. | 주문 생성 시 상품 ID에 해당하는 상품이 없거나 삭제된 경우 (Soft Delete 포함) |
| 409 | P005 | 현재 상품 상태로는 주문할 수 없습니다. | 상품 상태가 SOLD_OUT 또는 DISCONTINUED인 경우 |
| 409 | P006 | 상품 재고가 부족합니다. | 주문 수량이 상품의 현재 재고보다 많은 경우 |
| 404 | A005 | 해당 ID의 관리자를 찾을 수 없습니다. | 주문 처리 중 관리자 정보가 존재하지 않는 경우 |
| 404 | O001 | 주문을 찾을 수 없습니다. | 주문 ID에 해당하는 주문이 없거나 삭제된 경우 (Soft Delete 포함) |
| 409 | O002 | 배송이 완료되거나 취소된 경우 상태를 변경할 수 없습니다. | 현재 주문 상태가 COMPLETED 또는 CANCEL인 경우 |
| 409 | O003 | 주문이 준비 중일 경우에만 취소가 가능합니다. | 현재 주문 상태가 PREPARING이 아닌 경우 |