| HTTP Method | Description           | Endpoint                                             | Role         | Notes                      | Authentication Required       |
|-------------|-----------------------|------------------------------------------------------|--------------|----------------------------|--------------------------------|
| POST        | 회원가입              | /v1/users/signup                                     | Public       |                            |                                |
| GET         | 이메일 중복 체크       | /v1/email/check?email={email}                        | Public       |                            |                                |
| GET         | 닉네임 중복 체크       | /v1/nickname/check?nickname={nickname}               | Public       |                            |                                |
| DELETE      | 회원탈퇴              | /v1/users/resign                                     | Admin        |                            | AccessToken                    |
| DELETE      | 회원탈퇴              | /v1/users/resign                                     | User         |                            | AccessToken                    |
| POST        | 인증번호 전송         | /v1/auth/send-verification-code                      | Public       | 이메일로 인증번호 전송 API | 회원가입, 비밀번호 찾기에 필요 |
| POST        | 인증번호 확인         | /v1/auth/check-verification-code                     | Public       |                            |                                |
| POST        | 로그인                | /v1/auth/login                                       | Public       |                            | AccessToken, RefreshToken      |
| PATCH       | 로그아웃              | /v1/auth/logout                                      | Admin        |                            | AccessToken                    |
| PATCH       | 로그아웃              | /v1/auth/logout                                      | User         |                            | AccessToken                    |
| POST        | 토큰 재발급           | /v1/auth/token                                       | Admin        |                            | RefreshToken, AccessToken      |
| POST        | 토큰 재발급           | /v1/auth/token                                       | User         |                            | RefreshToken, AccessToken      |
| POST        | 아이디 찾기           | /v1/auth/forget-email                                | Public       |                            |                                |
| GET         | 비밀번호 재설정       | /v1/auth/forget-password?username={username}&phoneNumber={phoneNumber} | Public       |                            |                                |
| GET         | 프로필 조회           | /v1/users/me                                         | Admin        |                            | AccessToken                    |
| GET         | 프로필 조회           | /v1/users/me                                         | User         |                            | AccessToken                    |
| POST        | 공연장 등록           | /v1/places                                           | Admin        |                            | AccessToken                    |
| GET         | 공연장 전체 조회       | /v1/places                                           | Admin        |                            | AccessToken                    |
| GET         | 사용 가능 공연장 조회   | /v1/places/enable                                    | Admin        |                            |                                |
| GET         | 공연장 단건 조회       | /v1/places/{placeId}                                 | Admin        |                            | AccessToken                    |
| PATCH       | 공연장 수정           | /v1/places/{placeId}                                 | Admin        |                            | AccessToken                    |
| DELETE      | 공연장 삭제           | /v1/places/{placeId}                                 | Admin        |                            | AccessToken                    |
| POST        | 좌석 등록             | /v1/places/{placeId}/seats                           | Admin        |                            | AccessToken                    |
| GET         | 특정 공연장 좌석 전체조회 | /v1/places/{placeId}/seats                           | Admin        |                            | AccessToken                    |
| GET         | 좌석 상세조회         | /v1/seats/{seatId}                                   | Admin        |                            | AccessToken                    |
| PATCH       | 좌석 정보 수정         | /v1/seats/{seatId}                                   | Admin        |                            | AccessToken                    |
| DELETE      | 좌석 삭제             | /v1/seats/{seatId}                                   | Admin        |                            | AccessToken                    |
| POST        | 좌석 등급 등록         | /v1/seat-grades                                      | Admin        |                            | AccessToken                    |
| GET         | 좌석 등급 설정 완료 확인 | /v1/seat-grades/confirm                              | Admin        |                            | AccessToken                    |
| GET         | 좌석 등급 전체 조회     | /v1/seat-grades                                      | Admin        |                            | AccessToken                    |
| PATCH       | 좌석 등급 수정         | /v1/seat-grades                                      | Admin        |                            | AccessToken                    |
| PATCH       | 좌석 등급 삭제         | /v1/seat-grades/delete                               | Admin        |                            | AccessToken                    |
| GET         | 해당 회차의 좌석등급 전체 조회 | /v1/seat-grades                                      | User         |                            | AccessToken                    |
| GET         | 리뷰 전체 조회         | /v1/contents/{contentId}/review                      | Admin        |                            | AccessToken                    |
| PATCH       | 리뷰 상세 조회         | /v1/reviews/{reviewId}                               | Admin        |                            | AccessToken                    |
| DELETE      | 리뷰 삭제             | /v1/reviews/{reviewId}                               | Admin        |                            | AccessToken                    |
| POST        | 리뷰 등록             | /v1/contents/{contentId}/reviews                     | User         |                            | AccessToken                    |
| GET         | 리뷰 전체 조회         | /v1/contents/{contentId}/reviews                     | Public       |                            | AccessToken                    |
| PATCH       | 리뷰 수정             | /v1/reviews/{reviewId}                               | User         |                            | AccessToken                    |
| DELETE      | 리뷰 삭제             | /v1/reviews/{reviewId}                               | User         |                            | AccessToken                    |
| POST        | 회차 등록             | /v1/rounds                                           | Admin        |                            | AccessToken                    |
| PATCH       | 회차 정보 수정         | /v1/rounds/{roundId}                                 | Admin        |                            | AccessToken                    |
| PATCH       | 회차 상태 수정         | /v1/rounds/{roundId}/status                          | Admin        |                            | AccessToken                    |
| GET         | 회차 단일 조회(어드민)   | /v1/rounds/{roundId}                                 | Admin        |                            | AccessToken                    |
| GET         | 회차 전체 조회(어드민)   | /v1/rounds                                           | Admin        |                            | AccessToken                    |
| GET         | 회차 단일 조회(유저)     | /v1/rounds/{roundId}                                 | Public       |                            |                                |
| GET         | 회차 전체 조회(유저)     | /v1/rounds                                           | Public       |                            |                                |
| POST        | 공연 등록             | /v1/contents                                         | Admin        |                            | AccessToken                    |
| PATCH       | 공연 수정             | /v1/contents/{contentId}                             | Admin        |                            | AccessToken                    |
| PATCH       | 공연 상태 변경         | /v1/contents/{contentId}/status                      | Admin        |                            | AccessToken                    |
| GET         | 공연 단일 조회(어드민)   | /v1/contents/{contentId}                             | Admin        |                            | AccessToken                    |
| GET         | 공연 전체 조회(어드민)   | /v1/contents                                         | Admin        |                            | AccessToken                    |
| GET         | 공연 단일 조회(유저)     | /v1/contents/{contentId}                             | Public       |                            |                                |
| GET         | 공연 전체 조회(유저)     | /v1/contents                                         | Public       |                            |                                |
| POST        | 카테고리 등록          | /v1/categories                                       | Admin        |                            | AccessToken                    |
| PATCH       | 카테고리 수정          | /v1/categories/{categoryId}                          | Admin        |                            | AccessToken                    |
| GET         | 카테고리 전체 조회(어드민) | /v1/categories                                       | Admin        |                            | AccessToken                    |
| GET         | 카테고리 전체조회(유저)   | /v1/categories                                       | Public       |                            |                                |
| DELETE      | 카테고리 삭제          | /v1/categories/{categoryId}                          | Admin        |                            | AccessToken                    |
| PATCH       | 카테고리 복구          | /v1/categories/{categoryId}/reactivate               | Admin        |                            | AccessToken                    |
| POST        | 출연진 등록            | /v1/casts                                            | Admin        |                            | AccessToken                    |
| PATCH       | 출연진 수정            | /v1/casts/{castId}                                   | Admin        |                            | AccessToken                    |
| GET         | 출연진 조회(어드민)      | /v1/casts                                            | Admin        |                            | AccessToken                    |
| GET         | 출연진 조회(유저)        | /v1/casts                                            | Public       |                            |                                |
| DELETE      | 출연진 삭제            | /v1/casts/{castId}                                   | Admin        |                            | AccessToken                    |
| POST        | 예매 등록             | /v1/reservations                                     | User         |                            | AccessToken                    |
| GET         | 예매 조회             | /v1/rounds/{roundId}/reservations                    | User         |                            | AccessToken                    |
| GET         | 예매 상세 조회         | /v1/rounds/{roundId}/reservations/detail             | User         |                            | AccessToken                    |
| GET         | 점유 중인 좌석 조회      | /v1/rounds/{roundId}/reservations/occupied           | User         |                            | AccessToken                    |
| POST        | 예매 취소             | /v1/roundId/{roundId}/reservations/release           | User         |                            | AccessToken                    |
| POST        | 결제 클라이언트 키      | /v1/payment/client-key                               | User         |                            | AccessToken                    |
| POST        | 결제                  | /v1/payment/confirm                                  | User         |                            | AccessToken                    |
| POST        | 결제 성공              | /v1/payment/success                                  | User         |                            | AccessToken                    |
| GET         | 결제 실패              | /v1/payment/fail                                     | User         |                            | AccessToken                    |
| GET         | 티켓 전체 조회         | /v1/tickets?pageNum={pageNum}                        | User         |                            | AccessToken                    |
| GET         | 티켓 단일 조회         | /v1/tickets/{ticketId}                               | Admin, User  |                            | AccessToken                    |
