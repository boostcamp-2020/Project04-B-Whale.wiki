## 공통 헤더
```
    {
        "Authorization": "Bearer " + Access Token,
        "Content-Type": "application/json",
        "Accept": "application/json"
    }
```

## 로그인 요청
* 상태 코드
    | status code | 설명 |
    | -------- | -------- |
    | 200     | 요청 성공  |
    | 500     | 서버 에러  |
* url
    ```=http
    GET /api/oauth/login/apple
    GET /api/oauth/login/naver
    ```
* request
    ```=json
    none
    ``` 
* response
    - redirect to apple or naver

#### 로그인 성공 콜백
* 상태 코드
    | status code | 설명 |
    | -------- | -------- |
    | 200     | 요청 성공  |
    | 500     | 서버 에러  |
* url
    ```=http
    GET /api/oauth/callback/apple
    GET /api/oauth/callback/naver
    ```
* request
    ```=json
    none
    ``` 
* response
    ```=json
    {
        "token":
    }
    ```

## 유저 정보 조회
* 상태 코드
    | status code | 설명 |
    | -------- | -------- |
    | 200     | 요청 성공  |
    | 401     | 권한 에러  |
    | 404     | 유저 존재 X |
    | 500     | 서버 에러  |
* url
    ```=http
    GET /api/user/me
    ```
* request
    ```=json
    none
    ``` 
* response
    ```=json
    {
        "id": Number,
        "name": String,
        "profileImageUrl": String
    }
    ```
    
## 유저 검색
* 상태 코드
    | status code | 설명 |
    | -------- | -------- |
    | 200     | 요청 성공  |
    | 401     | 권한 에러  |
    | 404     | 유저 존재 X |
    | 500     | 서버 에러  |
* url
    ```=http
    GET /api/user?username=String
    ```
* request
    ```=json
    none
    ``` 
* response
    ```=json
    {
        "id": Number,
        "name": String,
        "profileImageUrl": String
    }
    ```

## 유저 탈퇴
* 상태 코드
    | status code | 설명 |
    | -------- | -------- |
    | 204     | 요청 성공  |
    | 401     | 권한 에러  |
    | 404     | 유저 존재 X|
    | 500     | 서버 에러  |
* url
    ```=http
    DELETE /api/user/me
    ```
* request
    ```=json
    none
    ``` 
* response
    ```=json
    none
    ```