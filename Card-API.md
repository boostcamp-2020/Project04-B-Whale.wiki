## 공통 헤더
```
    {
        "Authorization": "Bearer " + Access Token,
        "Content-Type": "application/json",
        "Accept": "application/json"
    }
```

## 카드 상세 조회
* 상태 코드
    | status code | 설명 |
    | -------- | -------- |
    | 200     | 요청 성공  |
    | 403     | 권한 에러  |
    | 404     | 카드 존재 X |
    | 500     | 서버 에러  |
* url
    ```=http
    GET /api/card/{cardId}
    ```
* request 
    ```=json 
    none
    ``` 
* response
    ```=json
    {
        "id": Number,
        "title": String,
        "content": String,
        "dueDate": String,
        "position": String,
        "list": {
            "id": Number,
            "title": String,
        },
        "board": {
            "id": Number,
            "title": String
        },
        "members": [
            {
                "id": Number,
                "name": String,
                "profileImageUrl": String
            },
        ]
        "comments" : [
            {
                "id": Number,
                "content": String,
                "createdAt": String,
                "user": {
                    "id": Number,
                    "name": String,
                    "profileImageUrl": String
                }
            },
        ],
    }
    ```

## 카드 추가
* 상태 코드
    | status code | 설명 |
    | -------- | -------- |
    | 201     | 요청 성공  |
    | 401     | 권한 에러  |
    | 404     | 보드 존재 X, 유저 존재 X |
    | 500     | 서버 에러  |
* url
    ```=http
    POST /api/list/{listId}/card
    ```
* request 
    ```=json 
    {
        "title": String, (required)
        "dueDate": String, (required)
        "content": String (optional)
    }
    ``` 
* response
    ```=json
    {
        "id": Number,
        "title": String, 
        "position": Number,
        "dueDate": String, 
        "content": String,
    }
    ```

## 카드 수정
* 상태 코드
    | status code | 설명 |
    | -------- | -------- |
    | 204     | 요청 성공  |
    | 401     | 인증 에러  |
    | 403     | 권한 에러  |
    | 404     | 카드 존재 X |
    | 409     | 리스트 변경 에러 |
    | 500     | 서버 에러  |
* url
    ```=http
    PATCH /api/card/{cardId}
    ```
* request 
    ```=json 
    {
        "listId": Number (optional),
        "title": String (optional),
        "content": String (optional),
        "position": String (optional),
        "dueDate": String (optional)
    }
    ``` 
* response
    ```=json
    none
    ```

## 카드 삭제
* 상태 코드
    | status code | 설명 |
    | -------- | -------- |
    | 204     | 요청 성공  |
    | 401     | 인증 에러  |
    | 403     | 권한 에러  |
    | 404     | 카드 존재 X |
    | 500     | 서버 에러  |
* url
    ```=http
    DELETE /api/card/{cardId}
    ```
* request 
    ```=json 
    none
    ``` 
* response
    ```=json
    none
    ```
    
## 일별 카드 조회
* 상태 코드
    | status code | 설명 |
    | -------- | -------- |
    | 200     | 요청 성공  |
    | 401     | 권한 에러  |
    | 404     | 카드 존재 X |
    | 500     | 서버 에러  |
* url
    ```=http
    GET /api/card?q=date:{2020-01-01} member:{me or nickname}
    ```
* request 
    ```=json
    none
    ``` 
* response
    ```=json
    {
        cards: [
            {
                "id": Number,
                "title": String,
                "dueDate": String,
                "commentCount": Number
            }
        ]
    }
    ```

## 일별 카드 개수
* 상태 코드
    | status code | 설명 |
    | -------- | -------- |
    | 200     | 요청 성공  |
    | 401     | 권한 에러  |
    | 404     | 카드 존재 X |
    | 500     | 서버 에러  |
* url
    ```=http
    GET /api/card/count?q=startdate:2020-01-01 enddate:2020-01-31 member:{me or userId}
    ```
* request 
    ```=json
    none
    ``` 
* response
    ```=json
    {
        "cardCounts" : [{
            "dueDate": String, (ex. '2020-01-01'),
            "count": Number
        }]
    }
    ```

## 카드에 멤버 추가/삭제
* 상태 코드
    | status code | 설명 |
    | -------- | -------- |
    | 200     | 요청 성공  |
    | 401     | 인증 에러  |
    | 403     | 권한 에러  |
    | 404     | 카드 존재 X |
    | 409     | 멤버 추가 에러 |
    | 500     | 서버 에러  |
* url
    ```=http
    PUT /api/card/{cardId}/member
    ```
* request 
    ```=json
    {
        "userIds": Number[]
    }
    ``` 
* response
    ```=json
    none
    ```
