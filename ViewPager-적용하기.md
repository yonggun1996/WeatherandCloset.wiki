### 이번에는 처음 앱을 설치한 사람들에게 간단하게 앱을 설명해주는 기능이 있었으면 좋겠다고 생각을 했습니다. 구글링을 해본 결과 Viewpager가 있다는 것을 알게 됐고, ViewPager와 ViewPager2가 어떻게 다른것인지에 대해 알게 되었습니다.

1. ViewPager와 ViewPager2는 어떻게 다른가?
  - 세로 방향으로 넘겨볼 수 있습니다.
  - 오른쪽에서 왼쪽으로 이동할 수 있게 했습니다.
  - 출처 : https://developer.android.com/training/animation/vp2-migration
  
2. 종속성을 추가합니다.

```implementation "androidx.viewpager2:viewpager2:1.0.0"```

3. 보여줄 화면들의 xml을 만듭니다. 저는 하나의 프래그먼트에 이미지와 이미지를 설명하는 텍스트를 설정했습니다.

- 첫 번째 화면에 대한 xml코드

```xml
<?xml version="1.0" encoding="utf-8"?>
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".Intro1Fragment">

    <androidx.constraintlayout.widget.ConstraintLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent">

        <TextView
            android:id="@+id/textView_fragment_logo"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="32dp"
            android:text="Weather &amp; Closet"
            android:textSize="20dp"
            android:textColor="#FF8200"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toTopOf="parent" />

        <ImageView
            android:id="@+id/intro_img1"
            android:layout_width="240dp"
            android:layout_height="400dp"
            android:layout_marginTop="36dp"
            android:src="@drawable/explicate1"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toBottomOf="@+id/textView_fragment_logo" />

        <TextView
            android:id="@+id/intro_exp1"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="24dp"
            android:text="먼저 성별을 선택합니다."
            android:textColor="#323232"
            android:textSize="20dp"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toBottomOf="@+id/intro_img1" />

    </androidx.constraintlayout.widget.ConstraintLayout>
</FrameLayout>
```

우선 전체 화면을 FrameLayout으로 감쌉니다. 그 후 ConstraintLayout을 FrameLayout의 가로, 세로를 "match_parent"로 맞춥니다. 그 후 이미지와 텍스트를 각각 설정했습니다.

4. 각 xml코드에 연결되는 프래그먼트를 설정합니다.

```kotlin
import android.os.Bundle
import androidx.fragment.app.Fragment
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup

class Intro1Fragment : Fragment() {
    override fun onCreateView(
        inflater: LayoutInflater, container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View? {
        // Inflate the layout for this fragment
        return inflater.inflate(R.layout.fragment_intro1, container, false)

    }
}
```
이렇게 각각의 프래그먼트를 설정하면 추후에 보여줄 어댑터를 통해 프래그먼트를 호출해 각각에 맞는 화면을 보여주게 됩니다.

5. 각각의 프래그먼트를 보여주고 끼워줄 xml 파일을 만듭니다. 종속성을 설정한 ViewPager2를 xml코드 상에 입력을 하게 되고 kotlin 코드로 만든 어댑터를 연결을 하면 ViewPager2에 화면이 보여지게 됩니다.

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <androidx.viewpager2.widget.ViewPager2
        android:id="@+id/intro_pager"
        android:layout_width="match_parent"
        android:layout_height="650dp"
        app:layout_constraintBottom_toTopOf="@+id/next_button"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintVertical_bias="0.0">

    </androidx.viewpager2.widget.ViewPager2>

    <Button
        android:id="@+id/next_button"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginEnd="30dp"
        android:layout_marginBottom="20dp"
        android:text="다음"
        android:textColor="#FF8200"
        android:background="@drawable/layout_border"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

또한 버튼은 다음페이지를 넘기기 위해서 만들었습니다.

6. 각 프래그먼트를 연결해주는 어댑터를 만듭니다.
```kotlin
class IntroFragmentAdapter(fragmentActivity: FragmentActivity) : FragmentStateAdapter(fragmentActivity) {

    override fun getItemCount(): Int {
        return 5
    }

    override fun createFragment(position: Int): Fragment {
        //FragmentActivity에 연결이 됐을 때
        //각 페이지마다 설정한 클래스를 반환해 각각의 내용을 보여준다
        if(position == 0){
            return Intro1Fragment()
        }else if(position == 1){
            return Intro2Fragment()
        }else if(position == 2){
            return Intro3Fragment()
        }else if(position == 3){
            return Intro4Fragment()
        }else{
            return Intro5Fragment()
        }
    }


}
```

어댑터를 설정할때에는 FragmentStateAdapter를 상속을 받은 후에 실행을 해야 합니다. 그에 따른 메소드를 선언을 해야 하는데 페이지의 개수를 알려주는 메소드인 getItemCount()와 Fragment와 연결된 각 페이지를 보여주는 createFragment(position: Int)를 선언합니다.

createFragment 메소드에는 보여줄 페이지를 받아오면  position으로 받아오면 각각의 프래그먼트를 보여주게 합니다.

7. 프래그먼트를 보여줄 액티비티를 설정하는 kotlin파일을 만듭니다. 여기서는 어댑터 클래스와 연결을 하고, 그에 따른 viewpager2를 설정합니다. 또한 버튼 클릭 후 이벤트를 설정을 합니다.

```kotlin 
class FragmentActivity : AppCompatActivity(){

    private val TAG = "FragmentActivity"
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_fragment_main)
        Log.d(TAG, "intro page")

        //액션바 숨김
        val actionBar = supportActionBar
        actionBar?.hide()

        val viewPager2 : ViewPager2 = findViewById(R.id.intro_pager)
        val adapter_val = IntroFragmentAdapter(this)//Adapter 클래스와 연결하기 위한 상수
        intro_pager.adapter = adapter_val//activity_fragment_main에서 설정한 viewpager2를 어댑터와 연결한다


        next_button.setOnClickListener {
            if(viewPager2.currentItem == 4){//마침버튼을 누르면 main페이지로 이동
                startActivity(Intent(this, MainActivity::class.java))
                finish()
            }else{//버튼을 눌렀을 때 마지막 페이지가 아니면 다음 장으로 넘긴다
                viewPager2.currentItem = viewPager2.currentItem + 1
            }
        }

        //viewpager의 몇 번째 페이지인가를 알게 하는 코드
        viewPager2.registerOnPageChangeCallback(object : ViewPager2.OnPageChangeCallback(){
            override fun onPageSelected(position: Int) {
                super.onPageSelected(position)

                if(position == 4){//마지막 페이지면 버튼이 마침 버튼으로 바뀐다
                    next_button.setText("마침")
                }else{//그렇지 않으면 다음 버튼이 된다
                    next_button.setText("다음")
                }
            }
        })

    }


}
```

※ ViewPager2를 사용하는데 도움이 된 블로그와 사이트 : https://choheeis.github.io/newblog//articles/2020-08/ViewPager2 (전반적인 ViewPager2를 어떻게 사용하는지 알게 되었습니다.)

https://quarl894.github.io/articles/2017-11/Android-App-%EC%B2%AB-%EC%8B%A4%ED%96%89-%EC%B2%B4%ED%81%AC(SharedPreferences)(처음으로 실행했는지 알기 위해서 이 블로그를 참고했습니다.)