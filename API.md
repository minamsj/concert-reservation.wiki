
### 1. 유저 토큰 발급 API
* EndPoint : `POST /api/v1/user/token`
* Request : 
  * Body:
   ```
      {
         "userId": "String"
      }

* Response : 
  * 성공: `200 OK`
      ```
      {
         "uuid": "String"
         "position": int
      }
  * 실패: `400 Bad Request`
      ```
      {
         "error": "INVALID_USER_ID",
         "message": "존재하지 않는 ID 입니다."
      }


***


### 2. 예약 가능 날짜 / 좌석 API
* EndPoint : `GET /api/v1/reservation/dates-seats`
* Request : 
  * Body:
   ```
      {
         "concertId": int
      }

* Response : 
  * 성공: `200 OK`
      ```
      {
         "schedules_id": int,
         "schedules_date": "Date"
         "seats": [
            {
               "seat_num" : int,
               "available_yn": "boolean"
            }
         ]
      }
  * 실패: `400 Bad Request`
      ```
      {
         "error": "INVALID_CONCERT_ID",
         "message": "존재하지 않는 콘서트 ID입니다."
      }


***


### 3. 좌석 예약 요청 API
* EndPoint : `POST /api/v1/reservation/seat`
* Request : 
  * Body:
   ```
      {
         "concertId": int,
         "schedules_id": int,
         "seat_num": int,
         "userId": "String"
      }

* Response : 
  * 성공: `200 OK`
      ```
      {
         "reservation_id": int"
         "status": "RESERVED",
         "message": "좌석 예약이 완료되었습니다."
      }
  * 실패: `400 Bad Request`
      ```
      {
         "error": "SEAT_ALREADY_RESERVED",
         "message": "해당 좌석은 이미 예약되었습니다."
      }

  * 실패: `400 Bad Request`
      ```
      {
         "error": "INVALID_SEAT_NUM,
         "message": "존재하지 않는 좌석입니다."
      }


***


### 4. 잔액 충전 / 조회 API
* EndPoint : `GET /api/v1/user/point`
* Request : 
  * Body:
   ```
      {
         "userId": "String"
      }

* Response : 
  * 성공: `200 OK`
      ```
      {
         "userId": "String",
         "amount": int
      }
  * 실패: `400 Bad Request`
      ```
      {
         "error": "INVALID_USER_ID",
         "message": "존재하지 않는 ID 입니다."
      }


* EndPoint : `POST /api/v1/user/point`
* Request : 
  * Body:
   ```
      {
         "userId": "String",
         "amount": int
      }

* Response : 
  * 성공: `200 OK`
      ```
      {
         "userId": "String",
         "amount": int
      }
  * 실패: `400 Bad Request`
      ```
      {
         "error": "INVALID_AMOUNT",
         "message": "충전 금액은 0보다 커야 합니다."
      }

***


### 5. 결제 API
* EndPoint : `POST /api/v1/payment`
* Request : 
  * Body:
   ```
      {
         "reservationId": int,
         "userId": "String",
         "amount": int
      }

* Response : 
  * 성공: `200 OK`
      ```
      {
         "payment_id": "P12345",
         "status": "PAID",
         "message": "결제가 완료되었습니다."
      }
  * 실패: `400 Bad Request`
      ```
      {
          "error": "INSUFFICIENT_BALANCE",
          "message": "잔액이 부족합니다."
      }

  * 실패: `404 Not Found`
      ```
      {
          "error": "RESERVATION_NOT_FOUND",
          "message": "예약 정보를 찾을 수 없습니다."
      }