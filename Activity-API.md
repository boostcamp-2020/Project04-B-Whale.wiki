## 공통 헤더
```
    {
        "Authorization": "Bearer " + Access Token,
        "Content-Type": "application/json",
        "Accept": "application/json"
    }
```

## 보드별 활동기록 조회
* 상태 코드
    | status code | 설명 |
    | -------- | -------- |
    | 200     | 요청 성공  |
    | 401     | 권한 에러  |
    | 404     | 카드 존재 X |
    | 500     | 서버 에러  |
* url
    ```=http
    GET /api/activity?boardId={boardId}
    ```
* request 
    ```=json 
    none
    ``` 
* response
    ```=json
    {
        activities: [
            {
                "id": Number,
                "boardId": Number,
                "content": String,
                "createdAt": Date
            }
        ]
    }
    ```