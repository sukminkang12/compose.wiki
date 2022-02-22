# Layouts in Jetpack Compose
### CompositionLocalProvider
'composition tree'를 통해 암시적으로 데이터를 전달 할 수 있다.  
독특하게도 가변인자를 받는 함수이다.

### LocalContentAlpha
Child의 불투명도 수준을 정의한다.  
CompositionLocalProvider 의 인자 중 하나로 넣을 수 있다.

## Modifier 추가 정보
### 선택적 Modifier 매개변수
대부분의 Composable은 선택적 Modifier를 매개변수로 받아 유연한 구성이 가능하다.  
따라서, 설계를 할 때 이 부분을 고려해 설계한다면 확장성이 유용해진다. 

### 매개변수의 순서가 중요하다
```
modifier.padding(16.dp).clickable 
```
위 경우엔 padding이 적용되고나서 clickable이 되기때문에 클릭가능한 영역이 16dp 만큼의 영역이 줄어든다.  

이를 방지하기 위해
```
modifier.clickable{}.padding(16.dp)
```
clickable을 먼저 적용하고 padding을 적용하는것이 중요하다.

## Scaffold
`TopAppBar`, `BottomAppBar`, `FloatingActionButton` 과 같은 일반적인 최상위 Material 구성 요소에 대한 슬롯을 제공한다.  
### topBar
레이아웃에서 최상단을 구성하는 요소 
### TopAppBar
기본으로 제공하는 제목, 탐색 아이콘 및 작업을 위한 슬롯이 있는 Composable

### Lazy list
Column은 화면에 표시되지 않은 항목까지 포함한 모든 목록을 렌더링하므로 목록 크기가 커지면 성능에 문제가 발생한다.  
이 문제를 방지하기 위해 Lazy Column을 사용하여 화면에 보이는 항목만 렌더링하도록 구현한다.  

### Image
Bitmap 혹은 벡터 이미지를 사용할 수 있는 Composable.  
이미지를 원격으로 가져오는 경우 앱에서 asset을 다운로드하고 비트맵으로 디코딩한다음 Image와 함께 렌더링한다.  
이러한 단계를 단순화하기 위해 효율적으로 작업을 실행하는 Composable을 제공하는 Coil 라이브러리를 사용한다.

### animateScrollToItem
기존의 smoothscrolltoposition 처럼 Compose 에서 제공하는 스크롤 위치 수동제어 기능이다.  
스크롤하는 동안 목록 렌더링을 차단하는 것을 방지하기 위해 스크롤 API는 일시 중단 하는 기능이다.   
따라서 코루틴을 사용하는 CoroutineScope 내에서 사용해야만 한다.  
