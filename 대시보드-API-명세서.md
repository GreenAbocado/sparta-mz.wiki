# [Dashboard Summary] 대시보드 요약 통계 조회

## 기본 정보

| 항목 | 내용 |
|---|---|
| Method | GET |
| URL | `/dashboard/summary` |
| 설명 | 각 도메인의 요약 통계를 제공 |
| 인증 | 필요 |

## Request

### Header

| 이름 | 값 | 필수 | 설명 |
|---|---|---|---|
| Cookie | `JSESSIONID=?` | O | 세션 정보 |

## Response

### 성공 (상태 코드: **200 OK**)

| 필드 | 타입 | 설명 |
|---|---|---|
| totalAdminCount | Long | 전체 관리자 수 |
| activeAdminCount | Long | 활성 관리자 수 |
| totalCustomerCount | Long | 전체 고객 수 |
| activeCustomerCount | Long | 활성 고객 수 |
| totalProductCount | Long | 전체 상품 수 |
| lowStockProductCount | Long | 재고가 5개 이하인 상품 수 |
| totalOrderCount | Long | 전체 주문 수 |
| todayOrderCount | Long | 오늘 주문 수 |
| totalReviewCount | Long | 전체 리뷰 수 |
| averageRating | Double | 전체 리뷰의 평균 평점 |

**성공 예시**

```json
{
  "totalAdminCount": 6,
  "activeAdminCount": 6,
  "totalCustomerCount": 10,
  "activeCustomerCount": 7,
  "totalProductCount": 3,
  "lowStockProductCount": 0,
  "totalOrderCount": 18,
  "todayOrderCount": 18,
  "totalReviewCount": 13,
  "averageRating": 3.8
}
```

# [Widgets Data] 대시보드 위젯 데이터 조회

## 기본 정보

| 항목 | 내용 |
|---|---|
| Method | GET |
| URL | `/dashboard/widget` |
| 설명 | 전체 매출, 상태별 주문 수, 재고 부족 상품 수 조회 |
| 인증 | 필요 |

## Request

### Header

| 이름 | 값 | 필수 | 설명 |
|---|---|---|---|
| Cookie | `JSESSIONID=?` | O | 세션 정보 |

## Response

### 성공 (상태 코드: **200 OK**)

| 필드 | 타입 | 설명 |
|---|---|---|
| totalSales | Long | 총 매출 |
| todaySales | Long | 오늘 매출 |
| preparingOrderCount | Long | 준비 중인 주문 수 |
| shippingOrderCount | Long | 배송 중인 주문 수 |
| deliveredOrderCount | Long | 배송 완료된 주문 수 |
| lowStockProductCount | Long | 재고가 5개 이하인 상품 수 |
| soldOutProductCount | Long | 품절 상품 수 |

**성공 예시**

```json
{
  "totalSales": 16600,
  "todaySales": 16600,
  "preparingOrderCount": 5,
  "shippingOrderCount": 0,
  "deliveredOrderCount": 13,
  "lowStockProductCount": 0,
  "soldOutProductCount": 0
}
```


# [Charts Data] 차트 데이터 조회

## 기본 정보

| 항목 | 내용 |
|---|---|
| Method | GET |
| URL | `/dashboard/charts` |
| 설명 | 대시보드 차트 표시를 위한 데이터를 제공 |
| 인증 | 필요 |

## Request

### Header

| 이름 | 값 | 필수 | 설명 |
|---|---|---|---|
| Cookie | `JSESSIONID=?` | O | 세션 정보 |

## Response

### 성공 (상태 코드: **200 OK**)

| 필드 | 타입 | 설명 |
|---|---|---|
| reviewRatingDistribution | List<ProductRatingCountResponse> | 리뷰 평점 분포 |
| customerStatusDistribution | List<CustomerStatusCountResponse> | 고객 상태 분포 |
| productCategoryDistribution | List<ProductCategoryCountResponse> | 상품 카테고리별 상품 수 분포 |

### ProductRatingCountResponse

| 필드 | 타입 | 설명 |
|---|---|---|
| rating | int | 리뷰 평점 |
| count | Long | 해당 평점의 리뷰 개수 |

### CustomerStatusCountResponse

| 필드 | 타입 | 설명 |
|---|---|---|
| status | CustomerStatus | 고객 상태 |
| count | Long | 해당 상태의 고객 수 |

### ProductCategoryCountResponse

| 필드 | 타입 | 설명 |
|---|---|---|
| category | ProductCategory | 상품 카테고리 |
| count | Long | 해당 카테고리의 상품 수 |

