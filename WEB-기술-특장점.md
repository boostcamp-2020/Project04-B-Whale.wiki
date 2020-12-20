## > 환경변수 관리
- 배포, 개발, 로컬, 테스트 네 가지 환경에 맞춰 반복적으로 사용되거나 민감한 정보들을 .env 변수로 관리합니다.

<img src="https://i.imgur.com/VV2t67W.png" width="50%">

<br>
<br>

## > Validation
- 사용자 요청에 대한 유효성 검사와 환경 변수 유효성 검사를 수행합니다.

<img src="https://i.imgur.com/ik8nFly.png" width="50%">

<br>
<br>

## > Error Handling
- 커스텀 에러 객체를 생성하여 상황에 알맞은 에러 코드와 에러 메시지를 설정할 수 있습니다.
- 사용자 요청 중 발생한 에러는 Express의 마지막 미들웨어에서 처리됩니다.

<img src="https://i.imgur.com/T1mofTd.png" width="50%">
<img src="https://i.imgur.com/xQJZKah.png" width="50%">

<br>
<br>

## > Test Code
- Jest를 사용하여 API 및 사용자 정의 함수(Service, util 등)에 대한 테스트를 진행합니다.

<img src="https://i.imgur.com/JXAC8mh.png" width="50%">

<br>
<br>

## > React hook을 사용한 상태관리
- React의 context와 reducer를 사용하여 컴포넌트의 상태를 관리합니다.