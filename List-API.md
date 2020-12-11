## 공통 헤더
```
    {
        "Authorization": "Bearer " + Access Token,
        "Content-Type": "application/json",
        "Accept": "application/json"
    }
```

## 리스트 추가
* 상태 코드
    | status code | 설명 |
    | -------- | -------- |
    | 201     | 요청 성공  |
    | 401     | 권한 에러  |
    | 404     | 보드 존재 X, 유저 존재 X |
    | 500     | 서버 에러  |
* url
    ```=http
    POST /api/board/{boardId}/list    
    ```
* request 
    ```=json 
    {
        "title": String (required)
    }
    ``` 
* response
    ```=json
    {
        "listId": Number,
        "title": String,
        "position": Number
    }
    ```
    

## 리스트 수정
* 상태 코드
    | status code | 설명 |
    | -------- | -------- |
    | 204     | 요청 성공  |
    | 401     | 권한 에러  |
    | 404     | 보드 존재 X, 유저 존재 X |
    | 500     | 서버 에러  |
* url
    ```=http
    PATCH /api/list/{listId}
    ```
* request 
    ```=json 
    {
        "position": Number (optional),
        "title": String (optional)
    }
    ``` 
* response
    ```=json
    none
    ```

## 리스트 삭제
* 상태 코드
    | status code | 설명 |
    | -------- | -------- |
    | 204     | 요청 성공  |
    | 401     | 권한 에러  |
    | 404     | 보드 존재 X, 유저 존재 X |
    | 500     | 서버 에러  |
* url
    ```=http
    DELETE /api/list/{listId}
    ```
* request 
    ```=json 
    none
    ``` 
* response
    ```=json
    none
    ```