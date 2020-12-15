## 공통 헤더
```
    {
        "Authorization": "Bearer " + Access Token,
        "Content-Type": "application/json",
        "Accept": "application/json"
    }
```

## 댓글 추가
* 상태 코드
    | status code | 설명 |
    | -------- | -------- |
    | 201     | 요청 성공  |
    | 401     | JWT X  |
    | 403     | 보드에 속하지 않을 때  |
    | 404     | 카드 존재 X |
    | 500     | 서버 에러  |
* url
    ```=http
    POST /api/card/{cardId}/comment
    ```
* request 
    ```=json 
    {
        "content": String (required)
    }
    ``` 
* response
    ```=json
    {
        "id": Number,
        "content": String,
        "createdAt": String,
        "user": {
            "id": Number,
            "name": String,
            "profileImageUrl": String,
        }
    }
    ```

## 댓글 수정
* 상태 코드
    | status code | 설명 |
    | -------- | -------- |
    | 200     | 요청 성공  |
    | 401     | JWT X  |
    | 403     | 댓글 주인이 아님  |
    | 404     | 댓글 존재 X |
    | 500     | 서버 에러  |
* url
    ```=http
    PATCH /api/comment/{commentId}
    ```
* request 
    ```=json 
    {
        "content": String (required)
    }
    ``` 
* response
    ```=json
    {
        "id": Number
        "content": String
        "createdAt": String,
        "user": {
            "id": Number
            "name": String
            "profileImageUrl": String
        }
    }
    ```
## 댓글 삭제
* 상태 코드
    | status code | 설명 |
    | -------- | -------- |
    | 204     | 요청 성공  |
    | 401     | JWT 또는 다른 인증 문제  |
    | 403     | 본인 댓글이 아닌 경우 |
    | 404     | 댓글 존재 X |
    | 500     | 서버 에러  |
* url
    ```=http
    DELETE /api/comment/{commentId}
    ```
* request 
    ```=json 
    none
    ``` 
* response
    ```=json
    none
    ```