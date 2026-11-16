[← iOS 개발 기록](https://github.com/majung-team/majung-ios/wiki/Home)

# 버튼을 눌렀는데, 왜 한 박자 뒤에 반응할까?

탑승자가 메시지를 입력하다가 장소를 제안하려고 한다. 버튼을 눌렀는데 키보드만 내려가거나, 화면이 바로 넘어가지 않으면 한 번 더 누르게 된다.

작은 불편이지만 자주 쓰는 흐름에서는 눈에 띈다. 마중 iOS의 입력 화면을 고치면서도 버튼의 동작, 키보드가 닫히는 시점, 스크롤 화면의 터치 처리를 따로 살펴봐야 했다.

## 화면에 버튼이 보인다고 바로 터치를 받는 건 아니다

스크롤 안에 있는 버튼을 누르면 iOS는 손가락이 탭을 하려는지, 스크롤을 시작하려는지 판단한다. `UIScrollView`의 `delaysContentTouches`가 켜져 있으면 이 과정에서 터치 처리가 늦어질 수 있다. [Apple 문서](https://developer.apple.com/documentation/uikit/uiscrollview/delayscontenttouches)에도 이 동작이 설명돼 있다.

마중은 대상 스크롤 뷰의 이 값을 꺼서 짧은 버튼 탭을 바로 처리하도록 했다. 그런데 처음에는 이 설정이 키보드 입력이 활성화된 뒤에만 적용될 수 있었다. 한 번 입력창을 누른 다음에는 괜찮아도, 화면에 들어오자마자 누르는 첫 버튼은 다른 조건에 놓이는 셈이다.

설정 시점을 화면이 실제 윈도에 붙는 순간까지 앞당겼다. 키보드가 열려 있지 않아도 적용하고, 화면 계층이 만들어지는 시점을 고려해 다음 메인 작업에서도 한 번 더 확인한다.

이는 마중의 대상 화면에서 터치 전달을 조정한 것이다. 모든 버튼 지연의 원인이 이 속성이라는 뜻은 아니다. 네트워크를 기다리는 버튼은 요청 시간도 따로 봐야 한다.

## 키보드를 닫는 제스처가 버튼을 가로막지 않게

입력창 밖을 누르면 키보드가 내려가도록 제스처를 추가했다. 이 제스처가 원래 버튼의 터치를 취소하면, 사용자는 ‘첫 탭은 키보드 닫기, 두 번째 탭은 버튼 실행’을 해야 한다.

그래서 키보드 닫기용 제스처에는 다음 설정을 적용했다.

```swift
recognizer.cancelsTouchesInView = false
recognizer.delaysTouchesBegan = false
recognizer.delaysTouchesEnded = false
```

키보드를 닫으면서 기존 화면의 터치도 전달한다. 제스처 자체는 입력에 포커스가 있을 때만 활성화한다. 스크롤 설정을 적용할 때는 지도와 텍스트 입력 뷰 내부를 제외해, 지도 이동이나 글자 선택까지 바꾸지 않도록 범위를 좁혔다.

메시지 전송이나 장소 제안처럼 다음 동작이 정해진 곳에서는 포커스도 명시적으로 정리한다. 단순히 키보드가 화면에서 사라졌는지뿐 아니라, 입력창이 계속 활성 상태로 남아 있는지도 함께 맞춰야 했다.

## 자동 테스트가 실패한 이유도 같은 걸까?

입력창을 누른 직후 자동 테스트가 글자를 입력하면, 아직 입력 포커스가 준비되지 않아 실패할 수 있다. 이 경우에는 앱의 터치 설정을 바꾸는 것과 별개로 **테스트가 실제 입력 가능한 상태를 기다려야** 한다.

따라서 검증도 나눴다. UI 테스트에서는 입력 포커스를 확인한 뒤 타이핑하고, 메시지 전송 후 장소 제안으로 넘어가는 흐름을 확인한다. 앱 코드에서는 첫 화면 진입 때 설정이 적용되는지, 키보드를 반복해서 열고 닫아도 버튼과 스크롤을 사용할 수 있는지 살핀다.

초대 링크 입력 때 나온 화면 크기 경고도 별도로 추적했다. 간격만 조정했을 때는 남았고, 키보드 툴바 대신 하단 안전 영역에 닫기 바를 배치한 비교에서는 사라졌다. 이 관찰만으로 SwiftUI 자체의 버그라고 단정하지는 않았다.

‘키보드 문제’라는 이름 하나로 묶기에는 서로 다른 원인이 있었다. 첫 터치가 전달되는 시점, 제스처의 간섭, 입력 포커스, 테스트의 대기 조건을 나눠 보니 수정할 위치도 분명해졌다.

<details>
<summary>구현과 검증 기록</summary>

- [스크롤 터치와 키보드 닫기 제스처](https://github.com/majung-team/majung-ios/blob/57d6f9ca5a6294aa62734c7a0911518c8daa6413/Majung/DesignSystem/MajungComponents.swift#L132)
- [첫 윈도 연결 시 설정을 적용한 PR #60](https://github.com/majung-team/majung-ios/pull/60)
- [메시지에서 장소 제안으로 넘어가는 흐름 수정](https://github.com/majung-team/majung-ios/commit/d077ce04cd224d40697fd658eb612111ff00e0f3)
- [입력 화면 경고 비교 기록](https://github.com/majung-team/majung-ios/commit/9315ef8d602acb47f22feb2a97f6e29497fee5a0)
- [실제 UI 시나리오와 포커스 대기 코드](https://github.com/majung-team/majung-ios/blob/57d6f9ca5a6294aa62734c7a0911518c8daa6413/MajungUITests/MajungE2EUITests.swift)

</details>

이전 글 · [실시간 연결은 살아 있는데, 화면은 왜 그대로일까?](https://github.com/majung-team/majung-ios/wiki/Refresh-that-went-missing)

다음 글 · [앱을 닫아도 도착 시간은 믿을 수 있을까?](https://github.com/majung-team/majung-ios/wiki/Live-Activity-freshness)
