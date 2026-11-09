# ERD

moaparts 서비스의 관계형 데이터베이스(MariaDB) 구조입니다. 테이블 28개를 6개 영역으로 나눠 설명합니다.

![ERD](https://raw.githubusercontent.com/ddarahakit2024/mlo-03-p1-team0/main/docs/ERD.png)

## 읽는 법

- **실선**: 실제 외래 키(FK) 관계
- **점선**: 외래 키는 없지만 로그인 사용자(subject)로 이어지는 논리 관계
  - subject 는 로그인 토큰에 들어 있는 사용자 식별값입니다. 이메일 회원은 `users.id`(예: `"1"`), 카카오 회원은 `kakao:<카카오 회원 번호>` 입니다.
  - 이메일 회원과 카카오 회원을 같은 컬럼에 담기 위해 `*_subject` 컬럼(VARCHAR)으로 저장하고 외래 키는 걸지 않았습니다.
- **키**: PK 기본 키, FK 외래 키, UK 고유 키
- 모든 시각은 UTC 로 저장하고 화면에만 한국 시간으로 보여 줍니다. 금액은 원 단위 정수(`*_krw`)입니다.
- 가격은 덮어쓰지 않고 `product_price_history` 에 이력으로 쌓습니다. 주문·반품 줄에는 주문 당시 이름과 단가를 저장합니다.
- 사용자 행동 이벤트(조회, 노출, 클릭, 검색 등)는 이 DB 가 아니라 MongoDB `events` 컬렉션에 저장합니다.

## 테이블 한눈에 보기

| 영역 | 테이블 | 설명 |
| --- | --- | --- |
| 1. 회원 | [`users`](#users) | 이메일로 가입한 회원. |
|  | [`kakao_accounts`](#kakao_accounts) | 카카오로 로그인한 회원. subject 는 `kakao:<카카오 회원 번호>`. |
|  | [`user_profiles`](#user_profiles) | 로그인 주체별 추가 정보(사용 목적, 관리자 여부). 이메일 회원은 가입 때 만들고, 관리자를 지정할 때도 만든다. |
| 2. 상품·가격 | [`products`](#products) | 판매 상품. 8개 카테고리 400여 개. 대부분의 테이블이 이 테이블을 참조한다. |
|  | [`product_attributes`](#product_attributes) | 상품의 정형 스펙(상품마다 1행). 호환성·병목 검사와 외부 가격 매칭에 쓴다. |
|  | [`product_benchmarks`](#product_benchmarks) | 상품의 벤치마크 점수(상품마다 여러 줄). |
|  | [`product_price_history`](#product_price_history) | 가격을 덮어쓰지 않고 쌓는 가격 이력. 가격 변동 그래프, 1년 최저가, 목표가 알림의 기준이다. |
|  | [`market_events`](#market_events) | 모의 시장 가격 모델이 쓰는 시장 일정(할인 행사, 신제품 발표, 수요 이슈). |
| 3. 가격 알림 | [`price_alerts`](#price_alerts) | 사용자가 상품마다 등록한 목표가. 판매가가 목표가 이하가 되면 알림함에 알림을 넣는다. |
|  | [`notifications`](#notifications) | 사용자 알림함. 관련 상품·질문·글이 지워져도 알림은 남도록 외래 키를 걸지 않았다. |
|  | [`price_match_requests`](#price_match_requests) | 외부 판매처가 더 쌀 때 사용자가 남기는 최저가 매칭 요청. 요청 당시 가격을 그대로 저장한다. |
| 4. 장바구니·주문·반품 | [`builds`](#builds) | 견적 게시판의 견적 답글을 장바구니에 한 번에 담을 때 만드는 견적 묶음. 장바구니 줄과 주문 줄이 이 번호로 이어진다. |
|  | [`cart_items`](#cart_items) | 장바구니에 담긴 상품 한 줄. |
|  | [`product_orders`](#product_orders) | 주문 한 건. 주문 번호를 PortOne 결제 번호로 그대로 쓴다. |
|  | [`product_order_items`](#product_order_items) | 주문에 담긴 상품 한 줄. 상품 정보가 바뀌어도 주문 내역이 그대로 남도록 주문 당시 이름과 단가를 저장한다. |
|  | [`return_requests`](#return_requests) | 반품 신청. 결제한 주문의 상품 일부를 수량 단위로 신청하고, 관리자가 승인하면 환불한다. |
|  | [`return_request_items`](#return_request_items) | 반품 신청에 담긴 상품 한 줄. |
| 5. 리뷰·질문·커뮤니티 | [`product_reviews`](#product_reviews) | 구매한 사용자가 상품마다 1개씩 남기는 리뷰. |
|  | [`questions`](#questions) | 질문 게시판의 질문(PC 조립·호환성 질문). |
|  | [`question_answers`](#question_answers) | 질문에 달린 답변. 질문을 지우면 함께 지운다. |
|  | [`question_images`](#question_images) | 질문에 첨부한 이미지. 파일은 S3 에 있고 여기에는 위치만 저장한다. |
|  | [`question_uploads`](#question_uploads) | 질문을 저장하기 전에 S3 에 먼저 올린 임시 업로드. 질문을 저장하면 사용 처리하고, 만료되면 버린다. |
|  | [`pending_s3_deletions`](#pending_s3_deletions) | S3 에서 지워야 할 파일의 재시도 대기열. S3 삭제가 확인되면 행을 지운다. |
|  | [`community_posts`](#community_posts) | 커뮤니티 글(자유 게시판, 견적 게시판). |
|  | [`community_comments`](#community_comments) | 커뮤니티 글의 댓글. 견적 글의 댓글(견적 답글)에는 부품 목록을 붙일 수 있다. 글을 지우면 함께 지운다. |
|  | [`community_comment_items`](#community_comment_items) | 견적 답글의 부품 한 줄. 가격은 저장하지 않고 보여 줄 때 현재 판매가로 계산한다. |
| 6. 추천 | [`recommendation_models`](#recommendation_models) | 추천 모델 학습 기록(학습 한 번 = 1행). |
|  | [`product_recommendations`](#product_recommendations) | 모델별로 상품마다 추천 상품 순위(상품마다 20개). |

## 주요 관계

- `products` 1 : N `product_price_history`, `product_benchmarks`, `product_reviews`, `price_alerts`, `cart_items`, `product_order_items` 등. `product_attributes` 와는 1 : 1
- `product_orders` 1 : N `product_order_items` (주문 한 건에 상품 여러 줄), `product_orders` 1 : N `return_requests` 1 : N `return_request_items`
- `builds` 1 : N `cart_items`, `product_order_items`: 견적 답글에서 담은 부품이 장바구니를 거쳐 주문까지 같은 견적 묶음 번호로 이어진다
- `questions` 1 : N `question_answers`, `question_images` / `community_posts` 1 : N `community_comments` 1 : N `community_comment_items`
- `recommendation_models` 1 : N `product_recommendations`, 추천 행은 `products` 를 두 번(보고 있는 상품, 추천 상품) 참조한다
- 사용자(subject) 1 : N 장바구니·주문·반품·리뷰·질문·답변·글·댓글·알림·견적 묶음 (논리 관계)

## 1. 회원

가입한 사용자와 로그인 주체(subject)를 저장한다.

### users

이메일로 가입한 회원.

| 컬럼 | 타입 | 키 | NULL | 설명 |
| --- | --- | --- | --- | --- |
| `id` | INT | PK |  | 회원 번호. 이메일 회원의 subject 는 이 값("1") |
| `email` | VARCHAR(320) | UK |  | 로그인 이메일 |
| `hashed_password` | VARCHAR(255) |  |  | 해시한 비밀번호(원문은 저장하지 않음) |
| `name` | VARCHAR(100) |  |  | 이름(화면 표시 이름) |

### kakao_accounts

카카오로 로그인한 회원. subject 는 `kakao:<카카오 회원 번호>`.

| 컬럼 | 타입 | 키 | NULL | 설명 |
| --- | --- | --- | --- | --- |
| `kakao_user_id` | VARCHAR(64) | PK |  | 카카오 회원 번호 |
| `nickname` | VARCHAR(100) |  |  | 카카오 닉네임 |

### user_profiles

로그인 주체별 추가 정보(사용 목적, 관리자 여부). 이메일 회원은 가입 때 만들고, 관리자를 지정할 때도 만든다.

| 컬럼 | 타입 | 키 | NULL | 설명 |
| --- | --- | --- | --- | --- |
| `subject` | VARCHAR(100) | PK |  | 로그인 주체. 이메일 회원 `<users.id>`, 카카오 회원 `kakao:<id>` |
| `purpose` | VARCHAR(20) |  | O | 사용 목적(gaming·office·creative·development·other). NULL = 선택 안 함 |
| `role` | VARCHAR(20) |  | O | `admin` 이면 관리자, NULL 이면 일반 회원 |
| `created_at` | DATETIME |  |  | 생성 시각 |
| `updated_at` | DATETIME |  |  | 수정 시각 |

## 2. 상품·가격

판매 상품과 스펙·벤치마크, 판매처별 가격 이력, 가격에 영향을 주는 시장 일정을 저장한다.

### products

판매 상품. 8개 카테고리 400여 개. 대부분의 테이블이 이 테이블을 참조한다.

| 컬럼 | 타입 | 키 | NULL | 설명 |
| --- | --- | --- | --- | --- |
| `id` | INT | PK |  | 상품 번호 |
| `name` | VARCHAR(200) |  |  | 상품명 |
| `brand` | VARCHAR(100) |  |  | 제조사 |
| `category` | VARCHAR(20) |  |  | 카테고리(cpu·gpu·mainboard·memory·storage·psu·case·cooler) |
| `price_krw` | INT |  |  | 현재 판매가(원). 바뀔 때마다 `product_price_history` 에 이력이 남는다 |
| `stock` | INT |  |  | 재고 수량(0 이상) |
| `thumbnail_url` | VARCHAR(1000) |  |  | 대표 이미지 경로 |
| `summary` | VARCHAR(500) |  |  | 한 줄 요약 |
| `description` | TEXT |  |  | 상세 설명 |
| `specs` | JSON |  |  | 화면에 보여 주는 스펙 표 `[{label, value}]` |
| `released_on` | DATE |  |  | 출시일. 출시 전 상품은 목록·상세에서 숨긴다 |
| `performance_score` | INT |  |  | 같은 카테고리 안에서 비교하는 성능 지수(1~100000). 가성비 지수 = 성능 ÷ 가격 |
| `display_order` | INT |  |  | 기본 정렬 순서 |
| `created_at` | DATETIME |  |  | 등록 시각 |

제약: `CHECK(stock >= 0)`, `CHECK(performance_score >= 1 AND performance_score <= 100000)`

### product_attributes

상품의 정형 스펙(상품마다 1행). 호환성·병목 검사와 외부 가격 매칭에 쓴다.

| 컬럼 | 타입 | 키 | NULL | 설명 |
| --- | --- | --- | --- | --- |
| `product_id` | INT | PK, FK |  | 상품 번호(1:1) → `products.id` |
| `model_code` | VARCHAR(100) | UK |  | 제조사 모델 번호. 외부 판매처 가격을 매칭하는 키 |
| `series` | VARCHAR(100) |  |  | 제품 시리즈 |
| `attributes` | JSON |  |  | 카테고리별 스펙 JSON(소켓, 코어 수, TDP, 메모리 규격, 폼팩터, 전원 커넥터 등) |
| `updated_at` | DATETIME |  |  | 수정 시각 |

### product_benchmarks

상품의 벤치마크 점수(상품마다 여러 줄).

| 컬럼 | 타입 | 키 | NULL | 설명 |
| --- | --- | --- | --- | --- |
| `id` | INT | PK |  | 벤치마크 번호 |
| `product_id` | INT | FK |  | 상품 번호 → `products.id` |
| `name` | VARCHAR(50) |  |  | 벤치마크 이름(예: `passmark_cpu_mark`) |
| `score` | DOUBLE |  |  | 점수 |
| `source_url` | VARCHAR(500) |  |  | 출처 URL |
| `updated_at` | DATETIME |  |  | 수정 시각 |

제약: `UNIQUE(product_id, name)`

### product_price_history

가격을 덮어쓰지 않고 쌓는 가격 이력. 가격 변동 그래프, 1년 최저가, 목표가 알림의 기준이다.

| 컬럼 | 타입 | 키 | NULL | 설명 |
| --- | --- | --- | --- | --- |
| `id` | INT | PK |  | 이력 번호 |
| `product_id` | INT | FK |  | 상품 번호 → `products.id` |
| `price_krw` | INT |  |  | 기록한 가격(원) |
| `source` | VARCHAR(20) |  |  | 판매처(`store` 자사, `coupang`, `naver`) |
| `recorded_at` | DATETIME |  |  | 기록 시각(UTC) |
| `origin` | VARCHAR(20) |  | O | 외부 가격의 출처(`simulated` 모의 시장 모델, `collected` 크롤링 수집). 자사 가격은 NULL |

### market_events

모의 시장 가격 모델이 쓰는 시장 일정(할인 행사, 신제품 발표, 수요 이슈).

| 컬럼 | 타입 | 키 | NULL | 설명 |
| --- | --- | --- | --- | --- |
| `id` | INT | PK |  | 일정 번호 |
| `code` | VARCHAR(80) | UK |  | 일정 코드(예: `black-friday-2026`) |
| `name` | VARCHAR(100) |  |  | 일정 이름 |
| `kind` | VARCHAR(20) |  |  | 종류(`sale` 할인 행사, `launch` 신제품 발표, `demand` 수요 이슈) |
| `starts_on` | DATE |  |  | 시작일 |
| `ends_on` | DATE |  |  | 종료일(포함) |
| `categories` | JSON |  |  | 적용 카테고리 목록. 빈 배열 = 전체 |
| `sources` | JSON |  |  | 적용 판매처 목록. 빈 배열 = 전체 |
| `min_pct` | DOUBLE |  |  | 최소 변동률(%). sale 은 할인율, demand 는 상승률 |
| `max_pct` | DOUBLE |  |  | 최대 변동률(%) |
| `note` | VARCHAR(300) |  |  | 메모 |

## 3. 가격 알림

목표가 알림, 알림함, 최저가 매칭 요청을 저장한다.

### price_alerts

사용자가 상품마다 등록한 목표가. 판매가가 목표가 이하가 되면 알림함에 알림을 넣는다.

| 컬럼 | 타입 | 키 | NULL | 설명 |
| --- | --- | --- | --- | --- |
| `id` | INT | PK |  | 알림 설정 번호 |
| `owner_subject` | VARCHAR(100) |  |  | 등록한 로그인 사용자(subject) |
| `product_id` | INT | FK |  | 상품 번호 → `products.id` |
| `target_price_krw` | INT |  |  | 목표가(원) |
| `notified_at` | DATETIME |  | O | 목표가 도달 알림을 보낸 시각. NULL = 아직 안 보냄(가격이 다시 오르면 비운다) |
| `created_at` | DATETIME |  |  | 등록 시각 |
| `updated_at` | DATETIME |  |  | 수정 시각 |

제약: `UNIQUE(owner_subject, product_id)`

### notifications

사용자 알림함. 관련 상품·질문·글이 지워져도 알림은 남도록 외래 키를 걸지 않았다.

| 컬럼 | 타입 | 키 | NULL | 설명 |
| --- | --- | --- | --- | --- |
| `id` | INT | PK |  | 알림 번호 |
| `owner_subject` | VARCHAR(100) |  |  | 받는 로그인 사용자(subject) |
| `kind` | VARCHAR(20) |  |  | 종류(`price_target` 목표가 도달, `price_low` 1년 최저가 갱신, `answer` 새 답변, `quote` 견적 도착) |
| `title` | VARCHAR(100) |  |  | 제목 |
| `body` | VARCHAR(300) |  |  | 내용 |
| `product_id` | INT |  | O | 관련 상품 번호(외래 키 없음) |
| `question_id` | INT |  | O | 관련 질문 번호(외래 키 없음) |
| `post_id` | INT |  | O | 관련 커뮤니티 글 번호(외래 키 없음) |
| `created_at` | DATETIME |  |  | 생성 시각 |
| `read_at` | DATETIME |  | O | 읽은 시각. NULL = 안 읽음 |

### price_match_requests

외부 판매처가 더 쌀 때 사용자가 남기는 최저가 매칭 요청. 요청 당시 가격을 그대로 저장한다.

| 컬럼 | 타입 | 키 | NULL | 설명 |
| --- | --- | --- | --- | --- |
| `id` | INT | PK |  | 요청 번호 |
| `owner_subject` | VARCHAR(100) |  |  | 요청한 로그인 사용자(subject) |
| `product_id` | INT | FK |  | 상품 번호 → `products.id` |
| `store_price_krw` | INT |  |  | 요청 당시 자사 판매가(원) |
| `external_source` | VARCHAR(20) |  |  | 더 싼 외부 판매처(`coupang`, `naver`) |
| `external_price_krw` | INT |  |  | 요청 당시 외부 최저가(원) |
| `status` | VARCHAR(20) |  |  | 상태(`requested`) |
| `created_at` | DATETIME |  |  | 요청 시각 |

## 4. 장바구니·주문·반품

장바구니, 결제한 주문, 반품·환불을 저장한다. 견적 묶음(builds)으로 "한 대분 PC" 단위 구매를 추적한다.

### builds

견적 게시판의 견적 답글을 장바구니에 한 번에 담을 때 만드는 견적 묶음. 장바구니 줄과 주문 줄이 이 번호로 이어진다.

| 컬럼 | 타입 | 키 | NULL | 설명 |
| --- | --- | --- | --- | --- |
| `id` | VARCHAR(32) | PK |  | 견적 묶음 번호(uuid 32자) |
| `owner_subject` | VARCHAR(100) |  |  | 담은 로그인 사용자(subject) |
| `source` | VARCHAR(20) |  |  | 출처(`quote` 견적 답글) |
| `post_id` | INT |  | O | 견적 글 번호(외래 키 없음) |
| `comment_id` | INT |  | O | 견적 답글 번호(외래 키 없음) |
| `created_at` | DATETIME |  |  | 생성 시각 |

### cart_items

장바구니에 담긴 상품 한 줄.

| 컬럼 | 타입 | 키 | NULL | 설명 |
| --- | --- | --- | --- | --- |
| `id` | INT | PK |  | 장바구니 줄 번호 |
| `owner_subject` | VARCHAR(100) |  |  | 장바구니 주인(로그인 사용자(subject)) |
| `product_id` | INT | FK |  | 상품 번호 → `products.id` |
| `quantity` | INT |  |  | 수량 |
| `build_id` | VARCHAR(32) | FK | O | 견적 묶음에서 담았으면 그 묶음 번호. NULL = 직접 담음 → `builds.id` |
| `added_price_krw` | INT |  | O | 처음 담을 때의 판매가(원). 담은 뒤 가격 변동을 보여 줄 때 쓴다 |
| `created_at` | DATETIME |  |  | 담은 시각 |
| `updated_at` | DATETIME |  |  | 수정 시각 |

제약: `UNIQUE(owner_subject, product_id)`

### product_orders

주문 한 건. 주문 번호를 PortOne 결제 번호로 그대로 쓴다.

| 컬럼 | 타입 | 키 | NULL | 설명 |
| --- | --- | --- | --- | --- |
| `payment_id` | VARCHAR(100) | PK |  | 주문 번호 겸 결제 번호(`order-` + uuid) |
| `buyer_subject` | VARCHAR(100) |  |  | 구매자(로그인 사용자(subject)) |
| `status` | VARCHAR(20) |  |  | 주문 상태(`READY` 결제 대기, `PAID` 결제 완료, `CANCELLED` 취소) |
| `order_name` | VARCHAR(200) |  |  | 주문명(예: "RTX 5070 외 2건") |
| `total_krw` | INT |  |  | 결제 금액(원) |
| `recipient_name` | VARCHAR(50) |  |  | 받는 사람 |
| `phone` | VARCHAR(20) |  |  | 연락처 |
| `postal_code` | VARCHAR(10) |  |  | 우편번호 |
| `address1` | VARCHAR(200) |  |  | 기본 주소 |
| `address2` | VARCHAR(200) |  |  | 상세 주소 |
| `delivery_memo` | VARCHAR(100) |  |  | 배송 메모 |
| `payment_provider` | VARCHAR(20) |  |  | 결제 방식(`portone`, 시뮬레이션용 모의 결제 `mock`) |
| `created_at` | DATETIME |  |  | 주문 생성 시각 |
| `paid_at` | DATETIME |  | O | 결제 완료 시각 |
| `cancelled_at` | DATETIME |  | O | 취소 시각 |

### product_order_items

주문에 담긴 상품 한 줄. 상품 정보가 바뀌어도 주문 내역이 그대로 남도록 주문 당시 이름과 단가를 저장한다.

| 컬럼 | 타입 | 키 | NULL | 설명 |
| --- | --- | --- | --- | --- |
| `id` | INT | PK |  | 주문 줄 번호 |
| `payment_id` | VARCHAR(100) | FK |  | 주문 번호 → `product_orders.payment_id` |
| `product_id` | INT | FK |  | 상품 번호 → `products.id` |
| `product_name` | VARCHAR(200) |  |  | 주문 당시 상품명 |
| `unit_price_krw` | INT |  |  | 주문 당시 단가(원) |
| `quantity` | INT |  |  | 수량 |
| `build_id` | VARCHAR(32) | FK | O | 견적 묶음 번호. NULL = 바로 구매 또는 직접 담은 상품 → `builds.id` |

### return_requests

반품 신청. 결제한 주문의 상품 일부를 수량 단위로 신청하고, 관리자가 승인하면 환불한다.

| 컬럼 | 타입 | 키 | NULL | 설명 |
| --- | --- | --- | --- | --- |
| `id` | INT | PK |  | 반품 번호 |
| `payment_id` | VARCHAR(100) | FK |  | 반품할 주문 번호 → `product_orders.payment_id` |
| `requester_subject` | VARCHAR(100) |  |  | 신청한 로그인 사용자(subject) |
| `reason` | VARCHAR(30) |  |  | 사유(`defective` 불량, `incompatible` 호환 안 됨, `not_as_described` 설명과 다름, `wrong_item` 오배송, `changed_mind` 단순 변심) |
| `detail` | VARCHAR(500) |  |  | 상세 사유 |
| `status` | VARCHAR(20) |  |  | 상태(`REQUESTED` → `APPROVED` → `REFUNDED`, 또는 `REJECTED` 거절, `WITHDRAWN` 철회) |
| `items_total_krw` | INT |  |  | 반품 상품 합계(원) |
| `shipping_deduction_krw` | INT |  |  | 차감 배송비(원). 단순 변심이면 왕복 배송비를 뺀다 |
| `refund_amount_krw` | INT |  |  | 환불 금액(원) = 상품 합계 − 배송비 차감 |
| `requested_at` | DATETIME |  |  | 신청 시각 |
| `decided_at` | DATETIME |  | O | 승인·거절·철회 시각 |
| `decided_by_subject` | VARCHAR(100) |  | O | 결정한 사람(관리자 또는 철회한 신청자) |
| `reject_reason` | VARCHAR(200) |  | O | 거절 사유 |
| `refunded_at` | DATETIME |  | O | 환불 완료 시각 |
| `refund_error` | VARCHAR(200) |  | O | 환불 실패 사유(실패하면 APPROVED 로 남아 다시 승인할 수 있다) |

### return_request_items

반품 신청에 담긴 상품 한 줄.

| 컬럼 | 타입 | 키 | NULL | 설명 |
| --- | --- | --- | --- | --- |
| `id` | INT | PK |  | 반품 줄 번호 |
| `return_id` | INT | FK |  | 반품 번호 → `return_requests.id` |
| `product_id` | INT | FK |  | 상품 번호 → `products.id` |
| `quantity` | INT |  |  | 반품 수량 |
| `unit_price_krw` | INT |  |  | 주문 당시 단가(원). 상품 가격이 바뀌어도 환불 금액은 그대로다 |

## 5. 리뷰·질문·커뮤니티

사용자가 쓰는 글(리뷰, 질문·답변, 자유·견적 게시판)과 질문 첨부 이미지를 저장한다.

### product_reviews

구매한 사용자가 상품마다 1개씩 남기는 리뷰.

| 컬럼 | 타입 | 키 | NULL | 설명 |
| --- | --- | --- | --- | --- |
| `id` | INT | PK |  | 리뷰 번호 |
| `product_id` | INT | FK |  | 상품 번호 → `products.id` |
| `author_subject` | VARCHAR(100) |  |  | 작성자(로그인 사용자(subject)) |
| `author_name` | VARCHAR(100) |  |  | 작성자 표시 이름 |
| `rating` | INT |  |  | 평점(1~5) |
| `content` | TEXT |  |  | 내용 |
| `created_at` | DATETIME |  |  | 작성 시각 |
| `updated_at` | DATETIME |  |  | 수정 시각 |

제약: `CHECK(rating >= 1 AND rating <= 5)`, `UNIQUE(product_id, author_subject)`

### questions

질문 게시판의 질문(PC 조립·호환성 질문).

| 컬럼 | 타입 | 키 | NULL | 설명 |
| --- | --- | --- | --- | --- |
| `id` | INT | PK |  | 질문 번호 |
| `title` | VARCHAR(200) |  |  | 제목 |
| `content` | TEXT |  |  | 내용 |
| `author_subject` | VARCHAR(100) |  |  | 작성자(로그인 사용자(subject)) |
| `author_name` | VARCHAR(100) |  |  | 작성자 표시 이름 |
| `product_id` | INT | FK | O | 관련 상품 번호. NULL = 연결 없음 → `products.id` |
| `view_count` | INT |  | O | 조회수 |
| `accepted_answer_id` | INT |  | O | 채택한 답변 번호(외래 키 없음) |
| `created_at` | DATETIME |  |  | 작성 시각 |
| `updated_at` | DATETIME |  |  | 수정 시각 |

### question_answers

질문에 달린 답변. 질문을 지우면 함께 지운다.

| 컬럼 | 타입 | 키 | NULL | 설명 |
| --- | --- | --- | --- | --- |
| `id` | INT | PK |  | 답변 번호 |
| `question_id` | INT | FK |  | 질문 번호 → `questions.id` |
| `author_subject` | VARCHAR(100) |  |  | 작성자(로그인 사용자(subject)) |
| `author_name` | VARCHAR(100) |  |  | 작성자 표시 이름 |
| `content` | TEXT |  |  | 내용 |
| `created_at` | DATETIME |  |  | 작성 시각 |
| `updated_at` | DATETIME |  |  | 수정 시각 |

### question_images

질문에 첨부한 이미지. 파일은 S3 에 있고 여기에는 위치만 저장한다.

| 컬럼 | 타입 | 키 | NULL | 설명 |
| --- | --- | --- | --- | --- |
| `id` | INT | PK |  | 이미지 번호 |
| `question_id` | INT | FK |  | 질문 번호 → `questions.id` |
| `filename` | VARCHAR(255) |  |  | 원래 파일 이름 |
| `bucket` | VARCHAR(255) |  |  | S3 버킷 |
| `object_key` | VARCHAR(255) | UK |  | S3 객체 키 |

### question_uploads

질문을 저장하기 전에 S3 에 먼저 올린 임시 업로드. 질문을 저장하면 사용 처리하고, 만료되면 버린다.

| 컬럼 | 타입 | 키 | NULL | 설명 |
| --- | --- | --- | --- | --- |
| `id` | VARCHAR(32) | PK |  | 업로드 번호 |
| `author_subject` | VARCHAR(100) |  |  | 올린 로그인 사용자(subject) |
| `bucket` | VARCHAR(255) |  |  | S3 버킷 |
| `object_key` | VARCHAR(255) | UK |  | S3 객체 키 |
| `filename` | VARCHAR(255) |  |  | 원래 파일 이름 |
| `content_type` | VARCHAR(30) |  |  | 파일 형식(MIME) |
| `size_bytes` | INT |  |  | 파일 크기(바이트) |
| `expires_at` | DATETIME |  |  | 업로드 만료 시각 |
| `consumed` | BOOLEAN |  |  | 질문에 사용했는지 여부 |

### pending_s3_deletions

S3 에서 지워야 할 파일의 재시도 대기열. S3 삭제가 확인되면 행을 지운다.

| 컬럼 | 타입 | 키 | NULL | 설명 |
| --- | --- | --- | --- | --- |
| `id` | INT | PK |  | 대기 번호 |
| `bucket` | VARCHAR(255) |  |  | S3 버킷 |
| `object_key` | VARCHAR(255) |  |  | S3 객체 키 |
| `created_at` | DATETIME |  |  | 등록 시각 |

### community_posts

커뮤니티 글(자유 게시판, 견적 게시판).

| 컬럼 | 타입 | 키 | NULL | 설명 |
| --- | --- | --- | --- | --- |
| `id` | INT | PK |  | 글 번호 |
| `board` | VARCHAR(20) |  |  | 게시판(`free` 자유, `build` 견적) |
| `title` | VARCHAR(200) |  |  | 제목 |
| `content` | TEXT |  |  | 내용 |
| `author_subject` | VARCHAR(100) |  |  | 작성자(로그인 사용자(subject)) |
| `author_name` | VARCHAR(100) |  |  | 작성자 표시 이름 |
| `budget_krw` | INT |  | O | 견적 예산(원). 견적 글만 |
| `purpose` | VARCHAR(20) |  | O | 용도(gaming·office·creative·development·other). 견적 글만 |
| `monitor_resolution` | VARCHAR(10) |  | O | 모니터 해상도(fhd·qhd·uhd·none). 견적 글만 |
| `preferences` | JSON |  | O | 선호 조건 목록(quiet·small·white·rgb·upgradable). 견적 글만 |
| `created_at` | DATETIME |  |  | 작성 시각 |
| `updated_at` | DATETIME |  |  | 수정 시각 |

제약: `CHECK(board IN ('free', 'build'))`

### community_comments

커뮤니티 글의 댓글. 견적 글의 댓글(견적 답글)에는 부품 목록을 붙일 수 있다. 글을 지우면 함께 지운다.

| 컬럼 | 타입 | 키 | NULL | 설명 |
| --- | --- | --- | --- | --- |
| `id` | INT | PK |  | 댓글 번호 |
| `post_id` | INT | FK |  | 글 번호 → `community_posts.id` |
| `author_subject` | VARCHAR(100) |  |  | 작성자(로그인 사용자(subject)) |
| `author_name` | VARCHAR(100) |  |  | 작성자 표시 이름 |
| `content` | TEXT |  |  | 내용 |
| `created_at` | DATETIME |  |  | 작성 시각 |
| `updated_at` | DATETIME |  |  | 수정 시각 |

### community_comment_items

견적 답글의 부품 한 줄. 가격은 저장하지 않고 보여 줄 때 현재 판매가로 계산한다.

| 컬럼 | 타입 | 키 | NULL | 설명 |
| --- | --- | --- | --- | --- |
| `id` | INT | PK |  | 부품 줄 번호 |
| `comment_id` | INT | FK |  | 견적 답글 번호 → `community_comments.id` |
| `product_id` | INT | FK |  | 상품 번호 → `products.id` |
| `quantity` | INT |  |  | 수량(1~10) |

제약: `CHECK(quantity >= 1 AND quantity <= 10)`, `UNIQUE(comment_id, product_id)`

## 6. 추천

상품 조회 이벤트로 학습한 "함께 본 상품" 추천(Item-CF) 결과를 저장한다. 최근 모델 5개만 남긴다.

### recommendation_models

추천 모델 학습 기록(학습 한 번 = 1행).

| 컬럼 | 타입 | 키 | NULL | 설명 |
| --- | --- | --- | --- | --- |
| `id` | INT | PK |  | 모델 번호 |
| `version` | VARCHAR(40) | UK |  | 모델 버전(`itemcf-<id>`) |
| `algorithm` | VARCHAR(40) |  |  | 알고리즘(`itemcf-cosine`) |
| `trained_at` | DATETIME |  |  | 학습 시각 |
| `trained_by` | VARCHAR(100) |  |  | 학습을 실행한 관리자 subject |
| `events_since` | DATETIME |  | O | 학습에 쓴 이벤트의 시작 시각. NULL = 전체 |
| `event_count` | INT |  |  | 학습에 쓴 상품 조회 이벤트 수 |
| `session_count` | INT |  |  | 학습에 쓴 세션 수 |
| `product_count` | INT |  |  | 이벤트에 나온 상품 수 |
| `pair_count` | INT |  |  | 함께 본 상품 쌍 수 |
| `params` | JSON |  |  | 학습 매개변수 JSON(이웃 수, 줄임 값, 기본 점수 가중치 등) |
| `duration_ms` | INT |  |  | 학습에 걸린 시간(ms) |

### product_recommendations

모델별로 상품마다 추천 상품 순위(상품마다 20개).

| 컬럼 | 타입 | 키 | NULL | 설명 |
| --- | --- | --- | --- | --- |
| `id` | INT | PK |  | 추천 번호 |
| `model_id` | INT | FK |  | 모델 번호 → `recommendation_models.id` |
| `product_id` | INT | FK |  | 보고 있는 상품 번호 → `products.id` |
| `recommended_product_id` | INT | FK |  | 추천 상품 번호 → `products.id` |
| `rank` | INT |  |  | 순위(1~20) |
| `score` | DOUBLE |  |  | 최종 점수 = cf_score + 0.5 × base_score |
| `cf_score` | DOUBLE |  |  | 함께 본 정도(코사인 유사도에 함께 본 세션 수로 줄임 적용) |
| `base_score` | DOUBLE |  |  | 같은 카테고리·비슷한 가격대 기본 점수 |
| `co_sessions` | INT |  |  | 두 상품을 함께 본 세션 수 |

제약: `UNIQUE(model_id, product_id, recommended_product_id)`
