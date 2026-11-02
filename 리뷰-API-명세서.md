# [Get Reviews List] 리뷰 목록 조회

기본 정보
| 항목 | 내용 |
|---|---|
| Method | GET |
| URL | `/reviews` |
| 설명 | 전체 리뷰 목록을 조회하며, 검색 및 조건별 필터링, 페이징, 정렬 기능 제공 |
| 인증 | 필요 |

Request
- Header

| 이름 | 값 | 필수 | 설명 |
|---|---|---|---|
| Cookie | `JSESSIONID=?` | O | 세션 정보 |

- Query Parameter

| 이름 | 타입 | 필수 | 기본값 | 설명 |
|---|---|---|---|---|
| keyword | String | X | - | 고객명 또는 상품명 검색 |
| page | int | X | 1 | 페이지 번호 |
| size | int | X | 10 | 페이지당 조회할 리뷰 수 |
| sortBy | String | X | id | 정렬 기준 (`rating`, `createdAt`) |
| sortOrder | String | X | asc | 정렬 순서 (`asc`, `desc`) |
| rating | Integer | X | - | 평점 필터 (1~5) |

Response

- 성공 (상태 코드: **200 OK**)
| 필드 | 타입 | 설명 |
|---|---|---|
| content | List<ReviewResponse> | 리뷰 목록 |
| currentPage | int | 현재 페이지 번호 |
| pageSize | int | 페이지당 조회 개수 |
| totalElements | long | 전체 리뷰 수 |
| totalPages | int | 전체 페이지 수 |

- ReviewResponse
| 필드 | 타입 | 설명 |
|---|---|---|
| id | Long | 리뷰 ID |
| orderNo | String | 주문 번호 |
| customerName | String | 고객 이름 |
| productName | String | 상품명 |
| rating | int | 평점 |
| content | String | 리뷰 내용 |
| createdAt | LocalDateTime | 리뷰 작성일 |

성공 예시

```json
{
  "content": [
    {
      "id": 5,
      "orderNo": "261031-163924",
      "customerName": "이서연",
      "productName": "상품1",
      "rating": 4,
      "content": "가격 대비 만족스러운 상품입니다.",
      "createdAt": "2026-10-31T17:52:56.524709"
    },
    {
      "id": 4,
      "orderNo": "261031-142813",
      "customerName": "김민준",
      "productName": "상품3",
      "rating": 2,
      "content": "전체적으로 무난합니다.",
      "createdAt": "2026-10-31T17:52:56.523709"
    },
    {
      "id": 3,
      "orderNo": "261031-125641",
      "customerName": "이서연",
      "productName": "상품2",
      "rating": 5,
      "content": "기대했던 것보다 훨씬 좋습니다.",
      "createdAt": "2026-10-31T17:52:56.52271"
    }
  ],
  "currentPage": 1,
  "pageSize": 10,
  "totalElements": 3,
  "totalPages": 1
}

``` 
---

# [Get Review] 리뷰 상세 조회

기본 정보
| 항목 | 내용 |
|---|---|
| Method | GET |
| URL | `/reviews/{reviewId}` |
| 설명 | 특정 리뷰 정보 조회 |
| 인증 | 필요 |

Request
- Header
| 이름 | 값 | 필수 | 설명 |
|---|---|---|---|
| Cookie | `JSESSIONID=?` | O | 세션 정보 |

- Path Variable
| 이름 | 타입 | 설명 |
|---|---|---|
| reviewId | Long | 조회할 리뷰 ID |

Response

- 성공 (상태 코드: **200 OK**)

| 필드 | 타입 | 설명 |
|---|---|---|
| id | Long | 리뷰 ID |
| orderNo | String | 주문 번호 |
| customerName | String | 고객 이름 |
| productName | String | 상품명 |
| rating | int | 평점 |
| content | String | 리뷰 내용 |
| createdAt | LocalDateTime | 작성일 |

성공 예시

```json
{
  "id": 1,
  "orderNo": "261031-103821",
  "customerName": "박지훈",
  "productName": "상품2",
  "rating": 5,
  "content": "배송도 빠르고 상품도 만족스럽습니다.",
  "createdAt": "2026-10-31T17:52:56.516709"
}
```

---

# [Delete Review] 리뷰 삭제

기본 정보
| 항목 | 내용 |
|---|---|
| Method | DELETE |
| URL | `/reviews/{reviewId}` |
| 설명 | 특정 리뷰 정보 삭제 |
| 인증 | 필요 |

Request
- Header
| 이름 | 값 | 필수 | 설명 |
|---|---|---|---|
| Cookie | `JSESSIONID=?` | O | 세션 정보 |

- Path Variable
| 이름 | 타입 | 설명 |
|---|---|---|
| reviewId | Long | 삭제할 리뷰 ID |

Response
- 성공 (상태 코드: **200 OK**)
| 필드 | 타입 | 설명 |
|---|---|---|
| id | Long | 리뷰 ID |
| deletedAt | LocalDateTime | 삭제 시간 |

성공 예시

```json
{
  "id": 1,
  "deletedAt": "2026-10-31T18:05:03.6326494"
}
```

---

# 공통 에러 코드

| HTTP 상태 | 에러 코드 | 메시지 | 발생 상황 |
|---|---|---|---|
| 400 | G001 | 요청 형식이 잘못되었습니다. | 경로 변수 타입 변환 실패 |
| 400 | G002 | 입력값 검증에 실패하였습니다. | 요청 데이터 검증 오류 |
| 404 | G003 | URL 경로가 잘못되었습니다. | 존재하지 않는 URL 경로 요청 |
| 405 | G004 | HTTP 메서드가 잘못되었습니다. | 지원하지 않는 HTTP 메서드 요청 |
| 401 | G005 | 인증에 실패하였습니다. | 인증되지 않은 사용자 요청 |
| 401 | G006 | 세션이 강제 만료되었습니다. 다시 로그인 해주세요. | 세션 강제 만료 |
| 404 | R001 | 리뷰를 찾을 수 없습니다. | 해당 리뷰 ID가 존재하지 않거나 이미 삭제된 경우 |