# ERD

![ERD](https://raw.githubusercontent.com/ddarahakit2024/mlo-03-p1-team0/main/docs/ERD.png)

- **실선**: 외래 키, **점선**: 로그인 사용자(subject)로 이어지는 관계
- subject 는 이메일 회원이면 `users.id`, 카카오 회원이면 `kakao:<카카오 번호>` 이다.
- 사용자 행동 이벤트는 MariaDB 가 아니라 MongoDB 에 저장한다.

| 영역 | 테이블 | 설명 | 주요 속성 |
| --- | --- | --- | --- |
| 회원 | `users` | 이메일 회원 | id, email, name |
| | `kakao_accounts` | 카카오 회원 | kakao_user_id, nickname |
| | `user_profiles` | 사용 목적, 관리자 여부 | subject, purpose, role |
| 상품·가격 | `products` | 판매 상품 | id, name, brand, category, price_krw, stock |
| | `product_attributes` | 정형 스펙(상품당 1행) | product_id, model_code, attributes |
| | `product_benchmarks` | 벤치마크 점수 | product_id, name, score |
| | `product_price_history` | 판매처별 가격 이력 | product_id, source, price_krw, recorded_at |
| | `market_events` | 할인 행사·신제품 출시 일정 | code, kind, starts_on, ends_on |
| 가격 알림 | `price_alerts` | 목표가 알림 | owner_subject, product_id, target_price_krw |
| | `notifications` | 알림함 | owner_subject, kind, title, read_at |
| | `price_match_requests` | 최저가 매칭 요청 | owner_subject, product_id, external_price_krw |
| 장바구니·주문 | `builds` | 견적 묶음 | id, owner_subject, post_id |
| | `cart_items` | 장바구니 | owner_subject, product_id, quantity |
| | `product_orders` | 주문 | payment_id, buyer_subject, status, total_krw |
| | `product_order_items` | 주문 상품 | payment_id, product_id, quantity, unit_price_krw |
| | `return_requests` | 반품 신청 | payment_id, reason, status, refund_amount_krw |
| | `return_request_items` | 반품 상품 | return_id, product_id, quantity |
| 리뷰·커뮤니티 | `product_reviews` | 상품 리뷰 | product_id, author_subject, rating |
| | `questions` | 질문 | title, author_subject, product_id |
| | `question_answers` | 답변 | question_id, author_subject, content |
| | `question_images` | 질문 이미지(S3 위치) | question_id, object_key |
| | `question_uploads` | 이미지 임시 업로드 | author_subject, object_key, expires_at |
| | `pending_s3_deletions` | S3 삭제 대기 | bucket, object_key |
| | `community_posts` | 자유·견적 게시판 글 | board, title, author_subject, budget_krw |
| | `community_comments` | 댓글·견적 답글 | post_id, author_subject, content |
| | `community_comment_items` | 견적 답글의 부품 목록 | comment_id, product_id, quantity |
| 추천 | `recommendation_models` | 추천 모델 학습 기록 | version, trained_at, event_count |
| | `product_recommendations` | 상품별 추천 순위 | model_id, product_id, recommended_product_id, rank |
