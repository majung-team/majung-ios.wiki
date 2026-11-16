[← iOS 개발 기록](https://github.com/majung-team/majung-ios/wiki/Home)

# 앱을 닫아도 도착 시간은 믿을 수 있을까?

마중 화면을 나가도 iPhone 위에는 도착 시간이 남아 있다. 다른 앱을 쓰면서 차량이 얼마나 가까워졌는지 볼 수 있다면 편하다.

그런데 숫자가 계속 줄어든다고, 차량 정보를 계속 받고 있다는 뜻일까?

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/majung-team/majung-ios/images/live-activity-expanded.png" width="280" alt="마중의 다이내믹 아일랜드 확장 화면. 이동 상태, 만날 장소와 도착 예상 시간을 표시한다.">
  <br><sub>로컬 UI 테스트의 시뮬레이터 캡처. 장소·차량 정보는 테스트 데이터다.</sub>
</p>

## 카운트다운은 네트워크 없이도 움직인다

Live Activity에는 예상 도착 시각을 넘길 수 있다. iOS는 그 시각까지 남은 시간을 화면에 표시한다. 초 단위로 앱이 숫자를 보내지 않아도 카운트다운은 움직인다.

하지만 그 사이 차량이 멈췄거나, 만날 장소가 바뀌었거나, 연결이 끊겼다면? 마지막 예상 시각만으로 계속 줄어드는 숫자는 오히려 잘못된 확신을 줄 수 있다.

마중에서는 **예상 도착 시각과 차량 정보를 믿을 수 있는 기한을 따로 관리**했다. 예를 들어 ‘4분 후 도착’ 정보의 유효 기한이 10초라면, 4분 동안 같은 예상값을 믿는 대신 10초 뒤에는 갱신이 필요하다고 표시한다. 이 숫자는 동작을 설명하기 위한 예시다.

## 유효 기한이 지나면 숫자 대신 확인 안내

차량 정보가 최신 상태인지, 현재 만날 장소에 대한 정보인지, 유효 기한이 남았는지를 확인한 뒤 도착 시간을 만든다. 기한은 `ActivityContent.staleDate`에도 전달한다. Apple은 이 시각을 Live Activity가 오래된 정보로 간주되는 기준으로 정의한다. [staleDate 문서](https://developer.apple.com/documentation/activitykit/activitycontent/staledate)

위젯은 오래된 상태이거나 유효 기한이 없는 경우 ‘갱신 필요’, ‘앱 열어 확인’을 보여준다. 도착 상태에도 별도 기한을 두었다. 차량이 도착했다는 표시 역시 무한히 최신인 채 남아 있으면 안 되기 때문이다.

| 받은 정보 | 잠금화면에서의 처리 |
| --- | --- |
| 현재 장소에 대한 최신 차량 정보 | 유효 기한 안에서 도착 시간 표시 |
| 픽업 정보만 갱신되고 차량 정보는 아직 없음 | 같은 픽업·같은 장소이며 이전 기한이 남았을 때만 기존 카운트다운 유지 |
| 차량 정보가 명시적으로 오래됐다고 옴 | 이전 카운트다운으로 되돌리지 않음 |
| 장소가 바뀌거나 유효 기한이 끝남 | 이전 도착 시간 제거 또는 갱신 필요 안내 |
| 픽업 종료 | Live Activity 종료 |

도착 예상값이 같더라도 새 정보가 들어오면 유효 기한은 바뀔 수 있다. 그래서 ‘남은 시간이 같은가’만 비교해 업데이트를 생략하지 않고, 유효 기한도 비교한다.

## 처음부터 차량 정보가 없다면?

Live Activity를 처음 만들 때 아직 차량 정보가 없는 경우도 있다. 이 상황에서 과거 시각을 `staleDate`로 넣으면 초기 다이내믹 아일랜드 화면이 나타나지 않는 현상을 테스트 과정에서 관찰했다.

초기 데이터가 없을 때는 시스템에 전달하는 `staleDate`를 비워 두고, 위젯이 자체적으로 ‘정보 확인이 필요하다’고 판단하도록 바꿨다. 화면은 만들되, 확인하지 못한 도착 시간을 보여주지는 않는 방식이다. 이 관찰을 모든 iOS 환경에서 발생하는 플랫폼 결함으로 일반화하지는 않았다.

## 화면이 남아 있는 것과 앱이 계속 실행되는 것은 다르다

현재 구현은 앱이 백그라운드로 넘어간 뒤 최대 25초의 갱신 유예 시간을 요청한다. 운영체제가 더 일찍 종료할 수 있으므로 보장된 실행 시간은 아니다. 그 이후에도 서버 연결이 계속 유지된다고 가정하지 않는다.

따라서 이 기능은 앱 종료 뒤에도 항상 실시간 차량 위치를 받는 기능으로 소개하면 안 된다. 오래된 정보는 확인 안내로 바뀌고, 현황을 눌러 앱으로 돌아왔을 때 최신 상태를 다시 읽는다. APNs 기반의 지속적인 원격 갱신은 현재 검증 범위에 포함하지 않았다.

테스트에서는 기한 만료, 명시적으로 오래된 차량 정보, 장소 변경, 같은 도착 예상값의 기한 갱신을 각각 검사했다. UI 테스트는 차량 정보 없이 시작하는 화면과 유효 기한이 지난 화면도 다룬다.

잠금화면 현황은 숫자를 오래 남기는 것보다, **언제 다시 확인해야 하는지 드러내는 것**이 더 중요했다.

<details>
<summary>구현과 검증 기록</summary>

- [Live Activity 상태와 유효 기한 계산](https://github.com/majung-team/majung-ios/blob/57d6f9ca5a6294aa62734c7a0911518c8daa6413/Majung/Features/Pickup/PickupLiveActivityService.swift)
- [갱신 필요 상태를 표시하는 위젯](https://github.com/majung-team/majung-ios/blob/57d6f9ca5a6294aa62734c7a0911518c8daa6413/MajungLiveActivity/MajungLiveActivityWidget.swift#L23)
- [도착 시간 유지·만료·장소 변경 테스트](https://github.com/majung-team/majung-ios/blob/57d6f9ca5a6294aa62734c7a0911518c8daa6413/MajungTests/PickupTrackerTests.swift#L489)
- [초기 차량 정보가 없는 상태 수정](https://github.com/majung-team/majung-ios/commit/ec95ff6f8ae91c3cb46db660bf9d9ed95bd9aec3)

</details>

이전 글 · [버튼을 눌렀는데, 왜 한 박자 뒤에 반응할까?](https://github.com/majung-team/majung-ios/wiki/First-tap-and-keyboard)

다음 글 · [손가락으로 그린 선을 따라, 빈자리까지](https://github.com/majung-team/majung-ios/wiki/Parking-a-drawn-path)
