### 추가했으면 하는 기능
i18n (Internationalization) - 영어, 한국어, 등 다양한 언어 지원

## 지도 API
### Comparision of Leaflet & Mapbox

Leaflet

- [Leaflet — an open-source JavaScript library for interactive maps](https://leafletjs.com/) 

- BDS-2 라이센스

- 2010년에 만들어진 라이브러리

- 사용하기 쉽고 가벼운 라이브러리

- 오래된 라이브러리인 만큼 다수의 플러그인과 많은 예시, 커뮤니티 존재

- 3D지도와 같은 고급 기능이 필요하지 않은 간단한 2D 지도 구현에 적합

- d3를 활용하여 매핑을 하고자할 때, 기본적으로는 가장 익숙하고, 친근한 네이버지도나 구글맵을 활용하고, 추가적으로 데이터에 맞는 지도의 레이어를 구성하고싶을때는 이 leaflet를 활용하면 좋다. (**D3.js (Data-Driven Documents)**는 웹브라우저 상에서 동적이고 인터렉티브한 정보 시각화를 구현하기 위한 자바스크립트 라이브러리이다.)

Mapbox

- 지도 사용시 MAU 25,000명까지 무료

- OpenLayers와 Leaflet에서 제공하지 못하는 3D 지도 렌더링 기능을 제공할 수 있는 - 지도 라이브러리

- Mapbox GL v2 부터 유료 전환

- [[Library] 지도 관련 라이브러리 Leaflet.js](https://bryceyangs.github.io/study/2021/04/04/Library-Leaflet/) 

- [▶d3.js 튜토리얼 :: Leaflet map 라이브러리 활용하기 ① 기본설정](https://visualize.tistory.com/360) 

### Flutter에서 Leaflet을 활용하여 지도 그리기

- Flutter_map package를 사용하여 지도를 구현하는 방법

  준비물

  Flutter Map Package:   [pub.dev/packages/flutter_map](https://pub.dev/packages/flutter_map)

  Geolocator Package:   [pub.dev/packages/geolocator](https://pub.dev/packages/geolocator)

  위 두 Package를 설치합니다.

  Flutter Map은 leaflet기반으로 구성되어있는 지도를 그려주는 라이브러리입니다.

  Geolocator는 현재 사용자의 위치를 받아오기 위해 사용하는 라이브러리입니다.

  **자세한 구현 코드 등은 링크 참고

  [[Flutter] Flutter_map package를 사용해 지도 구현하기](https://bigstar-vlog.tistory.com/72) 

- Flutter에서 Mapbox를 활용하여 지도를 구현하는 방법

  Flutter MapBox Integration: Complete Guide with Example ([Flutter MapBox Integration: Complete Guide with Example](https://dhruvnakum.xyz/flutter-mapbox-integration-complete-guide-with-example) )

  : Flutter와 mapbox연동이 링크에 굉장히 자세히 설명되어 있음

  flutter : Mapbox_gl package ([mapbox_gl | Flutter Package](https://pub.dev/packages/mapbox_gl) )

## 크롤링
INPUT : 위도, 경도, 반지름 (검색할 구역을 원으로 잡았을 때 그 원의 반지름), Type(optional, 장소의 종류 (e.g. 레스토랑, 옷가게, 주점, etc.)

OUTPUT : 가까운 20개의 위도, 경도, 이름, place_id, compound_code, global_code, rating

**Type을 지정할 것인가?**

| Type을 지정하지 않고 지역의 반지름을 작게 잡고, 인구 밀도 단위로 촘촘하게 크롤링 하는 방향으로 진행

**API도 금액이 있고 반지름안에서 가까운 20개만 response되므로 도시로 갈수록 위도, 경도, 반지름을 좁게 설정하고, 시골로 갈수록 위도, 경도, 반지름을 크게 설정해야하는데 어떻게 알고리즘을 구성할 것인가?**

| 지역별 인구밀도를 기준으로 크롤링의 분포를 달리 반영함. (Census를 기준으로 인구밀도, 또는 가게밀도를 측정해서 진행 할 예정)

구글 맵  / 장소 세부 정보 API(검색을 위해서는 place_id 필요)

장소 세부정보  |  Places API  |  Google for Developers 

구글 맵 / 주변 지역 키워드 검색(place_id, type, rate 확인 가능) <- 이것만으로 충분하다고 봄

주변 지역 검색  |  Places API  |  Google for Developers