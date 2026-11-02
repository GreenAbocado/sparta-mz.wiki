- 대시보드 요약 통계
- 위젯용 데이터 통계
- 차트 데이터
- 최근 주문 목록

<html>
<body>
<!--StartFragment--><h1>[Recent Orders List]</h1>
<h2>Request</h2>
<h3>Header</h3>

이름 | 값 | 필수 | 설명
-- | -- | -- | --
Cookie | JSESSIONID=? | O | 세션 정보


<!-- notionvc: ccb6a973-096d-46f5-ae0a-e472e16b703e --><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><h2>Response</h2>
<h3>성공 (상태코드: <strong>200 OK</strong> )</h3>

필드 | 타입 | 설명
-- | -- | --
orderNo | String | 주문번호
customerName | String | 고객명,
productName | String | 상품명
totalPrice | Long | 금액
status | OrderStatus | 상태


<p><strong>예시</strong></p>
<pre><code class="language-json">[
	{
	&quot;orderNo&quot;: &quot;261031-170106&quot;,
	&quot;customerName&quot;: &quot;최유나&quot;,
	&quot;productName&quot;: &quot;상품1&quot;,
	&quot;totalPrice&quot;: 2000,
	&quot;status&quot;: &quot;COMPLETED&quot;
	},
	{
	&quot;orderNo&quot;: &quot;261031-170105&quot;,
	&quot;customerName&quot;: &quot;박지훈&quot;,
	&quot;productName&quot;: &quot;상품2&quot;,
	&quot;totalPrice&quot;: 300,
	&quot;status&quot;: &quot;COMPLETED&quot;
	},
	{
	&quot;orderNo&quot;: &quot;261031-170104&quot;,
	&quot;customerName&quot;: &quot;강도현&quot;,
	&quot;productName&quot;: &quot;상품1&quot;,
	&quot;totalPrice&quot;: 3000,
	&quot;status&quot;: &quot;COMPLETED&quot;
	},
	{
	&quot;orderNo&quot;: &quot;261031-170103&quot;,
	&quot;customerName&quot;: &quot;강도현&quot;,
	&quot;productName&quot;: &quot;상품3&quot;,
	&quot;totalPrice&quot;: 10,
	&quot;status&quot;: &quot;COMPLETED&quot;
	},
	{
	&quot;orderNo&quot;: &quot;261031-170102&quot;,
	&quot;customerName&quot;: &quot;정하늘&quot;,
	&quot;productName&quot;: &quot;상품2&quot;,
	&quot;totalPrice&quot;: 200,
	&quot;status&quot;: &quot;COMPLETED&quot;
	},
	{
	&quot;orderNo&quot;: &quot;261031-170101&quot;,
	&quot;customerName&quot;: &quot;정하늘&quot;,
	&quot;productName&quot;: &quot;상품1&quot;,
	&quot;totalPrice&quot;: 2000,
	&quot;status&quot;: &quot;COMPLETED&quot;
	},
	{
	&quot;orderNo&quot;: &quot;261031-163929&quot;,
	&quot;customerName&quot;: &quot;최유나&quot;,
	&quot;productName&quot;: &quot;상품3&quot;,
	&quot;totalPrice&quot;: 50,
	&quot;status&quot;: &quot;COMPLETED&quot;
	},
	{
	&quot;orderNo&quot;: &quot;261031-163928&quot;,
	&quot;customerName&quot;: &quot;이서연&quot;,
	&quot;productName&quot;: &quot;상품3&quot;,
	&quot;totalPrice&quot;: 50,
	&quot;status&quot;: &quot;COMPLETED&quot;
	},
	{
	&quot;orderNo&quot;: &quot;261031-163924&quot;,
	&quot;customerName&quot;: &quot;이서연&quot;,
	&quot;productName&quot;: &quot;상품1&quot;,
	&quot;totalPrice&quot;: 8000,
	&quot;status&quot;: &quot;COMPLETED&quot;
	},
	{
	&quot;orderNo&quot;: &quot;261031-142813&quot;,
	&quot;customerName&quot;: &quot;김민준&quot;,
	&quot;productName&quot;: &quot;상품3&quot;,
	&quot;totalPrice&quot;: 20,
	&quot;status&quot;: &quot;COMPLETED&quot;
	}
]
</code></pre>
<!-- notionvc: ffc9c9cc-a443-4694-8f87-7b6249fa6897 --><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><h3>실패</h3>

HTTP 상태 | 에러 코드 | 메시지 | 발생 상황
-- | -- | -- | --
400 | G001 | 요청 형식이 잘못되었습니다. | 경로변수 타입 변환 실패
400 | G002 | 입력값 검증에 실패하였습니다. | 검증 오류
404 | G003 | URL 경로가 잘못되었습니다. | URL 경로 오류
405 | G004 | HTTP 메서드가 잘못되었습니다. | HTTP 메서드 오류
401 | G005 | 인증에 실패하였습니다. | 인증 실패
401 | G006 | 세션이 강제 만료되었습니다. 다시 로그인 해주세요. | 세션 강제 만료
(슈퍼 관리자) |   |   |  


<p><strong>예시</strong></p>
<pre><code class="language-json">{
    &quot;code&quot;: &quot;G003&quot;,
    &quot;message&quot;: &quot;URL 경로가 잘못되었습니다.&quot;,
    &quot;timestamp&quot;: &quot;2026-11-02T14:51:17.4458451&quot;
}
</code></pre>
<!-- notionvc: 31079f22-3c8e-40eb-a4f4-f191a05e117d --><!--EndFragment-->
</body>
</html>