## 저는 이 Json 파일을 파싱을 해야 했습니다. 그래서 저는 **Volley**를 이용해 Json파일을 끌어왔습니다.

## Volley란?

* 앱 내에서 네트워킹을 쉽고 빠르게 해주는 HTTP 라이브러리
* Request 객체를 RequestQueue에 추가해 서버에 요청을 보내고 그에 대한 응답을 RequestQueue가 받아와 다시 Request 객체에 넘겨줘 서버의 데이터를 받아온다.
* 또한 여려개의 네트워크를 동시에 연결이 가능하다
* 가져온 데이터로 UI를 올바로 채우는 작업을 쉽게 실행할 수 있습니다.

-출처 : https://developer.android.com/training/volley?hl=ko

### 참고로 volley가 나온 후 많은 HTTP 라이브러리가 나왔습니다. 추후에 진행될 프로젝트에서는 최신 방식인 Retrofit2를 이용해 파싱을 해 보도록 하겠습니다.

## 사용법
1. build.gradle 파일에 다음과 같은 종속 항목을 추가합니다.

`dependencies {
        ...
        implementation 'com.android.volley:volley:1.1.1'
    }`

2. 웹 데이터를 끌어올 수 있는 인터넷 권한을 Manifest에 추가합니다.

`<uses-permission android:name="android.permission.INTERNET"/>`

3. Json 파일을 끌어올 수 있게 jsonParse함수를 생성합니다. 이 함수에는 URL, RequestQueue를 선언합니다.

```kotlin
private fun jsonparse() {
    val url =
        "https://api.openweathermap.org/data/2.5/onecall?lat=${latitude}&lon=${longitude}&exclude=24,daily=2&appid=APPKEY&units=metric"//URL
    val requestQueue = Volley.newRequestQueue(application)//RequestQueue 변수 선언
}
```

4. URL에 대한 응답을 받기 위한 JsonObjectRequest 변수를 선언합니다. 이때 들어와야하는 파리미터는 데이터를 받아 들이는 방식(Post, Get 등등..), url, 받아들이는게 성공한 경우의 코드, 실패한 경우의 코드 이것들을 받아와야 합니다.

```kotlin
val jsonObjectRequest = JsonObjectRequest(Request.Method.GET, url, null,

    Response.Listener { response ->
        val jsonObject = response.getJSONObject("current")//current 객체를 가져오기 위한 코드
        val temp = jsonObject["temp"].toString()//current 객체의 온도를 가져온다
        val feels_like = jsonObject["feels_like"].toString()//current 객체의 체감온도를 가져온다

        Log.d(TAG,"기온 : ${temp} / 체감온도 : ${feels_like}")

        var current_weather_array = jsonObject.getJSONArray("weather")//객체 내의 배열을 가져오기 위한 코드
        var current_weather_object = current_weather_array.getJSONObject(0)//그 배열의 0번째 데이터를 가져온다
        var icon_code = current_weather_object.getString("icon")//그 배열의 icon키의 값을 가져온다
        Log.d(TAG,"아이콘 : ${icon_code}")

        set_image(icon_code)
        now_temp_tv.setText("현재온도 : ${Math.round(temp.toDouble())}")//현재 온도 설정
        feels_like_tv.setText("체감온도 : ${Math.round(feels_like.toDouble())}")//체감 온도 설정

        val nowweather_str = set_nowWeather(icon_code)
        now_weather.setText(nowweather_str)

        flag_temp = Math.round(temp.toDouble()).toInt()

        set_outer()
        set_shirt()
        set_pants()
        set_other()
    },
    Response.ErrorListener {
        Toast.makeText(this,"데이터를 호출하는데 실패했습니다.", Toast.LENGTH_SHORT).show()//데이터를 불러오지 못할 경우 토스트 메세지를 남긴다
    }
)
```

![OpenWeatherAPI5](https://user-images.githubusercontent.com/68115246/113650681-9529bc80-96cb-11eb-9fe3-efad2332845c.PNG)

이 코드는 위의 이미지를 참조로 했으며, 실질적으로 json 데이터를 가져오는 방법은 주석으로 설명을 대신하겠습니다.

-Json 데이터를 가져오는 방법을 알게된 사이트 : https://kkangsnote.tistory.com/44

-Volley로 Json 파일을 파싱하는 방법을 알게된 동영상 : https://www.youtube.com/watch?v=y2xtLqP8dSQ

-코틀린으로 volley를 구현한 블로그 : https://link2me.tistory.com/1824