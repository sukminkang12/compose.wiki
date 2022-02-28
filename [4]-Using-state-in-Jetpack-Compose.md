### Using state in Jetpack Compose
## state
시간이 지남에 따라 바뀔 수 있는 모든 값.  
예를들어, room DB에 저장된 값, 클래스의 변수 또는 가속도계에서 읽은 기기의 값일 수도 있다.  
## UI 업데이트 루프
![image](https://user-images.githubusercontent.com/39121338/155960721-272614ff-95ae-4b6c-bc6b-15adb2ea8252.png)  
모든 안드로이드 앱에는 위와 같은 UI 업데이트 루프가 있다.  

event - 사용자 또는 프로그램 다른 부분에 의해 생성  
update state - event handler는 UI 에서 사용하는 state를 변경  
display state - 새로운 state를 표시하도록 UI를 업데이트  
