### RecyclerView를 사용하게된 이유 : 앞서 스피너로 날짜와 시간을 설정하면 그에 따른 날씨들을 1시간 단위로 보여줘야 했습니다. 레이아웃을 적게 차지하면서 많은 양의 데이터를 한번에 보여줄 수 있는 방법을 RecyclerView를 사용하게 되었습니다.

### 리스트뷰의 요소

1. 데이터(Data) : 리스트뷰를 보여줄 일과뇐 규칙을 가진 데이터들이 필요합니다. 저는 현재 날짜와 날씨, 날씨에 대한 이미지, 기온을 나타내야 했습니다.

2. 스크롤 영역(ScrollArea) : 리스트뷰를 보여줄 화면 영역을 말합니다.

3. 뷰홀더(ViewHolder) : 데이터가 적용될 반복되는 뷰를 말합니다.저는 activity_set_weather.xml에서 반복될 데이터의 구조를 설정하고, WeatherViewHolder.kt에서 xml에서 설정한 구조에서 데이터를 설정합니다.

4. 어댑터(Adapter) : 함수처럼 데이터를 컨트롤하는 역할을 합니다. 데이터를 뷰홀더의 어떤 부분에 적용해야하는지 설정해줍니다. 뷰홀더에 받아온 데이터를 연결하는 역할을 합니다.


### 사용방법

1. build.gradle에서 라이브러리를 추가합니다.

```
implementation "androidx.recyclerview:recyclerview:1.1.0"
```

2. 데이터를 받는 데이터 클래스 만들기

```kotlin
class WeatherData(val date : String, val weather_img_code : String, val weather_text : String, val temp : Int){

}
```

RecyclerView에 데이터를 전달하기 위한 클래스입니다. 저는 날짜, 날씨에 대한 이미지, 현재 날씨, 현재기온을 받아올 예정입니다.

3. 각각의 데이터를 WeatherData리스트에 담고 WeatherData()클래스에 넘겨 각각의 데이터를 저장합니다.

```kotlin
val setting_weather_list : ArrayList<WeatherData> = ArrayList<WeatherData>() //하나의 viewholder를 표현하기 위한 리스트
setting_weather_list.add(WeatherData(setting_date_txt,weather_icon,setting_weather_txt,Math.round(dt_temp).toInt())) //WeatherData에 데이터를 전달
```

4. 하나의 뷰홀더가 될 xml파일을 설정합니다.

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="150dp"
    android:layout_height="wrap_content"
    android:orientation="vertical">

    <TextView
        android:id="@+id/setting_date_tv"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center"
        android:gravity="center"
        android:text="날짜"
        android:textSize="15sp"
        android:textColor="@color/text"/>

    <ImageView
        android:id="@+id/setting_image_iv"
        android:layout_width="45dp"
        android:layout_height="45dp"
        android:layout_gravity="center"
        android:gravity="center" />

    <TextView
        android:id="@+id/setting_weather_tv"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center"
        android:gravity="center"
        android:text="날씨"
        android:textSize="15sp"
        android:textColor="@color/text"/>

    <TextView
        android:id="@+id/setting_temp_tv"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center"
        android:gravity="center"
        android:text="온도"
        android:textSize="15sp"
        android:textColor="@color/text"/>

</LinearLayout>
```

