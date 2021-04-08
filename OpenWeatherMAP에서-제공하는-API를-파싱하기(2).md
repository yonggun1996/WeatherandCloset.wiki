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