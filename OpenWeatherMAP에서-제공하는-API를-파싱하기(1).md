### 저는 유동적으로 변하는 날씨 데이터가 필요했기 때문에 날씨 API를 확인해야 했습니다. 그 중 OpenWeatherMap이라는 사이트에서 2일 동안 1시간 단위로 제공하는 JSON 데이터를 안드로이드 스튜디오에 적용해야 했습니다.

# OpenWeatherMap에서 제공하는 API를 가져오기
※로그인이 되어있다는 가정하에 이 글을 남깁니다.

1. 자신의 API KEY를 확인합니다.
![](https://user-images.githubusercontent.com/68115246/113648582-c902e300-96c7-11eb-8b51-7c3683bc71b5.PNG)

2. 상단의 Price탭을 선택해 사각형 그림으로 되어있는 곳을 클릭합니다. 이 메뉴가 2일동안 1시간단위로 제공하는 API 입니다.
![](https://user-images.githubusercontent.com/68115246/113647189-4f69f580-96c5-11eb-9911-2b5e112b4820.PNG)

3. 이 URL을 주소창에 입력해 데이터가 어떻게 나오는지 확인합니다.
![](https://user-images.githubusercontent.com/68115246/113649149-e1273200-96c8-11eb-9ae0-9ac06741b1fe.PNG)

주황색 글씨로 된 부분을 살펴보시면 됩니다. lat는 위도를 lon은 경도를 입력합니다. 그리고 API key부분엔느 자신이 발급 받은 API key를 넣고 주소창에 입력을 합니다.

![](https://user-images.githubusercontent.com/68115246/113649919-47f91b00-96ca-11eb-91e3-e755818659e9.PNG)

참고로 수치들이 kelvin단위로 나옵니다. 그래서 units(단위)을 metric으로 바꿔주면 섭씨온도대로 나옵니다.

4. 각각 어떠한 것들을 나타내는지 알아봅시다.

![](https://user-images.githubusercontent.com/68115246/113650681-9529bc80-96cb-11eb-9fe3-efad2332845c.PNG)

이 부분은 현재 날씨에 대한 모든 정보를 담았습니다. 기온, 체감온도, 일출/일몰시간, 구름, 바람세기 등등을 말이죠.

![](https://user-images.githubusercontent.com/68115246/113650689-98bd4380-96cb-11eb-8cbc-000c92c8cf01.PNG)

이 부분은 각 시간대별 날씨 정보를 담고 있습니다. dt는 시간인데 이는 unixtime입니다. 그 외의 부분은 동일합니다.

저는 이 영상을 보고 이 api가 어떤 api인지 알게 되었습니다.

출처 : https://www.youtube.com/watch?v=ccTAedW2KPg&t=411s