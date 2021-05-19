### RecyclerView를 사용하게된 이유 : 앞서 스피너로 날짜와 시간을 설정하면 그에 따른 날씨들을 1시간 단위로 보여줘야 했습니다. 레이아웃을 적게 차지하면서 많은 양의 데이터를 한번에 보여줄 수 있는 방법을 RecyclerView를 사용하게 되었습니다.

### 리스트뷰의 요소

1. 데이터(Data) : 리스트뷰를 보여줄 일관된 규칙을 가진 데이터들이 필요합니다. 저는 현재 날짜와 날씨, 날씨에 대한 이미지, 기온을 나타내야 했습니다.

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

5. REcyclerView의 어댑터에 사용할 뷰홀더를 kt파일로 만듭니다. set_weather.xml에서 설정한 이미지뷰, 테그트뷰를 여기서 정의합니다.

```kotlin
//RecyclerView 어댑터에 사용할 뷰홀더
class WeatherDataViewHolder(v : View) : RecyclerView.ViewHolder(v) {

    var view : View = v//activity_set_weather xml파일의 이미지와 텍스트뷰를 설정하기위해 view를 끌어온다

    fun bind(item: WeatherData){

        //이미지 설정
        val url = "http://openweathermap.org/img/wn/${item.weather_img_code}@2x.png"
        Glide.with(view.context)
            .load(url)
            .into(view.setting_image_iv)

        view.setting_date_tv.text = item.date//날짜 설정
        view.setting_weather_tv.text = "날씨 : " + item.weather_text//날씨 설정
        view.setting_temp_tv.text = "기온 : " + item.temp.toString()//온도 설정
    }

}

```

6. Adapter 클래스를 만듭니다. 이 클래스는 RecyclerView.Adapter<WeatherDataViewHolder>()를 상속받은 후 필수로 선언해야하는 메소드들을 선언합니다.

```kotlin
class WeatherAdapter(val itemList : ArrayList<WeatherData>) : RecyclerView.Adapter<WeatherDataViewHolder>() {

    override fun getItemCount(): Int {
        //생성자로부터 받은 데이터의 갯수 측정
       return itemList.size
    }

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): WeatherDataViewHolder {
        //어댑터에서 사용할 뷰홀더를 성정
        val inflatedView = LayoutInflater.from(parent.context)
            .inflate(R.layout.activity_set_weathers,parent,false)

        return WeatherDataViewHolder(inflatedView)
    }

    override fun onBindViewHolder(holder: WeatherDataViewHolder, position: Int) {
        //뷰홀더의 apply 함수를 이용해서 bind함수를 호출해서
        //각각의 데이터를 item_contacts를 사용하는 ViewHolder에 적용한다.
        val item = itemList[position]
        holder.apply {
            bind(item)
        }
    }
}
```

-getCount() : 생성자로붙 받은 데이터의 갯수 측정
-onCreateViewHolder(parent: ViewGroup, viewType: Int) : 어댑터에서 사용할 뷰홀더를 설정
-onBindViewHolder(holder: WeatherDataViewHolder, position: Int) : 뷰홀더의 apply함수를 이용해 bind함수를 호출한다. 그 후 각각의 데이터를 item_contacts를 사용하는 ViewHolder에 적용한다

7. WeatherActivity에서 어댑터를 연결하는 코드를 작성합니다.

```kotlin
val adapter = WeatherAdapter(setting_weather_list)
mRecyclerView.adapter = adapter
```

8. activity_weather.xml에 RecyclerView를 선언해 설정한 데이터들이 들어갈 수 있도록 합니다.

```
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:orientation="vertical" android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:layout_margin="10dp"
    android:background="@color/background">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1.5"
        android:orientation="vertical">

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="center"
            android:text="설정한 시간의 날씨"
            android:textSize="30dp"
            android:layout_marginBottom="10dp"
            android:textColor="@color/text"/>

        <androidx.recyclerview.widget.RecyclerView
            android:id="@+id/mRecyclerView"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:scrollbars="horizontal"
            app:reverseLayout="true"
            app:layoutManager="androidx.recyclerview.widget.LinearLayoutManager"/>

    </LinearLayout>
</LinearLayout>
```

9. 저는 RecyclerView를 가로로 보여줘야 했기 때문에 다음과 같이 코드를 짰습니다.

```kotlin
mRecyclerView.layoutManager = LinearLayoutManager(this).also { it.orientation = LinearLayoutManager.HORIZONTAL }
```

-RecyclerView를 어떻게 설정하는지 알게 된 블로그 : https://dalgonakit.tistory.com/138

-RecyclerView를 가로로 보여주게 하는 방법을 알게된 블로그 : https://gyubgyub.tistory.com/36