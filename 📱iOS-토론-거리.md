## iOS 토론거리

### 코딩 컨벤션
<details>
<summary>1. class, struct , protocol, extension 은 선언 후 첫 줄 개행</summary>

```swift
class Example {

  let exampleNumber: Int
}
```

#### switch-case 구문의 각 case 사이는 개행
```swift
switch type {
  case .A:
    print("A 입니다.")

  case .B:
    print("B 입니다.")

  case .C:
    print("C 입니다.")
}
```

</details>

<details>
<summary>2. switch-case 구문의 각 case 사이는 개행</summary>

#### 
```swift
switch type {
  case .A:
    print("A 입니다.")

  case .B:
    print("B 입니다.")

  case .C:
    print("C 입니다.")
}
```

</details>








#### 테스트 가능한 구조 만들기
    - MVVM-C 아키텍처 패턴 사용
    - 이슈당 한 개 이상의 테스트 케이스 작성
    - 화면 전환 시 ViewController 에 생성자로 의존성 주입

#### View 를 구성하는 방법? 
    - View의 모든 속성은 코드로 설정
    - 정적인 뷰는 Storyboard로 작성
    - 동적인 뷰는 코드로 작성

#### 디렉토리
    - Scene 단위 별로 분리

#### Coordinator 구조
<img width="782" alt="스크린샷 2020-11-19 오후 7 21 06" src="https://user-images.githubusercontent.com/20080283/99653559-81731600-2a9c-11eb-8bda-79d9ae1f83e9.png">


#### - [Keychain에 관한 토론](https://github.com/boostcamp-2020/Project04-B-Whale/wiki/Keychain%EC%97%90-%EA%B4%80%ED%95%9C-%ED%86%A0%EB%A1%A0)

#### - [xCode Setting](https://github.com/boostcamp-2020/Project04-B-Whale/wiki/xCode-Setting)

#### MVVM이 아닌 MVVM-C를 선택한 이유
    - MVVM 에서 ViewModel 은 비즈니스 로직을, View는 presentation 및 presentation logic 을 처리한다.
    - MVVM-C 를 통해 화면을 전환하는 presentation logic 을 Coordinator 가 처리하게 하여 View 를 가볍게 만들기 위함

<img src="https://user-images.githubusercontent.com/20080283/99752223-42d66d80-2b27-11eb-842e-650a486f4768.png" width="50%">

#### Coordinator의 start()에서 UIViewController return 하는것이 맞는가?
- 하위 Coordinate 로부터 UIViewController 객체를 반환받고 상위 Coordinate 에서 이를 present or push 하는 것이 더 자연스럽다. 그렇게 하지 않으면 하위 Coordinate 에서 present or push 해야 하는데 최초에 present 나 push 할 (쓰지도 않을) Root UIViewController or UINavigationController 를 강제로 넣어줘야 하기 때문에 굉장히 부자연스러워진다.

#### Coordinator에 사용되는 객체 넣어주는 시점

#### openURL 요청을 어디서 할 것인가?