# 마중, iPhone에서 생긴 일

마중은 차량의 도착 시간과 탑승자의 준비 상태를 이어 주는 픽업 서비스다. iOS 앱에서는 만날 장소를 제안하고 메시지를 보내거나, 앱 밖에서 도착 현황을 확인할 수 있다. 가볍게 즐기는 주차 퍼즐도 담았다.

취소한 뒤에도 남은 알림, 놓쳐 버린 갱신 신호, 한 번 더 누르게 되는 버튼. iPhone에서 만난 문제를 어떻게 재현하고 고쳤는지 기록했다.

[앱 소개와 실행 방법](https://github.com/majung-team/majung-ios#readme) · [서비스 전체 개발 기록](https://github.com/majung-team/majung/wiki)

## 화면 뒤의 이야기

<table>
<tr>
<td width="50%" valign="top">
<sub>알림 · 비동기 작업</sub>
<h3><a href="https://github.com/majung-team/majung-ios/wiki/Notification-after-cancel">취소했는데 “곧 도착”이라니?</a></h3>
<p>취소 화면 위에 남은 도착 알림. 지운 뒤에 등록이 끝나는 경우까지 챙겨야 했다.</p>
</td>
<td width="50%" valign="top">
<sub>실시간 갱신 · 응답 순서</sub>
<h3><a href="https://github.com/majung-team/majung-ios/wiki/Refresh-that-went-missing">실시간 연결은 살아 있는데,<br>화면은 왜 그대로일까?</a></h3>
<p>새 소식은 받았다. 그런데 이미 조회 중이라는 이유로 다시 읽을 기회를 놓쳤다.</p>
</td>
</tr>
<tr>
<td valign="top">
<sub>터치 · 키보드 · UI 테스트</sub>
<h3><a href="https://github.com/majung-team/majung-ios/wiki/First-tap-and-keyboard">버튼을 눌렀는데,<br>왜 한 박자 뒤에 반응할까?</a></h3>
<p>입력하다 다른 버튼을 누르는 짧은 순간. 터치 전달과 키보드 포커스를 따로 살펴봤다.</p>
</td>
<td valign="top">
<sub>Live Activity · 정보의 유효 기한</sub>
<h3><a href="https://github.com/majung-team/majung-ios/wiki/Live-Activity-freshness">앱을 닫아도<br>도착 시간은 믿을 수 있을까?</a></h3>
<p>계속 줄어드는 숫자가 최신 정보라는 보장은 없다. 다시 확인할 시점도 화면에 담았다.</p>
</td>
</tr>
<tr>
<td colspan="2" valign="top">
<sub>잠깐 주차 · 경로와 충돌 판정</sub>
<h3><a href="https://github.com/majung-team/majung-ios/wiki/Parking-a-drawn-path">손가락으로 그린 선을 따라, 빈자리까지</a></h3>
<p>중심은 지나갔는데 범퍼가 닿았다. 선을 따라가는 작은 차에 차체와 주차 방향을 더한 과정.</p>
</td>
</tr>
</table>

구현과 테스트 링크는 각 글의 아래에 모아 두었다. 차량·웹·서버를 함께 다룬 연동 기록과 이용 안내는 [마중 메인 위키](https://github.com/majung-team/majung/wiki)에서 볼 수 있다.
