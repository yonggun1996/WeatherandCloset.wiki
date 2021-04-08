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

`private fun jsonparse() {
        val url =
            "https://api.openweathermap.org/data/2.5/onecall?lat=${latitude}&lon=${longitude}&exclude=24,daily=2&appid=APPKEY&units=metric"//URL
        val requestQueue = Volley.newRequestQueue(application)//RequestQueue 변수 선언
}`

4. URL에 대한 응답을 받기 위한 JsonObjectRequest 변수를 선언합니다. 이때 들어와야하는 파리미터는 데이터를 받아 들이는 방식(Post, Get 등등..), url, 받아들이는게 성공한 경우의 코드, 실패한 경우의 코드 이것들을 받아와야 합니다.

`val jsonObjectRequest = JsonObjectRequest(Request.Method.GET, url, null,

    Response.Listener { response ->
        val jsonObject = response.getJSONObject("current")
        val temp = jsonObject["temp"].toString()
        val feels_like = jsonObject["feels_like"].toString()

        Log.d(TAG,"기온 : ${temp} / 체감온도 : ${feels_like}")

        var current_weather_array = jsonObject.getJSONArray("weather")
        var current_weather_object = current_weather_array.getJSONObject(0)
        var icon_code = current_weather_object.getString("icon")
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
        Toast.makeText(this,"데이터를 호출하는데 실패했습니다.", Toast.LENGTH_SHORT).show()
    }
)`

![](https://www.google.com/url?sa=i&url=http%3A%2F%2Fm.kyeongin.com%2Fview.php%3Fkey%3D20181010000733388&psig=AOvVaw1ISGDynBUZpLF7rHVRCsL3&ust=1617540176973000&source=images&cd=vfe&ved=0CAIQjRxqFwoTCPC7leqN4u8CFQAAAAAdAAAAABAD)