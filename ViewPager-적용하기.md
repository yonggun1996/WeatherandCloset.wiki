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