**성공 예시**

```json
{
  "reviewRatingDistribution": [
    {
      "rating": 5,
      "count": 5
    },
    {
      "rating": 4,
      "count": 4
    },
    {
      "rating": 3,
      "count": 2
    },
    {
      "rating": 2,
      "count": 1
    },
    {
      "rating": 1,
      "count": 1
    }
  ],
  "customerStatusDistribution": [
    {
      "status": "ACTIVE",
      "count": 7
    },
    {
      "status": "INACTIVE",
      "count": 3
    },
    {
      "status": "SUSPENDED",
      "count": 0
    }
  ],
  "productCategoryDistribution": [
    {
      "category": "ELECTRONICS",
      "count": 3
    },
    {
      "category": "CLOTHING",
      "count": 0
    },
    {
      "category": "FOOD",
      "count": 0
    }
  ]
}
```

# [Recent Orders List] 최근 주문 목록 조회

## 기본 정보

| 항목 | 내용 |
|---|---|
| Method | GET |
| URL | `/dashboard/recent` |
| 설명 | 최근 주문 10개를 조회 |
| 인증 | 필요 |
| 권한 | 관리자 |

## Request

### Header

| 이름 | 값 | 필수 | 설명 |
|---|---|---|---|
| Cookie | `JSESSIONID=?` | O | 세션 정보 |

## Response

### 성공 (상태 코드: **200 OK**)

| 필드 | 타입 | 설명 |
|---|---|---|
| orderNo | String | 주문번호 |
| customerName | String | 고객명 |
| productName | String | 상품명 |
| totalPrice | Long | 총 주문 금액 |
| status | OrderStatus | 주문 상태 |

**성공 예시**

```json
[
  {
    "orderNo": "261031-170106",
    "customerName": "최유나",
    "productName": "상품1",
    "totalPrice": 2000,
    "status": "COMPLETED"
  },
  {
    "orderNo": "261031-170105",
    "customerName": "박지훈",
    "productName": "상품2",
    "totalPrice": 300,
    "status": "COMPLETED"
  },
  {
    "orderNo": "261031-170104",
    "customerName": "강도현",
    "productName": "상품1",
    "totalPrice": 3000,
    "status": "COMPLETED"
  },
  {
    "orderNo": "261031-170103",
    "customerName": "강도현",
    "productName": "상품3",
    "totalPrice": 10,
    "status": "COMPLETED"
  },
  {
    "orderNo": "261031-170102",
    "customerName": "정하늘",
    "productName": "상품2",
    "totalPrice": 200,
    "status": "COMPLETED"
  },
  {
    "orderNo": "261031-170101",
    "customerName": "정하늘",
    "productName": "상품1",
    "totalPrice": 2000,
    "status": "COMPLETED"
  },
  {
    "orderNo": "261031-163929",
    "customerName": "최유나",
    "productName": "상품3",
    "totalPrice": 50,
    "status": "COMPLETED"
  },
  {
    "orderNo": "261031-163928",
    "customerName": "이서연",
    "productName": "상품3",
    "totalPrice": 50,
    "status": "COMPLETED"
  },
  {
    "orderNo": "261031-163924",
    "customerName": "이서연",
    "productName": "상품1",
    "totalPrice": 8000,
    "status": "COMPLETED"
  },
  {
    "orderNo": "261031-142813",
    "customerName": "김민준",
    "productName": "상품3",
    "totalPrice": 20,
    "status": "COMPLETED"
  }
]
```


# 공통 에러 코드

| HTTP 상태 | 에러 코드 | 메시지 | 발생 상황 |
|---|---|---|---|
| 400 | G001 | 요청 형식이 잘못되었습니다. | 경로 변수 타입 변환 실패 |
| 400 | G002 | 입력값 검증에 실패하였습니다. | 요청 데이터 검증 오류 |
| 404 | G003 | URL 경로가 잘못되었습니다. | 존재하지 않는 URL 경로 요청 |
| 405 | G004 | HTTP 메서드가 잘못되었습니다. | 지원하지 않는 HTTP 메서드 요청 |
| 401 | G005 | 인증에 실패하였습니다. | 인증되지 않은 사용자 요청 |
| 401 | G006 | 세션이 강제 만료되었습니다. 다시 로그인 해주세요. | 세션 강제 만료 |

## 에러 응답 예시

```json
{
  "code": "G003",
  "message": "URL 경로가 잘못되었습니다.",
  "timestamp": "2026-11-02T14:51:17.4458451"
}